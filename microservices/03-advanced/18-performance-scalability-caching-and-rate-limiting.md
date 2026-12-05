# Chapter 18: Performance, Scalability, Caching and Rate Limiting

## Learning objectives
- Explain the problem, guarantees and limitations of the approach.
- Trace the runtime behavior and identify critical state transitions.
- Design for failure, security, observability and safe operations.
- Evaluate alternatives using measurable requirements.

## 1. Concept and motivation

Microservice performance depends on the complete request graph: network hops, fan-out, serialization, queues, databases, contention and tail latency. Scaling one service can overload its dependencies; optimize the bottleneck, not the component with the most replicas.

A distributed system is only as reliable as the end-to-end behavior users experience. Local success does not guarantee workflow success: downstream dependencies, network partitions, resource exhaustion and version skew must be considered explicitly.

## 2. Internal workings

Horizontal scaling adds instances but may increase database connections and downstream demand. Little's Law relates concurrency, throughput and latency (L=λW). Cache-aside reads cache then source and populates; TTL, invalidation and versioning define staleness. Rate limiting uses token bucket, leaky bucket or fixed/sliding windows.

### Operational lifecycle

1. Establish identity, contract and resource/deadline budget.
2. Execute bounded work and record relevant state transitions.
3. Classify success, business rejection and infrastructure failure separately.
4. Emit correlated telemetry and preserve enough evidence for diagnosis.
5. Recover, reconcile or degrade according to documented policy.

## 3. Production scenario

A product page fans out to Catalog, Reviews and Recommendations. Parallel calls reduce average latency but total latency follows the slowest dependency. Cache public product metadata; avoid caching per-user authorization-sensitive responses without correct keying. Apply per-tenant quotas at ingress.

### Architecture flow

```mermaid
flowchart TD
 A[Incoming work] --> B[Validate identity and budget]
 B --> C[Execute bounded operation]
 C --> D[Persist result / emit outcome]
 D --> E[Observe and report]
 C -. dependency or resource failure .-> F[Contain, recover or degrade]
 F --> E
```

### Practical example

Measure p50/p95/p99, throughput, error rate, CPU, memory, pool saturation, cache hit ratio and downstream load. Use load tests that model realistic concurrency and traffic shape. Set connection-pool limits and queue bounds; apply admission control before saturation.

```ts
undefined
```

This is a focused illustration. A production implementation also needs configuration validation, typed failure handling, tests, structured telemetry, secrets management and operational ownership.

## 4. Failure modes and edge cases

Cache stampedes, stale reads, hot keys, thundering herds, unbounded fan-out and per-instance rate limits that multiply across replicas are common failures. A cache outage can overwhelm the origin; plan bypass limits and warm-up.

Explicitly test: slow dependency; unavailable dependency; duplicate or concurrent work; process termination at a commit boundary; partial rollout with mixed versions; resource exhaustion; and recovery after the fault is removed. Document which outcomes are safe to retry, which require reconciliation and which must fail closed.

## 5. Design choices and trade-offs

Optimize end-to-end critical paths. Cache only when stale semantics are acceptable. Prefer bounded fan-out and bulk operations. Autoscale using leading indicators such as queue depth or concurrency, with dependency capacity constraints.

| Concern | Questions to answer |
|---|---|
| Correctness | What is authoritative? Which invariants must never be violated? |
| Latency | What is the end-to-end budget, including fan-out and queueing? |
| Availability | What can degrade, and what must fail explicitly? |
| Capacity | What resource saturates first, and how is overload rejected? |
| Security | Who is the caller, what may it do, and what data may cross the boundary? |
| Operations | Who is on call? How are rollout, rollback, recovery and audit performed? |

## 6. Best practices
- Define measurable objectives and explicit ownership.
- Bound concurrency, time, memory, payload size and queue growth.
- Separate business errors from transport and infrastructure failures.
- Use least privilege, secret rotation and data minimization.
- Instrument user journeys and dependency behavior with correlated telemetry.
- Exercise recovery procedures before an incident.

