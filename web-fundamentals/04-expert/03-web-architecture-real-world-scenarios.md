# Chapter 14 — Web Architecture: Real-World Scenarios

> **Level:** Expert  
> **Track:** Web Fundamentals  
> **Goal:** Apply web, networking, distributed-systems, and reliability knowledge to realistic production architecture and incident scenarios.

## Learning objectives

By the end of this chapter, you should be able to:

- Design a high-level architecture for a global web application.
- Reason about request paths, data ownership, capacity, caching, and failure domains.
- Diagnose latency, elevated errors, traffic spikes, DNS failures, and dependency outages.
- Design resilient checkout, search, media delivery, and notification workflows.
- Choose between synchronous and asynchronous processing.
- Define safe retry, timeout, idempotency, and recovery strategies.
- Plan canary deployments, rollback, disaster recovery, and incident response.
- Communicate architecture trade-offs clearly in system-design and production interviews.

## 1. How to approach a real-world architecture problem

Avoid starting with a list of technologies. Start with the problem and constraints.

A practical sequence:

1. Clarify functional requirements and critical user journeys.
2. Clarify non-functional requirements: latency, availability, durability, consistency, security, compliance, and cost.
3. Estimate traffic, data volume, concurrency, and growth.
4. Identify domain boundaries and authoritative data owners.
5. Draw the request path and data flow.
6. Identify bottlenecks and failure domains.
7. Define caching, scaling, and resilience mechanisms.
8. Add observability, deployment, and recovery strategy.
9. State trade-offs and assumptions explicitly.

### 1.1 Requirements template

| Area | Questions |
|---|---|
| Users | Who uses the system? Which regions and devices? |
| Workload | Read/write ratio, peak traffic, burst patterns, payload sizes? |
| Latency | Which actions have strict response-time requirements? |
| Availability | What is the target for critical journeys? |
| Consistency | Which operations require immediate correctness? |
| Durability | Which data must never be lost after acknowledgement? |
| Security | Authentication, authorization, privacy, abuse prevention? |
| Operations | Deployment frequency, recovery objectives, team ownership? |
| Cost | Infrastructure, data transfer, storage, and operational constraints? |

## 2. Scenario: Design a global high-traffic website

### Requirements

- Users worldwide browse public pages and static assets.
- Most traffic is read-heavy.
- Content updates are less frequent than reads.
- Pages should load quickly on mobile networks.
- The origin should survive traffic spikes and regional failures.

### High-level architecture

```mermaid
flowchart TB
    U[Global users] --> DNS[Global DNS / Anycast]
    DNS --> EDGE[CDN edge]
    EDGE --> WAF[WAF / bot protection]
    WAF --> LB[Regional load balancer]
    LB --> WEB[Stateless web/API instances]
    WEB --> CACHE[(Distributed cache)]
    WEB --> DB[(Primary data store)]
    DB --> REPLICA[(Read replicas)]
    CMS[Content management] --> DB
    CMS --> PURGE[Cache invalidation]
    PURGE --> EDGE
```

### Design decisions

**Traffic steering**
- Use DNS-based global traffic management or anycast edge routing.
- Route to healthy regions with available capacity.
- Understand DNS caching and existing connections; traffic shifts are not instantaneous.

**Static assets**
- Store versioned assets in object storage and distribute them through a CDN.
- Use long-lived immutable caching for content-hashed filenames.
- Keep HTML freshness shorter or revalidate it so content changes propagate.

**Dynamic pages**
- Cache public, non-personalized responses where safe.
- Use explicit cache keys and Vary dimensions.
- Avoid shared caching of user-specific content.

**Origin protection**
- Apply request limits, bot controls, bounded concurrency, and origin shielding.
- Prevent cache stampedes and uncontrolled cache bypass.
- Maintain enough origin capacity for cache misses and uncached routes.

**Regional resilience**
- Deploy critical services across multiple availability zones.
- Define what happens if a region is lost.
- Replicate data according to freshness and recovery requirements.
- Test regional failover, not merely the traffic-routing configuration.

### Trade-offs

A globally cached site can deliver excellent read latency, but content invalidation and personalization are difficult. Active-active regions improve locality and resilience but require explicit data ownership and conflict handling.

