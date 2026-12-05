# PostgreSQL & SQL — Learning Roadmap

A practical, interview-oriented learning track covering relational database design, SQL problem-solving, PostgreSQL internals, concurrency, query performance, and production database architecture.

The roadmap contains **12 focused chapters** organized by difficulty. It balances portable SQL fundamentals with PostgreSQL-specific behavior and emphasizes engineering decisions that matter in production systems.

## Learning Levels

- **Beginner:** Database concepts, PostgreSQL architecture, SQL syntax, and relational querying.
- **Intermediate:** Data modeling, analytical SQL, indexing, transactions, and concurrency.
- **Advanced:** PostgreSQL storage internals, query planning, optimization, and advanced features.
- **Expert:** Replication, availability, recovery, scalability, and database architecture.

## Table of Contents

### Beginner

1. [Database Fundamentals and PostgreSQL Architecture](01-beginner/01-database-fundamentals-and-postgresql-architecture.md)
2. [SQL Fundamentals, Data Types and Constraints](01-beginner/02-sql-fundamentals-data-types-and-constraints.md)
3. [SQL Queries, Joins, Subqueries and Set Operations](01-beginner/03-sql-queries-joins-subqueries-and-set-operations.md)

### Intermediate

4. [Data Modeling, Relationships and Normalization](02-intermediate/04-data-modeling-relationships-and-normalization.md)
5. [Aggregations, Window Functions and Advanced SQL](02-intermediate/05-aggregations-window-functions-and-advanced-sql.md)
6. [Indexing Strategies and Query Performance](02-intermediate/06-indexing-strategies-and-query-performance.md)
7. [Transactions, ACID and Concurrency Control](02-intermediate/07-transactions-acid-and-concurrency-control.md)

### Advanced

8. [PostgreSQL Internals, MVCC and Storage Architecture](03-advanced/08-postgresql-internals-mvcc-and-storage-architecture.md)
9. [Query Planning, EXPLAIN and Database Optimization](03-advanced/09-query-planning-explain-and-database-optimization.md)
10. [PostgreSQL Advanced Features and Application Integration](03-advanced/10-postgresql-advanced-features-and-application-integration.md)

### Expert

11. [Replication, Partitioning, Backup and High Availability](04-expert/11-replication-partitioning-backup-and-high-availability.md)
12. [Database Architecture, Scalability and Interview Preparation](04-expert/12-database-architecture-scalability-and-interview-preparation.md)

## Scope and Learning Priorities

The chapters concentrate on:

- Relational database concepts, PostgreSQL client-server architecture, processes, schemas, and database objects.
- SQL data definition, manipulation, querying, types, NULL semantics, constraints, and keys.
- Joins, subqueries, CTEs, set operations, aggregation, and window functions.
- Entity relationships, schema design, normalization, denormalization, and integrity.
- PostgreSQL indexes, index selection, query plans, statistics, and performance tuning.
- Transactions, ACID, MVCC, isolation levels, row and table locks, deadlocks, and anomalies.
- Heap storage, pages, tuples, WAL, shared buffers, visibility maps, vacuum, and autovacuum.
- JSONB, arrays, full-text search, extensions, functions, triggers, and application integration.
- Replication, partitioning, backup, point-in-time recovery, failover, and high availability.
- Connection pooling, workload management, scaling strategies, multi-tenant architecture, and database system design.

Individual SQL operators, data types, index operator classes, PostgreSQL configuration parameters, and maintenance commands are taught inside the chapters where they are useful. They do not become standalone chapters unless they warrant substantial independent treatment.

## Chapter Standard

Each chapter focuses on its own subject; difficulty is represented by the folder rather than repeated as sections inside every chapter. Depending on the topic, chapters include:

- Learning objectives and prerequisites.
- Detailed conceptual explanations and why the feature or mechanism exists.
- SQL execution behavior and PostgreSQL internals where relevant.
- Runnable SQL examples with sample schemas, data, queries, and expected results.
- Query plans, diagrams, and step-by-step reasoning where useful.
- Real-world product scenarios and production database considerations.
- Advantages, limitations, trade-offs, best practices, and common mistakes.
- Meaningful interview questions with reasoned answers.
- Practical SQL exercises, key takeaways, and authoritative references.

The material is oriented toward product-based software engineering interviews, emphasizing SQL problem-solving, data integrity, query-performance diagnosis, concurrency reasoning, and scalable database architecture.

## Version and Documentation Notes

The track uses PostgreSQL's current official documentation as the primary reference. PostgreSQL features, planner behavior, defaults, and configuration options can vary by major version. Verify details against the version deployed in a project.

## Prerequisites

Basic programming logic and familiarity with application data are helpful. No prior database administration experience is required. Basic command-line knowledge is useful for running PostgreSQL locally.

## Official References

- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/current/)
- [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [SQL Commands](https://www.postgresql.org/docs/current/sql-commands.html)
- [Queries](https://www.postgresql.org/docs/current/queries.html)
- [Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [Concurrency Control](https://www.postgresql.org/docs/current/mvcc.html)
- [Performance Tips](https://www.postgresql.org/docs/current/performance-tips.html)
- [Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
- [High Availability, Load Balancing and Replication](https://www.postgresql.org/docs/current/high-availability.html)

---

**Model the data. Understand the query. Engineer for correctness and scale.**