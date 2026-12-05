# Database Architecture, Scalability and Interview Preparation

## Learning Objectives
- Design a PostgreSQL-backed data architecture for a production product.
- Evaluate vertical scaling, read replicas, partitioning, caching, and sharding.
- Plan connection capacity and workload isolation.
- Reason about consistency across databases, caches, and message brokers.
- Design multi-tenant data isolation and operational safeguards.
- Communicate database design decisions in system design interviews.

## 1. Start with Workload, Not Technology

Database architecture should follow product requirements and access patterns. Before choosing indexes, replicas, or sharding, quantify:
- Read/write ratio and peak request rate.
- Transaction boundaries and consistency requirements.
- Data volume, growth, and retention.
- Query shapes and latency objectives.
- Availability, RPO, and RTO.
- Tenant count and tenant-size skew.
- Operational maturity and cost constraints.

A design that works for 10,000 rows may fail at billions of rows because of different access patterns, maintenance, and operational constraints.

## 2. Reference Architecture

~~~mermaid
flowchart TB
    APP[Application Services] --> POOL[Connection Pool]
    POOL --> P[Primary PostgreSQL]
    P --> R1[Read Replica A]
    P --> R2[Read Replica B]
    P --> CACHE[(Cache)]
    P --> OUTBOX[(Outbox Table)]
    OUTBOX --> PUB[Publisher Worker]
    PUB --> MQ[Message Broker]
    MQ --> CON[Consumers]
    P --> BACKUP[Base Backup + WAL Archive]
    R1 --> MON[Monitoring]
    P --> MON
~~~

This is a conceptual architecture. Cache and replica consistency, outbox delivery, backup retention, and failover require explicit policies.

## 3. Capacity Planning

Estimate workload before tuning.

### 3.1 Connections

Total possible database connections are the sum across:
- Web application instances.
- Background workers.
- Scheduled jobs.
- Administrative and monitoring tools.
- Migration and failover processes.

If 12 application replicas each have a pool maximum of 15, the web tier alone can open 180 server connections. A pool limit is per process unless configured otherwise.

A pooler can multiplex many application clients over fewer PostgreSQL backends. Choose pool mode based on session-state requirements.

### 3.2 CPU and Memory

CPU pressure may come from query execution, sorting, hashing, JSON processing, encryption, and background maintenance. Memory pressure includes shared buffers, per-backend memory, work_mem operations, connection overhead, and OS cache.

Do not multiply a single work_mem setting by max_connections and assume that is exact consumption, but do model concurrent operations and worst-case queries. Use workload measurements and headroom.

### 3.3 Storage and I/O

Estimate:
- Current data and index size.
- Growth and retention.
- WAL generation rate.
- Temporary file volume.
- Backup and replica storage.
- Vacuum and index maintenance headroom.

Capacity planning must account for temporary duplication during table rewrites, index builds, restores, and failover.

## 4. Scaling Strategies

### 4.1 Vertical Scaling

Increase CPU, memory, and storage performance on a primary.

Advantages:
- Simple application model.
- Strong transactional semantics remain local.
- Fewer distributed coordination concerns.

Limitations:
- Hardware and cost ceilings.
- Maintenance and failover still required.
- A larger machine does not fix poor queries or unbounded workload.

### 4.2 Read Replicas

Replicas distribute read workloads that tolerate lag. They do not distribute writes automatically and can return stale data.

Common routing:
- Writes and read-after-write: primary.
- Stale-tolerant feed/report: replica.
- Critical administrative reads: primary or consistency-aware routing.

Monitor replica lag and route around unhealthy replicas.

### 4.3 Caching

Cache frequently read, expensive-to-compute data when staleness can be controlled.

Patterns:
- Cache-aside: application reads cache, falls back to database, then populates cache.
- Write-through: write path updates cache and database under a defined consistency strategy.
- Materialized views: database-maintained or refreshed derived query results.

