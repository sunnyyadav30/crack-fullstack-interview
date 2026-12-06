# 19. Distributed Systems Fundamentals

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

In a distributed system, components communicate over networks and can fail independently. A timeout does not reveal whether a remote operation failed, succeeded or is still executing. Correctness requires explicit treatment of uncertainty.

**Chapter goal:** reason about partial failure, time, coordination and state across independent processes.

## 2. Core concepts and internal workings

### Partial failure and failure models

A process can crash, pause, become slow, lose connectivity or return incorrect data. Network partitions isolate healthy nodes. A timeout is a local decision that the caller has waited long enough, not proof that the remote side did nothing.

### Failure detection and deadlines

Failure detectors use timeouts and missed heartbeats to suspect nodes, but asynchronous networks make perfect failure detection impossible. Propagate an overall deadline across calls; reserve time for local work and avoid nested unbounded timeouts.

### Time and ordering

Wall clocks can drift and jump; timestamps from different machines do not establish a reliable total order. Monotonic clocks are useful for elapsed time. Lamport clocks establish a partial ordering relation; vector clocks can represent causal relationships at greater metadata cost.

### Coordination and shared state

Leader election, locks, leases and consensus coordinate distributed decisions. A distributed lock alone is not enough if an old holder can continue after lease expiry; fencing tokens help downstream resources reject stale owners.

### Idempotency and recovery

Operations should be safe to retry where possible. Use stable operation IDs, deduplication, durable state transitions and reconciliation. Model workflows explicitly so a process crash does not erase the business state needed to recover.

## 3. Architecture and execution model

Assume messages can be delayed, duplicated or lost; processes can pause; clocks disagree; and dependencies can fail independently. Make each operation's durable state transition explicit. Use timeouts to bound waiting, idempotency to tolerate retries, and coordination protocols only where a shared decision truly requires them.

~~~mermaid
sequenceDiagram
  participant A as Service A
  participant B as Service B
  A->>B: Execute operation
  Note over B: Operation commits successfully
  B--xA: Response lost in network
  A->>A: Deadline expires; outcome is unknown
  A->>B: Retry with same operation ID
  B->>B: Detect duplicate and return prior result
  B-->>A: Original outcome
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

A payment API times out after sending an authorization request. The payment provider may have completed authorization even though the response was lost. The caller must not blindly create a second authorization. It reuses the same idempotency key or queries the provider by operation reference, then reconciles local payment state.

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
| Availability vs. coordination | Avoiding coordination improves local availability but can allow conflicting updates; coordination improves agreement at latency and availability cost. |
| Timeout length vs. resource retention | Short deadlines free resources quickly but increase false timeouts; long deadlines retain resources and increase tail latency. |
| Wall-clock timestamps vs. logical clocks | Wall clocks are useful for human time but unreliable for causal order; logical clocks capture ordering relationships without physical synchronization. |
| Retry vs. reconciliation | Retries are simple for known transient failures; ambiguous outcomes often require lookup and reconciliation. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Treating timeout as proof of remote failure.
- Using wall-clock timestamps as a globally reliable sequence.
- Retrying side effects without idempotency.
- Assuming a distributed lock guarantees correctness after lease expiry.
- Ignoring paused processes and stale leaders.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. What is a partial failure?

**Answer:** A situation where one part of a distributed system fails or becomes unreachable while other parts continue. The overall system may observe timeouts or inconsistent knowledge about the remote outcome.

### Q2. Why can't a timeout prove that an operation failed?

**Answer:** The request may have reached the server and committed before the response was lost or delayed. The caller only knows it did not receive a response before its deadline.

### Q3. What is a fencing token?

**Answer:** A monotonically increasing token associated with ownership. A downstream resource rejects operations carrying an older token, preventing a stale lock holder from writing after a newer owner takes over.

## 8. Practical exercises

1. Draw a failure timeline for a request that commits remotely but times out at the caller. Design safe retry and reconciliation behavior.
2. Explain why wall-clock timestamps cannot reliably order events from two machines. Propose a causal-ordering strategy for a collaborative document.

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
