# 21. Distributed Systems and AWS Event-Driven Architecture

## Learning objectives
- Design asynchronous workflows using AWS messaging and orchestration.
- Understand delivery semantics, idempotency, ordering and schema evolution.
- Explain Step Functions, saga patterns, outbox and event sourcing concepts.
- Handle retries, partial failure and operational replay.

## 1. Event-driven architecture
An event describes something that happened, such as OrderPlaced or PaymentAuthorized. Producers publish events without requiring direct knowledge of every consumer. Consumers react independently, enabling loose coupling and asynchronous scale.

Events should describe facts, not commands disguised as facts. Define event ownership, schema, version, timestamp, correlation ID and sensitive-data policy.

## 2. AWS event services
- **EventBridge:** event bus and content-based routing across AWS, custom and partner sources.
- **SNS:** pub/sub fanout to multiple subscribers.
- **SQS:** durable queue buffering and consumer-controlled processing.
- **Lambda:** event-driven compute.
- **Step Functions:** stateful workflow orchestration with retries, branching, waits and service integrations.

Choose each service by delivery, routing, buffering, ordering and workflow requirements rather than treating them as interchangeable.

## 3. Delivery semantics and idempotency
At-most-once can lose work but avoids repeated delivery; at-least-once retries and may duplicate; effectively-once business outcomes are usually implemented through idempotency and transactional state changes. Exactly-once claims are scoped to a specific system and boundary.

Use stable event IDs or idempotency keys. Persist processing state atomically with business changes where possible. A deduplication table with a unique key can prevent repeated side effects, but its retention and concurrency behavior must be designed.

## 4. Step Functions and sagas
Step Functions coordinates multi-step workflows with state, branching, retries, catches and service integrations. Standard and Express workflows have different execution and delivery characteristics; select based on duration, throughput, audit and semantics.

A saga decomposes a distributed transaction into local transactions and compensating actions. Compensation is a business action, not a true rollback; it may fail or require manual resolution.

## 5. Outbox and event sourcing
The transactional outbox pattern writes business state and an event record in one database transaction. A publisher later forwards the event, avoiding the dual-write gap between database commit and message publication.

Event sourcing stores state changes as an append-only event history and derives current state through projections. It can support audit and temporal reconstruction but increases schema evolution, replay and operational complexity.

## 6. Ordering, retries and poison messages
Ordering is usually scoped to a queue, message group or partition, not globally. Define the ordering key from business semantics. Retry only transient errors, use backoff and jitter, route poison messages to DLQs and provide controlled replay.

## 7. Common mistakes
- Treating event delivery as exactly once across all services.
- Publishing events before a database transaction commits.
- Using non-idempotent consumers.
- Requiring global ordering without business need.
- Replaying old events without considering changed business rules.
- Using a saga without defined compensation and manual recovery.
- Putting sensitive data into broadly distributed event payloads.

## 8. Interview questions and answers

### Q1. What is event-driven architecture?
**Answer:** Components communicate through events representing facts, reducing direct temporal and deployment coupling. It improves extensibility but requires schema, delivery and failure management.

### Q2. Compare EventBridge, SNS and SQS.
**Answer:** EventBridge routes events by content and source; SNS broadcasts to subscribers; SQS buffers work for consumers to poll and delete. They can be combined for fanout and durable processing.

### Q3. What is at-least-once delivery?
**Answer:** A message is retried until accepted or policy limits are reached, so duplicates may occur. Consumers must be idempotent.

### Q4. What does idempotency mean for a payment consumer?
**Answer:** Reprocessing the same payment event must not charge the customer again. Use a stable idempotency key and persist the result with a uniqueness or conditional-write guarantee.

### Q5. What is a saga?
**Answer:** A saga is a sequence of local transactions coordinated through events or an orchestrator, with compensating actions for failures. It avoids a single distributed database transaction but requires explicit recovery logic.

### Q6. Compare saga orchestration and choreography.
**Answer:** Orchestration uses a coordinator such as Step Functions to direct steps. Choreography lets services react to events. Orchestration improves workflow visibility; choreography reduces central control but can be harder to trace.

### Q7. What is the transactional outbox pattern?
**Answer:** It writes the business update and an event record in the same database transaction. A separate publisher delivers the outbox event, avoiding inconsistent dual writes.

### Q8. What is event sourcing?
**Answer:** It stores a sequence of domain events as the source of truth and derives current state through projections. It improves auditability but adds replay and schema complexity.

### Q9. How should event schemas evolve?
**Answer:** Version contracts, favor backward-compatible additive changes, validate consumers and avoid removing fields until all consumers have migrated.

### Q10. How do you handle poison messages?
**Answer:** Apply bounded retries, move repeated failures to a DLQ, capture diagnostic context, fix the underlying issue and redrive messages in a controlled and idempotent manner.

### Q11. What is the role of Step Functions?
**Answer:** It orchestrates stateful workflows with branching, retries, error handling, waits and integrations, making long-running business processes observable.

### Q12. Why is exactly-once processing difficult?
**Answer:** Network failures can make the outcome of a remote operation ambiguous, and retries may repeat side effects. Systems typically achieve effectively-once business outcomes through idempotency and transactional boundaries.

### Q13. How would you design an order workflow?
**Answer:** Persist the order and outbox event transactionally, publish OrderPlaced, orchestrate inventory and payment steps, use idempotent consumers and compensations, and monitor workflow state and DLQs.

### Q14. How do you handle out-of-order events?
**Answer:** Define whether ordering is required and at what scope. Use version numbers, sequence checks, message-group keys or state-machine validation to reject, buffer or reconcile stale events. Do not assume timestamps alone establish a reliable total order.

