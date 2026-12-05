# 11. Cloud Databases, Data Processing and Messaging

## Learning objectives

- Choose relational, key-value, document, analytical and time-series data services by access pattern.
- Understand managed database responsibilities, consistency, replication, backup and connection limits.
- Compare queues, publish/subscribe messaging and event streams.
- Design asynchronous workflows with idempotency, retries, dead-letter handling and observability.

## 1. Managed data services

A managed database reduces infrastructure operations such as hardware provisioning, patching or automated backups, depending on the service. It does not remove application and data responsibilities: schema design, indexing, query performance, access control, retention, recovery objectives and cost remain yours.

| Data system | Strength | Typical use |
|---|---|---|
| Relational (SQL) | Transactions, constraints, joins and rich queries | Orders, payments, user/account data |
| Key-value | Fast lookup by key and predictable access | Sessions, carts, counters, caching |
| Document | Flexible nested records and document-oriented queries | Catalogs, profiles, content metadata |
| Wide-column | High write/read throughput for known partitioned access patterns | Telemetry, large-scale event records |
| Analytical warehouse/lake | Scans and aggregates across large datasets | BI, reporting, data science |
| Time-series | Time-indexed writes and retention/aggregation features | Metrics, sensor and operational data |

Do not choose NoSQL simply because an application is large or because SQL is assumed to be slow. Model actual query patterns, transactional boundaries, data volume and operational constraints.

## 2. Availability, consistency and recovery

Understand the service's guarantees:
- **Replication:** copies data across nodes or zones.
- **Synchronous replication:** acknowledgment waits for replica participation, often trading latency/availability for stronger durability.
- **Asynchronous replication:** lower write latency may introduce replication lag and a non-zero recovery point.
- **Read replica:** can scale reads or support recovery, but may be stale and is not automatically a failover-ready backup.
- **Backup / point-in-time recovery:** restores from a protected recovery point; validate retention and restore duration.

Connection pools matter. If every application instance opens hundreds of database connections during a scale-out event, the database can be overwhelmed even when compute has ample capacity. Use bounded pools, proxies where appropriate, and admission control.

## 3. Queues, pub/sub and event streams

| Pattern | Core model | Use when |
|---|---|---|
| Queue | A message is made available to one competing consumer (subject to service semantics) | Work distribution and background jobs |
| Pub/sub | A publisher fans an event out to independent subscribers | Notifications and event-driven integration |
| Event stream | Ordered append log partitioned by key, with consumer offsets and retention | Replay, multiple consumers and event history |

Delivery semantics vary. At-most-once can lose work; at-least-once can redeliver; exactly-once claims are scoped to specific platform operations and do not automatically make external side effects exactly once.

Design consumers to be idempotent. A common approach stores a processed event ID or uses a unique business key within the same transaction as the side effect.

## 4. Asynchronous workflow architecture

```mermaid
flowchart LR
  API[Order API] --> DB[(Orders DB)]
  DB --> OUT[Outbox publisher]
  OUT --> Q[Queue / event broker]
  Q --> W[Worker]
  W --> EXT[External fulfillment]
  Q -. repeated failures .-> DLQ[Dead-letter queue]
  W --> OBS[Metrics and tracing]
```

The transactional outbox pattern addresses the dual-write problem: the application writes business state and an outbox record in one database transaction; a publisher later forwards the event. Consumers still need idempotency because publication and delivery may repeat.

## 5. Retry, ordering and poison messages

A robust consumer:
1. Validates the message schema and version.
2. Checks idempotency or deduplication state.
3. Executes a bounded unit of work.
4. Commits the business effect and acknowledgment in a safe order.
5. Retries transient failures with exponential backoff and jitter.
6. Sends repeatedly failing messages to a dead-letter queue for inspection and controlled replay.

Avoid infinite immediate retries. They can create hot loops, increase costs and overload a failing dependency. Ordering is usually scoped to a partition, key or message group; global ordering can limit throughput.

## 6. Data processing patterns

- **Batch:** process a bounded set on a schedule; optimize throughput and repeatability.
- **Stream processing:** continuously process events; manage event time, late arrivals, checkpoints and replay.
- **Change data capture (CDC):** publish database changes from a transaction log or managed capture mechanism.
- **ETL/ELT:** extract, transform and load data into analytical systems.

Track schema evolution and data quality. A consumer should handle compatible additions and have a deliberate strategy for incompatible event versions.

## 7. Security, reliability and cost

