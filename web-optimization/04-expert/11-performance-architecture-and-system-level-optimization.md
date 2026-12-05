# Chapter 11: Performance Architecture and System-Level Optimization

## Learning Objectives

- Design performance strategy across frontend, backend, network, and delivery infrastructure.
- Define performance budgets, SLIs, SLOs, and error budgets for user journeys.
- Evaluate caching, CDN, edge, rendering, and data architecture trade-offs.
- Plan for high traffic, geographic distribution, and graceful degradation.
- Establish ownership and governance for third-party and shared platform performance.
- Structure product-engineering interview answers around measurable constraints and trade-offs.

## 1. Performance as an End-to-End System Property

A user-visible operation crosses multiple systems:

```mermaid
flowchart LR
  A[Browser UI] --> B[CDN / Edge]
  B --> C[Frontend server]
  C --> D[API gateway]
  D --> E[Application services]
  E --> F[Cache]
  E --> G[Database]
  E --> H[External services]
  H --> E
  F --> E
  G --> E
  E --> D
  D --> C
  C --> B
  B --> A
```

A slow page may be caused by any layer or by the interaction between layers. Frontend optimization cannot compensate for a database query that takes several seconds; backend optimization cannot compensate for shipping megabytes of unnecessary JavaScript.

Define performance from the user's task and measure the complete path.

## 2. Performance Requirements and Budgets

### 2.1 Translate product goals into measurable requirements

Avoid requirements such as "the site must be fast." Specify:
- Which user journey matters.
- Which device and network classes are in scope.
- Which metric and percentile are measured.
- What constitutes success.
- How failures are detected.
- Which team owns remediation.

Example requirement: "For the product detail route on supported mobile traffic, p75 LCP should remain within the good threshold, and the add-to-cart interaction should meet the agreed responsiveness target."

This is a starting point; production targets should reflect actual audience, business needs, and baseline capability.

### 2.2 SLIs and SLOs

- **SLI (Service Level Indicator):** a quantitative measure of service behavior, such as successful request latency or task completion.
- **SLO (Service Level Objective):** a target for an SLI over a defined window.
- **SLA (Service Level Agreement):** an external or contractual commitment, often with consequences.

For web performance, an SLI might be the proportion of eligible visits with good LCP or the p75 latency of a critical interaction. Define eligibility, sampling, aggregation, and exclusions precisely.

### 2.3 Error budgets

An error budget represents the allowed amount of SLO failure over a window. It helps teams balance feature delivery and reliability/performance work.

If a critical user journey repeatedly exceeds its latency objective, the team may pause risky changes and prioritize performance remediation. The policy should be explicit and should not encourage hiding bad measurements.

## 3. Performance Architecture Across Layers

### 3.1 Frontend

- Minimize critical client JavaScript.
- Use appropriate rendering strategy by route.
- Prioritize LCP resources.
- Keep interactions responsive.
- Avoid unnecessary DOM and layout work.
- Use responsive media and stable geometry.
- Measure user journeys in the field.

### 3.2 Backend and APIs

- Set latency objectives for critical endpoints.
- Avoid serial dependency chains.
- Use pagination and bounded response sizes.
- Optimize database queries and indexes.
- Apply timeouts and cancellation.
- Avoid unbounded fan-out.
- Return only required fields.
- Use idempotency and safe retries where applicable.

### 3.3 Data layer

- Use indexes that match query patterns.
- Avoid N+1 access patterns.
- Use connection pooling and bounded concurrency.
- Cache data according to freshness and consistency needs.
- Monitor query latency and lock contention.
- Apply pagination and data retention policies.

### 3.4 Delivery layer

- Serve static assets through a CDN.
- Use immutable fingerprinted assets.
- Configure compression and HTTP caching.
- Reduce cross-region round trips.
- Monitor edge and origin behavior.
- Design cache invalidation and deployment compatibility.

## 4. Latency Budgets and Critical Paths

A user journey often consists of dependent operations. Its latency is determined by the critical path, not simply the sum of every operation if some execute in parallel.

Example:
- Browser requests page.
- Server fetches user and product data.
- Recommendations and inventory may be independent after product identity is known.
- Rendering waits for critical product data but may stream secondary recommendations later.

A latency budget assigns time to stages so teams can identify where time is consumed. It is not a promise that every stage can always be bounded independently; tail latency and shared resources complicate the model.

Use distributed tracing and request IDs to connect frontend navigation with backend services. Avoid exposing sensitive identifiers in client telemetry.

## 5. Caching Architecture and Consistency

Choose cache layers based on content:
- Browser cache for versioned static assets.
- CDN for public, geographically distributed content.
- Application cache for reusable computed results.
- Database or query cache where the engine supports it.
- Client data cache for state shared across route transitions.

