# 38. Designing Real-World Systems: Core Applications

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Interview problems become easier when recurring architecture patterns are recognized. The goal is not to memorize a single diagram but to understand the dominant workload, state model, hot paths and failure modes for each product.

**Chapter goal:** apply component-level design principles to common product systems and explain their critical scaling decisions.

## 2. Core concepts and internal workings

### URL shortener and Pastebin

Both map a short identifier to stored content. Key concerns include collision-resistant ID generation, read-heavy traffic, expiration, abuse, hot links, cache behavior and durable writes. Pastebin adds content size, syntax highlighting, privacy and retention.

### Notification and file services

Notification systems need preference, template, channel routing, retry, deduplication and provider quotas. File services need direct upload, multipart transfer, scanning, metadata, lifecycle and signed delivery. Both benefit from asynchronous processing.

### News feed and activity timeline

A feed combines a user's own content and followed accounts. Fan-out-on-write precomputes recipient timelines; fan-out-on-read assembles at request time. Hybrid approaches handle celebrity users and uneven follower counts. Ranking and freshness are separate from storage.

### Chat and messaging

Chat requires conversation membership, message ordering, durable history, online delivery, unread state, attachments and reconnect. Partition by conversation or another locality key, and distinguish durable message acceptance from ephemeral typing or presence.

### Autocomplete and analytics

Autocomplete uses prefix indexes, tries or search structures with popularity and personalization. Analytics pipelines ingest events, aggregate by time and dimension, and need late-data, retention and query-cost policies.

## 3. Architecture and execution model

For each product, identify the primary read/write path, authoritative state, derived views, fan-out pattern, hot-key risk, retention and failure semantics. Reuse known building blocks but adapt partition keys and consistency to the actual access pattern.

~~~mermaid
flowchart TD
  Product[Product use cases] --> Workload[Read / write / fan-out profile]
  Workload --> State[Authoritative state and lifecycle]
  State --> Pattern[Choose storage and processing pattern]
  Pattern --> Scale[Partitioning, caching and queues]
  Scale --> Failure[Failure, retries and recovery]
  Failure --> UX[User-visible guarantees]
~~~

Use the diagram to explain ownership and the control/data path. For a production design, add deployment boundaries, data classification, protocols, timeouts and recovery procedures where they affect the system's guarantees.

## 4. Worked system design example

For a news feed, store posts as authoritative content and maintain per-user timeline references as a derived view. Normal users can use fan-out-on-write to make reads fast. High-follower accounts may use fan-out-on-read or hybrid assembly to avoid enormous write amplification. Feed entries carry post IDs and ranking metadata; the read path hydrates current visibility and authorization before returning content.

~~~mermaid
flowchart TD
  Requirements[Product and quality requirements] --> Architecture[Architecture and ownership boundaries]
  Architecture --> State[Authoritative state and contracts]
  State --> Operations[Scaling, failure handling and operations]
  Operations --> Evidence[Metrics, tests and recovery evidence]
  Evidence --> Decisions[Revisit assumptions and decisions]
~~~

This is an iterative engineering loop. A production architecture should be validated through workload tests, failure exercises, security review and operational evidence—not only design-time reasoning.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Fan-out-on-write vs. fan-out-on-read | Write fan-out improves read latency but creates write amplification; read fan-out saves writes but increases request-time work. |
| Precomputed vs. on-demand results | Precomputation shifts cost to writes and storage; on-demand computation increases read latency and dependency load. |
| Durable vs. ephemeral state | Messages and posts require durability; typing and presence can be ephemeral with leases. |
| Global index vs. partitioned index | Global search simplifies discovery but may be expensive; partitioned indexes improve locality but require fan-out and merge. |

A sound decision is conditional. State the workload, business invariants, failure assumptions and operational capabilities under which the selected option is preferable.

## 6. Failure modes and common mistakes

- Using one storage model for unrelated access patterns.
- Ignoring celebrity or hot-key skew in feed and chat workloads.
- Confusing message accepted, delivered and read states.
- Failing to re-check visibility and authorization on derived feed results.
- Building analytics synchronously into user-facing write paths.

Review the design for partial completion, stale derived state, duplicate operations, overload, regional or dependency failure, security boundary bypass and recovery. Assign an owner to each operationally significant risk.

## 7. Interview questions and answers

### Q1. How do you handle celebrity users in a feed?

**Answer:** Use a hybrid fan-out strategy: precompute for ordinary users and merge high-follower content at read time or through specialized pipelines, avoiding massive write amplification.

### Q2. How do you guarantee chat message order?

**Answer:** Define the ordering scope, commonly per conversation, assign a server-side sequence or durable log order and ensure clients detect gaps and resynchronize. Global ordering across all conversations is usually unnecessary.

### Q3. Why separate notification delivery from notification creation?

**Answer:** Creation records intent and preferences; delivery is an external side effect with provider failures, retries, quotas and channel-specific status. Separating them allows durable retries and independent scaling.

## 8. Practical exercises

1. Design a news feed for users with highly skewed follower counts. Compare fan-out-on-write, read and hybrid approaches.
2. Design a chat service with durable history and ephemeral presence. Define conversation partition key, ordering, reconnect and unread-count strategy.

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
