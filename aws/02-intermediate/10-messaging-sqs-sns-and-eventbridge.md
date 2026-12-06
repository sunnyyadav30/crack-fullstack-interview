# 10. Messaging and Event-Driven Services: SQS, SNS and EventBridge

## Learning objectives
- Explain queues, pub/sub and event buses.
- Compare SQS, SNS and EventBridge use cases.
- Understand delivery, ordering, retries, visibility timeout and DLQs.
- Design idempotent consumers and observable asynchronous workflows.

## 1. Why asynchronous messaging?
Messaging decouples producers from consumers in time and deployment. It can absorb bursts, isolate failures and allow independent scaling. It also introduces eventual processing, duplicate delivery, ordering constraints, retries and message lifecycle management.

## 2. Amazon SQS
Simple Queue Service is a managed message queue. Producers send messages; consumers poll and process them. A message becomes temporarily invisible after receipt for the visibility timeout. The consumer deletes it after successful processing. If it is not deleted before visibility expires, it can be delivered again.

Standard queues provide high throughput and at-least-once delivery with best-effort ordering. FIFO queues support ordering within message groups and deduplication features, with service-specific throughput and deduplication semantics.

### 2.1 Visibility timeout and DLQ
Set visibility timeout longer than expected processing time, with extension where supported for long work. Configure a redrive policy to move repeatedly failing messages to a dead-letter queue. Monitor queue age and DLQ depth; investigate and redrive only after fixing the cause.

## 3. Amazon SNS
Simple Notification Service is a pub/sub messaging service. Publishers send messages to topics; subscriptions deliver to endpoints such as SQS, Lambda, HTTPS or email where supported.

SNS fanout can distribute one event to multiple queues, isolating consumer processing and retry behavior. Subscription filters can route subsets of messages to subscribers.

## 4. Amazon EventBridge
EventBridge routes events from AWS services, custom applications and supported SaaS integrations to targets based on event patterns or schedules. Event buses separate event producers from consumers. Rules match events and invoke configured targets.

EventBridge is useful for event routing and integration across services. It is not a replacement for every queue: use SQS when consumers need durable pull-based work buffering and explicit message visibility/deletion semantics.

## 5. Choosing the service

| Need | Service pattern |
|---|---|
| Buffer work for competing consumers | SQS queue |
| Broadcast one message to multiple subscribers | SNS topic |
| Route events based on event content or schedule | EventBridge bus/rule |
| Fanout with independent consumer backlog | SNS to multiple SQS queues |
| Long-running business workflow with state | Step Functions plus messaging where appropriate |

## 6. Reliability design
- Assume duplicate delivery and make consumers idempotent.
- Use bounded retries and exponential backoff with jitter where the client controls retries.
- Define poison-message handling and DLQ ownership.
- Monitor oldest-message age, queue depth, receive count and consumer errors.
- Set message retention and payload-size strategy; use S3 references for large payloads where appropriate.
- Design ordering only where business semantics require it.

### 6.1 Event-driven flow
```mermaid
flowchart LR
  P[Producer] --> SNS[SNS topic]
  SNS --> Q1[SQS queue: billing]
  SNS --> Q2[SQS queue: analytics]
  Q1 --> C1[Billing consumer]
  Q2 --> C2[Analytics consumer]
  C1 --> D1[(DLQ)]
  C2 --> D2[(DLQ)]
```

## 7. Common mistakes
- Assuming a message is processed exactly once.
- Deleting a message before its side effect is durable.
- Setting visibility timeout shorter than processing time.
- Ignoring DLQ age and never redriving poison messages.
- Using FIFO when global ordering is unnecessary.
- Publishing sensitive data without access and retention controls.
- Failing to version event schemas.

## 8. Interview questions and answers

### Q1. What problem does a message queue solve?
**Answer:** It decouples producers and consumers, buffers bursts and enables asynchronous processing. It improves isolation but introduces eventual completion and delivery semantics to manage.

