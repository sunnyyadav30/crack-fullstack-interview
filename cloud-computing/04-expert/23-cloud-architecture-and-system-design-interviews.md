# 23. Cloud Architecture Reviews and System Design Interviews

## Learning objectives
- Use a repeatable method to design and review cloud systems under ambiguous requirements.
- Translate product requirements into capacity, reliability, security and cost constraints.
- Communicate architecture choices with diagrams, failure analysis and explicit trade-offs.
- Practice senior-level system design questions with structured answers.

## 1. A repeatable system-design method

A good design is a reasoned response to constraints, not a collection of fashionable services.

1. **Clarify requirements:** users, use cases, read/write behavior, consistency, latency, availability, retention, compliance and geography.
2. **Quantify scale:** average and peak RPS, payload size, storage growth, concurrency, fan-out and traffic skew.
3. **Define interfaces and data model:** APIs, entities, ownership, access patterns and invariants.
4. **Draw high-level architecture:** clients, edge, compute, data, messaging and external dependencies.
5. **Trace critical paths:** one read, one write and one asynchronous workflow end to end.
6. **Analyze bottlenecks and failures:** saturation, hot keys, retries, queues, regional failures and dependency outages.
7. **Add security and operations:** identity, authorization, encryption, audit, telemetry, SLOs, deployment and recovery.
8. **Compare alternatives:** explain why the choice fits and what would trigger redesign.

Ask clarifying questions early. State assumptions when the interviewer cannot provide an answer.

## 2. Requirements and capacity estimation

Separate functional requirements from non-functional requirements (NFRs). Functional examples include creating a resource, searching records, processing events and notifying users. NFRs include p95/p99 latency, availability, durability, peak throughput, consistency, recovery, privacy, residency and cost.

### Estimation example

Assume 10 million daily active users, each making 20 API requests per day:

- Daily requests = 10,000,000 × 20 = 200 million.
- Average RPS = 200,000,000 / 86,400 ≈ 2,315.
- At a peak-to-average factor of 5, peak RPS ≈ 11,575.

This is an initial estimate. Add burst shape, endpoint distribution, cache hit ratio, payload size, background traffic and headroom. Validate with load tests.

## 3. Reference architecture and request path

~~~~mermaid
flowchart TB
  Client[Client] --> Edge[DNS CDN WAF]
  Edge --> LB[Load balancer or API gateway]
  LB --> App[Stateless application tier]
  App --> Cache[(Cache)]
  App --> DB[(Primary database)]
  App --> Q[Message queue]
  Q --> Worker[Background workers]
  Worker --> DB
  App --> Obs[Logs metrics traces]
  Worker --> Obs
  DB --> Backup[(Backup and recovery)]
~~~~

Explain the request path precisely. A write may authenticate the caller, validate authorization, enforce an idempotency key, commit a transaction, publish an event through an outbox, and return. If event publication happens after the database commit without an outbox or equivalent, a crash can leave committed data without its event.

## 4. Data and consistency decisions

Choose stores from access patterns and invariants:
- Relational database for transactions, constraints and joins.
- Key-value/document store for key-oriented access and flexible records.
- Search index for text retrieval and ranking; generally not the source of truth.
- Object storage for large immutable or semi-structured blobs.
- Cache for derived, expiring data.
- Stream/queue for asynchronous work and decoupling.

Distinguish consistency from availability and durability. State which operations require strong consistency, which tolerate eventual consistency, and how stale reads or duplicate events are handled.

For asynchronous processing, cover at-least-once delivery, idempotent consumers, bounded retries, dead-letter queues, ordering keys and replay. “Exactly once” must be scoped to the boundaries and transaction model that provide it.

## 5. Reliability, capacity and failure analysis

For each critical dependency ask: What fails? How is it detected? What does the caller observe? Is retry safe and bounded? Can the system shed load or degrade gracefully? What is the recovery process and data-loss window?