### Q15. What should be considered before replaying a large event backlog?
**Answer:** Validate schema compatibility, idempotency, consumer capacity, downstream rate limits, ordering, retention and business side effects. Replay gradually with monitoring and a stop mechanism so historical events do not overwhelm current traffic or repeat irreversible actions.

## 9. Practical exercises
1. Design an order saga with reserve inventory, authorize payment, confirm order and compensation paths.
2. Add idempotency to a duplicate-prone SQS consumer.
3. Draw an outbox architecture and identify its transaction boundary.
4. Define event versioning and replay rules for an order event.

## Architecture diagrams: reliable distributed workflows

### Saga orchestration with compensating actions

```mermaid
flowchart TD
  START[Order accepted] --> RES[Reserve inventory]
  RES --> PAY[Authorize payment]
  PAY --> SHIP[Arrange shipment]
  SHIP --> DONE[Order confirmed]
  RES -->|Failure| CANCEL[Cancel order]
  PAY -->|Failure| REL[Release inventory]
  REL --> CANCEL
  SHIP -->|Failure| REFUND[Void / refund payment]
  REFUND --> REL
  REL --> CANCEL
```

A saga coordinates local transactions across services. Compensation is a business action, not a database rollback; it may fail and therefore needs retries, idempotency and reconciliation.

### Transactional outbox event publication

```mermaid
flowchart LR
  API[Application command] --> TX[Single database transaction]
  TX --> ORDER[(Business state update)]
  TX --> OUTBOX[(Outbox event row)]
  RELAY[Outbox relay / CDC] --> OUTBOX
  RELAY --> BUS[EventBridge / SNS / Kafka]
  BUS --> CONSUMER[Consumer]
  CONSUMER --> DEDUPE[Idempotency / inbox record]
  DEDUPE --> STATE[(Consumer state)]
```

The outbox stores the business change and event record atomically in one database transaction. Publication can be repeated, so consumers still need deduplication and idempotent effects.

### Event replay and poison-message handling

```mermaid
flowchart TD
  EVENT[Event stream or queue] --> CONSUME[Consumer]
  CONSUME --> VALID{Valid and processable?}
  VALID -->|Yes| EFFECT[Apply idempotent effect]
  VALID -->|No transient| RETRY[Bounded retry with backoff]
  RETRY --> CONSUME
  VALID -->|Permanent / poison| DLQ[DLQ or quarantine]
  DLQ --> TRIAGE[Inspect, repair and approve]
  TRIAGE --> REPLAY[Controlled replay]
  REPLAY --> CONSUME
```

Replay must account for ordering, duplicate effects, schema compatibility, downstream capacity and whether the original business action is still valid.


## 10. Key takeaways
- Event-driven design decouples producers and consumers but introduces asynchronous failure modes.
- SQS, SNS, EventBridge and Step Functions serve distinct roles.
- Idempotency is central to safe retries.
- Sagas and outbox patterns address distributed transaction limitations.
- Event schemas, replay and DLQs need operational ownership.

## Further reading
- [Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [AWS Step Functions](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)
- [Saga pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga.html)
- [Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)


## Deep dive: Distributed-system correctness on AWS

AWS services provide building blocks, but distributed-systems guarantees still need to be designed by the application. Network calls can time out after the remote side has completed work. Messages can be delivered more than once. Consumers can restart between receiving an event and committing a database update. A robust architecture assumes partial failure and makes state transitions recoverable.

### At-least-once delivery and idempotent effects

Many event-driven integrations provide at-least-once delivery. This means a consumer must be prepared to process the same logical event more than once. Use a stable event ID or business idempotency key and record successful processing atomically with the business effect. If the side effect is external, such as a payment API, pass an idempotency key to that provider where supported and reconcile uncertain outcomes.

### Ordering, partitioning and hot keys

Ordering is usually guaranteed only within a defined scope, such as an SQS FIFO message group or a Kinesis shard. Partition keys influence parallelism and ordering. A key with highly skewed traffic can become hot and constrain throughput. Choose keys that preserve required per-entity order while distributing independent entities across partitions.

### Sagas and compensating actions

A long-running business workflow may span services that cannot share one ACID transaction. A saga models the workflow as steps with compensating actions. Compensation is not always a literal rollback: refunding a payment is a new business operation, not erasing the original charge. Use AWS Step Functions or an event-driven orchestrator where explicit state, retries, timeouts and human intervention are valuable.

~~~mermaid
flowchart TD
  Start[Order accepted] --> Reserve[Reserve inventory]
  Reserve --> Pay[Authorize payment]
  Pay --> Ship[Create shipment]
  Ship --> Done[Order confirmed]
  Reserve -->|Failure| Reject[Reject order]
  Pay -->|Failure| Release[Release inventory]
  Ship -->|Failure| Refund[Void or refund payment]
  Release --> Comp[Compensated]
  Refund --> Comp
~~~

### Event schema and ownership

Treat events as public contracts between independently deployed services. Include event ID, event type, schema version, timestamp, producer and business aggregate identifier. Prefer additive schema evolution, maintain compatibility tests and document ownership. Do not publish database table snapshots as events without a clear domain contract; publish facts meaningful to consumers.

### Replay and poison events

Replay can repair missed downstream processing, but replaying old events may trigger duplicate external effects or violate current business rules. Consumers should distinguish original event time from processing time, validate schema and route poison events to a controlled failure path. Retain enough event history to support the business recovery requirement, not simply the maximum technically possible retention.

## Additional practical exercise

Design an order saga involving inventory, payment and shipping. Define state transitions, event contracts, idempotency keys, timeouts, retries, compensations, DLQ handling and a manual recovery path for an uncertain payment result.
