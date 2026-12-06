# 24. Event-Driven Architecture

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Tightly coupled synchronous calls make producers depend on consumer availability and release timing. Event-driven architecture decouples components through published facts, but introduces eventual consistency, schema evolution and replay concerns.

**Chapter goal:** model asynchronous interactions around facts and build evolvable event contracts.

## 2. Core concepts and internal workings

### Events, commands and notifications

A command asks a receiver to perform an action; an event states that something happened. Event notifications carry minimal information and require consumers to fetch details; event-carried state transfer includes enough data to reduce synchronous reads. Choose based on coupling, privacy and consistency.

### Broker and topology

Publish-subscribe systems route events to independent consumer groups. Partitioned logs provide per-partition ordering and replay; queue brokers often distribute work among competing consumers. Retention, acknowledgement and delivery behavior vary by technology.

### Event contracts and schema evolution

An event should have stable identity, type, version, timestamp, producer and business payload. Prefer additive compatible changes; use schema registry or contract tests where appropriate. Never silently change the meaning of an existing field.

### Ordering, idempotency and replay

Ordering is usually guaranteed only within a partition or key. Consumers must tolerate duplicates and out-of-order delivery where possible. Replay requires deterministic handling, versioned schemas and a strategy for side effects that must not be repeated.

### Event sourcing and CQRS relationship

Event sourcing stores a sequence of domain events as the source of truth; projections derive query views. CQRS separates command and query models but does not require event sourcing. Both increase modeling and operational complexity.

## 3. Architecture and execution model

Choose event boundaries around meaningful business facts, not every internal method call. Define producer ownership, event schema, partition key, retention, consumer contract, duplicate handling and replay policy. Events should be immutable facts; corrections are represented by new events or compensating actions.

~~~mermaid
flowchart LR
  Order[Order Service] -->|OrderPlaced| Broker[Event Broker]
  Broker --> Inventory[Inventory Consumer]
  Broker --> Billing[Billing Consumer]
  Broker --> Notification[Notification Consumer]
  Inventory --> InvDB[(Inventory State)]
  Billing --> BillDB[(Billing State)]
  Notification --> Delivery[Email / Push]
  Broker --> Replay[Replay / Rebuild Projection]
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

When an order is placed, the Order service publishes OrderPlaced with an event ID, order ID, customer reference, item summary, schema version and timestamp. Inventory reserves stock; billing starts payment capture; notifications send a confirmation. Each consumer owns its local state and records processed event IDs. A failed consumer can resume from its offset without blocking unrelated subscribers.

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
| Event notification vs. event-carried state | Notification minimizes payload coupling but requires fetches; state transfer reduces synchronous dependencies but duplicates data and may expose sensitive fields. |
| Central schema registry vs. decentralized contracts | A registry improves compatibility checks; decentralized ownership is flexible but needs strong contract governance. |
| Replay vs. side-effect safety | Replay rebuilds projections and recovers consumers, but external side effects need deduplication or replay-specific controls. |
| Global order vs. partition order | Global order limits parallelism; per-key ordering often matches business invariants more efficiently. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Publishing events that describe implementation details instead of business facts.
- Assuming event delivery is exactly once across all downstream effects.
- Changing event semantics without versioning.
- Replaying events that trigger duplicate payments or emails.
- Using a single partition key that creates a hot partition.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. What is the difference between a command and an event?

**Answer:** A command requests an action and may be rejected by its target. An event records a fact that has already occurred and can be consumed by multiple interested components.

### Q2. Does event-driven architecture require Kafka?

**Answer:** No. It is an architectural style that can use many brokers, queues, logs or even database-backed messaging. The technology should fit retention, ordering, throughput and operational needs.

### Q3. How do consumers handle duplicate events?

**Answer:** Use stable event IDs, idempotent state transitions, inbox/deduplication records or unique constraints, and commit progress only after durable processing.

## 8. Practical exercises

1. Define event contracts for OrderPlaced, PaymentAuthorized and InventoryReserved. Specify identity, versioning, partition key and privacy boundaries.
2. Design a replay procedure for rebuilding a search projection without sending duplicate customer notifications.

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
