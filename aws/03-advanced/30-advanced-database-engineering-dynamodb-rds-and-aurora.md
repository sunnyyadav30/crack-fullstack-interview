# 30. Advanced Database Engineering: DynamoDB, RDS and Aurora

## Learning objectives
- Design DynamoDB tables from access patterns using partition and sort keys.
- Understand secondary indexes, transactions, Streams, TTL and global tables.
- Engineer relational connection management, pooling and read scaling.
- Explain Aurora operational capabilities and database deployment strategies.
- Design migrations, consistency and recovery for production data systems.

## 1. Database engineering starts with access patterns

A database choice is not just SQL versus NoSQL. Define:
- Read and write patterns and their peak rates.
- Data size, growth and retention.
- Consistency and transaction requirements.
- Query flexibility and relationship complexity.
- Latency, availability and recovery objectives.
- Operational expertise and cost constraints.

Chapter 08 introduces RDS, Aurora and DynamoDB. This chapter deepens data modeling, operational behavior and production engineering.

## 2. DynamoDB data modeling

DynamoDB is a managed key-value and document database. Design tables around access patterns. The partition key distributes items; an optional sort key organizes related items within a partition-key value and enables range or prefix access patterns.

Example single-table key model for an order platform:

| Entity | PK | SK | Attributes |
|---|---|---|---|
| Customer | CUSTOMER#123 | PROFILE | name, email |
| Order | CUSTOMER#123 | ORDER#9001 | status, total, createdAt |
| Order item | ORDER#9001 | ITEM#1 | productId, quantity |
| Shipment | ORDER#9001 | SHIPMENT#1 | carrier, tracking |

The exact model must be designed to support the queries. Single-table design is a technique, not a rule that every application must use one table.

### Access pattern to key design

```mermaid
flowchart TD
  Q[Business access patterns] --> P[Identify entity relationships]
  P --> KEY[Choose partition and sort keys]
  KEY --> INDEX[Add GSI / LSI only for required queries]
  INDEX --> DIST[Analyze key distribution and hot partitions]
  DIST --> CAP[Estimate capacity and item sizes]
  CAP --> TEST[Load test realistic skew and query patterns]
```

## 3. Indexes and hot partitions

- **GSI:** supports alternate partition and optional sort-key access patterns; it has its own key schema and capacity behavior.
- **LSI:** shares the table partition key and uses an alternate sort key; it must be defined at table creation and has specific constraints.
- **Sparse index:** only items containing the relevant index key attributes appear in that index.
- **Projection:** determines which attributes are copied into an index.

A hot partition can occur when many requests target the same partition key. Use high-cardinality keys, write sharding or a data model that distributes workload. Do not add random suffixes without designing how reads aggregate across shards.

## 4. Conditional writes and transactions

Conditional expressions enforce invariants such as "update only if current status is PENDING" or "create only if this item does not exist." Transactions coordinate multiple item operations atomically within supported service constraints.

Use idempotency tokens or application-level deduplication for retried commands. A successful conditional write can be used to ensure a business transition occurs only once.

## 5. DynamoDB Streams, TTL and global tables

- **DynamoDB Streams:** capture item-level changes for downstream processing and integration. Stream consumers should be idempotent.
- **TTL:** asynchronously expires items based on a configured timestamp attribute; it is not a precise scheduler.
- **Global tables:** replicate table data across Regions for multi-Region access. Understand consistency mode, conflict behavior, replication lag and regional failure implications.
- **DAX:** an in-memory cache for eligible DynamoDB workloads; understand its consistency and access-pattern trade-offs.

### Stream-driven materialization

```mermaid
flowchart LR
  APP[Application write] --> DDB[(DynamoDB table)]
  DDB --> STREAM[DynamoDB Streams]
  STREAM --> LAMBDA[Lambda consumer]
  LAMBDA --> SEARCH[Search index / analytics projection]
  LAMBDA --> NOTIFY[Notification / downstream event]
  LAMBDA --> DEDUPE[Idempotency record]
```

A stream consumer can be retried. Make projections repeatable, handle partial batch failures and define how to rebuild a projection from source data.

## 6. Relational database connection engineering

Relational databases have finite connection and memory capacity. An application fleet that scales horizontally can exhaust database connections even when each instance uses a modest pool.

Estimate the maximum connection demand:

```text
Potential connections = application instances × pool size per instance
```

Then include background workers, admin sessions, migration jobs and failover overlap. Use conservative pools, query timeouts and backpressure.

### RDS Proxy and connection pooling

```mermaid
flowchart LR
  A1[Application instance A] --> P[RDS Proxy]
  A2[Application instance B] --> P
  A3[Lambda concurrency] --> P
  P --> POOL[Managed backend connection pool]
  POOL --> DB[(RDS / Aurora)]
  P --> MET[Connection and borrow metrics]
```