## 3. Scenario: Design an e-commerce checkout system

### Requirements

- Users add items to a cart.
- Inventory must not be oversold.
- Payment is processed by an external provider.
- Orders must be durable.
- Email and analytics can be asynchronous.
- A user must be able to safely retry after an uncertain response.

### Architecture

```mermaid
flowchart TB
    C[Client] --> API[API gateway]
    API --> CART[Cart service]
    API --> ORDER[Order service]
    ORDER --> INV[Inventory reservation]
    ORDER --> PAY[Payment adapter]
    ORDER --> DB[(Order database)]
    ORDER --> OUT[(Transactional outbox)]
    OUT --> MQ[Event broker]
    MQ --> MAIL[Notification worker]
    MQ --> ANA[Analytics consumer]
    PAY --> EXT[Payment provider]
```

### Critical design decisions

**Inventory reservation**
- Use an atomic conditional update, transaction, or reservation model.
- Represent reservation expiry and release explicitly.
- Do not rely on a cached stock count for final checkout authorization.
- Consider contention for popular products.

**Payment idempotency**
- Generate a stable idempotency key for one logical payment attempt.
- Reuse it when the client retries that same attempt.
- Persist the association between the key, order, and provider result.
- Reconcile uncertain outcomes with the provider rather than blindly charging again.

**Order durability**
- Commit the order state and outbox event in one database transaction.
- Publish events asynchronously.
- Make consumers idempotent.

**User-facing response**
- Distinguish accepted/pending from completed.
- If payment outcome is uncertain, return a status that the client can poll or query.
- Do not report success before the business contract says the order is confirmed.

### Failure analysis

| Failure | Safe behaviour |
|---|---|
| Client times out after payment succeeds | Query status using idempotency key; do not create a second charge |
| Inventory reserved, payment declined | Release or expire reservation through a compensating workflow |
| Payment succeeds, order update delayed | Reconcile provider state and complete order transition idempotently |
| Email provider unavailable | Keep order valid; retry notification asynchronously |
| Event publisher crashes | Outbox record remains available for later publication |
| Consumer receives duplicate event | Deduplicate by stable event/operation ID |

### Trade-off

Checkout prioritizes correctness over raw throughput. Inventory and payment operations need stronger guarantees than view counts or recommendation events.

## 4. Scenario: Design a large-scale search experience

### Requirements

- Users search a large catalog.
- Queries should return quickly.
- Index updates may lag behind source-of-truth writes.
- Search traffic can spike unpredictably.

### Architecture

```mermaid
flowchart LR
    U[Client] --> API[Search API]
    API --> CACHE[(Query cache)]
    CACHE -->|Miss| SEARCH[Search cluster]
    SOURCE[(Primary catalog DB)] --> CDC[Change stream / outbox]
    CDC --> PIPE[Indexer]
    PIPE --> SEARCH
    SEARCH --> API
    API --> U
```

### Design decisions

- Keep the transactional database as the source of truth.
- Build a separate search index optimized for retrieval and ranking.
- Update the index asynchronously using an outbox, change data capture, or event stream.
- Make index updates idempotent and version-aware.
- Cache popular queries carefully; include filters, locale, permissions, and personalization dimensions in the cache key where relevant.
- Use pagination strategies appropriate for the search engine; deep offset pagination can become expensive.
- Protect the search cluster with concurrency limits, query timeouts, and load shedding.

### Consistency contract

A newly created product may not appear in search immediately. If the product owner needs read-your-writes behaviour, the application can show the newly created record directly or provide a targeted read path until indexing catches up.

Do not imply that search index freshness is identical to transactional database consistency.

## 5. Scenario: Design video or image delivery

### Requirements

- Large media files are served globally.
- Users have different device and network capabilities.
- Media is expensive to transfer.
- Content may be public or private.

### Architecture

```mermaid
flowchart TB
    UP[Uploader] --> API[Upload API]
    API --> OBJ[(Object storage)]
    OBJ --> JOB[Transcoding / image processing]
    JOB --> VAR[Media variants]
    VAR --> CDN[CDN]
    USER[Viewer] --> CDN
    CDN -->|Cache miss| OBJ
    AUTH[Authorization service] --> CDN
```

