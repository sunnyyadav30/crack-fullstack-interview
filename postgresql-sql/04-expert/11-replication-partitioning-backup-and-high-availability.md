# Replication, Partitioning, Backup and High Availability

## Learning Objectives
- Distinguish physical and logical replication.
- Explain streaming replication, replication slots, and replication lag.
- Understand synchronous and asynchronous replication trade-offs.
- Choose partitioning strategies and understand pruning.
- Design backups, WAL archiving, and point-in-time recovery.
- Plan failover, recovery objectives, and operational testing.

## 1. Availability and Recovery Vocabulary

High availability (HA) aims to keep a service available through component failure. Disaster recovery (DR) restores service and data after a larger incident.

Define two business objectives:
- **RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time.
- **RTO (Recovery Time Objective):** Maximum acceptable time to restore service.

A design cannot claim a zero RPO or low RTO without validating the entire chain: storage durability, replication, failover automation, application reconnection, backups, and operational procedures.

## 2. Replication Overview

Replication maintains copies of database changes on another PostgreSQL instance or system.

Reasons include:
- Standby readiness for failover.
- Read scaling for suitable workloads.
- Geographic distribution.
- Data integration and selective publication.
- Reduced recovery time after primary failure.

A replica is not a backup. Replication can copy accidental deletes, corruption, or malicious changes.

## 3. Physical Streaming Replication

Physical replication sends WAL records from a primary to a standby, which replays them to maintain a physical copy of the cluster.

~~~mermaid
flowchart LR
    A[Primary PostgreSQL] -->|WAL stream| B[Standby WAL Receiver]
    B --> C[WAL Replay]
    C --> D[Standby Data Files]
    A --> E[WAL Archive]
~~~

A standby is typically created from a base backup and then kept current by streaming and/or archived WAL.

### 3.1 Asynchronous Replication

The primary can acknowledge a commit before the standby confirms receipt or replay. This usually reduces write latency but can lose recently acknowledged transactions if the primary fails before WAL reaches a surviving standby.

Replication lag can be measured in bytes, time, or replay position. A lagging standby may return stale reads.

### 3.2 Synchronous Replication

With synchronous replication, commit acknowledgment waits for configured standby confirmation. This can reduce the window of acknowledged data loss, depending on synchronous_commit and synchronous_standby_names settings.

Synchronous policies trade write latency and availability for stronger durability guarantees. A commit waiting for a synchronous standby can block if the standby is unavailable, depending on configuration.

Distinguish:
- WAL received by standby.
- WAL flushed to durable standby storage.
- WAL replayed and visible to standby queries.

The selected acknowledgment level determines what has been confirmed.

## 4. Replication Slots and WAL Retention

Replication slots prevent required WAL from being removed before a consumer has received it. This protects replication continuity but can cause WAL storage to grow if a consumer is disconnected or stalled.

Monitor:
- Slot activity and restart_lsn.
- Retained WAL bytes.
- Standby receive and replay lag.
- Disk space and WAL archive health.

A forgotten inactive slot can fill the primary disk. Set retention safeguards and alert on inactive slots and WAL growth.

## 5. Logical Replication

Logical replication publishes row-level changes for selected tables using publications and subscriptions.

~~~sql
-- On publisher
CREATE PUBLICATION app_publication
FOR TABLE customers, orders;

-- On subscriber
CREATE SUBSCRIPTION app_subscription
CONNECTION 'host=publisher dbname=app user=repl'
PUBLICATION app_publication;
~~~

Logical replication can support selective data movement and version/platform migration use cases. It is not identical to physical replication:
- It replicates logical row changes, not the entire physical cluster.
- Schema changes are not automatically replicated as a complete DDL migration workflow.
- Sequences and some object state need separate planning.
- Initial table synchronization and conflict handling require attention.

Use dedicated replication credentials with least privilege and secure connection settings. Do not place real credentials in source-controlled examples.

## 6. Read Replicas and Consistency

A hot standby can serve read-only queries. Because replay is asynchronous in many deployments, a read immediately after a primary write may not be visible on a replica.

Patterns:
- Route writes and read-after-write requests to the primary.
- Use replica reads for stale-tolerant analytics or browsing.
- Track replay lag and avoid replicas beyond an application tolerance.
- Consider session consistency tokens or wait-for-replay mechanisms where needed.

A read replica does not automatically increase write capacity. It can also compete for I/O and CPU during replay and query execution.

## 7. Partitioning

Partitioning divides one logical table into smaller physical partitions. PostgreSQL declarative partitioning supports range, list, and hash strategies.

### 7.1 Range Partitioning

