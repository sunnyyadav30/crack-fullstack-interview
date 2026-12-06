# 29. AWS Streaming: Kinesis and Real-Time Data Processing

## Learning objectives
- Distinguish event streams, message queues and event buses.
- Explain Kinesis Data Streams, shards, partition keys and consumer models.
- Understand Amazon Data Firehose delivery and managed stream processing.
- Design ordering, replay, retention, checkpointing and failure handling.
- Compare Kinesis with SQS, SNS, EventBridge and Amazon MSK.

## 1. Streaming versus messaging

A queue commonly distributes work to consumers and removes messages after successful processing. A stream is an ordered, retained sequence of records that consumers can process independently and replay within the retention window.

| Need | Candidate |
|---|---|
| Durable work queue with visibility timeout | SQS |
| Pub/sub fan-out | SNS |
| Event routing by event pattern | EventBridge |
| Partitioned retained event stream | Kinesis Data Streams |
| Managed delivery to destinations | Amazon Data Firehose |
| Managed Apache Kafka ecosystem | Amazon MSK |

The services overlap in some use cases but have different ordering, retention, consumer and operational semantics.

## 2. Kinesis Data Streams concepts

A stream contains shards. Each shard provides a sequence of records and a capacity boundary. Producers assign partition keys; Kinesis maps records with the same partition key to the same shard, preserving ordering within that shard's sequence.

Important concepts:
- **Partition key:** determines shard placement; poor distribution creates hot shards.
- **Sequence number:** identifies record order within a shard.
- **Retention:** controls how long records remain available for consumers and replay.
- **Enhanced fan-out:** provides dedicated read throughput for registered consumers.
- **Shard split/merge and scaling:** adjust stream capacity according to mode and workload.
- **Checkpoint:** records consumer progress so processing can resume.
- **Consumer lag:** indicates how far processing trails ingestion.

Exact throughput and scaling limits depend on stream mode, Region and current service quotas. Check AWS documentation rather than hardcoding assumptions.

## 3. Streaming architecture

```mermaid
flowchart LR
  SRC[Applications / devices] --> PROD[Kinesis producers]
  PROD --> STREAM[(Kinesis Data Streams)]
  STREAM --> C1[Consumer: fraud detection]
  STREAM --> C2[Consumer: analytics]
  STREAM --> C3[Consumer: operational metrics]
  STREAM --> FH[Amazon Data Firehose]
  FH --> S3[(S3 data lake)]
  C1 --> ALERT[Alert / action]
  C2 --> LAKE[(Curated analytics)]
```

Independent consumers can process the same retained records for different purposes. Each consumer must track progress and handle duplicate delivery or retries according to its client model.

## 4. Producer design

A producer should:
- Use stable, high-cardinality partition keys when workload ordering permits.
- Batch records to improve efficiency without violating latency needs.
- Retry throttling and transient errors with bounded backoff and jitter.
- Handle partial failures in batch operations.
- Monitor throttling, write latency and rejected records.
- Avoid sending secrets or unnecessary personal data into event payloads.

Partition-key selection is a data-model decision. A single customer or device that produces disproportionate traffic can create a hot shard.

## 5. Consumer models

### Shared-throughput consumers
Consumers read from shards using shared read throughput. Multiple consumers can compete for capacity.

### Enhanced fan-out
Registered consumers receive dedicated read throughput using a push-style subscription model, which can reduce contention for multiple independent consumers.

### Lambda event source mapping
Lambda can poll supported Kinesis stream sources and invoke functions with batches. Configure batch size, batching window, retry behavior, starting position, bisect-on-error and partial batch response behavior according to the event source mapping model.

### Consumer processing lifecycle

```mermaid
sequenceDiagram
  participant K as Kinesis shard
  participant C as Consumer
  participant DB as Consumer state store
  K->>C: Read records from sequence
  C->>C: Validate and process batch
  C->>DB: Apply idempotent effects
  DB-->>C: Commit successful result
  C->>DB: Persist checkpoint
  Note over C,DB: On failure, resume from last safe checkpoint
```

Checkpoint only after the corresponding effects are safely committed. If a consumer writes to a database and crashes before checkpointing, records may be processed again; use idempotency.

## 6. Amazon Data Firehose

Data Firehose is a managed service for delivering streaming data to supported destinations such as S3 and other integrated targets. It can buffer, transform and deliver records with less consumer infrastructure to manage.

Consider:
- Buffer size and interval, which trade latency for efficiency.
- Transformation and format conversion.
- Destination delivery failures and backup behavior.
- Compression, partitioning and dynamic partitioning where supported.
- Monitoring delivery freshness, errors and data format failures.

Firehose is a delivery service, not a general-purpose stream-processing engine with arbitrary stateful computation.

## 7. Real-time processing with Managed Service for Apache Flink