### Design decisions

- Upload directly to object storage through controlled, short-lived upload credentials where appropriate.
- Process media asynchronously into multiple resolutions and formats.
- Use adaptive bitrate streaming for video when needed.
- Use range requests for resumable downloads or media seeking.
- Set correct content type and cache policy.
- Use immutable media URLs for versioned public content.
- Protect private media with signed URLs/cookies or an authorization-aware delivery mechanism.
- Avoid leaking private object-store URLs or long-lived access credentials.

### Reliability concerns

- Processing jobs can be retried and must be idempotent.
- A failed transcode should not corrupt the original upload.
- CDN invalidation and variant versioning must be deliberate.
- Storage and egress cost can dominate compute cost.

## 6. Scenario: Traffic spike or flash crowd

A product launch, ticket sale, breaking-news event, or marketing campaign can cause traffic to increase dramatically in a short time.

### Failure chain

```mermaid
flowchart TD
    SPIKE[Traffic spike] --> EDGE[Cache misses increase]
    EDGE --> ORIGIN[Origin request rate rises]
    ORIGIN --> DB[Database saturates]
    DB --> LAT[Latency and errors rise]
    LAT --> RETRY[Client and proxy retries]
    RETRY --> MORE[Load increases further]
    MORE --> DB
```

### Response strategy

1. Confirm whether traffic is legitimate, abusive, or a mixture.
2. Check edge cache hit ratio and origin request rate.
3. Protect expensive endpoints with rate limits and admission control.
4. Serve stale but safe content where policy permits.
5. Bound database concurrency and queue depth.
6. Shed low-priority work such as recommendations or analytics.
7. Disable expensive optional features using controlled feature flags.
8. Avoid unbounded retries and synchronized cache refreshes.
9. Scale only where downstream capacity permits.
10. Communicate degraded functionality clearly.

### Capacity planning

Estimate peak request rate, average and tail service time, concurrency, payload size, cache hit ratio, and downstream limits. Load test realistic request mixes, not only one cheap endpoint.

Autoscaling is not instantaneous. Maintain baseline headroom for startup delay and sudden bursts.

## 7. Scenario: DNS failure or incorrect DNS configuration

### Symptoms

- Some users cannot resolve a hostname.
- Different regions receive different answers.
- A migration sends traffic to an old or incorrect endpoint.
- A service appears down even though origin instances are healthy.

### Diagnostic path

1. Query multiple recursive resolvers.
2. Inspect authoritative records and TTLs.
3. Check A, AAAA, CNAME, and relevant alias records.
4. Compare answers across geographic locations.
5. Check DNSSEC validation where enabled.
6. Verify the endpoint, certificate, and virtual-host configuration behind the answer.
7. Consider stale resolver caches and existing client connections.

### Recovery principles

- Correct the authoritative record.
- Understand that cached answers remain until expiry or cache eviction.
- Keep old endpoints healthy during planned migrations when possible.
- Use a staged cutover and monitor both old and new destinations.
- Avoid assuming that lowering TTL immediately before a change guarantees fast global convergence.

DNS health checks and traffic steering are useful, but they are not a substitute for application health and capacity checks.

## 8. Scenario: Database outage or severe degradation

### Symptoms

- API latency rises.
- Connection pools become exhausted.
- Queries time out.
- Application instances accumulate in-flight requests.
- Retries amplify database load.

### Immediate response

- Determine whether the database is unavailable, saturated, or partially degraded.
- Stop non-critical query traffic and expensive background jobs.
- Enforce connection and concurrency limits.
- Fail fast for operations that cannot proceed safely.
- Preserve capacity for critical reads or writes where possible.
- Avoid automatic failover until replica health and data consistency are understood.
- Communicate degraded behaviour to clients.

### Recovery

- Validate database health and replication state.
- Restore application traffic gradually.
- Check for retry backlog and queued work.
- Reconcile operations with uncertain completion.
- Monitor connection pool recovery and query latency.
- Review why application-side backpressure did not contain the failure.

A database failover is a data correctness event as well as an availability event. Confirm replication position, write ownership, and split-brain protections.

## 9. Scenario: Downstream service outage and cascading failure

