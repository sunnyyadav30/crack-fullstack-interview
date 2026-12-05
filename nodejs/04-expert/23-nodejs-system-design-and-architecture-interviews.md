# Node.js System Design and Architecture Interviews

## Learning objectives

System design interviews evaluate how you translate ambiguous requirements into a coherent architecture, reason about scale and failure, and explain trade-offs. Node.js knowledge should inform the design: event-loop behavior, I/O concurrency, worker pools, streams, connection limits and operational lifecycle.

After this chapter, you should be able to:
- Structure a system design discussion from requirements to operations.
- Estimate capacity and identify the first constrained resource.
- Design API, data, cache, queue and worker boundaries.
- Explain reliability, security, observability and evolution.
- Present trade-offs and a staged implementation plan.

## 1. A repeatable interview framework

1. Clarify users, core use cases and out-of-scope features.
2. Define scale assumptions: users, RPS, peak ratio, data volume, payload sizes and geographic distribution.
3. Establish non-functional requirements: latency, availability, consistency, durability, security and cost.
4. Define APIs and key data entities.
5. Draw high-level components and ownership boundaries.
6. Deep dive into the most important bottlenecks and failure modes.
7. Explain deployment, observability, security and operational workflows.
8. Summarize trade-offs, risks and the first version you would ship.

State assumptions clearly. A design is not strong because it contains many technologies; it is strong because each component addresses a requirement.

## 2. Reference Node architecture

```mermaid
flowchart TD
  C[Clients] --> E[Edge / API Gateway]
  E --> A[Node API replicas]
  A --> R[Cache]
  A --> D[(Primary database)]
  A --> O[Outbox]
  O --> Q[Message broker]
  Q --> W[Node worker pool]
  W --> X[External integrations / object storage]
  A --> T[Logs, metrics and traces]
  W --> T
  D --> T
```

This is a starting pattern, not a mandatory stack. A modular monolith with one database may be the right initial architecture. Add caches, brokers and separate services when scale, ownership or isolation justifies the operational cost.

## 3. Estimate before selecting infrastructure

For a workload of 2,000 requests per second with 5ms average CPU per request:

```text
CPU-seconds per second = 2,000 × 0.005 = 10
At 65% target utilization: 10 / 0.65 ≈ 15.4 cores
```

This rough estimate excludes GC, TLS, logging, background jobs and request mix. Validate with load tests. Also estimate:
- In-flight concurrency using Little's Law.
- Database query rate and connection budget across replicas.
- Cache working-set size and hit ratio.
- Queue throughput and oldest-message age.
- Object storage bandwidth and worker CPU for file processing.

Do not scale API replicas without calculating the pressure they add to shared dependencies.

## 4. Example design: notification platform

Requirements:
- Send email, push and in-app notifications.
- Support user preferences and templates.
- Handle traffic spikes and provider outages.
- Track delivery state and allow safe retry.

Design:
- API validates request and persists notification intent.
- Transactional outbox ensures the intent and publish event commit together.
- Broker buffers delivery jobs.
- Workers consume by channel/provider with bounded concurrency.
- Provider adapters enforce timeouts, retry policy and rate limits.
- Notification status is stored with idempotency keys and provider message IDs.
- In-app notifications use a durable store; WebSocket or push delivery is an optimization for realtime updates.

Key trade-offs:
- Queue partitioning by user or notification ID affects ordering and hot partitions.
- Provider rate limits require per-provider throttling.
- At-least-once delivery means duplicate-safe processing.
- User preference changes need a defined point-in-time policy.
- Email delivery acceptance is not the same as inbox delivery.

## 5. Example design: large file-processing service

Requirements:
- Accept large files.
- Validate and store them.
- Run CPU-heavy transformations.
- Support progress and retry.
- Prevent memory exhaustion.

Design:
1. API authorizes upload and issues a short-lived upload target or streams data to object storage.
2. Metadata and processing job are persisted transactionally.
3. Worker fleet consumes jobs from a durable queue.
4. Workers stream input, enforce size/type limits and use bounded CPU worker capacity.
5. Output is written to object storage and status updated idempotently.
6. Client polls status or receives notifications.

Node considerations:
- Use streams and backpressure; avoid buffering multi-gigabyte payloads.
- Move CPU-heavy transformations to worker threads or dedicated worker processes.
- Bound concurrent downloads, uploads and transformations.
- Keep temporary files and partial outputs under lifecycle cleanup.
- Separate API scaling from worker scaling.

## 6. Example design: real-time collaboration

Requirements:
- Many concurrent clients.
- Low-latency updates.
- Reconnect and missed-event recovery.
- Multi-instance deployment.

