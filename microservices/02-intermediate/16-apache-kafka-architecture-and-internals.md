# 16. Apache Kafka Architecture and Internals

## Learning objectives
- Explain Kafka brokers, topics, partitions and replicas.
- Understand leaders, followers, ISR and replication.
- Explain log segments, offsets and retention.
- Understand consumer position and partition ordering.
- Evaluate Kafka's strengths and operational trade-offs.

## 1. Kafka as a distributed event log

Apache Kafka is a distributed event streaming platform. A topic is divided into partitions, and each partition is an ordered append-only log. Records have offsets within their partition.

~~~mermaid
flowchart TD
  P[Producer] --> B1[Broker 1]
  P --> B2[Broker 2]
  B1 --> T1[Topic Partition 0]
  B2 --> T2[Topic Partition 1]
  T1 --> C[Consumer Group]
  T2 --> C
~~~

Kafka is not simply a transient queue. Records can remain available according to retention policy and be consumed by multiple independent groups.

## 2. Brokers, topics and partitions

A Kafka cluster contains brokers. A topic is a logical stream split into partitions for parallelism and distribution.

Each record is assigned to a partition, commonly by key. Records with the same key are normally routed to the same partition, preserving their relative order there.

Partition count affects parallelism, distribution, storage and operational overhead. Increasing partitions later can change key-to-partition mapping for default partitioners and should be planned carefully.

## 3. Replication and leaders

Each partition has replicas distributed across brokers:
- Leader handles reads/writes for that partition.
- Followers replicate the leader's log.
- In-Sync Replicas (ISR) are replicas considered sufficiently caught up under the configured rules.
- If a leader fails, a suitable replica may be elected.

~~~mermaid
flowchart LR
  Producer --> Leader[Partition Leader]
  Leader --> F1[Follower Replica]
  Leader --> F2[Follower Replica]
  Consumer --> Leader
~~~

Replication factor, minimum in-sync replicas and producer acknowledgement settings jointly influence durability and availability. Acknowledging only the leader is a different durability trade-off from waiting for replicated acknowledgement.

## 4. Log segments, offsets and retention

A partition is stored as log segments. The broker appends records and assigns monotonically increasing offsets within the partition. Consumers track offsets as their position in the log.

Retention can be time-based or size-based. Compaction retains the latest value per key according to policy and is useful for changelog/state topics. Compaction is not the same as a normal delete-on-consume queue.

## 5. Consumer groups

A consumer group shares partition work among its members. In a group, a partition is assigned to one consumer at a time under the normal group model. If there are more consumers than partitions, some consumers remain idle.

~~~mermaid
flowchart TD
  Topic[Topic: 4 partitions]
  Topic --> P0[P0]
  Topic --> P1[P1]
  Topic --> P2[P2]
  Topic --> P3[P3]
  P0 --> C1[Consumer 1]
  P1 --> C1
  P2 --> C2[Consumer 2]
  P3 --> C2
~~~

Different consumer groups independently read the same topic. This supports notification, analytics and fulfillment without one consumer group stealing events from another.

## 6. Ordering and delivery

Kafka guarantees order within a partition, not globally across a topic. Choose a key that matches the ordering invariant, such as orderId for order lifecycle records.

Consumer offset commits determine restart position. Committing before processing risks loss; committing after processing can cause duplicates if the consumer crashes between side effect and commit. Idempotent processing is therefore essential.

## 7. Kafka strengths and trade-offs

**Strengths:** high throughput, durable log, replay, partitioned parallelism, multiple consumer groups, stream processing ecosystem.

**Trade-offs:** partition planning, broker storage/network operations, consumer lag management, schema governance, rebalancing and operational complexity. Kafka is not automatically the best fit for simple task queues or request-response.

## 8. Common mistakes
- Assuming topic-wide ordering.
- Choosing too few or too many partitions without workload analysis.
- Using a random key when per-entity ordering matters.
- Treating retention as equivalent to consumer acknowledgement.
- Ignoring ISR, replication and acknowledgement configuration.
- Committing offsets before durable processing.
- Replaying events that trigger non-idempotent external side effects.

## 9. Interview questions and answers

**Q1. What is a Kafka partition?**  
An ordered append-only log within a topic. Partitions enable parallelism and distribution; ordering is guaranteed within each partition.

**Q2. What is an offset?**  
A record's sequential position in a partition. Consumer groups use offsets to track progress.

**Q3. Leader vs follower?**  
The leader handles partition reads/writes under normal operation; followers replicate its log and may become leader after failure.

**Q4. What is ISR?**  
The set of replicas considered sufficiently caught up to participate in safe replication/election under the cluster configuration.

**Q5. Why use a message key?**  
It determines partition assignment and can preserve per-key ordering. A poor key can cause skew or hot partitions.

**Q6. Can Kafka guarantee global order?**  
Not across multiple partitions. If global ordering is essential, it generally requires a single partition or a different coordination design, limiting parallelism.

## 10. Practical exercises
1. Design a topic/partition plan for Order events keyed by orderId.
2. Explain the effect of replication factor and minimum ISR.
3. Calculate consumer parallelism for 12 partitions and 5 consumers.
4. Design retention and compaction for an event topic versus a state changelog.
5. Explain duplicate processing around offset commit and database update.

**Validation:** Justify partition key, replication, retention, offset handling and consumer concurrency.

## Key takeaways
- Kafka topics are partitioned logs, not merely queues.
- Ordering is scoped to a partition.
- Replication settings define durability/availability trade-offs.
- Consumer groups scale work and maintain independent subscriptions.
- Offset management and idempotency determine practical delivery behavior.

## Further reading
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Kafka Design](https://kafka.apache.org/documentation/#design)