- Encrypt data and messages in transit and at rest.
- Use separate identities and least-privilege access for producers, consumers and operators.
- Restrict network paths and protect credentials.
- Monitor queue age, depth, publish/consume rate, retries, DLQ count and consumer lag.
- Monitor database connections, lock waits, replication lag, storage, slow queries and backup status.
- Estimate costs for provisioned capacity, storage, I/O, requests, retention, cross-zone transfer and data scans.

A growing queue can mean a consumer outage, insufficient capacity, downstream throttling or simply a traffic burst. Alert on age and business impact, not only raw depth.

## 8. Common mistakes

- Assuming managed database means schema, indexing and backups are someone else's responsibility.
- Treating a read replica as a backup.
- Scaling API instances without bounding database connections.
- Assuming exactly-once delivery across a database and external API.
- Retrying poison messages forever.
- Ignoring event schema evolution and consumer lag.
- Publishing an event before the transaction that creates its business state is committed.

## 9. Interview questions and answers

### Q1. How do you choose between relational and NoSQL databases?
**Answer:** Start with access patterns, transaction boundaries, consistency, schema evolution, query needs, scale and operational requirements. Relational systems fit structured relationships and rich transactions; NoSQL covers several models optimized for particular access patterns, not one universal alternative.

### Q2. What is the difference between vertical and horizontal database scaling?
**Answer:** Vertical scaling increases resources on a node and is often simpler but bounded. Horizontal scaling distributes data or reads across nodes and introduces partitioning, replication, routing and consistency complexity.

### Q3. Explain read replicas and their limitation.
**Answer:** Read replicas copy data from a primary to serve read traffic or support recovery. Replication may be asynchronous, so reads can be stale and failover requires promotion and client reconnection logic.

### Q4. What is database connection pooling?
**Answer:** A pool reuses a bounded set of database connections instead of opening one per request. It reduces connection overhead but must be sized against database limits and application concurrency to avoid overload.

### Q5. What is a message queue used for?
**Answer:** A queue decouples producers from consumers, buffers bursts and enables asynchronous processing. It improves isolation but introduces eventual processing, retry, ordering and duplicate-delivery considerations.

### Q6. Compare queues and publish-subscribe messaging.
**Answer:** A queue commonly distributes work among competing consumers; pub/sub distributes events to multiple subscribers. Actual delivery, ordering and retention semantics depend on the service.

### Q7. Why should consumers be idempotent?
**Answer:** At-least-once delivery and ambiguous acknowledgements can cause repeated messages. Consumers should use stable message IDs, deduplication records or idempotent state transitions so retries do not repeat irreversible effects.

### Q8. What is a dead-letter queue?
**Answer:** It stores messages that exceed retry or delivery policies for inspection and controlled redrive. Monitor its depth and age; a DLQ without ownership and remediation is merely hidden data loss.

### Q9. What is backpressure?
**Answer:** Backpressure limits producers or consumer concurrency when downstream capacity is saturated. Queue depth, processing latency and rejection rates can drive controlled admission rather than allowing unbounded work to exhaust dependencies.

### Q10. How would you design a reliable event-processing pipeline?
**Answer:** Define event schema and versioning, durable publication, delivery guarantees, idempotent consumers, bounded retries with backoff, DLQ handling, ordering requirements, observability and replay strategy. Include data privacy and access controls.

### Q11. What are common pitfalls when using managed databases?
**Answer:** Ignoring connection limits, backup restore tests, failover behavior, version upgrades, maintenance windows, storage growth, replica lag, parameter compatibility and provider-specific limits. Managed service does not eliminate database engineering.

## 10. Practical exercises

1. Design an order workflow with SQL transaction, outbox, broker, fulfillment worker and analytics consumer. Explain duplicate and failure behavior.
2. Implement a conceptual idempotency table keyed by event ID. Define transaction boundaries and retention.
3. Define retry, backoff, visibility/lease timeout and DLQ policies for a worker calling an unreliable external API.
4. Create a dashboard for database health and messaging health. Include queue age, consumer lag, connection saturation and business completion latency.

## Key takeaways

- Select data systems from access patterns and consistency requirements.
- Managed services reduce some infrastructure work but do not remove data ownership.
- Asynchronous messaging requires idempotency, bounded retries, dead-letter handling and schema evolution.
- Observe business completion and queue age, not only infrastructure utilization.

## Further reading

- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [Martin Fowler — Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Apache Kafka documentation](https://kafka.apache.org/documentation/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
