# 21. Distributed Consensus and Coordination

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Replicated services need a consistent way to elect leaders, commit ordered changes and coordinate configuration. Naive locks or heartbeat-based elections can produce split brain when networks delay messages or processes pause.

**Chapter goal:** understand how distributed nodes agree on replicated state and coordinate exclusive work.

## 2. Core concepts and internal workings

### Consensus problem

Consensus lets distributed nodes agree on a value or ordered log despite specified failures. Safety means nothing contradictory is committed; liveness means the system eventually makes progress under the protocol's timing and quorum assumptions.

### Leader election and terms

Protocols use terms, epochs or ballot numbers to distinguish leadership generations. A candidate needs votes from a quorum. A stale leader must not continue committing after a newer term has been established.

### Raft concepts

Raft separates leader election, log replication and safety. A leader appends entries, replicates them to followers and commits entries when a quorum has stored them under protocol rules. Followers apply committed entries in order.

### Paxos and quorum intuition

Paxos uses prepare/promise and accept phases to choose values under asynchronous delay assumptions. Multi-Paxos optimizes repeated decisions around a stable leader. Implementations are subtle; production systems generally use mature consensus libraries or products.

### Leases, locks and fencing

A lease grants time-bounded ownership, but pauses and clock uncertainty can leave an old owner running. A monotonically increasing fencing token must be checked by the protected resource. Coordination systems such as etcd or ZooKeeper provide primitives, not automatic application correctness.

## 3. Architecture and execution model

Use consensus for small, critical coordination state such as membership, leader terms or configuration—not as a general replacement for application databases. Define quorum membership, failure assumptions, persistence, snapshotting, reconfiguration and stale-leader rejection. Prefer established implementations and understand their operational failure modes.

~~~mermaid
flowchart TD
  Nodes[Consensus cluster] --> Election[Leader election in a new term]
  Election --> Leader[Leader accepts proposal]
  Leader --> Append[Append log entry]
  Append --> Replicate[Replicate to followers]
  Replicate --> Quorum{Stored by quorum?}
  Quorum -->|Yes| Commit[Commit and apply in order]
  Quorum -->|No| Retry[Wait / retry under protocol]
  Commit --> Clients[Reply to client]
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

A scheduler cluster uses a consensus-backed lease record to elect one active coordinator. Each leadership generation receives a monotonically increasing epoch. Jobs carry the epoch to the storage system, which rejects writes from older epochs. If the previous leader pauses and later resumes, its stale writes cannot overwrite work performed by the new leader.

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
| Consensus vs. eventual coordination | Consensus provides a stronger shared decision but needs quorum communication and durable logs; weaker coordination may be more available but permits conflicting state. |
| Small vs. large quorum cluster | Small clusters are simpler but tolerate fewer failures; larger clusters improve some failure tolerance while increasing coordination and operational complexity. |
| Lease duration vs. failover speed | Short leases improve takeover speed but increase sensitivity to pauses and clock assumptions; long leases delay recovery. |
| Custom protocol vs. mature system | Custom protocols fit specialized needs but carry high correctness risk; established systems reduce implementation risk but require operational expertise. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Assuming a heartbeat proves a node is healthy or dead.
- Allowing a former leader to write after leadership changes.
- Treating a distributed lock as sufficient without fencing.
- Changing cluster membership without following the consensus protocol.
- Using consensus for high-volume application data when another storage model is appropriate.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. What is consensus?

**Answer:** A protocol that lets distributed nodes agree on a value or ordered sequence despite specified failures, preserving safety while making progress when quorum and timing assumptions permit.

### Q2. Why does Raft use terms?

**Answer:** Terms identify leadership generations and help nodes reject stale messages or leaders. A leader from an older term cannot safely continue committing entries after a newer term is established.

### Q3. Why are fencing tokens needed with distributed locks?

**Answer:** A lock holder may pause beyond lease expiry and later resume. The protected resource checks monotonically increasing fencing tokens and rejects stale holders.

## 8. Practical exercises

1. Explain a Raft leader election and log replication sequence. Identify the quorum required in a five-node cluster and what happens when the leader loses quorum.
2. Design a distributed job scheduler lock using leases and fencing tokens. Explain how a paused old worker is prevented from committing stale updates.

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