Trade-offs:
- Freshness versus latency.
- Hit ratio versus cache fragmentation.
- Invalidation complexity versus bounded staleness.
- Memory cost versus recomputation.
- Personalization versus shared caching.

Use immutable URLs for static assets. For mutable or personalized data, define freshness and isolation explicitly. Never let a shared cache cross tenant or user boundaries.

## 6. Edge Computing and Regional Delivery

Edge compute can run logic near users, reducing round trips for suitable tasks. Examples include request routing, lightweight personalization, redirects, and cache-key decisions.

Not every workload belongs at the edge:
- Runtime limits may restrict CPU and memory.
- Database access may still require a distant origin.
- Replicated data creates consistency complexity.
- Cold starts and provider-specific constraints can affect latency.
- Debugging and observability may be harder across distributed regions.

Choose edge execution when it removes meaningful network distance or origin work and when data dependencies support it.

## 7. High-Traffic and Tail-Latency Considerations

At scale, average latency can look healthy while a subset of requests becomes very slow. Tail latency is affected by:
- Queueing and saturation.
- Database contention.
- Slow dependencies.
- Garbage collection and CPU pressure.
- Network variance.
- Retry amplification.
- Cache misses and stampedes.

### 7.1 Avoid retry amplification

Retries can improve resilience for transient failures, but uncontrolled retries increase load during an outage. Use:
- Timeouts based on user journey budgets.
- Bounded retries.
- Exponential backoff with jitter.
- Idempotency for operations that may be retried.
- Circuit breakers or load shedding where appropriate.

Do not retry non-idempotent operations without a safe protocol. A timed-out payment request may have succeeded on the server even if the client did not receive the response.

### 7.2 Graceful degradation

When optional services are slow or unavailable:
- Render core content without recommendations.
- Keep navigation and account access available.
- Use stale data only where product semantics allow.
- Disable non-essential expensive features.
- Communicate degraded state clearly.
- Preserve user input and allow safe retry.

Graceful degradation should be designed in advance, not improvised during an incident.

## 8. Third-Party and Platform Governance

Third-party scripts can introduce unpredictable network, execution, privacy, and availability costs. Establish:
- An inventory and business owner for every integration.
- A performance budget.
- Consent and privacy requirements.
- Loading conditions and user-intent rules.
- Failure and timeout behavior.
- Periodic review and removal criteria.

Shared frontend platform teams should own common build tooling, design-system performance contracts, and measurement infrastructure. Product teams remain responsible for their route composition and user workflows.

## 9. Performance Incident Response

A practical incident process:

1. Detect a user-visible regression through RUM, SLO alert, or support signal.
2. Establish scope, affected routes, devices, regions, and releases.
3. Check recent deploys, infrastructure, CDN, and dependency changes.
4. Mitigate immediate impact: rollback, disable optional feature, or route around a failing dependency.
5. Use traces and profiling to identify root cause.
6. Implement a focused correction.
7. Validate with synthetic and field measurements.
8. Document contributing factors and prevention actions.

The post-incident review should focus on system causes, detection gaps, and preventive controls rather than blame.

## 10. Architecture Decision Framework

For any proposed optimization, ask:

1. Which user task and metric does it improve?
2. What evidence identifies the bottleneck?
3. Which system boundary changes?
4. What is the expected latency or resource benefit?
5. What new complexity or consistency risk is introduced?
6. How will the change be measured?
7. What is the rollback or failure strategy?
8. Who owns the behavior over time?

Examples:
- Moving rendering to the server can improve initial content but increase server CPU and TTFB if data access is slow.
- Adding a CDN can reduce latency but introduces cache invalidation and personalization risks.
- Prefetching can improve navigation but waste bandwidth.
- Caching recommendations can reduce backend load but tolerate stale results.
- Moving computation to a worker can improve responsiveness but add serialization and lifecycle complexity.

## 11. Product-Based Interview Case Study: Design a Fast Commerce Product Page

### Requirements

A product page must:
- Display title, price, availability, and hero image quickly.
- Support variant selection and add-to-cart.
- Show optional recommendations and reviews.
- Work on mobile networks.
- Handle inventory and pricing correctness.

### Architecture discussion

**Rendering:** Server-render critical product information for early content visibility. Stream or load secondary sections independently where appropriate.

**Assets:** Deliver responsive hero variants through a CDN, reserve image dimensions, and avoid lazy-loading the LCP image. Lazy-load lower-page media.

**JavaScript:** Keep initial client code small. Hydrate only interactive controls and load review/recommendation widgets as needed.

**Data:** Fetch product and pricing data on the critical path. Load optional recommendations independently. Use explicit freshness and cache policies for inventory and price.