Suppose the product page synchronously calls recommendation, pricing, inventory, and review services. One slow dependency can hold request resources while the others remain healthy.

### Better design

- Set an end-to-end deadline.
- Allocate smaller time budgets to downstream calls.
- Use concurrency limits and circuit breakers.
- Make non-critical calls asynchronous or optional.
- Return partial content when safe.
- Cache stable data with explicit freshness.
- Isolate resource pools for critical operations.
- Avoid retrying every failed call at every layer.

### Dependency classification

| Dependency | User impact | Possible policy |
|---|---|---|
| Authentication | Critical | Fail closed for protected operations |
| Price calculation | Critical for checkout | Require authoritative result |
| Recommendations | Optional | Omit or use cached result |
| Reviews | Usually non-critical | Serve cached or partial result |
| Analytics | Non-critical | Queue asynchronously |

Graceful degradation must preserve business correctness. Never substitute stale inventory or payment state if doing so can cause overselling or duplicate charges.

## 10. Scenario: Slow website despite healthy servers

A server dashboard can look healthy while users experience a slow page.

Possible causes:
- Slow DNS or connection setup.
- Poor CDN cache hit ratio.
- Large JavaScript bundles.
- Render-blocking resources.
- Main-thread long tasks.
- Oversized images or fonts.
- Third-party scripts.
- Mobile network latency.
- Client-side layout and rendering work.

### Investigation workflow

1. Segment RUM by geography, device, browser, and release.
2. Identify the affected user journey and Core Web Vital.
3. Inspect the browser waterfall and critical rendering path.
4. Identify LCP resource discovery and TTFB.
5. Inspect INP interactions and long tasks.
6. Check CLS sources.
7. Correlate frontend timings with edge and backend traces.
8. Test the suspected fix under representative network/device conditions.
9. Validate with field data after release.

Do not conclude that the backend is fast solely because its average handler duration is low. Network, queues, rendering, and third-party dependencies also contribute.

## 11. Scenario: Safe deployment and rollback

### Problem

A new version introduces a database query regression or incompatible response format.

### Deployment strategy

- Build and test immutable artifacts.
- Use backward-compatible schema changes.
- Deploy to a small canary.
- Compare error rate, latency percentiles, saturation, and business metrics.
- Increase traffic gradually.
- Stop rollout automatically or manually when guardrails fail.
- Keep a tested rollback path.
- Ensure rollback does not depend on reversing destructive data migrations.

### Feature flags

Feature flags separate deployment from release. They can disable a problematic feature quickly, but stale flags create complexity and must have owners and removal dates.

### Rollback is not always enough

If a new version wrote data in a format the old version cannot read, code rollback may worsen the incident. Use expand-and-contract migrations and compatibility tests.

## 12. Scenario: Multi-region disaster recovery

### Requirements

- Users should continue using critical functions after a regional outage.
- Data loss must remain within an agreed RPO.
- Service should recover within an agreed RTO.

### Design checklist

**Compute**
- Capacity available in surviving regions.
- Deployment artifacts and configuration replicated.
- Secrets and certificates accessible.

**Data**
- Replication mode and lag monitored.
- Write ownership and promotion procedure explicit.
- Split-brain prevention in place.
- Recovery and reconciliation tested.

**Traffic**
- Health-based global routing.
- DNS TTL and client caching understood.
- Failback procedure defined.

**Operations**
- Runbooks and decision authority documented.
- Dependencies and third-party providers included.
- Regular game days validate assumptions.

A region is not recoverable merely because a load balancer can send traffic to another region. The data and dependencies must be ready.

## 13. Scenario: Security incident at the web edge

### Example symptoms

- Sudden request volume from unusual sources.
- Cache hit ratio collapses.
- High rate of expensive query parameters.
- Unexpected origin traffic.
- Suspicious authentication failures or bot activity.

### Response

1. Preserve evidence and establish incident ownership.
2. Determine whether traffic is abusive, misconfigured, or legitimate.
3. Apply targeted rate limits and bot controls.
4. Protect expensive origin routes.
5. Verify WAF and gateway policy changes.
6. Avoid broad blocks that harm legitimate users.
7. Rotate credentials or keys only when compromise is suspected and with a safe rollout plan.
8. Review logs, traces, and access patterns with sensitive data redacted.
9. Document impact and improve controls after containment.