## 7. Common mistakes
1. Treating infrastructure automation as a substitute for application-level correctness.
2. Measuring only average latency and missing tail behavior.
3. Creating alerts without a user-impact hypothesis or response runbook.
4. Assuming a healthy process is ready to receive production traffic.
5. Failing to test mixed-version deployments and recovery paths.

## 8. Interview questions and answers

### Q1. What problem does this discipline solve?

**Answer:** Microservice performance depends on the complete request graph: network hops, fan-out, serialization, queues, databases, contention and tail latency. Scaling one service can overload its dependencies; optimize the bottleneck, not the component with the most replicas. The mechanism is useful only when it supports a measurable user or business requirement; otherwise it adds cost and failure modes.

### Q2. Walk through its internal behavior.

**Answer:** Horizontal scaling adds instances but may increase database connections and downstream demand. Little's Law relates concurrency, throughput and latency (L=λW). Cache-aside reads cache then source and populates; TTL, invalidation and versioning define staleness. Rate limiting uses token bucket, leaky bucket or fixed/sliding windows. The key is to understand the state transitions and boundaries where work can be delayed, duplicated, rejected or partially completed.

### Q3. What is the most dangerous failure mode?

**Answer:** Cache stampedes, stale reads, hot keys, thundering herds, unbounded fan-out and per-instance rate limits that multiply across replicas are common failures. A cache outage can overwhelm the origin; plan bypass limits and warm-up. The highest-risk case is often ambiguity: a caller cannot tell whether a remote side effect committed. Design explicit idempotency, outcome lookup or reconciliation for that case.

### Q4. How would you make the design observable?

**Answer:** Instrument request rate, latency distributions, errors and saturation, plus domain-specific state and dependency signals. Propagate trace context, use bounded-cardinality metric labels and define alerts around SLO impact.

### Q5. How do you test it under failure?

**Answer:** Inject latency, connection loss, process termination, duplicate requests/messages and resource pressure. Assert business invariants and recovery behavior, not just that an exception was thrown.

### Q6. What are the trade-offs?

**Answer:** Optimize end-to-end critical paths. Cache only when stale semantics are acceptable. Prefer bounded fan-out and bulk operations. Autoscale using leading indicators such as queue depth or concurrency, with dependency capacity constraints. Choose based on workload, consistency, latency, blast radius, cost and team operational maturity.

### Q7. What security controls are required?

**Answer:** Authenticate user and workload identities, authorize at the resource owner, apply least privilege, validate untrusted input, protect secrets, encrypt traffic and avoid logging sensitive payloads.

### Q8. How would you operate this in production?

**Answer:** Define service ownership, dashboards, SLOs, alerts, runbooks, capacity thresholds, release gates, rollback and recovery tests. Review incidents and remove recurring failure causes.

### Q9. When is a simpler design preferable?

**Answer:** When the additional isolation, scale or deployment flexibility is not needed, a modular monolith or platform-native primitive may provide the required properties with lower operational burden.

### Q10. How would you prove the implementation is safe to release?

**Answer:** Combine automated unit, component, integration and contract tests with security checks, load/fault tests, migration compatibility checks and a progressive rollout monitored against user-facing SLOs.

## 9. Practical exercises
1. Draw the request/resource/state flow and mark trust boundaries, capacity limits and failure points.
2. Implement a small representative service or policy with typed errors and structured telemetry.
3. Create automated tests for success, authorization denial, timeout, dependency outage and process restart.
4. Run a load or fault experiment; record p50/p95/p99, saturation and recovery behavior.
5. Write an operational runbook with detection, mitigation, recovery and validation steps.

**Completion criteria:** the design is testable, failure behavior is explicit, security is enforced at the correct boundary, telemetry supports diagnosis, and trade-offs are documented.

## 10. Key takeaways
- Design for the failure modes inherent in independent processes.
- Measure end-to-end behavior and preserve business invariants.
- Bound resource consumption and make recovery deliberate.
- Operational readiness is part of the architecture.

