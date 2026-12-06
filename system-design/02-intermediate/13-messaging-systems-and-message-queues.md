# 13. Messaging Systems and Message Queues

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Long-running or bursty work should not always execute inside a user request. Queues buffer work and let consumers process independently, but introduce delivery, ordering, retry and duplicate-processing concerns.

**Chapter goal:** decouple workloads and design reliable asynchronous processing.

## 2. Core concepts and internal workings

### Queue, topic and broker

A queue commonly distributes each message to one competing consumer; a topic broadcasts or routes messages to multiple subscriptions. Brokers persist, route and deliver messages according to product-specific semantics. Kafka-style logs retain ordered partitions for replay, unlike many traditional work queues.

### Producer and consumer lifecycle

A producer serializes and publishes a message; the broker accepts it according to durability settings; a consumer receives, processes and acknowledges or commits progress. Acknowledgement should occur after the business outcome is durable, not merely after receipt.

### Delivery semantics

At-most-once can lose work; at-least-once can redeliver; exactly-once claims are scoped to particular broker transactions or processing boundaries. End-to-end side effects still require idempotency, deduplication or transactional integration.

### Ordering, retries and dead letters

Ordering is usually scoped to a queue, partition or key. Retries need bounded attempts, backoff and classification of transient vs. permanent failures. Dead-letter queues preserve messages that cannot be processed, but require ownership, alerting and replay procedures.

### Backpressure and scaling

Queue depth and message age reveal consumer lag. Scale consumers only when downstream capacity allows it. Bound prefetch, batch size and concurrency; otherwise more consumers can overload databases or external APIs.

## 3. Design model

Define message schema, key, ordering scope, retention, acknowledgement point, retry policy, poison-message handling and replay owner before choosing a broker. Consumers should be idempotent. Monitor oldest-message age and processing failures, not queue depth alone.

~~~mermaid
sequenceDiagram
  participant P as Producer
  participant B as Broker
  participant C as Consumer
  participant DB as Consumer Database
  P->>B: Publish message with stable ID
  B-->>P: Durable publish acknowledgement
  B->>C: Deliver message
  C->>DB: Apply idempotent business change
  DB-->>C: Commit result
  C->>B: Ack / commit offset
  Note over B,C: Failure before acknowledgement may cause redelivery
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

After an order is accepted, the application publishes OrderPlaced. An inventory consumer reserves stock, while a notification consumer sends a confirmation. Each consumer tracks the event ID or performs an idempotent state transition. If notification delivery fails, it retries with backoff and eventually moves the message to a dead-letter queue for inspection; inventory and order processing do not wait for email delivery.

~~~mermaid
flowchart LR
  Input[Client or producer] --> Boundary[Validated boundary]
  Boundary --> Core[Core component / policy]
  Core --> State[(Authoritative state)]
  Core --> Async[Async or downstream work]
  Async --> Outcome[Observable outcome]
  State --> Outcome
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Queue vs. event log | Queues distribute work; retained logs support replay and multiple independent consumer groups. |
| At-least-once vs. at-most-once | At-least-once favors avoiding loss but requires duplicate safety; at-most-once avoids duplicates but may lose messages. |
| Ordering vs. throughput | Global ordering constrains parallelism; partition-key ordering preserves local sequence with more concurrency. |
| Large batches vs. latency | Batching improves efficiency but can increase latency and redelivery scope. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Acknowledging before durable processing completes.
- Assuming a message is delivered exactly once end-to-end.
- Retrying poison messages forever without backoff or dead-letter handling.
- Increasing consumer concurrency without protecting downstream dependencies.
- Ignoring schema evolution and event ownership.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. What is the difference between a queue and a topic?

**Answer:** A queue typically distributes each message among competing consumers; a topic provides publish-subscribe semantics where multiple subscriptions can receive a copy or routed view of an event.

### Q2. Why is idempotency needed with at-least-once delivery?

**Answer:** A consumer may commit its business change and fail before acknowledging the message. The broker redelivers it; idempotency prevents the repeated delivery from duplicating the effect.

### Q3. What is backpressure?

**Answer:** It is a mechanism that slows or limits producers or intermediate stages when consumers cannot keep up, preventing unbounded queues and resource exhaustion.

## 8. Practical exercises

1. Design a retry and dead-letter policy for invoice generation. Classify transient, permanent and ambiguous failures.
2. A consumer processes a message, commits to the database, then crashes before acknowledging. Explain the recovery sequence and how duplicate effects are prevented.

For each exercise, include assumptions, a diagram, a brief decision record and at least one failure scenario. A useful answer explains why the design satisfies the requirements and what it deliberately does not optimize.

## 9. Key takeaways

- Start from requirements, workload and invariants rather than choosing technology first.
- Make ownership, contracts and authoritative state explicit.
- Understand the mechanism, not only the component's marketing-level purpose.
- Evaluate normal behavior, tail behavior and failure recovery.
- Prefer the simplest design that satisfies the stated constraints; add distribution or operational complexity only when justified.
- Measure the system and revisit assumptions as real workloads become visible.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
