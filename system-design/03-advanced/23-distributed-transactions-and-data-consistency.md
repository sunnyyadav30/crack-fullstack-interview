# 23. Distributed Transactions and Data Consistency

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

A business operation may update multiple services or databases, but a local database transaction cannot atomically cover arbitrary remote systems. Network failures create ambiguous outcomes and partial completion.

**Chapter goal:** coordinate business workflows across independently committed data stores.

## 2. Core concepts and internal workings

### Why distributed transactions are hard

Each participant has independent state and failure behavior. A coordinator may crash after some participants commit; responses can be lost; locks can be held during network waits. Atomicity across nodes requires a protocol and introduces availability and operational trade-offs.

### Two-Phase Commit

In prepare, a coordinator asks participants to persist enough state to commit or abort. In commit, it instructs them to finalize. 2PC can block if the coordinator fails at a critical point and participants hold prepared state; it requires durable logs and operational recovery.

### Saga pattern

A Saga decomposes a long-running transaction into local transactions. Each step has a compensating action where possible. Choreography uses events between participants; orchestration uses a coordinator that tracks state and commands steps.

### Outbox, inbox and CDC

The transactional outbox writes business state and an event record in one local transaction; a relay publishes it. Consumers use an inbox or deduplication record to make processing idempotent. CDC can capture committed changes, but event semantics and schema ownership still matter.

### Consistency and reconciliation

Compensation is not always a literal rollback: a refund is a new business action, not erasure of a charge. Model states such as pending, authorized, confirmed, failed and compensated. Reconciliation detects divergence between systems and repairs or escalates it.

## 3. Architecture and execution model

Define the business invariant first, then decide whether it must be atomic across one database boundary or can be represented as a stateful workflow. For long-running business processes, prefer explicit Saga state, idempotent commands, durable event publication, timeouts and reconciliation. Use 2PC only when participants and operational constraints justify its blocking and coupling costs.

~~~mermaid
flowchart TD
  Start[Create order: PENDING] --> Reserve[Reserve inventory]
  Reserve --> Payment[Authorize payment]
  Payment -->|Success| Confirm[Confirm order]
  Payment -->|Failure| Release[Release inventory]
  Reserve -->|Failure| Reject[Reject order]
  Confirm --> Done[COMPLETED]
  Release --> Compensated[COMPENSATED]
  Reject --> Failed[FAILED]
  Compensated --> Reconcile[Reconcile external outcomes]
  Failed --> Reconcile
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

Checkout reserves inventory, authorizes payment and confirms the order. If payment fails, the Saga releases the reservation. If the payment provider times out, the workflow enters an unknown/pending state and queries by idempotency key before deciding whether to retry or compensate. The order is not marked failed merely because the response was lost.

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
| 2PC vs. Saga | 2PC provides coordinated atomic commit but can block and tightly couples participants; Saga supports long-running workflows but exposes intermediate states and compensation. |
| Choreography vs. orchestration | Choreography reduces central coordination but makes workflow visibility harder; orchestration centralizes state but can become a critical component. |
| Compensation vs. rollback | Compensation records a new business action and may not perfectly reverse external effects. |
| CDC vs. application events | CDC captures database changes reliably; domain events express business meaning but require explicit publication discipline. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Calling a workflow failed after an ambiguous timeout without checking participant state.
- Assuming compensation erases history or always succeeds.
- Publishing an event after commit without an outbox, risking lost events.
- Acknowledging a consumed event before local state is durable.
- Ignoring stuck workflow detection and reconciliation.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. What is the main limitation of 2PC?

**Answer:** It coordinates atomic commit across participants but can block when the coordinator or network fails after participants prepare. It also holds resources and couples participant availability.

### Q2. What is a Saga?

**Answer:** A sequence of local transactions across services, with compensating actions or recovery steps for failures. It supports long-running workflows without one global database transaction.

### Q3. How does the transactional outbox solve dual-write problems?

**Answer:** The application writes business state and an outbox record in the same local transaction. A separate relay publishes the event, so a crash cannot commit the state while silently losing the event record.

## 8. Practical exercises

1. Design a Saga for hotel booking that reserves a room, charges a card and issues a confirmation. Include ambiguous payment outcome and failed compensation.
2. Explain the outbox pattern with a transaction boundary and show how the consumer deduplicates repeated event delivery.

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
