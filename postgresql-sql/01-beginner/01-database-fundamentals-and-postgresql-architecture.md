# Database Fundamentals and PostgreSQL Architecture

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain what a database solves and distinguish a DBMS, RDBMS, and database instance.
- Describe relational database concepts: relations, rows, columns, keys, schemas, and constraints.
- Explain PostgreSQL's client-server architecture and major server components.
- Trace a SQL request from a client through parsing, planning, execution, and result delivery.
- Understand PostgreSQL processes, memory areas, and background workers at a high level.
- Explain how PostgreSQL uses transactions and WAL to preserve correctness and durability.
- Identify when relational modeling is appropriate and describe common engineering trade-offs.

## 1. Why Databases Exist

Applications need to store state beyond the lifetime of a process or browser session. That state must remain available across restarts, be shared among multiple application instances, support concurrent access, and preserve correctness when failures occur.

A database management system (DBMS) provides software for storing, retrieving, updating, and protecting data. It manages concerns that would otherwise be difficult to implement consistently inside every application:

- Durable storage and recovery after process or machine failure.
- Concurrent operations from many clients.
- Data integrity through constraints and transactions.
- Querying and indexing for efficient retrieval.
- Access control and operational management.
- Backup, replication, monitoring, and maintenance.

Without a DBMS, an application might store records in files and invent its own locking, indexing, recovery, consistency, and query mechanisms. That can work for narrow workloads, but it becomes complex when several processes need safe concurrent access.

### 1.1 Database vs DBMS vs Database Server

| Term | Meaning | Example |
|---|---|---|
| Database | An organized collection of data | A commerce application's customer and order data |
| DBMS | Software that manages databases | PostgreSQL |
| Database server/instance | A running DBMS service managing database storage and client connections | A PostgreSQL server process group |
| Database client | Software that connects to and issues requests to the server | psql, an application driver, or an administration tool |

A PostgreSQL server can host multiple databases within one cluster. Each database contains schemas and objects such as tables, views, indexes, sequences, and functions.

### 1.2 File Storage vs Database

| Concern | Application-managed files | Relational database |
|---|---|---|
| Concurrent writes | Application must coordinate access | Transaction and locking mechanisms |
| Querying | Custom parsing and indexing | SQL and query planner |
| Integrity | Custom validation and coordination | Constraints and transactions |
| Recovery | Custom protocols and backups | WAL, recovery, and backup facilities |
| Relationships | Application-maintained references | Keys and joins |

A database does not remove the need for application design. It provides well-defined mechanisms that applications can use.

## 2. What Is a Relational Database?

A relational database organizes data into relations, commonly represented as tables. A table has columns with defined types and rows representing records.

Consider a simplified commerce system:

**customers**

| id | email | display_name |
|---:|---|---|
| 1 | maya@example.com | Maya |
| 2 | arun@example.com | Arun |

**orders**

| id | customer_id | status | total_cents |
|---:|---:|---|---:|
| 101 | 1 | paid | 4500 |
| 102 | 1 | pending | 1800 |
| 103 | 2 | paid | 7200 |

The orders.customer_id column refers to customers.id. This relationship lets the application retrieve related information without duplicating all customer data in each order row.

### 2.1 Core Relational Terms

- **Relation:** The mathematical concept represented by a table.
- **Tuple:** A row in a relation.
- **Attribute:** A named column.
- **Domain:** The set of valid values for an attribute, approximated in SQL by a data type and constraints.
- **Candidate key:** A minimal set of attributes that uniquely identifies a row.
- **Primary key:** The candidate key chosen as the table's main identifier.
- **Foreign key:** A constraint that requires referenced values to exist in another table or the same table.
- **Constraint:** A rule that restricts valid database states.

SQL tables are practical implementations of relational ideas and include behavior such as NULL values, duplicate rows unless prohibited, and ordering that the relational model does not assume by default.

### 2.2 Primary and Foreign Keys

A primary key uniquely identifies each row and cannot be NULL. A foreign key enforces a relationship between tables.

