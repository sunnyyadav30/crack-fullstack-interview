# 17. Kafka Producers, Consumers and Processing

## Learning objectives
- Understand producer acknowledgements, batching, compression and idempotence.
- Explain consumer groups, assignment and rebalancing.
- Design safe offset commits and retry behavior.
- Understand Kafka transactions and the scope of exactly-once processing.
- Operate consumers using lag and throughput signals.

## 1. Producer lifecycle

A producer serializes a record, selects a partition, batches records, sends requests to brokers and processes acknowledgements.

Important settings include:
- Key and partitioner: determine partition placement and per-key ordering.
- Batch size and linger: trade latency for throughput.
- Compression: reduce network and disk use at CPU cost.
- Acknowledgements: determine when the broker confirms a write.
- Retry and delivery timeout: bound attempts and total send time.
- Idempotence: prevent duplicate log entries caused by producer retries within supported producer semantics.

Tune from workload measurements. Increasing batch delay may improve throughput but increases publish latency.

## 2. Acknowledgement and durability

The producer acknowledgement setting changes the durability/latency trade-off. Waiting for replicated acknowledgement with an appropriate minimum ISR is generally safer than accepting only a leader-local write, but can reduce availability during replica shortages.

Producer idempotence prevents certain duplicate writes from retries within the producer protocol. It does not make arbitrary database or payment side effects exactly once.

## 3. Consumer group lifecycle

Consumers join a group, receive partition assignments, poll records, process them and commit offsets. When membership or partition topology changes, the group may rebalance.

~~~mermaid
flowchart TD
  Join[Consumer joins group] --> Assign[Coordinator assigns partitions]
  Assign --> Poll[Poll records]
  Poll --> Process[Process records]
  Process --> Commit[Commit offsets]
  Commit --> Poll
  Poll -->|Membership / topology change| Rebalance[Rebalance]
  Rebalance --> Assign
~~~

Rebalances temporarily interrupt processing and may cause work to be repeated. Cooperative assignment strategies can reduce disruption, but applications still need safe processing and shutdown behavior.

## 4. Offset commit strategies

- **Auto commit:** simpler, but may commit progress before processing is durably complete.
- **Commit after processing:** reduces loss risk, but a crash after side effect and before commit causes redelivery.
- **Transactional consume-process-produce:** can atomically commit consumed offsets with Kafka-produced output records within Kafka's transaction boundary.

For database side effects, use idempotent writes, inbox/deduplication records or an outbox. Kafka transactions do not automatically include an external SQL database or payment provider.

## 5. Delivery semantics and exactly-once

At-least-once processing is common: process, then commit; crash windows can create duplicates. At-most-once can lose work if offsets advance before processing. Exactly-once claims must state the scope.

Kafka transactions can provide exactly-once read-process-write semantics for Kafka topics when configured and consumed appropriately. They do not guarantee exactly-once email, HTTP calls or arbitrary database effects.

## 6. Retries and dead-letter handling

Retry transient failures with bounded backoff. Separate poison messages from temporary dependency failures. A retry topic can delay redelivery, while a DLQ stores records that cannot be processed automatically.

Preserve original topic, partition, offset, key, event ID, failure reason and attempt count. Reprocessing should be controlled and observable.

## 7. Consumer lag and capacity

Consumer lag is the difference between the latest available offset and the consumer group's committed/read position, interpreted per partition. Rising lag may indicate insufficient consumer capacity, slow downstream dependencies, hot partitions or rebalance churn.

Monitor:
- Lag by partition and group.
- Processing latency and error rate.
- Poll rate, batch size and commit frequency.
- Rebalance frequency and duration.
- Retry/DLQ volume.
- Broker request latency and throttling.

More consumers help only up to the number of partitions and only if downstream systems can absorb the load.

## 8. Common mistakes
- Assuming producer idempotence makes all business effects exactly once.
- Committing offsets before processing.
- Performing slow work on the poll thread without managing poll intervals.
- Creating unbounded retry loops.
- Ignoring poison messages and DLQ ownership.
- Scaling consumers without checking partition count or downstream capacity.
- Treating consumer lag as the only health signal.

## 9. Interview questions and answers

**Q1. What is producer idempotence?**  
A protocol feature that prevents duplicate records caused by certain producer retries within a producer session/identity scope. It does not cover arbitrary external side effects.

**Q2. Why does a consumer group rebalance?**  
When consumers join/leave, fail or partition topology changes. The coordinator redistributes partitions, which can pause processing and cause duplicates around commit boundaries.

**Q3. Commit before or after processing?**  
After durable processing is safer against loss but may redeliver after a crash. Design idempotent processing to tolerate duplicates.

**Q4. What does Kafka exactly-once mean?**  
With transactions and appropriate processing semantics, Kafka can atomically write output records and consumed offsets. It does not automatically include external databases or APIs.

**Q5. How do you handle poison messages?**  
Use bounded retries, classify permanent versus transient errors, route exhausted messages to a DLQ, alert and provide audited replay tooling.

**Q6. What does consumer lag indicate?**  
How far processing trails the log head. Diagnose partition skew, processing time, dependency saturation and rebalances before simply adding consumers.

## 10. Practical exercises
1. Choose producer settings for low-latency commands versus high-throughput telemetry.
2. Draw crash windows for process-then-commit and commit-then-process.
3. Design a Kafka consumer writing to SQL with inbox deduplication.
4. Define retry topic and DLQ metadata.
5. Calculate maximum consumer parallelism for 24 partitions.

**Validation:** State delivery guarantee, duplicate behavior, transaction scope and recovery procedure.

## Key takeaways
- Producer configuration trades latency, throughput and durability.
- Consumer group assignment determines parallelism.
- Offset commit order creates loss/duplicate windows.
- Kafka transactions have a bounded exactly-once scope.
- Lag, rebalances and downstream saturation must be monitored.

## Further reading
- [Kafka Producer Configurations](https://kafka.apache.org/documentation/#producerconfigs)
- [Kafka Consumer Configurations](https://kafka.apache.org/documentation/#consumerconfigs)
- [Kafka Transactions](https://kafka.apache.org/documentation/#semantics)
