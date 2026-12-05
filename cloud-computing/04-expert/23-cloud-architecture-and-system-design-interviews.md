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

**Q1. What is your first step in a system-design interview?**  
Clarify users, core use cases and NFRs. State assumptions and estimate scale before choosing components.

**Q2. How do you estimate peak capacity?**  
Estimate average workload from daily volume and time window, apply a justified peak factor, then account for endpoint mix, payload, concurrency, cache behavior, fan-out and headroom. Validate with load tests.

**Q3. How do you choose between SQL and NoSQL?**  
Start with access patterns, transaction boundaries, consistency, query needs, scale and operational constraints. Neither category is universally better.

**Q4. How do you make event-driven processing reliable?**  
Use durable messaging, idempotent consumers, bounded retries, dead-letter handling, observability and an outbox/inbox or equivalent pattern when coordinating database state with events.

**Q5. How do you handle a dependency outage?**  
Set timeouts, bounded retries with jitter and circuit breakers; isolate resources, apply backpressure and degrade gracefully. Define user-visible behavior and recovery.

**Q6. How do you defend an architecture choice?**  
Tie it to explicit requirements, compare alternatives, quantify key trade-offs and state what evidence would justify changing it.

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