~~~sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    display_name TEXT NOT NULL
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customers(id),
    status TEXT NOT NULL,
    total_cents INTEGER NOT NULL CHECK (total_cents >= 0)
);
~~~

The database prevents duplicate customer IDs, duplicate email values, missing customer references, and negative order totals.

A foreign key protects referential integrity, but it does not decide whether the current application user is allowed to access a row. Authorization remains an application/security concern.

## 3. What Is PostgreSQL?

PostgreSQL is an open-source object-relational database management system (ORDBMS). It implements SQL and adds features such as extensible data types, indexing methods, procedural languages, JSON support, and a rich extension ecosystem.

PostgreSQL is used for transactional applications, analytics workloads, geospatial data, and systems that need strong relational integrity.

Important characteristics include:

- ACID transactions and multiple isolation levels.
- MVCC-based concurrency control.
- Write-ahead logging and crash recovery.
- Declarative constraints and referential integrity.
- A cost-based query planner and multiple index access methods.
- Extensible types, operators, functions, and extensions.
- Streaming and logical replication capabilities.

PostgreSQL is not just a SQL parser around files. It is a database server with processes, memory management, storage structures, recovery mechanisms, and a query execution engine.

## 4. PostgreSQL Architecture

PostgreSQL uses a client-server architecture. Clients communicate with the server using the PostgreSQL wire protocol. The server accepts connections, authenticates clients, executes statements, and returns results.

~~~mermaid
flowchart TB
    C1[Application Driver] --> L[Postmaster / Main Server Process]
    C2[psql / Admin Client] --> L
    C3[Other Client] --> L
    L --> B1[Backend Process: Client 1]
    L --> B2[Backend Process: Client 2]
    L --> B3[Backend Process: Client 3]
    B1 --> SH[(Shared Memory)]
    B2 --> SH
    B3 --> SH
    B1 --> ST[(Database Storage)]
    B2 --> ST
    B3 --> ST
    BG[Background Processes] --> SH
    BG --> ST
~~~

The diagram is conceptual. Shared memory coordinates server activity, and background processes perform duties such as WAL writing, checkpointing, vacuuming, and statistics collection.

### 4.1 Main Server Process

On a typical Unix-like deployment, the main PostgreSQL process is commonly known as the postmaster. It:

- Starts and supervises server processes.
- Listens for connection requests.
- Performs initial connection handling and authentication coordination.
- Creates a dedicated backend process for an accepted client connection.
- Manages server shutdown and process lifecycle.

Terminology and implementation details vary by platform, but the central model is a supervising server process plus worker processes.

### 4.2 Backend Processes

In PostgreSQL's traditional process-based architecture, each active client connection is served by a backend process.

A backend is responsible for work associated with that client:

- Receiving protocol messages.
- Parsing and analyzing SQL.
- Planning statements where required.
- Executing plans.
- Accessing shared buffers and storage.
- Sending rows and command results.

This architecture provides process isolation between client sessions, but each connection consumes resources. Very large numbers of direct connections can increase memory use and scheduling overhead. Connection pooling is therefore important for many deployments and is revisited in Chapter 10.

### 4.3 Background Processes

PostgreSQL uses background processes for system-wide work. Common examples include:

| Process | Responsibility |
|---|---|
| Background writer | Writes dirty shared-buffer pages over time |
| WAL writer | Flushes WAL data from shared memory to WAL files |
| Checkpointer | Performs checkpoint-related writes and records recovery points |
| Autovacuum launcher/workers | Coordinate and perform vacuum/analyze maintenance |
| WAL sender | Sends WAL to replication clients |
| WAL receiver | Receives WAL from a primary on a standby |
| Statistics-related workers | Support statistics collection and reporting, depending on version |

The exact process set depends on configuration, workload, and PostgreSQL version.

## 5. Memory and Storage at a High Level

PostgreSQL uses shared memory and per-process memory.

### 5.1 Shared Memory

Important shared areas include:

- **Shared buffers:** Cache database pages read from storage.
- **WAL buffers:** Hold WAL records before they are written to WAL files.
- **Lock and process structures:** Coordinate concurrent backend activity.
- **Other shared metadata:** Support transaction visibility, statistics, and synchronization.