Cache invalidation is a consistency problem. Define TTL, invalidation events, versioning, and behavior during cache outages. Avoid caching authorization decisions longer than their revocation requirements permit.

### 4.4 Partitioning

Partitioning manages very large tables by lifecycle and access key. It can improve retention operations and pruning but does not automatically solve write throughput or distribute data across machines.

### 4.5 Sharding

Sharding distributes data across independent database nodes. It can increase write capacity and storage scale, but introduces:
- Shard-key selection and tenant skew.
- Cross-shard joins and transactions.
- Global uniqueness and ID generation.
- Rebalancing and resharding.
- Routing and failover complexity.
- Operational and observability overhead.

Do not shard prematurely. First optimize queries, indexes, connection use, hardware, and read scaling. A shard key should colocate common transactions and distribute load without creating hot partitions.

## 5. Consistency Across Components

A production system may involve PostgreSQL, Redis, a search index, and a message broker. These systems do not share one ACID transaction by default.

### 5.1 Cache Consistency

A common cache-aside write sequence is:
1. Commit database update.
2. Invalidate cache key.
3. Next reader loads fresh value.

If invalidation fails, stale data remains until TTL or repair. Publish invalidation through a durable outbox when missing an event is unacceptable.

### 5.2 Search Index Consistency

Search indexes are often updated asynchronously from database changes. The application should define whether search is eventually consistent, how quickly updates appear, and how to rebuild/reconcile the index.

### 5.3 Transactional Outbox and Idempotency

Write business state and outbox event in one database transaction. Publish asynchronously. Consumers store processed event IDs or use idempotent upserts so retries do not duplicate effects.

Exactly-once effects across arbitrary external systems are difficult; design for at-least-once delivery and idempotent processing.

## 6. Multi-Tenant Architecture

Common patterns:
- **Shared database, shared schema:** Tenant ID on rows; lowest operational overhead but requires rigorous isolation.
- **Shared database, separate schemas:** More namespace isolation, but migrations and connection/search_path management become complex.
- **Database per tenant:** Stronger operational separation, but increases provisioning, connection, migration, and monitoring burden.

Choose based on compliance, tenant count, noisy-neighbor risk, customization, and recovery requirements.

For shared tables:
- Derive tenant identity from authenticated membership.
- Scope all queries and unique constraints by tenant.
- Consider row-level security (RLS) as defense in depth.
- Use separate roles and least privilege.
- Test cross-tenant reads, writes, exports, background jobs, and support tools.

RLS policies are powerful but must account for table owners, BYPASSRLS roles, connection pooling, and trusted session context. Never treat a client-supplied tenant ID as trusted identity.

## 7. Data Lifecycle and Retention

Data lifecycle includes creation, active use, archival, deletion, and legal retention. Design retention with partitioning, archival, backups, and replicas in mind.

Deleting a row from the primary does not instantly erase it from old backups or archived WAL. Define retention and secure deletion expectations across all copies, subject to legal requirements.

Large deletes can generate substantial WAL and dead tuples. Batch deletes, partition detach/drop, or archival strategies may be safer depending on data model.

## 8. Reliability and Failure Modes

Plan for:
- Primary process or host failure.
- Storage exhaustion.
- Network partition between primary and standby.
- Replication lag.
- Connection pool exhaustion.
- Long-running transactions and lock queues.
- Backup corruption or missing WAL.
- Bad migration or accidental data deletion.
- Cache and broker outages.

For each failure, define detection, containment, recovery, data-loss expectation, and owner. A system diagram without failure behavior is incomplete.

## 9. Security and Operational Controls

- Separate application, migration, replication, and admin roles.
- Use TLS and managed credentials.
- Restrict network access and egress.
- Encrypt backups and control restore permissions.
- Audit privileged actions.
- Patch PostgreSQL and extensions.
- Monitor authentication failures and unusual query patterns.
- Keep secrets out of logs and connection strings in source control.
- Test restores and failover under controlled conditions.

## 10. Observability and SLOs