Managed Service for Apache Flink supports stateful stream processing for use cases such as windowed aggregations, enrichment, event-time computation and anomaly detection. Understand:
- Event time versus processing time.
- Windows and late events.
- State and checkpointing.
- Exactly-once processing guarantees within the engine's supported boundaries.
- External side-effect idempotency.
- Backpressure and recovery.

"Exactly once" within a stream processor does not automatically mean an external database, email or payment side effect occurs exactly once. End-to-end correctness needs transactional or idempotent integration.

## 8. Ordering, duplicates and replay

Ordering is generally constrained by partition/shard boundaries, not globally across an entire stream. If a business entity requires ordered processing, use a stable key for that entity and ensure consumer concurrency does not reorder effects.

```mermaid
flowchart TD
  REC[Stream record] --> VALID[Validate schema]
  VALID --> DEDUPE[Check event ID / idempotency]
  DEDUPE -->|Already processed| SKIP[Record duplicate and skip effect]
  DEDUPE -->|New| PROC[Apply business effect]
  PROC --> COMMIT[Persist result and checkpoint safely]
  VALID -->|Invalid| QUAR[Quarantine / error destination]
  PROC -->|Transient failure| RETRY[Bounded retry]
  RETRY --> PROC
```

Replay is useful for recovery and new consumers, but it can repeat external side effects. Use event IDs, consumer offsets/checkpoints, schema compatibility and replay-specific rate limits.

## 9. Security and operations
- Use IAM roles for producers and consumers.
- Encrypt streams and destinations with supported KMS configuration.
- Restrict network paths where VPC connectivity is supported.
- Protect schema and event payloads from sensitive-data leakage.
- Monitor incoming records/bytes, throttling, iterator age, consumer lag, read/write latency, delivery failures and processing errors.
- Set alarms on lag and freshness, not only service availability.
- Define retention and replay procedures.

## 10. Common mistakes
- Using one partition key for all records.
- Assuming global ordering across shards.
- Checkpointing before durable side effects.
- Assuming stream delivery removes duplicate-processing risk.
- Replaying records without protecting external side effects.
- Using Firehose when arbitrary stateful stream processing is required.
- Ignoring consumer lag and retention-window limits.
- Treating exactly-once engine processing as end-to-end exactly-once business behavior.

## 11. Interview questions and answers

### Q1. How is a stream different from a queue?
**Answer:** A stream retains ordered records for independent consumers and replay. A queue distributes work and typically removes a message after successful processing.

### Q2. What does a Kinesis partition key do?
**Answer:** It determines shard placement. Records with the same key are routed to the same shard, supporting per-key ordering but risking hot shards if key distribution is skewed.

### Q3. Does Kinesis provide global ordering?
**Answer:** No. Ordering is scoped to the shard/partition path. Global ordering requires a different design and usually reduces parallelism.

### Q4. What is consumer lag?
**Answer:** It measures how far a consumer is behind the stream. Growing lag can indicate insufficient processing capacity, downstream bottlenecks or consumer failures.

### Q5. What is enhanced fan-out?
**Answer:** It gives registered consumers dedicated read throughput rather than relying only on shared shard read capacity.

### Q6. What is Data Firehose used for?
**Answer:** Managed delivery of streaming data to supported destinations with buffering and optional transformation, reducing custom delivery infrastructure.

### Q7. Why are checkpoints important?
**Answer:** They record consumer progress. Checkpoint after effects are safely committed so a restart does not skip unprocessed records; duplicates remain possible and require idempotency.

### Q8. Does exactly-once stream processing guarantee one payment?
**Answer:** No. External side effects need idempotency or transaction coordination. Processor guarantees do not automatically cover unrelated external systems.

## 12. Practical exercises
1. Design a Kinesis stream for click events with partition-key distribution analysis.
2. Build two independent consumers with separate checkpoints.
3. Simulate consumer lag and calculate whether processing capacity can catch up before retention expires.
4. Design a replay procedure that cannot duplicate a financial side effect.
5. Compare Kinesis Data Streams, Firehose and SQS for three sample workloads.

## 13. Key takeaways
- Kinesis Data Streams retains partitioned records for independent consumers and replay.
- Partition-key distribution controls ordering scope and load distribution.
- Consumer checkpoints and idempotent side effects are essential.
- Firehose simplifies delivery; Flink supports stateful stream processing.
- Monitor lag, freshness, throttling and retention headroom.

## Further reading
- [Kinesis Data Streams Developer Guide](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)
- [Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html)
- [Managed Service for Apache Flink](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html)
- [Lambda with Kinesis](https://docs.aws.amazon.com/lambda/latest/dg/with-kinesis.html)
- [Amazon MSK](https://docs.aws.amazon.com/msk/latest/developerguide/what-is-msk.html)