Common for time-series and event data:

~~~sql
CREATE TABLE events (
    id BIGINT NOT NULL,
    occurred_at TIMESTAMPTZ NOT NULL,
    payload JSONB NOT NULL
) PARTITION BY RANGE (occurred_at);

CREATE TABLE events_2025_01
PARTITION OF events
FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

CREATE TABLE events_2025_02
PARTITION OF events
FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');
~~~

Range upper bounds are exclusive. Use UTC or clearly defined time-zone boundaries for time partitions.

### 7.2 List and Hash Partitioning

- LIST partitions by discrete values, such as region or category.
- HASH distributes rows across a fixed number of partitions based on a hash of the key.

Partitioning key selection should follow common filters, retention, and operational lifecycle. Partitioning by tenant is not automatically a good idea if there are thousands or millions of tenants.

### 7.3 Partition Pruning

When a query predicate constrains the partition key, PostgreSQL can skip partitions that cannot contain matching rows.

~~~sql
SELECT count(*)
FROM events
WHERE occurred_at >= TIMESTAMPTZ '2025-02-01 00:00:00+00'
  AND occurred_at <  TIMESTAMPTZ '2025-03-01 00:00:00+00';
~~~

Use EXPLAIN to confirm pruning. Functions, casts, parameterization, and generic plans can affect whether pruning is possible at planning or execution time.

### 7.4 Partitioning Trade-offs

Benefits:
- Drop/detach old data efficiently.
- Smaller per-partition indexes.
- Potential pruning for aligned queries.
- Maintenance isolation by partition.

Costs:
- More objects and operational complexity.
- Partition key constraints and uniqueness limitations.
- Planning overhead with excessive partitions.
- Cross-partition queries may still scan many partitions.
- Application migrations and retention need partition lifecycle automation.

Partitioning is not a substitute for indexing or query tuning.

## 8. Backup Strategy

A recoverable PostgreSQL backup strategy usually combines:
- Base backups of the cluster.
- Continuous WAL archiving for point-in-time recovery.
- Retention and offsite copies.
- Encryption and access control.
- Restore testing and documented runbooks.

Logical backups using pg_dump are useful for database/object-level migration and selective restore. Physical backups preserve cluster-level data files and are used with WAL for PITR.

### 8.1 pg_dump and pg_restore

~~~bash
pg_dump -Fc -d commerce -f commerce.dump
pg_restore --list commerce.dump
pg_restore -d commerce_restore commerce.dump
~~~

Custom-format dumps support selective restore and parallel restore. Logical backups do not capture every cluster-wide role and tablespace detail; use pg_dumpall or separate role/configuration management as appropriate.

### 8.2 Base Backup and WAL Archive

A physical base backup captures a consistent cluster state. WAL generated after the backup allows recovery to a later point, provided the required WAL is complete and retained.

A recovery design must verify:
- Base backup validity.
- WAL archive continuity.
- Timeline history.
- Recovery target selection.
- Credentials and encryption keys.
- Available compute and storage.
- DNS, application configuration, and connection routing.

## 9. Point-in-Time Recovery

PITR restores a base backup and replays WAL until a target time, transaction, or restore point.

~~~mermaid
flowchart TD
    A[Select Base Backup] --> B[Restore Data Directory]
    B --> C[Configure WAL Retrieval]
    C --> D[Replay WAL]
    D --> E{Recovery Target Reached?}
    E -->|No| D
    E -->|Yes| F[Promote / Open Recovered Instance]
    F --> G[Validate Data and Application]
~~~

PITR is essential for recovering from accidental deletion or logical corruption when a clean point before the incident exists. Replicas alone may already contain the mistake.

## 10. Failover and High Availability

Failover promotes a standby to become the new primary. It requires:
- Reliable failure detection.
- A decision about promotion and quorum.
- Fencing or preventing the old primary from accepting writes.
- Updating connection routing.
- Application reconnection and retry behavior.
- Rebuilding or reconfiguring former primary nodes.

Split brain occurs when two nodes accept writes as primary. Use a well-designed HA manager and fencing strategy; DNS changes alone do not guarantee exclusive leadership.

Failover automation should be tested during planned exercises, not first used during a production outage.

## 11. Operational Monitoring

Monitor:
- Primary availability and connection saturation.
- WAL generation rate and disk utilization.
- Replication receive/replay lag.
- Replication slot retention.
- Checkpoints and archive failures.
- Backup completion and age.
- Restore-test results.
- Partition creation and retention jobs.
- Failover and recovery duration.

Alert thresholds should reflect RPO/RTO and workload tolerance, not arbitrary static numbers.

