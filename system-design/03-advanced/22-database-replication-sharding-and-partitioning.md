# 22. Database Replication, Sharding and Partitioning

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

A single database may eventually hit storage, throughput, maintenance or geographic limits. Replication creates copies; partitioning divides data into subsets; sharding distributes subsets across independent database nodes. These techniques solve different problems.

**Chapter goal:** distribute data for availability, read capacity and scale while managing locality and rebalancing.

## 2. Core concepts and internal workings

### Replication topologies

Leader-follower replication sends writes from a leader to replicas. Multi-leader replication accepts writes at multiple locations and must resolve conflicts. Leaderless designs use quorum reads/writes and version reconciliation. Each topology has different consistency and failover semantics.

### Partitioning vs. sharding

Partitioning divides a logical dataset into partitions, often managed by one database cluster. Sharding distributes partitions across independent nodes. Partitioning can improve pruning and maintenance; sharding adds independent capacity but requires routing and cross-shard coordination.

### Shard-key selection

A good shard key distributes writes and storage while keeping common queries local. High-cardinality keys are not sufficient if traffic is skewed. Tenant ID may isolate customers but create a hot shard for a very large tenant; time ranges can create write hotspots.

### Hash, range and directory strategies

Hash sharding distributes keys more evenly but makes range queries and rebalancing less natural. Range sharding supports ordered scans but can concentrate recent writes. Directory-based mapping provides flexibility but introduces a routing metadata dependency.

### Rebalancing and cross-shard operations

Adding or removing shards requires data movement, dual reads/writes or routing transitions, validation and rollback. Cross-shard joins and transactions are expensive. Design APIs and data models to keep common invariants within one shard where possible.

## 3. Architecture and execution model

Start from the query and write patterns, not from an arbitrary shard count. Choose a partition key that balances distribution and locality. Define how routing metadata is updated, how a hot tenant is split, how resharding proceeds online and what happens to cross-shard transactions and backups.

~~~mermaid
flowchart TD
  Request[Request with partition key] --> Router[Shard Router / Directory]
  Router --> Decide{Key to shard mapping}
  Decide --> S1[(Shard A)]
  Decide --> S2[(Shard B)]
  Decide --> S3[(Shard C)]
  S1 --> ReplicasA[Replica set A]
  S2 --> ReplicasB[Replica set B]
  S3 --> ReplicasC[Replica set C]
  Router --> Rebalance[Rebalance metadata and move data]
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

A multi-tenant analytics service initially partitions events by tenant and time. Most tenants remain on shared shards, while a very large tenant receives dedicated capacity. Queries include tenant and time range so routing prunes to a small subset. The design includes a migration state where reads consult old and new placements until backfill and validation complete.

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
| Hash vs. range sharding | Hash improves distribution for skewed sequential keys; range preserves locality and range scans but risks hotspots. |
| Tenant isolation vs. utilization | Dedicated tenant shards improve noisy-neighbor isolation but can waste capacity for small tenants. |
| Replica reads vs. freshness | Replicas improve read throughput but may lag; critical reads may need leader routing or session guarantees. |
| Cross-shard transaction vs. application workflow | Distributed transactions preserve atomicity at cost and complexity; business workflows can sometimes use Saga and compensation. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Choosing a shard key based only on cardinality.
- Ignoring hot keys and skewed tenant sizes.
- Treating partitioning and sharding as synonyms.
- Assuming replication eliminates backup requirements.
- Designing resharding as an offline one-time operation without rollback.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. What is the difference between partitioning and sharding?

**Answer:** Partitioning divides a logical dataset into subsets; sharding distributes those subsets across independent database nodes. Some systems use the terms differently, so describe the actual topology.

### Q2. What makes a good shard key?

**Answer:** It distributes storage and write load while keeping frequent queries and transactions local. It must be evaluated against skew, growth, range queries and tenant isolation.

### Q3. Why is resharding difficult?

**Answer:** It requires moving data while reads and writes continue, updating routing safely, validating consistency and supporting rollback without losing or duplicating changes.

## 8. Practical exercises

1. Choose a shard key for a global messaging service. Analyze user inbox reads, conversation history, write distribution and hot users.
2. Design an online migration from four to eight shards. Include dual-write or change-capture strategy, validation, cutover and rollback.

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
