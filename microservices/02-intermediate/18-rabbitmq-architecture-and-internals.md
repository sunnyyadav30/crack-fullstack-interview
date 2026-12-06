# 18. RabbitMQ Architecture and Internals

## Learning objectives
- Explain exchanges, queues, bindings and routing keys.
- Compare direct, fanout, topic and headers exchanges.
- Understand acknowledgements, prefetch and publisher confirms.
- Design dead-letter and retry behavior.
- Compare RabbitMQ work queues with Kafka event logs.

## 1. RabbitMQ model

RabbitMQ is a message broker commonly used for task queues and routed messaging. Producers publish to exchanges. Exchanges route messages to queues according to exchange type, bindings and routing metadata. Consumers receive messages from queues.

~~~mermaid
flowchart LR
  Producer --> Exchange[Exchange]
  Exchange --> Q1[Queue A]
  Exchange --> Q2[Queue B]
  Q1 --> C1[Consumer 1]
  Q1 --> C2[Consumer 2]
  Q2 --> C3[Consumer 3]
~~~

A queue stores messages until they are delivered and acknowledged or otherwise removed according to queue and message policies.

## 2. Exchange types

| Exchange | Routing behavior | Example |
|---|---|---|
| Direct | Exact routing-key match | Route payment commands by key |
| Fanout | Broadcast to bound queues | Notify all subscribers |
| Topic | Pattern match routing key | order.created, order.* |
| Headers | Match message headers | Route by message attributes |

Bindings connect exchanges to queues and may include routing keys or arguments. A default exchange also supports direct routing to a queue by its name.

## 3. Acknowledgements and delivery

A consumer acknowledges a message after successful processing. If the consumer crashes or rejects without requeue, broker behavior follows the configured acknowledgement and dead-letter policy.

- Manual acknowledgement gives application control.
- Auto acknowledgement can lose messages if the consumer fails after delivery.
- Negative acknowledgement/reject can requeue or dead-letter.
- Publisher confirms let producers know the broker accepted responsibility according to configured durability semantics.

Durable queues and persistent messages are not enough by themselves to guarantee every failure scenario; queue type, replication, confirms and broker configuration matter.

## 4. Prefetch and backpressure

Prefetch limits the number of unacknowledged messages delivered to a consumer. It prevents a fast broker from overwhelming a slow consumer and provides a simple form of in-flight work control.

A very low prefetch may underutilize consumers; a very high prefetch may increase memory use and unfairly reserve work. Tune based on processing time, message size and consumer count.

## 5. Dead-lettering and retry

A queue can dead-letter messages after rejection without requeue, expiry or queue length policy. A DLX routes dead-lettered messages to another exchange/queue.

Retry designs may use delayed queues/TTL and dead-letter routing, or an external retry scheduler. Avoid immediate requeue loops: they can consume CPU and starve healthy messages.

Record retry count, original routing information and failure category. DLQ messages need ownership, alerting and a safe replay process.

## 6. Ordering and competing consumers

A queue can distribute work among competing consumers. Multiple consumers and requeues can affect observed order. If per-entity order matters, partition work by key or serialize processing for that entity.

Do not assume a general queue with several consumers and retries provides global business ordering.

## 7. RabbitMQ vs Kafka

| Concern | RabbitMQ | Kafka |
|---|---|---|
| Core model | Exchanges route to queues | Partitioned durable log |
| Consumer progress | Delivery and acknowledgement | Consumer offsets |
| Work distribution | Natural queue/competing consumers | Consumer groups over partitions |
| Replay | Requires retained/re-published messages or specific setup | Native log retention and offset reset |
| Routing | Rich exchange/binding routing | Topic/partition/key model |
| Typical fit | Task queues, routing, RPC patterns | Event streaming, replay, high-throughput pipelines |

Both can support durable messaging; choose based on routing, replay, throughput, ordering and operational requirements.

## 8. Common mistakes
- Publishing without confirms when durability matters.
- Auto-acknowledging before processing is safe.
- Unlimited prefetch and consumer concurrency.
- Immediate requeue loops.
- Assuming queue order survives multiple consumers and retries.
- Treating a DLQ as permanent storage with no owner.
- Assuming persistent messages alone provide complete HA guarantees.

## 9. Interview questions and answers

**Q1. What is an exchange?**  
A routing component that receives published messages and directs them to queues according to exchange type and bindings.

**Q2. Direct vs topic exchange?**  
Direct matches an exact routing key; topic supports wildcard patterns over dot-separated routing-key segments.

**Q3. What is prefetch?**  
A limit on unacknowledged deliveries, used to bound in-flight work and apply backpressure to consumers.

**Q4. Why use publisher confirms?**  
They let producers know the broker accepted responsibility for published messages according to the configured queue/durability semantics.

**Q5. What is dead-lettering?**  
Routing a message away from its original queue after conditions such as rejection, expiry or queue policy are met.

**Q6. RabbitMQ vs Kafka?**  
RabbitMQ provides flexible exchange-to-queue routing and work distribution. Kafka provides a retained partitioned log and offset-based consumption. The right choice depends on replay, routing, throughput and ordering needs.

## 10. Practical exercises
1. Design direct, fanout and topic exchange bindings for an order workflow.
2. Configure a conceptual manual-ack consumer with bounded prefetch.
3. Design retry and DLQ routing for a poison message.
4. Compare RabbitMQ and Kafka for email jobs, audit events and analytics streaming.
5. Explain what happens if a consumer crashes before and after acknowledgement.

**Validation:** Include routing topology, durability assumptions, acknowledgement timing, prefetch and DLQ recovery.

## Key takeaways
- Exchanges route; queues store and distribute; bindings define routing relationships.
- Acknowledgements and publisher confirms address different sides of delivery.
- Prefetch bounds in-flight work and protects consumers.
- Retry and DLQ design needs explicit ownership.
- RabbitMQ and Kafka have different core models and strengths.

## Further reading
- [RabbitMQ Documentation](https://www.rabbitmq.com/docs)
- [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials)