## 12. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Treat replica as backup | Bad changes replicate too | Independent backups and PITR |
| Ignore replication slots | WAL can fill disk | Monitor retention and inactive slots |
| Assume synchronous means zero risk | Depends on acknowledgment and failure model | Define exact sync policy and test |
| Read after write from lagging replica | Stale response | Route consistency-sensitive reads to primary |
| Partition without partition-key filters | No pruning benefit | Align key and queries |
| Create too many partitions | Planning and operational overhead | Choose useful granularity |
| Never test restore | Backup may be unusable | Scheduled restore drills |
| Failover without fencing | Split brain | Ensure old primary cannot write |
| Assume logical replication copies all DDL | Schema and sequence state need handling | Manage schema migration separately |

## 13. Interview Questions and Answers

### Q1. Physical vs logical replication?
Physical replication streams WAL to maintain a physical cluster copy. Logical replication decodes row-level changes and publishes selected table changes to a subscriber.

### Q2. Synchronous vs asynchronous replication?
Asynchronous replication reduces commit latency but can lose recent acknowledged transactions if the primary fails before WAL reaches a surviving standby. Synchronous replication waits for configured standby acknowledgment, trading latency/availability for stronger durability.

### Q3. What is replication lag?
The difference between primary WAL progress and standby receive, flush, or replay progress. Replay lag matters for query freshness; retained WAL and slots matter for disk safety.

### Q4. Why can a replication slot fill disk?
It retains WAL required by a consumer even if the consumer is disconnected or stalled. Monitor retained bytes and configure safeguards.

### Q5. Why is a read replica stale?
It may not have replayed recent WAL from the primary. Route read-after-write operations to the primary or enforce a suitable consistency wait.

### Q6. What is partition pruning?
The planner or executor excludes partitions whose constraints cannot match the query predicate, reducing scanned data.

### Q7. Range vs list vs hash partitioning?
Range partitions by intervals, list by enumerated values, and hash by a hash of the partition key. Choose based on query filters and lifecycle operations.

### Q8. Does partitioning replace indexes?
No. Partition pruning selects relevant partitions; indexes can still be needed inside each partition for selective access.

### Q9. What is PITR?
Point-in-time recovery restores a base backup and replays archived WAL until a specified target, allowing recovery to a point before an unwanted change.

### Q10. Why is pg_dump not the same as a physical backup?
pg_dump creates a logical representation of database objects and data. A physical backup captures cluster files and is used with WAL for physical recovery and PITR.

### Q11. What is split brain?
Multiple nodes accept writes as primary simultaneously, causing divergent histories. Prevent it with fencing, quorum/leadership control, and tested failover orchestration.

### Q12. How would you design for a five-minute RPO and fifteen-minute RTO?
Specify replication acknowledgment and WAL archive targets, automate detection/promotion/routing, maintain tested base backups, ensure standby capacity, and run timed recovery exercises. Validate the full service path, not just database promotion.

## 14. Practical Exercises

1. Set up a primary and standby in a disposable environment; observe WAL receive and replay positions.
2. Measure replica lag under write load and test a read-after-write route policy.
3. Create a replication slot, stop its consumer, and observe WAL retention; clean it up safely.
4. Partition an event table by month and verify pruning with EXPLAIN.
5. Create a logical publication/subscription and document schema and sequence migration responsibilities.
6. Produce a logical backup and restore it into a separate database.
7. Design a base-backup plus WAL archive plan and perform a PITR drill in a test environment.
8. Write a failover runbook that includes fencing, routing, client reconnection, and former-primary recovery.

## 15. Key Takeaways

- Replication improves availability and can support read scaling, but is not backup.
- Synchronous and asynchronous replication have different latency and data-loss trade-offs.
- Replication slots protect consumers but can retain unbounded WAL if unmanaged.
- Partitioning helps when key choice aligns with query predicates and data lifecycle.
- PITR requires a valid base backup and continuous required WAL.
- HA requires fencing and tested orchestration to avoid split brain.
- RPO and RTO must be measured through full recovery exercises.

## 16. Further Reading

- [Warm Standby and Streaming Replication](https://www.postgresql.org/docs/current/warm-standby.html)
- [Synchronous Replication](https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION)
- [Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html)
- [Replication Slots](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html#LOGICALDECODING-REPLICATION-SLOTS)
- [Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
- [Continuous Archiving and PITR](https://www.postgresql.org/docs/current/continuous-archiving.html)
- [High Availability](https://www.postgresql.org/docs/current/high-availability.html)

---

**Next:** Chapter 12 — Database Architecture, Scalability and Interview Preparation.