**Interaction:** Keep variant selection and add-to-cart responsive. Avoid long main-thread work and provide immediate state feedback. Protect add-to-cart with idempotent server semantics where needed.

**Observability:** Measure p75 LCP, INP, CLS, add-to-cart success and latency, API errors, and performance by device and region.

**Failure handling:** Product content should remain useful if recommendations fail. Inventory and price must not be silently stale beyond the allowed business rules.

A strong interview answer explains not only the architecture but also the measurements, trade-offs, and failure behavior.

## 12. Interview Questions and Answers

### Q1. How do you define a performance SLO for a web product?
Choose a user journey, define a measurable SLI, specify population, device/route segmentation, percentile, time window, and target. Include ownership, alerting, and a policy for handling sustained violations.

### Q2. What is the difference between SLI, SLO, and SLA?
SLI is the measurement, SLO is the internal target for that measurement, and SLA is an external commitment that may carry contractual consequences.

### Q3. How do you optimize an end-to-end request?
Trace the critical path across browser, CDN, frontend server, APIs, services, and database. Measure each stage, parallelize independent work, reduce payload, cache appropriate data, and protect dependencies with timeouts and bounded concurrency.

### Q4. Why can retries make an outage worse?
Retries add load to an already saturated dependency and can create retry storms. Use bounded retries, backoff with jitter, timeouts, idempotency, and load shedding.

### Q5. When should logic run at the edge?
When it benefits from proximity to users or avoids an origin round trip and does not require unsupported runtime features or strongly consistent distant data. Evaluate operational and consistency complexity.

### Q6. How would you design caching for personalized pages?
Separate public and private data, avoid shared caching of user-specific responses unless cache keys and isolation are rigorously designed, and define freshness per data type. Prefer caching shared static assets independently from personalized content.

### Q7. What is tail latency and why does it matter?
Tail latency describes slow requests near the high percentiles. A small fraction of very slow dependencies can dominate user experience and service-level objectives even when average latency is low.

### Q8. How do you prevent cache stampedes?
Use request coalescing, jittered expiration, stale-while-revalidate where safe, prewarming, and bounded refresh concurrency. Choose techniques that preserve freshness requirements.

### Q9. How do you design graceful degradation?
Identify core versus optional functionality, define acceptable stale data, isolate optional dependencies, set timeouts, preserve user input, and communicate failures. Test degraded paths before incidents.

### Q10. How would you design a performance budget for a multi-team product?
Set shared platform constraints for common assets and components, then route-specific budgets based on user journeys. Assign owners, automate deterministic checks, monitor field outcomes, and define an exception process.

### Q11. A CDN improves p50 but worsens p99. What do you investigate?
Inspect regional distribution, cache misses, origin fallback, connection behavior, large objects, queueing, and cache-key fragmentation. Compare edge and origin traces and ensure the p99 population is large enough for reliable conclusions.

### Q12. How do you prove an architectural optimization worked?
Define the expected mechanism and metrics before implementation, compare controlled tests, roll out gradually, monitor field distributions and error rates, and verify no correctness or accessibility regressions. Use rollback if the expected benefit does not appear.

## 13. Practical Exercises

1. Design SLIs and SLOs for a search journey and checkout journey, including percentiles and population.
2. Draw a request critical path for a product page and allocate a latency budget across browser, edge, server, APIs, and database.
3. Propose a cache architecture for public catalog data, personalized account data, and inventory.
4. Design retry, timeout, and graceful-degradation behavior for a recommendation service.
5. Create a third-party script governance policy with ownership, loading rules, budgets, and review cadence.
6. Prepare a system-design interview answer for a high-traffic content platform, including CDN, rendering, caching, RUM, and failure modes.

## Key Takeaways

- Performance is an end-to-end system property spanning browser, network, server, and data layers.
- Budgets and SLOs should be tied to real user journeys and measurable distributions.
- Caching and edge delivery improve latency only when correctness and isolation are preserved.
- Tail latency, queueing, retries, and cache stampedes become important at scale.
- Graceful degradation keeps core tasks available when optional dependencies fail.
- Governance and ownership make performance sustainable across teams.
- Strong architecture decisions include evidence, trade-offs, observability, and rollback plans.

## Further Reading

- [Google SRE Book: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE Book: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [web.dev: Web Vitals](https://web.dev/articles/vitals)
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [Cloudflare: CDN Learning Center](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)
- [Google Cloud Architecture Framework: Reliability](https://cloud.google.com/architecture/framework/reliability)

---
**Web Optimization learning track complete.** Continue validating these techniques against current browser behavior, production telemetry, and the needs of real user journeys.
