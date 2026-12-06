# 29. Data Pipelines and Stream Processing

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Batch jobs are effective for bounded datasets but may not meet low-latency requirements. Stream processing continuously transforms events, often with stateful windows and external outputs, and must handle late, duplicate and out-of-order data.

**Chapter goal:** process continuous event streams with explicit time, state, ordering and delivery semantics.

## 2. Core concepts and internal workings

### Batch and streaming models

Batch processing operates on bounded datasets and can optimize throughput and reproducibility. Stream processing handles unbounded event sequences with bounded state and continuous output. Many architectures combine both for low latency and historical correction.

### Event time and processing time

Event time is when the event occurred at the source; processing time is when a processor handles it. Network delays make them differ. Watermarks estimate when a system has likely observed most events for a time interval, enabling windows to close while late data remains possible.

### Windowing and state

Tumbling windows are fixed and non-overlapping; sliding windows overlap; session windows group activity separated by inactivity. Stateful operators maintain aggregates or joins. State needs checkpointing, TTL, recovery and capacity planning.

### Delivery and processing guarantees

At-least-once may duplicate outputs; at-most-once may lose work; exactly-once processing is scoped to coordinated state and sink transactions. External side effects still need idempotency or transactional integration. Checkpointing and offset commits must align with output durability.

### Backpressure and late data

Backpressure slows upstream operators when downstream stages cannot keep up. Late events may update previous results, be sent to side outputs or be dropped according to business policy. Monitor consumer lag, watermark delay, checkpoint duration and state size.

## 3. Architecture and execution model

Specify event schema, event-time field, partition key, window semantics, allowed lateness, state retention, checkpoint interval, sink idempotency and replay policy. A stream topology is a distributed stateful application: plan for state migration, backpressure, skewed keys and recovery, not only the happy-path transformation.

~~~mermaid
flowchart LR
  Producers[Event producers] --> Broker[Partitioned event log]
  Broker --> Source[Stream source and offsets]
  Source --> Parse[Validate and enrich]
  Parse --> Window[Window / keyed state]
  Window --> Checkpoint[Checkpoint state and offsets]
  Checkpoint --> Sink[(Idempotent or transactional sink)]
  Window --> Late[Late-event side output]
  Sink --> Consumers[Dashboards / alerts / data products]
~~~

Use the diagram to explain ownership and the control/data path. For a production design, add deployment boundaries, data classification, protocols, timeouts and recovery procedures where they affect the system's guarantees.

## 4. Worked system design example

A ride analytics pipeline computes completed trips per city in five-minute event-time windows. Events are partitioned by city or trip key, with a watermark and allowed-lateness policy. Checkpoints persist operator state and source offsets. Late events update correction outputs or a reconciliation table; downstream billing does not consume approximate analytics aggregates as authoritative charges.

~~~mermaid
sequenceDiagram
  participant Broker
  participant Processor
  participant State as Checkpointed State
  participant Sink
  Broker->>Processor: Events with event timestamps
  Processor->>Processor: Assign windows and advance watermark
  Processor->>State: Update keyed aggregate
  Processor->>Sink: Emit window result
  Sink-->>Processor: Durable / idempotent write
  Processor->>State: Checkpoint offsets and operator state
  Note over Processor,Sink: Late events follow explicit correction policy
~~~

This is an iterative engineering loop. A production architecture should be validated through workload tests, failure exercises, security review and operational evidence—not only design-time reasoning.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Batch vs. streaming | Batch is simpler and reproducible for bounded work; streaming reduces latency but introduces continuous operations and state recovery. |
| Event time vs. processing time | Event time reflects business occurrence but requires watermarks and late-data handling; processing time is simpler but can misclassify delayed events. |
| Exactly-once vs. at-least-once | Exactly-once requires coordinated state and sink semantics; at-least-once is often simpler when outputs are idempotent. |
| Large windows vs. state cost | Long windows capture broader patterns but increase state, recovery time and storage. |

A sound decision is conditional. State the workload, business invariants, failure assumptions and operational capabilities under which the selected option is preferable.

## 6. Failure modes and common mistakes

- Using processing time for a business metric that depends on occurrence time.
- Assuming a checkpoint makes arbitrary external side effects exactly once.
- Ignoring key skew and state growth.
- Dropping late events without understanding business impact.
- Scaling consumers without measuring sink throughput and backpressure.

Review the design for partial completion, stale derived state, duplicate operations, overload, regional or dependency failure, security boundary bypass and recovery. Assign an owner to each operationally significant risk.

## 7. Interview questions and answers

### Q1. What is a watermark?

**Answer:** A watermark is an estimate of event-time progress indicating that events earlier than a timestamp are unlikely to arrive, allowing windowed computations to emit results while still defining late-event handling.

### Q2. What is the difference between tumbling and sliding windows?

**Answer:** Tumbling windows are fixed, contiguous and non-overlapping. Sliding windows overlap and produce results at a configured interval.

### Q3. Why is exactly-once processing difficult?

**Answer:** Source offsets, operator state and sink effects must be coordinated. A checkpoint alone cannot prevent duplicate external side effects unless the sink participates transactionally or is idempotent.

## 8. Practical exercises

1. Design a streaming pipeline for click events that computes five-minute active users. Define event time, key, window, watermark and late-event behavior.
2. A stream processor restarts after writing output but before committing its source offset. Explain how duplicate output is avoided.

For each exercise, produce a concise design brief, architecture diagram, critical data flow, decision record and failure/recovery analysis. State what you would measure after launch to validate the design.

## 9. Key takeaways

- Begin with product outcomes, invariants and workload assumptions.
- Make authoritative state and ownership boundaries explicit.
- Understand the internal mechanism and operational failure modes of each pattern.
- Evaluate architecture through measurable reliability, latency, security and cost outcomes.
- Prefer incremental, reversible decisions when uncertainty is high.
- Treat production validation and operational ownership as part of the design.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design for the workload. Make trade-offs explicit. Lead through evidence.**
