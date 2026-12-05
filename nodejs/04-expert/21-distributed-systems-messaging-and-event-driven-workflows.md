# Distributed Systems, Messaging and Event-Driven Workflows

## Learning objectives

When a Node service communicates with another service through a network, failures become partial: one component may commit work while another times out, messages may be delivered more than once, and ordering may be limited. Reliable event-driven workflows make these semantics explicit.

After this chapter, you should be able to:
- Compare synchronous request/response with asynchronous messaging.
- Explain at-most-once, at-least-once and effectively-once processing.
- Design idempotent consumers, ordering and dead-letter handling.
- Apply transactional outbox and inbox/deduplication patterns.
- Operate workflows using queue age, lag, retries and replay controls.

## 1. Why messaging?

Synchronous calls are simple and provide an immediate result, but they couple caller availability and latency to the dependency. Messaging decouples producer and consumer lifecycles and buffers work. It is useful for notifications, media processing, analytics pipelines and long-running workflows.

Messaging introduces new concerns: eventual consistency, delivery semantics, schema evolution, duplicates, ordering, poison messages and operational lag. It does not remove complexity; it moves it into a workflow that must be observable and recoverable.

## 2. Delivery semantics

- **At-most-once:** a message is delivered zero or one times; loss is possible, duplicates are avoided by the delivery mechanism.
- **At-least-once:** messages are retried until acknowledged or otherwise handled; duplicates are possible.
- **Effectively-once business effect:** the transport may deliver more than once, but application-level idempotency/deduplication ensures one logical effect within a defined boundary.

"Exactly once" is often a misleading end-to-end claim. A broker may offer transactional semantics within its own boundary, but an external database or email provider is a separate system. Define precisely what is exactly-once and where the atomic boundary exists.

## 3. Idempotent consumers

A consumer should assume a message may be delivered more than once. Give each message a stable ID and persist the processed marker atomically with the business effect:

```js
async function handleMessage(message) {
  await db.transaction(async tx => {
    const alreadyProcessed = await tx.processedMessages.exists(message.id);
    if (alreadyProcessed) return;

    await applyBusinessEffect(tx, message.payload);
    await tx.processedMessages.insert({ id: message.id });
  });
}
```

The pseudocode assumes the marker and business update share the same transaction and a uniqueness constraint prevents concurrent duplicate processing. If the side effect is external (for example, sending an email), a database transaction cannot atomically commit that external action. Use an outbox, provider idempotency key or explicit reconciliation process.

## 4. Transactional outbox

A service that updates a database and then publishes a message has a dual-write problem. If the database commit succeeds but broker publication fails, downstream services never hear about the change. If publication happens first and the database commit fails, consumers see an event for a change that did not happen.

The outbox pattern writes the domain change and an outbox record in one database transaction. A relay publishes pending records. Publishing may happen more than once if the relay crashes after sending but before marking the record delivered, so consumers remain idempotent.

```mermaid
flowchart TD
  A[Command] --> B[Database transaction]
  B --> C[Update domain state]
  B --> D[Insert outbox event]
  C --> E[Commit]
  D --> E
  E --> F[Outbox relay]
  F --> G[Broker]
  G --> H[Consumer]
  H --> I[Deduplicate + apply effect]
```

Outbox operations need monitoring and cleanup/retention policy. A growing outbox backlog can indicate broker or relay failure.

## 5. Ordering and partitioning

Global ordering across all messages is expensive and often unnecessary. Brokers commonly preserve order within a partition or queue, not across the entire system. If order matters for one entity, use a stable partition key such as account ID or order ID.

Ordering introduces a trade-off: a hot key can concentrate traffic on one partition and limit parallelism. Consumers must also consider out-of-order events caused by retries or multiple producers. Include entity version or sequence information when consumers need to reject stale updates.

## 6. Poison messages, retries and dead-letter queues

A poison message repeatedly fails due to invalid data or a deterministic consumer bug. Retrying it forever blocks progress and creates noise.