Design:
- WebSocket gateways maintain client connections.
- Authentication occurs at handshake; every operation is authorized.
- Shared pub/sub distributes updates across gateway instances.
- Durable document state and event/version history support reconnect and conflict resolution.
- Clients send sequence/version information; server validates and applies updates.
- Slow consumers have bounded outbound queues and can be disconnected/resynchronized.

Trade-offs include state consistency, ordering, fan-out cost, hot documents and conflict resolution (for example, operational transformation or CRDTs). A persistent WebSocket alone does not provide durable delivery.

## 7. Node-specific bottlenecks to discuss

- Event-loop delay from synchronous CPU work.
- libuv thread-pool contention for filesystem/crypto/DNS-related operations.
- Worker queue saturation and serialization overhead.
- Buffer growth from missing stream backpressure.
- Database pool exhaustion across replicas.
- Cache stampedes and hot keys.
- Queue lag and poison messages.
- Memory growth from retained listeners, unbounded caches or external Buffer allocations.
- Shutdown behavior during rolling deployment.

For each bottleneck, identify the metric and mitigation rather than saying only "scale horizontally."

## 8. Architecture choices and trade-offs

**Modular monolith vs microservices:** a modular monolith simplifies transactions, deployment and local reasoning. Services can improve independent ownership and scaling but add network failures, distributed data consistency and operational overhead.

**Synchronous vs asynchronous processing:** synchronous APIs give immediate outcomes but couple latency and availability. Queues buffer work and improve resilience but introduce eventual consistency and status workflows.

**Cache vs source of truth:** caches reduce load but create invalidation and freshness complexity. Never bypass authorization with an incomplete cache key.

**Workers vs separate service:** workers reduce event-loop interference but share process lifecycle and host resources. Separate worker services provide independent scaling and failure isolation at deployment cost.

## 9. Interview questions and answers

### 1. Design a Node.js notification platform for millions of users.

Clarify channels, delivery latency, preference rules, throughput and durability. Persist notification intents, use an outbox and durable broker, partition work by a suitable key, and run channel-specific workers with provider rate limits. Use idempotency, retry/backoff and DLQ handling. Track queue age, provider acceptance, delivery outcomes and user-visible latency. Avoid claiming exactly-once delivery across external providers.

### 2. Design a file-processing service for large uploads and CPU-heavy transformations.

Use object storage for upload, persist metadata and job intent, then process through a durable queue. Stream data with limits and backpressure. Run CPU transforms in bounded worker processes/threads or dedicated workers. Make jobs idempotent, record progress and clean partial outputs. Scale API and worker fleets independently.

### 3. How would you diagnose rising queue age while API latency remains healthy?

The API is accepting work faster than consumers complete it. Inspect consumer throughput, concurrency, dependency latency, retry rate, partition hot spots and worker saturation. Apply admission control or producer throttling, add capacity only if dependencies can handle it, and investigate poison messages. API response time alone does not indicate workflow completion health.

### 4. When choose a modular monolith over microservices?

When domain boundaries are still evolving, the team is small, cross-domain transactions are common or independent scaling/ownership is not yet valuable. A modular monolith can preserve clear internal boundaries without network and deployment complexity. Split when there is measurable need for independent ownership, scaling, release cadence or fault isolation.

### 5. How do you design for graceful degradation?

Identify critical versus optional dependencies, define which stale/fallback data is safe, isolate optional work with bulkheads and timeouts, and shed low-priority traffic under overload. Keep correctness-sensitive operations on authoritative data. Expose degradation through metrics and client-visible status.

### 6. How do you explain trade-offs under interview time pressure?

State the requirement driving the choice, name one viable alternative, compare latency, consistency, complexity, cost and failure behavior, then explain what evidence would change the decision. Avoid presenting a technology list without a reason.

## 10. Practical exercises

1. Complete a design for a webhook delivery platform with retry schedules, endpoint rate limits, signatures, idempotency and DLQ.
2. Design a real-time collaboration service with WebSocket gateways, fan-out, ordering, reconnect and conflict resolution.
3. Capacity-plan a file-processing platform and calculate API, storage, worker and queue throughput.
4. For each design, identify one likely bottleneck and define metrics and load tests that would reveal it.
5. Present a 10-minute design review: requirements, APIs, data model, architecture, trade-offs, failure handling and evolution plan.

## Key takeaways

A strong system design is requirements-led and operationally complete. Use Node runtime knowledge to identify event-loop, worker, stream, memory and connection constraints. Explain data ownership, failure semantics, capacity and trade-offs, and start with the simplest architecture that meets the requirements.

## Further reading

- [Node.js Learn](https://nodejs.org/en/learn)
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [OpenTelemetry](https://opentelemetry.io/docs/)
