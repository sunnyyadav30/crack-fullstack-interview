# 12. Database Architecture and Scaling

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Application replicas do not remove database bottlenecks. Database capacity is constrained by query cost, write throughput, locks, storage, connection count, replication and data distribution.

**Chapter goal:** scale database reads and writes while preserving data ownership, consistency and recoverability.

## 2. Core concepts and internal workings

### Primary-replica architecture

A primary accepts writes and propagates changes to replicas. Replicas can serve read traffic, backups or analytics depending on configuration. Asynchronous replication introduces lag; a read immediately after a write may not be visible on a replica.

### Replication modes and failover

Synchronous replication waits for acknowledgement from a replica or quorum, improving durability guarantees at a latency and availability cost. Asynchronous replication improves write latency but can lose acknowledged data during certain failures. Failover must fence the old primary to avoid split brain.

### Partitioning and sharding

Partitioning divides a logical table or dataset into manageable subsets, often within one database system. Sharding distributes data across independent nodes. Range, hash and directory-based strategies differ in query locality, hot-key risk and rebalancing complexity.

### Connection management and query workload

Connection pools bound database sessions and reduce connection setup. Pool size must be coordinated across application instances and database limits. Query plans, indexes, lock contention and transaction duration often matter more than raw server count.

### Migration and recovery

Online migrations require compatibility between old and new application versions, backfill strategy, validation and rollback planning. Backups must be tested with restore drills. Replication is not a backup because accidental deletion or corruption can propagate.

## 3. Design model

First optimize schema, query shape, indexes and transaction scope. Then consider read replicas for read-heavy workloads where stale reads are acceptable. Partition or shard only when data volume, write throughput or operational isolation requires it. Every topology needs a defined failover, backup and resharding procedure.

~~~mermaid
flowchart TD
  App[Application] --> Pool[Connection Pool]
  Pool --> Primary[(Primary: writes)]
  Primary -->|Replication stream| R1[(Read Replica 1)]
  Primary -->|Replication stream| R2[(Read Replica 2)]
  App -->|Stale-tolerant reads| R1
  App -->|Stale-tolerant reads| R2
  Primary --> Backup[Independent backups / PITR]
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

A reporting-heavy application sends transactional writes to the primary and routes selected dashboard queries to replicas. The application uses the primary for read-after-write flows and any query that requires current committed state. Replica lag is measured and exposed; when lag exceeds a threshold, the router sends critical reads to the primary or returns a clear freshness indicator.

~~~mermaid
flowchart LR
  Input[Client or producer] --> Boundary[Validated boundary]
  Boundary --> Core[Core component / policy]
  Core --> State[(Authoritative state)]
  Core --> Async[Async or downstream work]
  Async --> Outcome[Observable outcome]
  State --> Outcome
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Read replicas vs. consistency | Replicas increase read capacity but may return stale data and complicate read-after-write behavior. |
| Synchronous vs. asynchronous replication | Synchronous acknowledgement improves durability but adds latency and can block writes when replicas are unavailable. |
| Partitioning vs. sharding | Partitioning can simplify maintenance within one database; sharding distributes load but adds routing and cross-shard complexity. |
| Large pool vs. small pool | Large pools increase concurrent sessions and can overload the database; small pools may create application wait queues. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Sending every read to replicas without defining staleness tolerance.
- Failing over without fencing the old primary.
- Treating replicas as backups.
- Sharding before measuring query and index bottlenecks.
- Running schema changes that break old and new application versions during rolling deployments.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. What is replication lag?

**Answer:** It is the delay between a change being committed on the primary and becoming visible on a replica. It affects read freshness and failover recovery-point guarantees.

### Q2. Why is database connection pooling important?

**Answer:** Database sessions consume resources. Pooling reuses connections and bounds concurrency, preventing large application fleets from creating unbounded database connections.

### Q3. When is sharding justified?

**Answer:** When a single database cannot meet throughput, storage, isolation or operational requirements after query, schema, index and vertical-scaling improvements have been considered.

## 8. Practical exercises

1. Design read/write routing for an application with read-after-write requirements on checkout and stale-tolerant product browsing.
2. Plan an online migration that adds a non-null column while old and new application versions may run simultaneously.

For each exercise, include assumptions, a diagram, a brief decision record and at least one failure scenario. A useful answer explains why the design satisfies the requirements and what it deliberately does not optimize.

## 9. Key takeaways

- Start from requirements, workload and invariants rather than choosing technology first.
- Make ownership, contracts and authoritative state explicit.
- Understand the mechanism, not only the component's marketing-level purpose.
- Evaluate normal behavior, tail behavior and failure recovery.
- Prefer the simplest design that satisfies the stated constraints; add distribution or operational complexity only when justified.
- Measure the system and revisit assumptions as real workloads become visible.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
