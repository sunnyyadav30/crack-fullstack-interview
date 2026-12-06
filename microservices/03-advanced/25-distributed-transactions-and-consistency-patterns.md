# 25. Distributed Transactions and Consistency Patterns

## Learning objectives
- Explain why a local ACID transaction cannot atomically cover independent services by default.
- Compare 2PC and Saga.
- Design choreography and orchestration.
- Understand compensation, semantic locks, outbox and inbox.
- Build recovery and reconciliation into business workflows.

## 1. The distributed transaction problem

A checkout workflow may update Order, reserve Inventory and authorize Payment. Each service owns its database. There is no shared local transaction that atomically commits all three independent stores.

A naive sequence can fail after one participant commits. The system must define durable workflow state, retries, compensation and reconciliation.

## 2. Two-Phase Commit (2PC)

2PC uses a coordinator and participants.

~~~mermaid
sequenceDiagram
  participant C as Coordinator
  participant A as Participant A
  participant B as Participant B
  C->>A: Prepare
  C->>B: Prepare
  A-->>C: Prepared
  B-->>C: Prepared
  C->>A: Commit
  C->>B: Commit
~~~

In the prepare phase, participants promise they can commit and retain resources/state. In the commit phase, the coordinator decides commit or abort.

2PC can provide atomicity under its assumptions but introduces coordinator dependency, blocking behavior, locks/resource retention and operational complexity. It is not always available across heterogeneous services or external providers.

## 3. Saga pattern

A Saga is a sequence of local transactions with compensating actions for failures.

Example:
- Create pending order.
- Reserve inventory.
- Authorize payment.
- Confirm order.
If payment fails, release inventory and reject/cancel the order.

~~~mermaid
flowchart TD
  A[Create pending order] --> B[Reserve inventory]
  B --> C[Authorize payment]
  C --> D[Confirm order]
  C -->|Failure| E[Release inventory]
  E --> F[Cancel order]
~~~

Compensation is a new business action, not a time machine. A refund does not erase the fact that a charge occurred; it creates a compensating financial transaction.

## 4. Choreography vs orchestration

**Choreography:** services react to events without a central coordinator. It reduces central workflow logic but can make process state and failure paths difficult to understand.

**Orchestration:** a workflow coordinator explicitly commands participants and tracks state. It centralizes process visibility but can become overly coupled if it owns domain rules that belong to services.

Choose based on workflow complexity, auditability, number of steps and need for operational control.

## 5. Saga state and semantic locks

Persist workflow state and step outcomes. Use unique workflow IDs, idempotent commands, timeouts and retry policies.

A semantic lock is a business state such as PENDING_PAYMENT that prevents conflicting operations while a long-running workflow is in progress. It is not a database lock held for minutes; it is a domain rule enforced by state transitions.

## 6. Transactional outbox

The dual-write problem occurs when a service commits business data and separately publishes an event. Either side can succeed alone.

The outbox writes business state and an event record in the same local database transaction. A publisher later forwards outbox records to the broker.

~~~mermaid
flowchart TD
  App[Service Transaction] --> DB[(Business Tables + Outbox)]
  DB --> Publisher[Outbox Publisher]
  Publisher --> Broker[(Message Broker)]
  Broker --> Consumer[Consumer]
~~~

The publisher may deliver duplicates if it crashes after broker publish but before marking the row sent. Consumers still need idempotency. CDC can publish outbox changes without polling, but adds operational setup.

## 7. Inbox and deduplication

An inbox stores received message IDs in the consumer's local transaction with the consumer's state change. A unique constraint prevents duplicate effects. Acknowledge the message after commit.

Outbox protects producer publication; inbox protects consumer processing. Neither automatically makes an external side effect exactly once.

## 8. Reconciliation

Compensation can fail or external outcomes can remain uncertain. Reconciliation compares authoritative records and workflow state, identifies stuck/inconsistent operations and applies audited repair actions.

Define:
- Stuck-state thresholds.
- Retry and manual-review queues.
- Idempotent repair commands.
- Audit history and operator permissions.
- Metrics for workflow age and compensation failures.

## 9. Common mistakes
- Assuming 2PC is always available or non-blocking.
- Treating compensation as rollback.
- Building a Saga without durable state.
- Retrying commands without idempotency.
- Publishing events outside the business transaction without outbox.
- Assuming inbox alone covers external provider effects.
- No reconciliation for stuck workflows.

## 10. Interview questions and answers

**Q1. What is a Saga?**  
A distributed business transaction composed of local transactions with compensating actions for failure.

**Q2. Choreography vs orchestration?**  
Choreography coordinates through events and local reactions. Orchestration uses a coordinator that tracks and commands workflow steps.

**Q3. 2PC vs Saga?**  
2PC coordinates atomic commit and may block while participants prepare. Saga allows local commits and uses compensation, so intermediate states are visible.

**Q4. Is compensation rollback?**  
No. It is a new business action that counteracts a previous effect where possible, and may itself fail.

**Q5. What does the outbox solve?**  
It atomically persists business state and the intent to publish an event, avoiding the database/broker dual-write gap.

**Q6. Why is inbox needed?**  
At-least-once delivery can duplicate messages. Inbox deduplication makes local consumer effects idempotent when stored atomically with the update.

## 11. Practical exercises
1. Design an order Saga with inventory reservation and payment authorization.
2. Define compensation for each completed step and explain irreversible actions.
3. Compare choreography and orchestration for a 10-step onboarding process.
4. Design outbox and inbox tables with unique event IDs.
5. Create a reconciliation workflow for a payment with unknown outcome.

**Validation:** Include durable state, idempotency, timeouts, compensation failures and manual recovery.

## Key takeaways
- Cross-service workflows are not one local ACID transaction.
- 2PC coordinates atomic commit but can block and is not universally practical.
- Sagas use local transactions and compensating business actions.
- Outbox/inbox patterns address producer and consumer reliability boundaries.
- Reconciliation is necessary for uncertain and stuck workflows.

## Further reading
- [Microservices.io — Saga](https://microservices.io/patterns/data/saga.html)
- [Microservices.io — Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Microservices.io — Transactional Inbox](https://microservices.io/patterns/communication-style/idempotent-consumer.html)