Useful database indicators:
- Query latency percentiles and throughput.
- Active, idle, and waiting connections.
- Lock waits and deadlocks.
- Cache hit and I/O behavior interpreted with context.
- WAL generation and archive status.
- Replication lag and slot retention.
- Autovacuum progress and transaction ID age.
- Disk capacity, temporary files, and table/index growth.
- Backup age and restore-test success.

Define service-level objectives around user-visible operations, not only database CPU. A low CPU database can still have poor tail latency from locks, network waits, or connection pool queues.

## 11. Database System Design Interview Framework

Use this sequence when asked to design a database-backed feature:

1. Clarify functional requirements and consistency invariants.
2. Estimate traffic, data size, growth, and retention.
3. Identify entities, relationships, keys, and constraints.
4. Define critical read/write paths and transaction boundaries.
5. Choose indexes from query patterns.
6. Plan connection pooling and capacity.
7. Discuss caching and replica consistency.
8. Explain partitioning or sharding only if justified.
9. Design backups, recovery, and failover.
10. Cover tenant isolation, security, monitoring, and failure modes.
11. State trade-offs and identify what you would measure before changing the design.

A strong interview answer explains why a choice fits the workload and when it would stop fitting.

## 12. Worked Example: Order Management System

Requirements:
- Customers create orders.
- Inventory cannot become negative.
- Orders and order items are durable.
- Clients can view order history.
- Fulfillment workers process pending orders.
- Analytics can tolerate delayed data.

Possible design:
- PostgreSQL primary stores customers, products, orders, order_items, inventory, and outbox.
- Unique idempotency key prevents duplicate order submission.
- Transaction validates inventory and creates order records.
- Index on (customer_id, created_at DESC, id DESC) supports history pagination.
- Partial index on pending work supports fulfillment polling.
- Worker claims jobs with a safe locking strategy and bounded batches.
- Outbox publishes order-created events to downstream consumers.
- Read replica handles stale-tolerant reporting; read-after-write goes to primary.
- Backups plus WAL archive support PITR.
- Monitoring covers query latency, queue age, replication lag, and inventory conflicts.

Trade-offs:
- Inventory contention may require per-product serialization or reservation design.
- A hot product can become a write hotspot.
- Analytics should not overload the transactional primary.
- Event consumers must be idempotent.
- Sharding is considered only after measuring limits and choosing a transaction-colocating key.

## 13. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Shard before measuring | Adds distributed complexity prematurely | Tune and scale simpler architecture first |
| Read all requests from replicas | Read-after-write can be stale | Route by consistency requirement |
| Cache without invalidation design | Stale or unauthorized data | TTL, invalidation, versioning, repair |
| Oversize every connection pool | Database overload | Fleet-wide connection budget |
| Use tenant ID from request as authority | Cross-tenant access | Derive from verified membership |
| Treat partitioning as sharding | Partitions remain in one cluster | Understand local vs distributed scaling |
| Claim exactly-once event delivery | Retries can duplicate effects | Idempotent consumer |
| Ignore restore drills | Backup may be unusable | Timed, verified restore tests |
| Monitor only CPU | Misses locks and queueing | User SLOs plus database indicators |

## 14. Interview Questions and Answers

### Q1. How do you scale PostgreSQL reads?
Optimize queries and indexes first, then use read replicas for stale-tolerant workloads and caching for repeated reads. Route read-after-write to the primary or use a consistency-aware mechanism.

### Q2. When would you shard?
When measured write/storage limits cannot be addressed sufficiently by query optimization, vertical scaling, partitioning, or read replicas. The shard key must distribute load and colocate common transactions.

### Q3. Partitioning vs sharding?
Partitioning divides a table within one PostgreSQL cluster. Sharding distributes data across independent database nodes and requires routing and distributed coordination.

### Q4. How do you choose a shard key?
Analyze access patterns, transaction boundaries, cardinality, distribution skew, growth, and rebalancing. Avoid keys that create a hot shard or scatter every common transaction.