### Q2. Compare SQS and SNS.
**Answer:** SQS is a queue that consumers poll and delete after processing. SNS is pub/sub that pushes notifications to multiple subscribers. SNS can fan out to separate SQS queues.

### Q3. What is EventBridge?
**Answer:** EventBridge is an event bus and routing service that matches events against rules and delivers them to targets. It supports AWS service, custom and partner event sources.

### Q4. What is visibility timeout in SQS?
**Answer:** It is the period after a consumer receives a message during which the message is hidden from other consumers. If the message is not deleted before timeout, it can become visible again.

### Q5. Why does SQS commonly require idempotent consumers?
**Answer:** Standard queues provide at-least-once delivery and duplicate messages can occur. Consumers must prevent repeated side effects using idempotency keys or conditional state transitions.

### Q6. Compare standard and FIFO queues.
**Answer:** Standard queues prioritize throughput and provide best-effort ordering with at-least-once delivery. FIFO queues provide ordering within message groups and deduplication features with different throughput constraints.

### Q7. What is a dead-letter queue?
**Answer:** A DLQ receives messages that exceed a configured receive or retry threshold. It isolates poison messages for diagnosis, remediation and controlled redrive.

### Q8. What is SNS fanout?
**Answer:** A publisher sends one message to an SNS topic, which delivers it to multiple subscriptions. Separate SQS subscriptions can maintain independent backlogs for each consumer.

### Q9. When would you choose EventBridge over SQS?
**Answer:** Choose EventBridge for content-based event routing, integration with AWS and partner services, and event-bus patterns. Choose SQS for durable work buffering and consumer-controlled polling and deletion.

### Q10. How should event schemas evolve?
**Answer:** Version schemas, make additive changes where possible, maintain backward compatibility and validate consumers before removing fields. Avoid breaking producers and consumers simultaneously.

### Q11. How do you monitor a queue-backed worker?
**Answer:** Track queue depth, oldest-message age, receive count, DLQ depth, consumer throughput, processing latency and error rates. Queue age often reveals user-visible delay better than depth alone.

### Q12. How do you prevent a retry storm?
**Answer:** Use bounded retries, exponential backoff with jitter, concurrency limits, DLQs and circuit-breaking or admission control where appropriate. Ensure retries do not overwhelm downstream dependencies.

## 9. Practical exercises
1. Design an order-created event fanout to billing, fulfillment and analytics using SNS and SQS.
2. Define idempotency behavior for duplicate payment events.
3. Choose queue type and message-group key for ordered account transactions.
4. Create an operational runbook for a growing DLQ.

## Architecture diagrams: messaging delivery and routing

### SQS visibility timeout and retry lifecycle

```mermaid
sequenceDiagram
  participant P as Producer
  participant Q as SQS queue
  participant W as Worker
  participant DLQ as Dead-letter queue
  P->>Q: Send message
  W->>Q: Receive message
  Note over Q: Message becomes temporarily invisible
  W->>W: Process idempotently
  alt Processing succeeds
    W->>Q: Delete message
  else Processing fails or times out
    Note over Q: Visibility timeout expires
    Q-->>W: Message can be received again
    opt Redrive threshold exceeded
      Q->>DLQ: Move message to DLQ
    end
  end
```

Visibility timeout is not a lock that guarantees exactly-once processing. A worker can complete a side effect and fail before deleting the message; idempotency is required.

### SNS fan-out to independent queues

```mermaid
flowchart LR
  PUB[Publisher] --> SNS[ SNS topic ]
  SNS --> Q1[SQS queue: email]
  SNS --> Q2[SQS queue: analytics]
  SNS --> Q3[SQS queue: fulfillment]
  Q1 --> W1[Email worker]
  Q2 --> W2[Analytics worker]
  Q3 --> W3[Fulfillment worker]
```

Separate queues isolate consumer speed and retry behavior. Configure queue policies, subscription filtering, DLQs and retention deliberately.