Use timeouts, bounded retries with jitter, circuit breakers, bulkheads, backpressure and rate limits. Avoid retry storms and unbounded queues. Define SLOs from user journeys, not infrastructure uptime alone.

A 99.9% monthly availability target permits roughly 0.1% of the measurement window as unavailability. The exact time allowance depends on the month and measurement window.

## 6. Security and operational design

- Authenticate identities and authorize every sensitive operation.
- Separate public, private and administrative interfaces.
- Apply least privilege and short-lived workload credentials.
- Protect secrets and keys; define rotation and recovery.
- Validate inputs, rate-limit abuse and protect against common application threats.
- Encrypt data in transit and at rest; classify sensitive fields.
- Emit audit events for security-relevant actions.
- Trace requests across services with correlation identifiers.
- Define deployment strategy, rollback, on-call ownership and runbooks.
- Include backup restore tests and disaster-recovery exercises.

Security and operations are design requirements, not a final checklist.

## 7. Architecture review checklist

| Area | Questions |
|---|---|
| Requirements | Are assumptions, peak load and user journeys explicit? |
| Scalability | What saturates first? How does the system scale and shed load? |
| Data | What is the source of truth? What consistency and retention are required? |
| Reliability | What are SLO, RTO, RPO and dependency failure behaviors? |
| Security | What are trust boundaries, identities and data classifications? |
| Operations | Who owns it? How is it deployed, monitored and recovered? |
| Cost | What are major cost drivers and unit economics? |
| Evolution | What is the simplest viable design and how can it change safely? |

Use architecture decision records (ADRs) for consequential choices: context, decision, alternatives, consequences, assumptions and revisit triggers.

## 8. Worked design: URL shortener

### Requirements
- Create a short code for a long URL.
- Redirect quickly and reliably.
- Support expiration, abuse prevention and basic analytics.
- Reads substantially outnumber writes.

### High-level design
- API validates URLs and authenticates management operations.
- Key generation creates a collision-resistant short code.
- Relational or key-value storage maps code to destination and metadata.
- Cache stores hot mappings with TTL/invalidation.
- Redirect service performs a fast lookup and returns an HTTP redirect.
- Event stream captures click analytics asynchronously.
- WAF/rate limits and abuse scanning protect the service.

### Trade-offs
- Random identifiers need collision detection; monotonic identifiers can reveal volume and require distributed allocation.
- Cache improves latency but stale entries require TTL or invalidation.
- Analytics should not block redirects; asynchronous delivery can be delayed or duplicated.
- Multi-region read caching is straightforward; globally consistent writes and uniqueness are harder.
- Define behavior for expired links, deleted targets, malicious destinations and hot keys.

## 9. Communicating in an interview

Narrate reasoning:
- “I will first clarify the consistency and latency requirements.”
- “At this traffic level, the read path is likely the dominant cost.”
- “This cache improves latency but introduces invalidation complexity.”
- “If a region fails, this is the data-loss and recovery behavior.”
- “I would start with this simpler architecture and evolve at a measurable threshold.”

Do not spend the whole interview listing provider product names. Explain responsibilities and interfaces, then map them to provider services.

## 10. Interview questions and answers

### Q1. What is your process for solving a cloud system-design interview?
**Answer:** Clarify functional requirements and constraints, quantify scale, define SLIs/SLOs, sketch components and data flows, identify state and consistency, design failure handling, cover security and observability, estimate cost, then explain trade-offs and evolution.

### Q2. Why should requirements be clarified before choosing services?
**Answer:** Requirements determine architecture. Without traffic, latency, durability, availability, compliance and budget constraints, service selection becomes product guessing rather than engineering.

### Q3. How do you estimate request throughput?
**Answer:** Convert daily or monthly volume to average requests per second, then apply peak-to-average ratio and request mix. For example, 8.64 million requests/day averages 100 requests/second; a peak factor of 5 implies roughly 500 requests/second before headroom.

### Q4. How do you estimate concurrency?
**Answer:** Use Little's Law: average in-flight requests approximately equal arrival rate multiplied by average time in system. Validate with latency distributions and load tests because averages hide tail behavior and burstiness.

