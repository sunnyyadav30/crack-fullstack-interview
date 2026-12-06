# 19. Reliable Messaging and Event Contracts

## Learning objectives
- Understand at-most-once, at-least-once and scoped exactly-once delivery.
- Design idempotent consumers and deduplication.
- Handle ordering, retries, poison messages and dead-letter queues.
- Evolve event schemas safely.
- Apply event envelopes and CloudEvents concepts.

## 1. Delivery semantics

| Delivery model | Behavior | Consequence |
|---|---|---|
| At-most-once | No redelivery | Messages may be lost |
| At-least-once | Retry until acknowledged | Duplicates are possible |
| Exactly-once | Atomicity within a defined system boundary | Scope and external effects must be stated |

Most business integrations should assume at-least-once delivery and make processing idempotent. A broker's exactly-once feature does not automatically include an external database, email provider or payment gateway.

## 2. Idempotent consumer

A consumer is idempotent when processing the same logical event more than once produces the same business result as processing it once.

Common implementation:
1. Give each event a stable unique ID.
2. Store processed IDs in an inbox/deduplication table.
3. In one local database transaction, insert the ID and apply the business update.
4. Treat a uniqueness conflict as already processed.
5. Acknowledge the broker message only after the transaction commits.

~~~mermaid
sequenceDiagram
  participant B as Broker
  participant C as Consumer
  participant DB as Consumer Database
  B->>C: Event id=evt-9
  C->>DB: Insert inbox id and update projection
  DB-->>C: Commit
  C-->>B: Acknowledge
  B->>C: Duplicate evt-9
  C->>DB: Inbox uniqueness check
  DB-->>C: Already processed
  C-->>B: Acknowledge duplicate
~~~

The inbox record and side effect must be atomic. If the consumer sends an external email, a database inbox alone cannot make the email provider's side effect exactly once; use provider idempotency or reconciliation.

## 3. Ordering

Define the business ordering requirement first. Often ordering is needed per aggregate or entity, not globally.

Use a partition/routing key such as orderId, sequence numbers or aggregate version. Consumers can detect gaps or stale versions. If events can arrive out of order, design state transitions to reject, buffer or reconcile them.

## 4. Retry strategy

Classify errors:
- Transient: network interruption, temporary dependency overload.
- Permanent: invalid schema, unsupported event type, business rejection.
- Unknown: requires bounded retries and investigation.

Use exponential backoff with jitter, attempt limits, retry budgets and delayed retry queues/topics. Avoid retry storms and infinite immediate requeue.

## 5. Dead-letter queues and replay

A DLQ holds messages that cannot be processed automatically after policy limits. Capture original topic/queue, partition/offset or routing key, event ID, attempt count, timestamps and sanitized failure details.

A replay process should:
- Require an owner and reason.
- Support selective replay.
- Preserve original event identity when deduplication is intended.
- Allow a new replay identity only when semantics require a new business action.
- Be rate-limited and observable.
- Avoid repeating external side effects.

A DLQ is not a substitute for fixing the underlying defect.

## 6. Event contract design

An event should include stable metadata:
- id: unique event identity.
- source: producer identity.
- type: semantic event name and version.
- subject: affected business entity.
- time: occurrence time.
- schema/content type.
- data: business payload.
- correlation/causation metadata where needed.

CloudEvents defines a common event envelope model. Keep payloads business-oriented and avoid exposing internal database rows.

## 7. Schema evolution

Compatibility strategies:
- Backward compatibility: new consumers can read old events.
- Forward compatibility: old consumers can tolerate new events.
- Full compatibility: both directions are supported.

Prefer additive optional fields, stable semantics and defaults. Do not reuse removed field numbers in protobuf. For Avro/Schema Registry workflows, select compatibility mode deliberately and validate changes in CI. Unknown enum values and strict deserializers need special care.

## 8. Common mistakes
- Assuming exactly-once broker delivery equals exactly-once business outcome.
- Committing/acknowledging before durable processing.
- Deduplicating only in process memory.
- Using event timestamps as the sole ordering mechanism.
- Infinite retries and immediate requeue loops.
- Replaying DLQ messages without understanding side effects.
- Publishing database snapshots as public domain events without contract design.

## 9. Interview questions and answers

**Q1. Why is at-least-once common?**  
Acknowledgement can be lost after processing, so brokers redeliver. It improves delivery reliability but creates duplicate-processing risk.

**Q2. How do you implement an idempotent consumer?**  
Use stable event IDs and persist deduplication/inbox state atomically with the local business update, then acknowledge after commit.

**Q3. What is a poison message?**  
A message that repeatedly fails due to permanent or deterministic conditions such as invalid schema or unsupported content.

**Q4. How do you preserve ordering?**  
Partition or route by the business entity key and process sequentially within that ordering boundary. Use sequence/version checks for gaps and stale events.

**Q5. What is a DLQ?**  
A destination for messages that exceed retry policy or cannot be processed, enabling alerting, inspection and controlled recovery.

**Q6. What does schema compatibility mean?**  
Whether old/new producers and consumers can exchange messages under a defined compatibility direction. Validate actual consumer behavior, not just schema syntax.

## 10. Practical exercises
1. Implement an inbox table for an OrderProjection consumer.
2. Draw crash windows before and after database commit and broker acknowledgement.
3. Design a retry policy for transient dependency failures and poison events.
4. Define a CloudEvents-style OrderConfirmed envelope.
5. Plan a backward-compatible event schema change.

**Validation:** Demonstrate idempotency, ordering assumptions, retry limits, DLQ operations and schema compatibility.

## Key takeaways
- At-least-once delivery means duplicates must be expected.
- Idempotency is an application-level business guarantee.
- Ordering is usually scoped to a business key.
- Retries need budgets, backoff and poison-message handling.
- Event contracts require versioning, compatibility and ownership.

## Further reading
- [CloudEvents Specification](https://cloudevents.io/)
- [Microservices.io — Idempotent Consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html)
- [Apache Avro](https://avro.apache.org/docs/)
