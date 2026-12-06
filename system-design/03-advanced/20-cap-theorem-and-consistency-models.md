# 20. CAP Theorem and Consistency Models

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Distributed data systems replicate state to improve availability and locality, but replicas can disagree temporarily. The CAP theorem describes a specific trade-off during partitions; it is often misrepresented as a permanent choice between two properties.

**Chapter goal:** understand consistency guarantees and the limits imposed by network partitions.

## 2. Core concepts and internal workings

### CAP theorem precisely

When a network partition prevents nodes from communicating, a distributed data system must choose whether to reject or delay some operations to preserve a single-copy consistency guarantee, or continue serving operations that may not reflect the latest committed value. Partition tolerance is a condition systems must handle, not a feature to turn off.

### Consistency models

Linearizability makes each operation appear atomic at one instant between invocation and response. Sequential consistency preserves a single order consistent with each process's program order. Causal consistency preserves cause-before-effect. Eventual consistency guarantees convergence if updates stop and propagation succeeds, but not immediate freshness.

### Read and write guarantees

Read-your-writes ensures a client sees its own completed updates; monotonic reads prevent a client from observing older state after newer state; monotonic writes preserve a client's write order. These guarantees can be provided through session routing, versions or quorum mechanisms.

### Quorums and replication

For N replicas, read quorum R and write quorum W overlap when R + W > N, under assumptions about replica membership and protocol. Quorum overlap alone does not automatically guarantee linearizability; versioning, conflict resolution and protocol details matter.

### PACELC and product semantics

PACELC extends the discussion: during a partition choose availability or consistency; else choose latency or consistency. Product operations can require different guarantees—for example, a social counter may tolerate stale reads while a bank transfer needs strict invariants.

## 3. Architecture and execution model

Define consistency per operation and user journey, not as a vague database label. Ask whether a read may be stale, whether a write must be globally ordered, whether clients need read-your-writes and what happens during a partition. Document the guarantee and its failure behavior in the API contract.

~~~mermaid
flowchart TD
  Replicas[Replicated data nodes] --> Partition{Network partition?}
  Partition -->|No| Normal[Normal operation: latency / consistency trade-offs]
  Partition -->|Yes| Choice{Preserve strong consistency?}
  Choice -->|Yes| CP[Reject or wait for some operations]
  Choice -->|No| AP[Continue selected operations with possible stale/conflicting state]
  CP --> Heal[Partition heals and replicas reconcile]
  AP --> Heal
  Heal --> Validate[Resolve versions / conflicts]
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

A shopping cart can often accept concurrent additions in multiple regions and merge them using item quantities or versioned operations. A bank account debit cannot safely allow two isolated regions to spend the same funds without coordination or preallocated rights. The correct choice depends on the invariant, not on a universal preference for CP or AP.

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
| Linearizability vs. availability during partition | Linearizable operations may block or fail when quorum/leader communication is unavailable; weaker semantics can keep serving with reconciliation. |
| Strong vs. eventual reads | Strong reads simplify clients but can add coordination and latency; eventual reads improve locality but require clients to tolerate staleness. |
| Quorum size vs. latency | Larger quorums can improve fault tolerance or consistency properties but increase latency and reduce availability under failures. |
| Global consistency vs. regional autonomy | Global ordering simplifies some invariants but adds cross-region coordination and latency. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Saying a system permanently chooses only two of consistency, availability and partition tolerance.
- Treating eventual consistency as no consistency or guaranteed immediate convergence.
- Assuming R + W > N alone proves linearizability.
- Using one consistency level for every product operation.
- Ignoring client-visible session guarantees.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. What does CAP actually state?

**Answer:** During a network partition, a distributed system cannot guarantee both availability for every request and a single-copy consistency guarantee such as linearizability. The trade-off is exposed when communication between replicas is unavailable.

### Q2. What is the difference between linearizability and eventual consistency?

**Answer:** Linearizability makes operations appear to occur atomically in real-time order. Eventual consistency permits temporarily divergent reads but promises convergence under stated conditions after updates stop.

### Q3. Does quorum overlap guarantee strong consistency?

**Answer:** Not by itself. It depends on replica protocol, version ordering, leader behavior, read repair, membership changes and failure assumptions. Quorum arithmetic is necessary in some designs but not a complete proof.

## 8. Practical exercises

1. Choose consistency guarantees for a bank balance, social like counter, shopping cart and product catalog. Justify each choice against user-visible behavior.
2. For N=5 replicas, analyze R=3 and W=3. Explain quorum overlap and list additional assumptions needed before claiming linearizable reads and writes.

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