### Q5. How do you choose between SQL and NoSQL for a system design?
**Answer:** Derive the choice from transaction boundaries, access patterns, relationships, consistency, schema evolution and scaling. Explain why the selected model supports the critical queries and what complexity it introduces.

### Q6. How do you design for high availability?
**Answer:** Identify failure domains and dependencies, remove single points of failure, distribute stateless capacity, select data replication/failover semantics, define recovery objectives and test failure scenarios. Do not equate multiple instances with end-to-end availability.

### Q7. How do you decide whether a cache is needed?
**Answer:** Identify repeated expensive reads or latency constraints, estimate hit ratio and staleness tolerance, then choose cache key, TTL, invalidation and failure behavior. A cache adds consistency and operational complexity and should solve a measured bottleneck.

### Q8. When should a system use a message queue?
**Answer:** Use a queue to decouple producers and consumers, absorb bursts and process work asynchronously. Define delivery semantics, ordering, retries, idempotency, DLQ handling and queue-age objectives.

### Q9. How would you prevent a queue from growing without bound?
**Answer:** Monitor arrival and completion rates, cap concurrency, apply backpressure or producer throttling, scale consumers within downstream limits and define load shedding or expiry for stale work. Queue depth and oldest-message age are key signals.

### Q10. How do you reason about consistency in a distributed architecture?
**Answer:** Identify which operations require read-after-write, ordering or atomicity. Choose a data model and replication approach that meets those guarantees, and document where eventual consistency is acceptable to users.

### Q11. How do you protect a public API?
**Answer:** Use strong authentication and authorization, TLS, input validation, rate limits, abuse detection, secure secrets, audit logging and least-privilege access to dependencies. Include data classification and privacy in logs and traces.

### Q12. What should be included in an architecture trade-off discussion?
**Answer:** State assumptions, compare at least two viable options, evaluate latency, throughput, reliability, security, complexity, cost and team capability, then explain why the chosen option fits and what evidence would cause reconsideration.

### Q13. How do you estimate storage capacity?
**Answer:** Multiply records or objects per time period by average size, retention and replication factor, then include indexes, metadata, compaction, growth and backup copies. Distinguish logical data from provisioned and billable capacity.

### Q14. How do you design a URL shortener at high level?
**Answer:** Use an API service, durable key-to-URL store, collision-safe ID generation, cache for hot mappings, asynchronous analytics and abuse controls. Define redirect latency, consistency after creation, expiry, custom aliases and availability requirements.

### Q15. What makes an architecture diagram useful in an interview?
**Answer:** It shows boundaries, request/data flows, trust zones, state ownership, dependencies and failure paths. Label synchronous versus asynchronous links and annotate assumptions instead of drawing only product boxes.

### Q16. How should an architecture evolve after launch?
**Answer:** Use production telemetry, SLOs, cost per unit and incident learning to identify bottlenecks. Prefer incremental reversible changes, validate with experiments and update operational ownership and documentation.

## 11. Practical exercises

1. Design a globally available image service. Cover upload authorization, object storage, metadata, processing queue, CDN, malware scanning, SLO and cost.
2. Design a notification platform with fan-out, preferences, rate limiting, retries, idempotency and delivery observability.
3. Calculate average/peak RPS, storage growth and rough bandwidth for a chosen system. State assumptions.
4. Review an architecture diagram and identify five single points of failure, trust-boundary gaps or unbounded resource risks.
5. Present a 10-minute design: requirements, estimates, diagram, critical path, failures, security, cost and evolution plan.

## 12. Key takeaways

- Requirements and estimates should drive architecture choices.
- Explain request paths, data ownership, consistency and failure behavior—not just boxes and arrows.
- Security, observability, recovery and unit economics belong in the initial design.
- The best interview answer is clear, defensible and explicit about assumptions and trade-offs.

## Further reading
- [Google SRE books](https://sre.google/books/)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [NIST publications](https://csrc.nist.gov/publications)