Security controls should be layered. A WAF does not replace authentication, authorization, input validation, or secure application code.

## 14. Incident management framework

### 14.1 Severity and roles

Define severity based on customer impact, affected critical journeys, data integrity, security, and duration.

Common roles:
- **Incident commander:** coordinates response and priorities.
- **Operations lead:** executes technical mitigation.
- **Communications lead:** provides internal and customer updates.
- **Subject matter experts:** investigate specific systems.

Small teams may combine roles, but responsibilities should remain explicit.

### 14.2 Incident timeline

Record:
- First observed symptom.
- Detection and alert time.
- Customer impact start and end.
- Mitigation actions.
- Recovery confirmation.
- Follow-up actions.

### 14.3 Blameless post-incident review

A useful review asks:
- What happened?
- What was the customer impact?
- Why did detection or mitigation take the time it did?
- Which technical and organizational conditions contributed?
- Which controls worked?
- What changes will reduce recurrence or impact?

Actions should have an owner, priority, and completion date.

## 15. Architecture decision records and trade-off communication

An Architecture Decision Record (ADR) captures a significant decision and why it was made.

Suggested structure:

```markdown
# ADR: [Decision title]

## Status
Proposed | Accepted | Superseded

## Context
What problem and constraints require a decision?

## Decision
What option was selected?

## Alternatives
What other options were considered?

## Consequences
Benefits, costs, risks, and follow-up work.

## Validation
How will the decision be tested or measured?
```

In interviews, explain:
1. Requirements and assumptions.
2. Proposed design.
3. Data flow and failure handling.
4. Bottlenecks and scaling plan.
5. Security and observability.
6. Alternatives and trade-offs.

A good design is not the one with the most technologies. It is the simplest design that satisfies the stated requirements with clear operational guarantees.

## 16. Best practices

1. Start from user journeys and measurable requirements.
2. Separate critical business operations from optional features.
3. Define data ownership and consistency per workflow.
4. Protect dependencies with deadlines, bounded concurrency, and backpressure.
5. Use idempotency and reconciliation for uncertain external operations.
6. Cache only when freshness, privacy, and invalidation are understood.
7. Test realistic traffic mixes and failure scenarios.
8. Deploy gradually with compatibility and rollback plans.
9. Monitor user outcomes as well as infrastructure metrics.
10. Practice disaster recovery and incident response.
11. Make degraded behaviour explicit and safe.
12. Record major architecture decisions and revisit them when assumptions change.

## 17. Common mistakes

- Selecting technologies before clarifying requirements.
- Designing for theoretical peak traffic without measuring workload.
- Treating every feature as equally critical.
- Assuming CDN or DNS failover guarantees application availability.
- Retrying payments or writes without idempotency.
- Relying on cache for authoritative inventory or financial state.
- Failing to account for database and downstream capacity during autoscaling.
- Treating health checks as a complete reliability strategy.
- Deploying incompatible application and schema versions together.
- Assuming a multi-region topology automatically provides disaster recovery.
- Alerting only on CPU or memory rather than user impact.
- Making broad security blocks without assessing legitimate traffic.
- Writing postmortems that assign blame rather than improve system conditions.

## 18. Interview questions and answers

### Foundational questions
**1. How do you approach a system-design problem?**  
Clarify requirements and constraints, estimate scale, identify core entities and flows, draw a high-level design, then analyze bottlenecks, failures, security, and trade-offs.

**2. What is a CDN useful for?**  
Serving cacheable content closer to users, reducing origin load and often improving latency.

**3. Why use a load balancer?**  
To distribute traffic across healthy instances and support scaling and availability.

**4. What is a single point of failure?**  
A component whose failure can cause the system or a critical function to fail because no effective redundancy or fallback exists.

**5. What is graceful degradation?**  
Preserving critical functionality while optional features are disabled or served from safe fallbacks.

**6. What is an SLO?**  
A target for a measurable service-level indicator over a defined time window.

**7. What is an RTO?**  
The target maximum time to restore service after a disruption.

**8. What is an RPO?**  
The target maximum data loss measured in time.

