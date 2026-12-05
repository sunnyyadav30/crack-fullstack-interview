# Chapter 05: Microservices Communication Fundamentals

## Learning objectives
- Explain the architectural terms and the problem each addresses.
- Identify service and domain boundaries from a realistic business workflow.
- Describe the impact on data, communication, delivery and operations.
- Recognize when a simpler design is preferable.

## 1. Core concepts

Services communicate through explicit contracts over synchronous request/response or asynchronous messages. Communication design determines temporal coupling, availability, latency, ordering, error handling and how changes propagate.

Do not equate a deployment unit with a domain model. A good boundary groups behavior and rules that belong together while minimizing the number of reasons teams must coordinate. Names and boundaries should reflect the business language, not just technical layers.

## 2. How it works

Synchronous calls require caller and callee to be available at the same time; the caller waits for a response. Asynchronous messaging allows producer and consumer to progress independently, but introduces broker operations, delayed processing, duplicate delivery and eventual consistency. Commands request action; events report facts.

### Boundary discovery workflow

```mermaid
flowchart TD
 A[Understand business goals] --> B[Map workflows and domain language]
 B --> C[Identify invariants and change coupling]
 C --> D[Assign behavior and data ownership]
 D --> E[Define contracts and dependencies]
 E --> F[Validate against real change scenarios]
 F -->|unclear| B
 F -->|cohesive| G[Document and implement boundary]
```

## 3. Practical example

Checkout synchronously asks Pricing for a final quote when the customer confirms, but emits OrderPlaced for downstream fulfillment and analytics. A notification service should not be on the critical checkout response path unless the business requires it.

### Example design

Synchronous path: caller authenticates, sends a bounded request, callee validates and responds, caller maps errors. Async path: producer commits business state and durable event intent, broker delivers, consumer validates/idempotently processes and acknowledges. The outbox pattern closes the database/message dual-write gap.

The example is intentionally small. A production design also needs access control, schema migration, error semantics, telemetry, test strategy and a named operational owner.

## 4. Decision framework

Define timeouts, deadlines, retry safety, idempotency, message identity, ordering scope, schema compatibility and dead-letter handling. Propagate trace context and correlation IDs. Keep payloads minimal and avoid leaking secrets or entire database records.

| Signal | What to examine |
|---|---|
| Cohesion | Do the rules and data change together? |
| Coupling | How many synchronous calls and coordinated releases are required? |
| Consistency | Which invariants require one local transaction? |
| Ownership | Can one team own the capability and its on-call responsibility? |
| Scale | Does this capability have distinct workload or availability needs? |
| Evolution | Are the concepts and contracts stable enough to separate? |

## 5. Common mistakes and pitfalls

Synchronous call chains amplify tail latency and availability dependencies. Async systems add lag and reconciliation. Fire-and-forget HTTP is not durable messaging. A broker does not guarantee exactly-once business effects; consumers still need idempotency.

Other warning signs include boundaries drawn around database tables, sharing internal models across services, exposing implementation details in APIs, and splitting before the domain language is understood. If every business change requires updates to many services, revisit the decomposition.

## 6. Best practices
- Model business workflows before drawing service boxes.
- Make ownership of behavior, data and operations explicit.
- Keep contracts small and express business meaning, not persistence structure.
- Prefer a modular monolith when distribution does not deliver a clear benefit.
- Reassess boundaries using real change, incident and dependency evidence.
- Record assumptions and revisit them as the domain evolves.

## 7. Interview questions and answers

### Q1. What is the main idea?

**Answer:** Services communicate through explicit contracts over synchronous request/response or asynchronous messages. Communication design determines temporal coupling, availability, latency, ordering, error handling and how changes propagate. The purpose is to reduce change coupling while keeping related invariants together—not to maximize the number of services.

### Q2. How do you identify a good boundary?

**Answer:** Synchronous calls require caller and callee to be available at the same time; the caller waits for a response. Asynchronous messaging allows producer and consumer to progress independently, but introduces broker operations, delayed processing, duplicate delivery and eventual consistency. Commands request action; events report facts. Examine business language, workflows, invariants, data ownership, change coupling and team capability. Validate the proposed boundary against several real change scenarios.

### Q3. Why not create one service per database table?

**Answer:** Tables are storage structures, not necessarily cohesive business capabilities. A single workflow may span several tables, while one table may contain data used by distinct contexts. Table-based splitting creates chatty interfaces and distributed transactions.

### Q4. What is the role of data ownership?

**Answer:** The owner enforces invariants and controls schema evolution. Other services consume supported APIs/events rather than writing its tables. This prevents hidden coupling and establishes an authoritative source for each business fact.

### Q5. When would you keep a monolith?

**Answer:** When the team is small, domain boundaries are uncertain, deployment independence is not valuable or distributed operations would outweigh the benefit. A modular monolith can enforce boundaries without network overhead.

### Q6. What signals indicate a poor boundary?

**Answer:** Frequent coordinated releases, circular dependencies, synchronous call chains for basic operations, duplicated ownership of the same invariant and teams unable to deploy or operate independently.