### Q5. How do you prevent stale cache reads?
Define TTL and invalidation, use versioned values or durable invalidation events, and bypass cache for operations requiring strong read-after-write consistency. Include repair and cache-outage behavior.

### Q6. How do you design read-after-write consistency with replicas?
Route the user's subsequent read to the primary, or use a mechanism that waits until a replica has replayed the relevant WAL position. Define timeout/fallback behavior.

### Q7. What is a noisy neighbor in multi-tenant databases?
One tenant's workload consumes disproportionate CPU, I/O, locks, or connections and degrades others. Apply quotas, workload isolation, per-tenant monitoring, and possibly separate infrastructure for large tenants.

### Q8. How would you model tenant isolation?
Derive tenant context from verified identity, scope queries and uniqueness constraints, consider RLS as defense in depth, and test all access paths including jobs, exports, and admin tools.

### Q9. How do you handle a database outage?
Stop unsafe retries and shed load, identify primary/standby and failure state, follow the failover runbook with fencing, restore routing, verify consistency, and monitor recovery. Communicate impact and preserve evidence.

### Q10. How do you choose between cache and read replica?
A cache is best for repeated results with acceptable staleness and explicit invalidation. A replica serves SQL reads over a broader dataset but has replay lag and consumes database resources. They solve different problems.

### Q11. What does RPO/RTO mean?
RPO is the maximum acceptable data-loss window; RTO is the maximum acceptable recovery duration. Both must be validated through backup and failover exercises.

### Q12. Design a scalable order database.
Start with normalized order, item, customer, product, inventory, and payment entities; enforce constraints and idempotency; define transaction and locking strategy; index order history and worker queues; add outbox events; route analytics to replicas/warehouse; and design backup, PITR, monitoring, and failover.

### Q13. How would you detect a database bottleneck?
Correlate endpoint traces with pg_stat_statements, EXPLAIN ANALYZE, buffers, lock waits, connection queueing, I/O, WAL, and vacuum metrics. Identify whether the bottleneck is CPU, I/O, locks, network, or application round trips.

### Q14. What changes when a single tenant becomes extremely large?
Measure its workload and isolation needs. Consider dedicated database/schema/cluster, tenant-aware partitioning or sharding, migration and routing strategy, and cross-tenant operational cost. Do not let a large tenant destabilize all others.

## 15. Practical Exercises

1. Design a PostgreSQL architecture for an order system at increasing traffic levels; state the bottleneck that justifies each scaling step.
2. Calculate a fleet-wide connection budget for web, worker, admin, and migration pools.
3. Design a cache-aside strategy for product catalog data, including invalidation failure and stale-read policy.
4. Compare shared-schema, schema-per-tenant, and database-per-tenant approaches for a SaaS product.
5. Choose a shard key for a multi-tenant event platform and analyze skew, cross-shard queries, and resharding.
6. Write an RPO/RTO plan and a timed backup-restore/failover exercise.
7. Present the worked order-management system in a 30-minute system design interview, including bottlenecks and trade-offs.

## 16. Key Takeaways

- Architecture starts with workload, correctness, and SLO requirements.
- Scale vertically and optimize before adding distributed complexity.
- Replicas, caches, partitioning, and sharding solve different problems.
- Connection capacity must be calculated across the entire application fleet.
- Cross-system consistency needs outbox, idempotency, and reconciliation.
- Tenant isolation must be enforced in every query and operational path.
- Backups and failover are only credible after restore and recovery drills.
- Strong system design answers explain trade-offs, failure modes, and measurement plans.

## 17. Further Reading

- [PostgreSQL High Availability](https://www.postgresql.org/docs/current/high-availability.html)
- [PostgreSQL Monitoring](https://www.postgresql.org/docs/current/monitoring.html)
- [PostgreSQL Connection Settings](https://www.postgresql.org/docs/current/runtime-config-connection.html)
- [PostgreSQL Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [PostgreSQL Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [PostgreSQL Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**PostgreSQL & SQL learning track complete.**
