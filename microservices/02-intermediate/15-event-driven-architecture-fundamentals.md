# 15. Event-Driven Architecture Fundamentals

## Learning objectives
- Distinguish commands, events, messages, queues and topics.
- Explain publish-subscribe and competing-consumer patterns.
- Understand event flow, eventual consistency and consumer responsibility.
- Select event-driven communication for suitable workflows.
- Recognize delivery, ordering and schema concerns.

## 1. What is event-driven architecture?

Event-driven architecture (EDA) structures interactions around events: records of facts that have occurred. Producers publish events; consumers subscribe and react independently.

Example: Order publishes OrderPlaced. Inventory reserves stock, Notification sends confirmation and Analytics updates a projection. Order does not need to call each consumer directly.

## 2. Commands, events and messages

| Concept | Meaning | Example |
|---|---|---|
| Command | Request for an action | ReserveInventory |
| Event | Fact that happened | InventoryReserved |
| Message | Transport envelope carrying command/event/data | Broker record |
| Queue | Work distribution to consumers | Generate invoice jobs |
| Topic | Named stream/category of records | order-events |

An event should be named in past tense and describe a business fact. A command is directed to an owner and may be accepted or rejected.

## 3. Publish-subscribe and competing consumers

~~~mermaid
flowchart TD
  Order[Order Service] --> Topic[(Order Events Topic)]
  Topic --> N1[Notification Group]
  Topic --> A1[Analytics Group]
  Topic --> F1[Fulfillment Group]
  Topic --> N2[Notification Consumer 2]
~~~

Independent consumer groups each receive the event stream. Within a group, multiple workers may share work. Queue semantics and topic semantics vary by broker.

## 4. Event lifecycle

A robust lifecycle includes:
1. Business state transition.
2. Durable event creation.
3. Publication to broker.
4. Consumer delivery.
5. Validation and deduplication.
6. Local state update.
7. Acknowledgement/offset commit.
8. Retry, dead-letter or reconciliation if processing fails.

Publishing an event separately after committing a database update creates a dual-write gap. The outbox pattern addresses this in Chapter 25.

## 5. Eventual consistency

A consumer's projection may lag behind the producer's authoritative state. A user may see an order accepted before the analytics or shipping view updates.

Design the user experience around explicit states such as PENDING, PROCESSING, CONFIRMED and FAILED. Define acceptable lag, monitoring thresholds and reconciliation behavior. Eventual consistency is a business decision, not an excuse for unexplained stale data.

## 6. Delivery semantics

- At-most-once: messages may be lost, but are not redelivered.
- At-least-once: messages are retried until acknowledged; duplicates are possible.
- Exactly-once: requires a carefully scoped definition and broker/consumer transaction support; external side effects still need idempotency.

Most business consumers should be designed for duplicate delivery. Use event IDs, unique constraints, inbox records or idempotent state transitions.

## 7. Ordering and partitioning

Global ordering is expensive and often unnecessary. Define the ordering key around the business invariant—for example, orderId for order lifecycle events. Partitioning by key can preserve order within a partition, but not across all partitions.

A consumer must also handle late, duplicated or out-of-order events when the system permits them.

## 8. When to use events

Good candidates:
- Independent side effects such as notification.
- Long-running business workflows.
- Fan-out to analytics and projections.
- Buffering bursty workloads.
- Integrating systems with different availability windows.

Poor candidates:
- A simple read that requires an immediate answer.
- A workflow where asynchronous delay is unacceptable.
- Replacing a clear command with an ambiguous broadcast.
- Every internal method call, regardless of business value.

## 9. Common mistakes
- Confusing command and event semantics.
- Assuming the broker guarantees exactly-once business effects.
- Publishing before the database transaction is durable.
- Ignoring schema compatibility.
- Depending on global ordering.
- Having no consumer lag or DLQ monitoring.
- Treating event replay as harmless when consumers perform external side effects.

## 10. Interview questions and answers

**Q1. What is an event?**  
An immutable statement that a business fact occurred. It is not a request for another service to perform an action.

**Q2. Queue vs topic?**  
A queue commonly distributes work among consumers; a topic commonly supports multiple independent subscriptions. Exact behavior depends on the broker.

**Q3. What is eventual consistency?**  
Different service-owned views converge after asynchronous propagation rather than changing simultaneously.

**Q4. Why design idempotent consumers?**  
At-least-once delivery can redeliver messages. Idempotency prevents duplicate processing from causing repeated business effects.

**Q5. Does a broker provide exactly-once processing?**  
Broker guarantees are scoped. External databases, payment providers and email systems require their own idempotency/reconciliation strategy.

**Q6. How do you preserve event ordering?**  
Partition or group by a business key and process sequentially within that ordering boundary. Avoid assuming global order across partitions.

## 11. Practical exercises
1. Classify a checkout workflow's messages as commands or events.
2. Design a consumer group topology for notification, analytics and fulfillment.
3. Define an idempotent consumer for OrderConfirmed.
4. Explain how to handle an event arriving before a dependent reference is available.
5. Define acceptable lag and alerts for a shipping projection.

**Validation:** Include delivery semantics, event identity, ordering key, schema evolution and recovery.

## Key takeaways
- Events communicate facts and enable independent reactions.
- Commands, events and messages have different semantics.
- Event-driven systems introduce eventual consistency and delivery concerns.
- Idempotency, ordering, schema evolution and observability are essential.
- Use events where decoupling and asynchronous completion create real value.

## Further reading
- [CloudEvents](https://cloudevents.io/)
- [Martin Fowler — What do you mean by Event-Driven?](https://martinfowler.com/articles/201701-event-driven.html)
- [Microservices.io — Event-driven architecture](https://microservices.io/patterns/data/event-driven-architecture.html)