## References
- https://sre.google/sre-book/table-of-contents/
- https://opentelemetry.io/docs/
- https://microservices.io/patterns/index.html


## Deep dive: diagnose the bottleneck before scaling

### Little's Law and capacity

Little's Law relates average in-flight work (L), arrival rate (lambda) and average time (W): (L = lambda W). At 200 requests/s and 250 ms average time, expected concurrency is about 50. If latency rises to 2 seconds at the same arrival rate, concurrency becomes about 400. More concurrent work consumes sockets, memory, database connections and worker capacity; it can further increase latency.

Throughput is limited by the bottleneck in the complete request graph. Adding Order replicas may increase pressure on Inventory or the database. Inspect CPU, event-loop/worker saturation, connection pools, lock waits, broker lag, cache hit rate and per-dependency latency before scaling.

### Fan-out and tail latency

A page needing five parallel services completes when the slowest required branch completes. Even if each service is usually fast, tail latency rises as dependencies increase. Reduce fan-out, batch requests, cache suitable data and mark non-critical dependencies optional. Measure p95/p99, not just averages.

### Cache-aside lifecycle

1. Read cache by key containing required tenant/resource dimensions.
2. On hit, return value subject to TTL/version rules.
3. On miss, read authoritative owner.
4. Populate cache with bounded TTL and return.
5. On update, invalidate or advance a version/key according to freshness policy.

Cache is not authoritative. Decide whether stale reads are acceptable, and use source reads/version checks for correctness-critical decisions. Avoid caching authorization outcomes without principal/policy context in the key.

### Cache stampede and hot keys

A popular key expiring can cause many callers to miss together and overload the database. Use request coalescing/single-flight, jittered TTL, refresh-ahead or stale-while-revalidate where semantics permit. Hot-key sharding or local caches may help, but invalidation becomes harder.

### Rate-limiting algorithms

- Fixed window is cheap but allows boundary bursts.
- Sliding log is precise but stores many timestamps.
- Sliding counter approximates a rolling window with less memory.
- Token bucket permits configured burst while enforcing average refill rate.
- Leaky bucket smooths outgoing traffic at a fixed rate.

Distributed limits need a chosen consistency model. Per-instance limits multiply when replicas grow; tenant quotas may require shared atomic counters or gateway policy. Return 429 and documented retry guidance. Limit by authenticated identity, tenant or expensive operation—not only source IP.

### Example token bucket pseudocode

```ts
type Bucket = { tokens: number; updatedAt: number };

function allow(bucket: Bucket, now: number, ratePerSecond: number,
               capacity: number, cost = 1): boolean {
  const elapsed = Math.max(0, now - bucket.updatedAt) / 1000;
  bucket.tokens = Math.min(capacity, bucket.tokens + elapsed * ratePerSecond);
  bucket.updatedAt = now;
  if (bucket.tokens < cost) return false;
  bucket.tokens -= cost;
  return true;
}
```

This is a single-process bucket. A distributed deployment needs atomic shared state or a gateway with explicit quota semantics.

### Interview deep dive

**Q11. Why can horizontal scaling reduce performance?** Replicas may multiply database connections, cache misses and downstream calls. If a shared dependency is saturated, more callers increase queueing and tail latency. Scale the bottleneck or add admission control.

**Q12. Cache invalidation versus TTL?** TTL bounds staleness without update propagation but allows stale reads until expiry. Explicit invalidation reduces stale time but can be lost or race with concurrent updates. Versioned keys and reconciliation make it more robust.

**Q13. How prevent cache stampedes?** Coalesce concurrent misses, jitter expirations, refresh ahead or serve stale only where allowed. Protect origin with bounded concurrency.

**Q14. Why is per-instance limiting insufficient for a global quota?** With N replicas, each can independently allow the full rate, multiplying actual quota by N. Use shared atomic state, consistent routing or gateway-level quota enforcement.