### EventBridge rule-based routing

```mermaid
flowchart TD
  SRC[Application or AWS event source] --> BUS[EventBridge event bus]
  BUS --> RULE1{Rule: order created}
  BUS --> RULE2{Rule: payment failed}
  BUS --> RULE3{Rule: shipment updated}
  RULE1 --> T1[Step Functions / SQS]
  RULE2 --> T2[Alerting / remediation]
  RULE3 --> T3[Notification service]
```

EventBridge routes events based on event patterns and targets. It is not a replacement for a work queue when a consumer needs explicit queue depth, visibility timeout and long-lived backlog control.


## 10. Key takeaways
- SQS buffers work; SNS broadcasts; EventBridge routes events.
- At-least-once delivery means consumers should be idempotent.
- Visibility timeout and DLQ policies are reliability controls.
- Monitor queue age and DLQ depth, not just successful API calls.
- Event schemas are contracts that need versioning.

## Further reading
- [Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Amazon SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- [Amazon EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)


## Deep dive: Messaging guarantees and reliable consumers

Messaging services decouple producers from consumers, allowing each component to scale and fail independently. The key design question is not merely which service sends an event, but what delivery, ordering, filtering, retention and replay behavior the business process requires.

### Queue versus pub/sub versus event bus

- **SQS** is a durable queue. A message is delivered to a consumer, which processes it and deletes it after success. Standard queues provide at-least-once delivery and best-effort ordering. FIFO queues support ordering within message groups and deduplication features with throughput constraints.
- **SNS** is a pub/sub service. A topic fans out notifications to subscribed endpoints such as queues, functions and HTTP endpoints. Subscription filtering can route selected messages to subscribers.
- **EventBridge** is an event bus with rule-based routing, event pattern matching and integrations across AWS services, SaaS partners and custom applications. It is useful when producers publish domain events and consumers independently subscribe to relevant event types.

### SQS visibility timeout and the duplicate-processing window

When a consumer receives an SQS message, the message becomes temporarily invisible to other consumers. If processing succeeds, the consumer deletes it. If processing fails or the consumer crashes, the message becomes visible again after the visibility timeout. Therefore, consumers must tolerate duplicate delivery. Set visibility timeout longer than normal processing time, but use a heartbeat/extension strategy for variable long-running work.

A dead-letter queue (DLQ) captures messages that repeatedly fail after the configured receive threshold. A DLQ is not a place to forget messages: alert on its depth, inspect failure causes and define a safe redrive process.

### Idempotency and the transactional outbox

A consumer should make repeated processing of the same business event safe. One approach is to store an idempotency key or processed-event record in the same transaction as the business state change. If a producer writes to a database and publishes an event as two separate operations, a crash between them can create missing or duplicate events. The transactional outbox pattern writes the business change and an outbox row in one database transaction; a relay later publishes the event and marks it delivered.

~~~mermaid
flowchart LR
  API[Application command] --> TX[Database transaction]
  TX --> Order[(Orders table)]
  TX --> Outbox[(Outbox table)]
  Outbox --> Relay[Outbox publisher]
  Relay --> Bus[EventBridge / SNS / SQS]
  Bus --> Consumer[Consumer]
  Consumer --> Dedup[Idempotency check]
  Dedup --> Effect[(Consumer state)]
~~~

### Ordering and schema evolution

Ordering is usually scoped, not global. FIFO message groups can preserve order within a group, but a single hot group limits parallelism. Event schemas should be versioned and evolve additively where possible. Consumers should ignore unknown optional fields and validate required fields. Do not assume every producer deploys at the same time as every consumer.

## Additional practical exercise

Design an order-created event flow with two consumers: billing and email. Choose SNS, SQS and/or EventBridge, define retry and DLQ behavior, idempotency key, ordering requirements and schema versioning. Explain what happens if billing is unavailable for 30 minutes.