### 5.2 Per-Backend Memory

Each backend also uses private memory for parsing/planning state, execution state, sort and hash operations, expression evaluation, and temporary operation contexts.

Settings such as work_mem influence memory available to certain query operations. It is not one global allocation per server; multiple operations and sessions can use it concurrently. A large value multiplied across active operations can produce substantial memory pressure.

### 5.3 Persistent Storage

A PostgreSQL cluster's data directory contains database files, relation data, WAL, configuration, and metadata. Tables and indexes are stored as relation files composed of fixed-size pages in the common implementation.

The physical representation is an advanced subject covered in Chapter 08. At this stage:

- Shared buffers cache pages in memory.
- Relation files persist table and index data.
- WAL records changes needed for durability and recovery.
- Checkpoints coordinate writing dirty pages and recovery state.

## 6. How PostgreSQL Executes a SQL Statement

A simplified query lifecycle:

~~~mermaid
flowchart TD
    A[Client sends SQL] --> B[Parse]
    B --> C[Analyze and Rewrite]
    C --> D[Plan]
    D --> E[Execute]
    E --> F[Read buffers or storage]
    F --> G[Return rows / command result]
~~~

### 6.1 Parse

The parser checks SQL syntax and builds an internal representation. Invalid grammar fails before execution.

### 6.2 Analyze and Rewrite

The analyzer resolves table and column names, checks types and permissions, and creates a query representation. The rewrite system applies rules such as view expansion.

### 6.3 Plan

The planner considers possible execution strategies and estimates costs using statistics and configuration. It may choose sequential scans, index scans, join algorithms, sorting, aggregation, and other plan nodes.

The planner selects a plan according to its cost model. It does not guarantee the fastest real-world plan because estimates can differ from actual data distribution or runtime conditions.

### 6.4 Execute

The executor runs plan nodes, accessing buffers and storage as required. It produces rows or performs a data-changing operation.

### 6.5 Return Results

The backend sends rows, metadata, and command status through the PostgreSQL protocol. A driver converts protocol data into language-level values.

Prepared statements and the extended query protocol can separate parse/plan work from repeated execution in some cases. Actual plan caching depends on statement usage and PostgreSQL planning decisions.

## 7. A First PostgreSQL Workflow

PostgreSQL can be accessed through command-line clients, graphical tools, or application drivers.

### 7.1 Connect with psql

A typical local connection:

~~~bash
psql -h localhost -p 5432 -U app_user -d commerce
~~~

Common psql commands:

~~~text
\\l          list databases
\\c commerce connect to a database
\\dn         list schemas
\\dt         list tables in the search path
\\d orders   describe a table
\\q          quit
~~~

Backslash commands are psql meta-commands, not SQL statements.

### 7.2 Create a Database and Schema

~~~sql
CREATE DATABASE commerce;
~~~

After connecting to that database:

~~~sql
CREATE SCHEMA app;

CREATE TABLE app.customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
~~~

A schema is a namespace inside a database. It helps organize objects and manage privileges. A schema is not the same thing as a database.

### 7.3 Insert and Query Data

~~~sql
INSERT INTO app.customers (email)
VALUES
    ('maya@example.com'),
    ('arun@example.com');

SELECT id, email, created_at
FROM app.customers
ORDER BY id;
~~~

SQL does not guarantee row ordering without ORDER BY. Do not rely on insertion order or a particular scan plan.

## 8. Relational Databases and Other Data Models

Relational databases are strong when data has meaningful structure, relationships, integrity constraints, and transaction requirements.

| Model | Typical structure | Often useful for |
|---|---|---|
| Relational | Tables, rows, relationships | Orders, payments, account data |
| Document | JSON-like documents | Flexible nested aggregates and evolving content |
| Key-value | Key mapped to value | Sessions, caches, simple lookups |
| Wide-column | Partitioned rows and column families | Large distributed write/read workloads |
| Graph | Nodes and edges | Relationship traversal and graph analysis |