RDS Proxy can pool and share database connections for supported engines and use cases. It does not fix inefficient queries, unlimited application concurrency or every session-pinning behavior. Validate feature support and pooling behavior for the chosen engine.

## 7. Aurora operational architecture

Aurora separates compute instances from a distributed cluster storage layer. Writer and reader endpoints provide different connection targets. Reader instances can scale eligible read workloads; replication and consistency characteristics need to be understood.

Operational topics:
- Parameter and cluster parameter groups.
- Backups, snapshots and point-in-time recovery.
- Failover priority and application reconnection.
- Reader endpoint behavior and connection pooling.
- Storage growth and I/O cost model.
- Blue/Green deployments where supported by engine and configuration.
- Monitoring query latency, locks, connections and replication.

### Blue/Green database deployment

```mermaid
flowchart LR
  APP[Application] --> BLUE[Blue: current database environment]
  BLUE -. replication .-> GREEN[Green: upgraded environment]
  TEST[Validation and compatibility tests] --> GREEN
  GREEN --> SWITCH[Controlled switchover]
  SWITCH --> APP
  SWITCH -. rollback window / recovery plan .-> BLUE
```

A database switchover is not a substitute for application compatibility testing. Validate replication health, schema compatibility, write freeze or catch-up requirements and rollback constraints.

## 8. Schema migration strategy

Use expand-and-contract:
1. Add new nullable columns, tables or compatible structures.
2. Deploy code that can read old and new forms.
3. Backfill existing records in bounded batches.
4. Verify counts, constraints and application behavior.
5. Switch reads/writes to the new form.
6. Remove obsolete structures only after all old application versions are retired.

For DynamoDB, schema flexibility does not remove the need for versioned item contracts and consumer compatibility.

## 9. Backup, restore and data correctness

A backup is useful only if it can be restored within required RTO/RPO. Test restore into an isolated environment, validate application consistency and document access to encryption keys. Replication is not a backup against accidental deletion or logical corruption.

## 10. Common mistakes
- Designing DynamoDB keys from entities without mapping queries.
- Using low-cardinality partition keys that create hot partitions.
- Creating indexes without considering write amplification and cost.
- Assuming TTL deletes items at an exact timestamp.
- Treating DynamoDB Streams as exactly-once delivery.
- Allowing each application instance to open an oversized connection pool.
- Assuming RDS Proxy eliminates all connection or transaction problems.
- Performing destructive schema migrations before old code is retired.
- Treating read replicas and Multi-AZ standby as interchangeable.
- Never testing restore or failover behavior.

## 11. Interview questions and answers

### Q1. How do you design a DynamoDB table?
**Answer:** Start with access patterns, then choose partition and sort keys, indexes, item shapes and distribution strategy. Validate with realistic data volume and key skew.

### Q2. What causes a hot partition?
**Answer:** Disproportionate traffic to one partition-key value or small set of values. Improve key distribution or redesign access patterns.

### Q3. Compare GSI and LSI.
**Answer:** A GSI has an independent partition key and can support alternate access patterns. An LSI shares the table partition key and changes the sort key, with creation-time and other constraints.

### Q4. Is DynamoDB TTL immediate?
**Answer:** No. Expiration is asynchronous. Do not use TTL as an exact-time workflow scheduler.

### Q5. Why use DynamoDB Streams?
**Answer:** To react to item changes and build downstream projections or integrations. Consumers must handle retries, duplicates and partial failures.

### Q6. Why can a serverless application exhaust RDS connections?
**Answer:** Lambda concurrency can create many concurrent database sessions. Use bounded concurrency, pooling/proxy where appropriate and query efficiency.

### Q7. What does RDS Proxy solve?
**Answer:** It can pool and reuse backend connections for supported engines and use cases, reducing connection churn. It does not solve all query, transaction or concurrency problems.

### Q8. How do you safely rename a database column?
**Answer:** Use expand-and-contract: add compatible schema, deploy dual-compatible code, backfill, switch usage and remove the old column after old versions are gone.

## 12. Practical exercises
1. Model customer/order access patterns in DynamoDB and document PK/SK and GSI choices.
2. Simulate a hot partition and compare alternative key distributions.
3. Build an idempotent DynamoDB Streams consumer.
4. Calculate maximum database connections for an autoscaling application fleet.
5. Design an RDS Proxy configuration and load-test connection behavior.
6. Write an expand-and-contract migration and rollback plan.

## 13. Key takeaways
- DynamoDB modeling begins with access patterns and key distribution.
- Indexes, Streams, TTL and global tables each have distinct consistency and operational behavior.
- Connection pools must be sized across the entire fleet, not per instance in isolation.
- RDS Proxy helps connection management but does not replace capacity engineering.
- Schema migration and restore testing are application-level responsibilities.

## Further reading
- [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [DynamoDB data modeling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-modeling-nosql.html)
- [DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html)
- [Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html)
- [Amazon Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
- [RDS Blue/Green Deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments.html)