A robust policy:
- Retry only transient errors with backoff and jitter.
- Bound attempts and total retry age.
- Move exhausted messages to a dead-letter queue (DLQ).
- Preserve original payload, headers, failure reason and attempt metadata.
- Provide safe inspection, correction and replay tooling.
- Ensure replay does not duplicate business effects.

A DLQ is not a trash can. It requires ownership, alerts, retention and an operational runbook.

## 7. Sagas and distributed workflows

A workflow spanning multiple services cannot generally use one ACID database transaction. A saga decomposes the workflow into local transactions with compensating actions for steps that need reversal.

Example order flow:
1. Reserve inventory.
2. Authorize payment.
3. Arrange shipment.
4. Confirm order.

If payment fails after inventory reservation, a compensating action releases the reservation. Compensation is not always a perfect rollback (a notification cannot be unsent); design business semantics and user communication accordingly.

## 8. Schema evolution and replay

Messages can remain in queues or archives long after producers deploy new code. Consumers should handle supported schema versions. Prefer additive evolution, explicit event versioning and compatibility tests. For replay, define whether old events are reprocessed with current logic or a versioned handler, and prevent duplicate side effects.

## 9. Observability for messaging

Track:
- Queue depth and oldest message age.
- Consumer lag and throughput.
- Retry rate and attempts per message.
- DLQ size and age.
- Processing latency and failure category.
- Outbox backlog and relay errors.
- Duplicate detection count.
- End-to-end workflow completion time.

Queue age is often more actionable than queue depth: a large queue may be healthy if it drains quickly, while a small queue with very old messages indicates stalled work.

## 10. Interview questions and answers

### 1. Why is at-least-once delivery common?

A consumer may process a message and crash before acknowledging it. The broker cannot know whether the business effect completed, so it redelivers. This favors avoiding message loss but requires idempotent consumers.

### 2. How do idempotency keys prevent duplicate effects?

A stable message or business-operation ID is stored with the business effect in an atomic transaction or deduplication boundary. Repeated deliveries find the existing marker and do not repeat the effect. External side effects need provider idempotency or a separate durable workflow.

### 3. Explain the transactional outbox pattern.

The producer writes its domain change and an outbox event in one database transaction. A relay later publishes the event. This prevents the database/message dual-write gap, but relay retries can duplicate publication, so consumers must deduplicate.

### 4. How do you handle ordering?

Partition or route messages by the entity whose order matters, use sequence/version numbers and make consumers detect stale or duplicate events. Global ordering reduces throughput and is rarely necessary. Hot partitions need capacity planning.

### 5. What is a poison message?

A message that repeatedly fails due to invalid content or deterministic processing errors. Bound retries, send exhausted messages to a DLQ, alert an owner and provide safe inspection and replay tooling. Do not retry forever.

### 6. What is a saga?

A saga is a sequence of local transactions across services, with compensating actions for steps that need reversal if a later step fails. It avoids a global distributed transaction but requires explicit state, retries, timeout handling and business-defined compensation semantics.

## 11. Practical exercises

1. Design an order workflow using an outbox and at-least-once delivery; document the atomic boundaries.
2. Implement an idempotent consumer with a unique processed-message key and concurrent duplicate tests.
3. Simulate a relay crash after publish but before acknowledgement and verify duplicate-safe processing.
4. Design partition keys and ordering guarantees for account ledger events.
5. Create a poison-message policy with retry backoff, DLQ metadata, alerting and controlled replay.

## Key takeaways

Messaging improves decoupling and buffering but introduces duplicates, ordering, lag and partial failure. Build idempotency into consumers, use outbox/inbox patterns around transactional boundaries, bound retries and operate DLQs as owned workflows. Be precise about delivery guarantees.

## Further reading

- [Transactional Outbox pattern](https://microservices.io/patterns/data/transactional-outbox.html)
- [Saga pattern](https://microservices.io/patterns/data/saga.html)
- [Google Cloud: Event-driven architecture](https://cloud.google.com/eventarc/docs/overview)
- [Node.js APIs](https://nodejs.org/api/)