These models are not interchangeable winners. Workload, query patterns, consistency needs, operational capabilities, and data relationships should drive the choice.

PostgreSQL can also store JSON and support specialized extensions. That does not remove the need to choose a suitable data model and access pattern.

## 9. PostgreSQL in Product Applications

A product backend may use PostgreSQL for accounts, organization memberships, orders, payment state, inventory, reservations, subscriptions, billing records, and audit/workflow state.

PostgreSQL is often the source of truth for transactional state. Caches, search engines, analytics stores, and message brokers may complement it, but introduce synchronization and consistency considerations.

### 9.1 Example: Order Creation

A correct order workflow often needs more than independent inserts. It must preserve business invariants:

- The customer exists.
- Each order item references a valid product.
- Prices and totals are calculated or verified by trusted server logic.
- Inventory rules are enforced.
- The order and associated records are committed atomically where required.

Transactions, constraints, locking, and isolation provide mechanisms for these guarantees. Their behavior is explored in Chapter 07.

## 10. Common Misconceptions and Mistakes

| Misconception or mistake | Why it is wrong | Correct understanding |
|---|---|---|
| A database is just a file | Concurrency, recovery, indexing, and transactions require machinery | A DBMS manages storage and coordinated access |
| A schema is the same as a database | PostgreSQL databases contain schemas | Database is top-level; schema organizes objects inside it |
| SQL returns rows in insertion order | Relations are unordered unless sorted | Use explicit ORDER BY |
| A primary key authorizes access | Keys identify rows, not user permissions | Enforce application authorization separately |
| More connections always mean more throughput | Connections consume server resources | Use pooling and capacity-aware concurrency |
| Shared buffers contain all database data | They are a cache | Data persists in relation files |
| Every successful INSERT is durable before commit | Transaction and WAL rules determine durability | Understand commit and WAL guarantees |

## 11. Best Practices

- Design relational entities around business concepts and explicit relationships.
- Use primary keys, foreign keys, NOT NULL, UNIQUE, and CHECK constraints to protect invariants.
- Avoid relying exclusively on application validation for data integrity.
- Use explicit column lists in INSERT and SELECT statements.
- Use ORDER BY whenever result order matters.
- Keep database roles and privileges scoped to required operations.
- Use connection pooling for applications with many concurrent requests.
- Keep PostgreSQL patched and use supported major versions.
- Monitor connection count, memory pressure, storage, replication lag, and query latency.
- Learn the actual query plan before tuning a slow query.
- Test backup and recovery procedures instead of assuming backups are usable.

## 12. Interview Questions and Answers

### Q1. What is a DBMS, and why do applications use one?

A DBMS manages durable storage, concurrent access, transactions, integrity, indexing, querying, and recovery. Applications use it to avoid implementing these capabilities independently and inconsistently.

### Q2. What is the difference between a database and a database server?

A database is an organized collection of data and objects. The database server is the running DBMS service that accepts connections and manages one or more databases. In PostgreSQL, a running cluster can host multiple databases.

### Q3. What makes PostgreSQL a relational database?

It supports relations represented as tables, typed columns, keys, constraints, joins, and declarative SQL. PostgreSQL adds extensibility and object-relational capabilities, while relational integrity and SQL remain central.

### Q4. What is the difference between a primary key and a foreign key?

A primary key uniquely identifies a row and cannot be NULL. A foreign key enforces that a value references an existing key in a related table, subject to its constraint definition.

### Q5. Explain PostgreSQL's process architecture.

A supervising server process accepts connections and starts backend processes for clients. Backends execute statements and coordinate through shared memory and storage. Background processes perform WAL writing, checkpointing, background writing, and autovacuum.

### Q6. Why does PostgreSQL use a process per client connection?

Process isolation separates backend execution contexts and can improve fault containment. The trade-off is per-connection memory and scheduling overhead, so applications commonly use connection pooling to control active server connections.

### Q7. What happens when PostgreSQL receives a SELECT statement?

It parses SQL, analyzes and rewrites the query, plans an execution strategy, executes the plan using buffers and storage, and returns rows through the client protocol. Prepared statements can change repeated parse and planning behavior.