### Applied understanding questions
**9. How would you protect a website during a traffic spike?**  
Use CDN caching, origin shielding, rate limits, bounded concurrency, load shedding, queue limits, and capacity headroom; prioritize critical user journeys.

**10. Why is cache invalidation difficult?**  
Multiple cache layers and variants may hold copies, and invalidation must identify all affected keys while balancing freshness and load.

**11. How would you prevent overselling inventory?**  
Use an authoritative atomic reservation or conditional update, handle expiry and release, and avoid relying on stale cache values for final allocation.

**12. How would you prevent duplicate payment charges?**  
Use stable idempotency keys, persist operation state, query provider outcomes after uncertain failures, and reconcile rather than blindly retry.

**13. Why use an asynchronous notification workflow?**  
Email or push delivery does not need to block order completion and can be retried independently.

**14. What is origin shielding?**  
An additional cache layer or controlled intermediary that consolidates cache misses and reduces duplicate requests to the origin.

**15. How do you investigate a DNS incident?**  
Compare authoritative and recursive answers, inspect records and TTLs, validate DNSSEC if used, and check the destination service and certificate behind the returned address.

**16. What is a cache stampede and how can it be mitigated?**  
Concurrent misses for one key overwhelm the origin; use request coalescing, stale serving, expiration jitter, and refresh concurrency limits.

**17. How do you safely roll out a schema change?**  
Use expand-and-contract: add compatible schema, deploy code that supports both forms, migrate data, switch reads/writes, and remove old fields after old versions are gone.

**18. What is a canary deployment?**  
Releasing a change to a small portion of traffic and progressively expanding after health and business metrics remain acceptable.

**19. How do you choose which feature to degrade first?**  
Rank features by user and business criticality, safety, dependencies, and ability to recover; preserve correctness for core transactions.

**20. Why is autoscaling not a complete solution to overload?**  
Scaling takes time and can amplify load on shared dependencies such as databases, caches, or third-party services.

### Protocol and internals questions
**21. Design a global content website. What are the key components?**  
Global traffic steering, CDN, WAF, regional load balancing, stateless application instances, cache, authoritative data store, and controlled content invalidation with regional recovery.

**22. Design an e-commerce checkout that tolerates client retries.**  
Use durable order state, inventory reservation, payment idempotency keys, transactional outbox, idempotent consumers, and a queryable status for uncertain outcomes.

**23. How would you respond to a database outage?**  
Contain traffic, bound connections and queues, shed non-critical work, avoid retry storms, verify failover consistency, recover gradually, and reconcile uncertain operations.

**24. How do you identify whether a slow page is a frontend or backend problem?**  
Combine RUM, browser waterfalls, Core Web Vitals, edge timing, distributed traces, and backend saturation metrics to decompose the full path.

**25. What should happen when a recommendation service fails?**  
The product page should remain usable; omit recommendations or use a safe cached result, while keeping critical pricing and inventory paths authoritative.

**26. How would you handle delayed search indexing?**  
Keep the primary database authoritative, process index updates asynchronously and idempotently, expose freshness expectations, and provide read-your-writes handling where required.

**27. What makes a multi-region disaster-recovery plan credible?**  
Measured RTO/RPO, replicated data and dependencies, capacity in the recovery region, tested failover and failback, runbooks, and regular exercises.

**28. How do you prevent retry amplification?**  
Use bounded retries with jitter, an overall deadline, idempotency, concurrency limits, and circuit breakers; avoid retries at every layer.

**29. How do you choose between active-active and active-passive?**  
Compare latency, availability, data consistency, conflict handling, cost, operational complexity, and recovery objectives.

**30. Why is a successful HTTP response not always business success?**  
The response may indicate acceptance or partial completion while asynchronous work remains pending; business state and operation status must be explicit.

**31. What is a good incident alert?**  
An actionable signal tied to customer impact or a meaningful risk, with a clear owner, runbook, and escalation policy.

**32. How do you design for partial failure?**  
Use deadlines, isolation, bounded queues, retries only where safe, circuit breakers, fallback behaviour, and explicit consistency contracts.

### Architecture and scenario questions
**33. Design a ticket-booking system for a flash sale.**  
Use waiting-room/admission control, rate limiting, authoritative inventory reservations, short reservation leases, idempotent checkout, queue-backed notifications, and strict concurrency controls. Avoid relying on cached availability for final booking.

