# 11. Cloud Databases, Data Processing and Messaging

## Learning objectives

By the end of this chapter, you should be able to:

- Choose managed data and messaging services while accounting for consistency, durability, throughput and operational responsibilities.
- Explain the core components and how they interact.
- Apply the concepts to a realistic application architecture.
- Identify failure modes, security concerns and operational trade-offs.

## 1. Core concepts

Managed relational databases provide SQL and transactional semantics while the provider handles some infrastructure tasks. NoSQL systems optimize particular access patterns. Warehouses/lakes support analytical workloads. Queues and event streams decouple producers and consumers.

Managed does not mean responsibility-free: schema design, indexes, access control, backups, restore tests, connection limits and data lifecycle remain important. Queues commonly provide at-least-once delivery, so consumers should be idempotent. Event streams retain ordered partitions or logs according to service semantics.

## 2. Architecture and practical application

```mermaid
flowchart LR
  API[API service] --> DB[(Transactional DB)]
  API --> Q[Queue / Event stream]
  Q --> W[Workers]
  W --> D[(Analytics store)]
```

## 3. Design considerations and trade-offs

Relational databases favor rich transactions and joins; NoSQL requires access-pattern-led modeling. Queues smooth bursts but add eventual processing and duplicate delivery. Streams support replay and multiple consumers but require partition/key planning.

A useful engineering decision should make its assumptions explicit: workload shape, latency target, availability objective, data sensitivity, operating capability and budget. Revisit the decision when those assumptions change.

## 4. Best practices

- Start from workload and business requirements rather than selecting a service by popularity.
- Prefer automation and repeatable configuration over manual console-only changes.
- Apply least privilege and encrypt data in transit and at rest where appropriate.
- Define health signals, ownership, backup/recovery and cost visibility before production.
- Test failure and recovery paths; a documented design is not proof that recovery works.

## 5. Interview questions

1. **When choose relational vs NoSQL?** Explain the underlying concept, the decision criteria and one production example.
2. **What are the main trade-offs?** Discuss performance, cost, reliability, security and operational complexity rather than giving a one-sided answer.
3. **How would you design this for production?** State assumptions, identify dependencies and failure domains, then explain monitoring and recovery.

## 6. Practical exercises

1. Design order processing with a transactional database, outbox/event publication, queue consumers and analytics sink. Explain duplicate and poison-message handling.
2. Draw the architecture and mark trust boundaries, dependencies and likely failure points.
3. Write down two alternatives and explain why your selected design is appropriate for the stated workload.

## 7. Key takeaways

- Choose managed data and messaging services while accounting for consistency, durability, throughput and operational responsibilities.
- The correct design depends on workload characteristics and explicit service objectives.
- Reliability, security, operations and cost must be considered together.

## Further reading

- PostgreSQL documentation; CNCF Cloud Native Glossary; transactional outbox pattern references
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