### Q8. What is the role of the query planner?

The planner evaluates execution strategies using statistics and cost estimates, then selects a plan. It may choose scan types, join algorithms, sorting, and aggregation. Estimates can differ from actual runtime behavior.

### Q9. What are shared buffers?

Shared buffers are PostgreSQL's shared cache of database pages. Backends read pages from storage into this cache and may reuse them. They are not a replacement for persistent data files.

### Q10. What is WAL?

Write-ahead logging records changes in a log before corresponding data pages must be persisted. WAL supports crash recovery and replication. Durability behavior depends on commit and configuration settings.

### Q11. What is the difference between a database and a schema in PostgreSQL?

A database is a top-level collection of objects. A schema is a namespace inside a database used to organize tables, views, functions, and other objects. A connection is made to a database, then objects are resolved within schemas.

### Q12. Why is ORDER BY required for deterministic query ordering?

SQL results are not inherently ordered. Physical row layout and query plans can change. ORDER BY explicitly defines the order the client should observe.

### Q13. When would you choose PostgreSQL over a document database?

Choose PostgreSQL when relationships, joins, constraints, transactions, and structured querying are important. A document database may fit aggregate-oriented data with flexible nested structures and access patterns. The decision should come from workload and consistency needs.

### Q14. Why is a connection pool useful with PostgreSQL?

Creating and maintaining many server connections consumes resources. A pool reuses a bounded set of connections across application requests, reducing connection churn and controlling concurrency. Pool size must be coordinated across application instances.

### Q15. Can PostgreSQL constraints replace application validation?

No. Constraints protect database invariants for all writers, including concurrent and non-application clients. Application validation provides better errors and enforces business workflows. Both are needed at their appropriate boundaries.

## 13. Practical Exercises

### Exercise 1: Database Vocabulary

Define DBMS, database, cluster, schema, table, relation, tuple, attribute, primary key, foreign key, and constraint. Give a product-oriented example for each.

### Exercise 2: Model a Commerce Database

Design tables for customers, products, orders, and order_items. Identify primary keys, foreign keys, unique constraints, and non-negative quantity/price checks. Draw an ER diagram and explain each relationship.

### Exercise 3: Run a PostgreSQL Workflow

Install or start a local PostgreSQL instance. Connect with psql, create a database and schema, create a table, insert sample rows, query them with ORDER BY, and inspect objects using psql meta-commands.

### Exercise 4: Trace a Query

Take a SELECT query and explain its path through parsing, analysis, planning, execution, buffer access, and result delivery. Identify which steps may change for a prepared statement.

### Exercise 5: Connection Capacity

Assume a service runs 8 application instances and each instance may open 20 database connections. Calculate the maximum potential application connections. Explain why the safe database connection budget must account for other services, admin access, background jobs, and failover headroom.

### Exercise 6: Relational vs Document Model

Model a customer profile and its orders in relational and document styles. Compare update behavior, joins, duplication, integrity, and likely query patterns.

## 14. Key Takeaways

- A DBMS manages persistence, concurrency, integrity, querying, and recovery.
- PostgreSQL is a client-server relational database with extensible capabilities.
- Tables, keys, and constraints model data relationships and protect invariants.
- The server uses backend processes, shared memory, storage, and background workers.
- SQL statements pass through parse, analyze/rewrite, plan, and execute stages.
- Shared buffers cache pages; relation files persist data; WAL supports durability and recovery.
- SQL does not guarantee row order without ORDER BY.
- Connection pooling and operational monitoring matter even for a well-designed schema.

## 15. Further Reading

- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/current/)
- [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [PostgreSQL Server Process Architecture](https://www.postgresql.org/docs/current/server-start.html)
- [PostgreSQL Connection Settings](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [PostgreSQL Shared Memory and WAL Settings](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL Write-Ahead Logging](https://www.postgresql.org/docs/current/wal-intro.html)
- [PostgreSQL SQL Commands](https://www.postgresql.org/docs/current/sql-commands.html)

---

**Next:** Chapter 02 — SQL Fundamentals, Data Types and Constraints.