**34. A deployment increases p99 latency but not average latency. How do you investigate?**  
Compare canary and baseline distributions, segment by route and region, inspect traces for slow dependencies and queueing, check resource saturation and connection pools, and roll back if the regression breaches guardrails.

**35. A payment provider times out but may have charged the customer. What do you do?**  
Mark the operation as uncertain/pending, retain its idempotency key, query or reconcile provider status, and avoid issuing a new logical charge until the outcome is known.

**36. A CDN cache hit ratio drops suddenly. What do you inspect?**  
Recent cache-key or header changes, query-string cardinality, cookies, Vary, TTL changes, purge events, origin response directives, and traffic mix.

**37. How would you keep a global site available during a regional database failure?**  
Define regional data ownership and replica promotion, route only operations that can be served consistently, preserve read-only or degraded capabilities where safe, and execute a tested recovery plan.

**38. How would you prevent a dependency outage from taking down the whole application?**  
Classify criticality, use separate resource pools, deadlines, bounded concurrency, circuit breakers, load shedding, and fallbacks for optional dependencies.

**39. How would you communicate a complex architecture decision in an interview?**  
State requirements and assumptions, show the request/data flow, identify consistency and failure boundaries, explain capacity and security, then compare alternatives and trade-offs.

**40. What is the most important principle in real-world web architecture?**  
Design around explicit user and business requirements, make failure behaviour intentional, measure the real system, and choose the simplest architecture that satisfies the required guarantees.

## 19. Practical exercises

1. **Global website design:** Draw a multi-region architecture for a read-heavy website. Explain DNS/anycast, CDN, origin shielding, data replication, and failover.
2. **Checkout failure matrix:** Enumerate failures at inventory, payment, database, broker, and notification stages. Define safe state transitions and recovery for each.
3. **Flash-sale capacity plan:** Estimate peak request rate and concurrency, identify hot keys and database limits, and propose admission control and load shedding.
4. **Search indexing design:** Create an event-driven indexing pipeline with idempotent updates, version checks, retries, and dead-letter handling.
5. **CDN cache analysis:** Model cache keys and TTLs for public, personalized, and localized content. Explain privacy and invalidation implications.
6. **Incident simulation:** Simulate a slow downstream dependency and use traces, metrics, and logs to identify queue growth and retry amplification.
7. **DNS migration plan:** Write a staged DNS cutover plan that accounts for TTLs, existing connections, certificate readiness, and rollback.
8. **Deployment safety:** Design a canary rollout with latency, error, and business guardrails plus an automated rollback condition.
9. **Disaster recovery:** Define RTO/RPO and run a tabletop exercise for a regional outage, including data promotion and failback.
10. **Architecture decision record:** Write an ADR comparing a modular monolith, microservices, and an event-driven architecture for a specified workload.

## 20. Chapter summary

Real-world web architecture is the application of protocol, infrastructure, distributed-systems, and operational knowledge to concrete user journeys. Good designs make data ownership, consistency, failure behaviour, and recovery explicit.

Key takeaways:

- Start with requirements and workload estimates, not technology choices.
- Use caching and edge delivery for read scale while protecting authoritative data.
- Protect critical transactions with reservations, idempotency, and reconciliation.
- Use asynchronous workflows for work that can complete later, with duplicate-safe consumers.
- Prevent traffic spikes and dependency failures from becoming cascading outages.
- Diagnose performance across browser, network, edge, application, and data layers.
- Make deployments reversible and schema changes backward-compatible.
- Treat disaster recovery as a tested operational capability.
- Communicate trade-offs clearly and keep the architecture no more complex than necessary.

## Chapter completion checklist
This chapter completes the planned Expert Web Fundamentals sequence:

- Chapter 12 — Distributed Web Architecture
- Chapter 13 — Advanced Network and Web Protocol Engineering
- Chapter 14 — Web Architecture: Real-World Scenarios

**Web Fundamentals learning path complete:** Basic → Intermediate → Advanced → Expert.

---

[← Previous chapter](02-advanced-network-and-web-protocol-engineering.md) · [Web Fundamentals roadmap](../README.md)
