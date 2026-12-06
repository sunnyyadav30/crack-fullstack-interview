# 27. Distributed Caching and Global Data Access

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

A cache shared by many application instances can reduce repeated database reads, but it becomes a distributed system of its own. Replication, partitioning, hot keys and regional access create failure and freshness concerns.

**Chapter goal:** design shared caches that serve geographically distributed workloads without hiding consistency and locality costs.

## 2. Core concepts and internal workings

### Distributed cache topology

A shared cache may be a single primary, replicated primary/replica, clustered keyspace or regional hierarchy. Topology determines failure domains, write behavior, failover and whether a key can be accessed locally or remotely.

### Partitioning and hot keys

Hash partitioning distributes keys across nodes; replication can improve read capacity for selected keys. A single popular key may overload one shard. Techniques include request coalescing, local near-cache, key replication, sharded counters and bounded TTL.

### Consistency and invalidation

Cache replication is often asynchronous. A write to the source followed by invalidation can race with an in-flight stale load. Versioned values, write-through, event-driven invalidation and bounded TTL provide different guarantees; none should be described as instant without protocol support.

### Regional access and edge hierarchy

A regional cache improves locality but requires data replication and invalidation between regions. Global data may be read from a home region or replicated to local regions. Tenant and residency boundaries may constrain placement.

### Failure and fallback

Cache nodes can fail, evict data or become partitioned. Applications need bounded fallback to the source of truth, admission control and degraded behavior. Cache warm-up after a cold restart can itself overload databases.

## 3. Architecture and execution model

Classify data by freshness, locality and access frequency. Use local near-cache only for data whose invalidation can be controlled; use regional shared cache for hot shared reads; keep authoritative writes in the source system. Model cache failure as a load-shift event and protect the origin with concurrency limits and stale serving where safe.

~~~mermaid
flowchart LR
  Client[Regional application] --> Near[Local near-cache]
  Near -->|Miss| Regional[Regional distributed cache]
  Regional -->|Miss| Source[(Authoritative data store)]
  Source --> Regional
  Regional --> Near
  Write[Source update] --> Event[Invalidation / version event]
  Event --> Regional
  Event --> Near
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

A global catalog service uses regional caches for product descriptions and a local process cache for immutable category metadata. Price and inventory are more freshness-sensitive and use shorter TTLs or direct authoritative reads for checkout. Product updates carry a version; caches reject older updates and expire entries if invalidation is delayed.

~~~mermaid
sequenceDiagram
  participant Caller
  participant Boundary as API / Coordinator
  participant Core as Owning Component
  participant State as Durable State
  participant Dependency as Downstream Dependency
  Caller->>Boundary: Request with identity and operation ID
  Boundary->>Core: Validate and authorize
  Core->>State: Read or persist state transition
  State-->>Core: Durable result
  Core->>Dependency: Bounded downstream operation
  Dependency-->>Core: Result or failure
  Core-->>Caller: Explicit outcome or pending state
~~~

The sequence is intentionally explicit about the durable state boundary. A timeout or lost response after a commit creates an unknown outcome; the design must use an operation ID, idempotency or reconciliation rather than assuming nothing happened.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Near-cache vs. shared cache | Near-cache is fastest but duplicates state and complicates invalidation; shared cache centralizes entries but adds network latency. |
| Regional replication vs. home-region reads | Regional copies reduce latency but need propagation and conflict rules; home-region reads simplify authority but increase cross-region latency. |
| Cache consistency vs. hit rate | Frequent invalidation improves freshness but lowers hit rate and increases origin load. |
| Cache fallback vs. origin protection | Direct fallback preserves correctness but can overload the source; use bounded concurrency and controlled stale reads. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Treating cache replication as equivalent to database consistency.
- Using a global cache key that omits tenant or authorization scope.
- Ignoring hot keys and cache warm-up behavior.
- Allowing all application instances to fall back to the database simultaneously.
- Caching mutable inventory or financial balances without explicit consistency semantics.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. What is a hot key?

**Answer:** A key receiving disproportionate traffic or updates, causing one cache partition or node to become a bottleneck even when overall cluster capacity appears sufficient.

### Q2. Why use a near-cache?

**Answer:** It reduces network round trips for frequently accessed data, but introduces per-process copies that must be invalidated or bounded by freshness rules.

### Q3. How should a cache outage be handled?

**Answer:** Limit fallback concurrency, shed non-critical traffic, use stale data only where safe, monitor origin saturation and avoid a synchronized cold-cache refill.

## 8. Practical exercises

1. Design a two-region cache for product metadata and checkout inventory. State which data can be stale and which reads must consult an authoritative source.
2. A single product key receives 30% of all cache requests. Propose mitigation strategies and explain their correctness trade-offs.

For each exercise, provide assumptions, an architecture or sequence diagram, a decision record and at least one failure scenario. Explain why the design satisfies the requirements and what it intentionally does not optimize.

## 9. Key takeaways

- Begin with the invariant and workload the system must support.
- Understand the protocol and state transition behind each architectural component.
- Make ownership, consistency, timeout and recovery behavior explicit.
- Evaluate tail behavior and partial failure, not only the successful request path.
- Prefer the simplest design that meets the requirement and can be operated safely.
- Validate assumptions with tests and production evidence.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