### Q7. How do you handle cross-boundary data needs?

**Answer:** Use an API for a bounded live query, or events and a materialized read model when latency, scale or availability favors local reads. Document freshness and reconciliation behavior.

### Q8. Is a bounded context always a microservice?

**Answer:** No. A bounded context is a modeling boundary. It may be implemented as a module, a group of services or a service, depending on deployment, scaling and team constraints.

### Q9. How should a boundary evolve?

**Answer:** Use evidence from change coupling, incidents, scaling and ownership. Refactor inside a modular monolith or extract incrementally behind a stable contract. Avoid big-bang decomposition.

### Q10. How do you explain the trade-off to a team?

**Answer:** Compare expected autonomy, isolation and scale benefits with added network failure, consistency, deployment and on-call cost. Make the decision conditional on measurable requirements.

## 8. Practical exercises

1. Choose a familiar domain (commerce, banking or booking) and list its core workflows and business invariants.
2. Draw a context map and identify at least four candidate capabilities. Explain why each belongs together.
3. Create a service ownership table: capability, authoritative data, invariants, consumers, API/events and owning team.
4. Trace one workflow across proposed boundaries. Mark synchronous calls, events, failure points and consistency expectations.
5. Compare a modular monolith and microservices design for the same requirements. Record the assumptions that would justify extraction.

**Completion criteria:** each proposed boundary has a business purpose, an owner, a data authority, an explicit contract and a rationale for its deployment shape.

## 9. Key takeaways
- Boundaries should follow cohesive business capabilities and invariants.
- Bounded contexts are semantic boundaries, not automatic deployment instructions.
- Data ownership is essential to independent evolution.
- Microservices are a trade-off, not a default upgrade from a monolith.

## References
- https://martinfowler.com/articles/microservices.html
- https://domainlanguage.com/ddd/reference/
- https://microservices.io/patterns/index.html


## Deep dive: choose communication by business semantics

Synchronous versus asynchronous is not simply HTTP versus broker. HTTP can return `202 Accepted` for work that completes later; a broker can support request/reply. Ask whether the caller must wait and whether both parties must be available simultaneously.

| Style | Producer knows | Temporal coupling | Typical use |
|---|---|---|---|
| Request/response | Immediate result/rejection | Both reachable now | Quote, authorization |
| Command message | Named receiver/action | Receiver can process later | Generate invoice, reserve stock |
| Pub/sub event | A fact/topic | Consumer may be offline within retention | Order placed, payment captured |
| Event log | Ordered records in a partition | Consumer tracks offsets/replays | Rebuild projections, audit |

A command is intent (`ReserveStock`); an event is a fact in past tense (`StockReserved`). Naming a command as if already complete confuses intent and outcome.

### Order placement example

1. Checkout calls Pricing synchronously for a quote.
2. Checkout submits idempotent PlaceOrder to Order.
3. Order commits order and outbox entry in one transaction.
4. Relay publishes OrderPlaced.
5. Inventory consumes and attempts reservation.
6. Inventory publishes StockReserved or StockReservationRejected.
7. Order/workflow updates visible status.
8. Notification consumes independently.

### Delivery and consumer lifecycle

- At-most-once: zero/one delivery; loss possible.
- At-least-once: retry/redelivery; duplicates possible.
- Effectively-once business processing: event identity recorded with business effect atomically.
- Ordering is often partition/key scoped, not global.

```mermaid
flowchart TD
 R[Receive message] --> V[Validate schema]
 V --> D{Event ID already processed?}
 D -->|Yes| A[Acknowledge duplicate]
 D -->|No| T[Apply effect and insert inbox ID in one transaction]
 T -->|Commit| A2[Acknowledge]
 T -->|Transient failure| Retry[Bounded retry]
 T -->|Permanent failure| DLQ[Dead-letter and alert]
```

Acknowledge-before-commit can lose work. Commit-before-ack can cause redelivery after a crash, hence idempotency. A DLQ needs ownership, retention, diagnosis and safe replay.

### Backpressure

If producers publish 900 messages/s and consumers process 500, backlog grows around 400/s. A broker stores pressure; it does not remove it. Use queue limits, consumer concurrency controls, lag alerts, admission policies and scaling based on downstream capacity.

### Interview deep dive

**Q7. Why doesn't a broker guarantee exactly-once business effects?** Broker transactions may cover message visibility/offsets, but a consumer DB write or third-party call is outside that transaction. Inbox ID committed with the business update makes repeated delivery a no-op.

**Q8. When publish an event?** After committing business state. Without outbox, crash after commit can lose event; publish-before-commit can announce rolled-back facts.

**Q9. How preserve ordering?** Define scope, key by aggregate (orderId), maintain sequence/version and detect gaps/stale updates. Do not assume global ordering.

**Q10. When is synchronous better?** When the caller cannot proceed without a current decision such as quote acceptance or authorization. Keep path short, propagate deadline and define dependency outage behavior.
