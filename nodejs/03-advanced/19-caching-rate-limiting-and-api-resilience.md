# Caching, Rate Limiting and API Resilience

## Learning objectives

A high-traffic API must protect its dependencies and control how much work it accepts. Caching reduces repeated work; rate limiting and admission control bound demand; resilience patterns prevent one failing dependency from consuming the entire service.

After this chapter, you should be able to:
- Choose a cache strategy and define freshness/invalidation behavior.
- Prevent cache stampedes and avoid unsafe cache keys.
- Compare common rate-limiting algorithms.
- Design circuit breakers, bulkheads, deadlines and load shedding.
- Explain how these controls work across multiple Node instances.

## 1. Caching: what and why

A cache stores a result so a later request can avoid recomputing it or querying a slower source. Common targets include configuration, reference data, expensive derived results and frequently read records.

Every cache design needs explicit answers:
- What is the cache key?
- Who owns the source of truth?
- How fresh must the value be?
- How is invalidation triggered?
- What happens on cache failure?
- Can stale data be served?
- Is the cached value safe to share across users or tenants?

A cache is an optimization, not the source of truth unless the architecture explicitly makes it one.

## 2. Cache strategies

- **Cache-aside:** application checks cache; on miss it loads the source and populates the cache. Simple, but concurrent misses can stampede the database.
- **Write-through:** writes update the cache and source in a coordinated path. It can improve read freshness but adds write latency and consistency complexity.
- **Write-behind:** writes go to cache first and are persisted later. This can improve write latency but risks data loss and requires durable buffering.
- **Read-through:** cache abstraction loads from the source on miss.

TTL is a simple freshness bound, but expiry is not the same as invalidation. A record may change before its TTL expires. Use explicit invalidation, versioned keys or short TTLs depending on correctness requirements.

## 3. Cache stampede and stale-while-revalidate

A cache stampede occurs when a popular key expires and many concurrent requests all query the source at once. Mitigations include:
- Request coalescing/single-flight: one loader per key; other callers await the same promise.
- Jittered TTLs to avoid many keys expiring simultaneously.
- Background refresh before expiry.
- Stale-while-revalidate when serving slightly stale data is acceptable.
- Distributed locks or leases when multiple instances must coordinate, with careful lease expiry and failure handling.

A local in-memory promise map only coalesces within one process. Across replicas, a distributed cache or coordination mechanism may be required.

## 4. Cache key correctness and security

A cache key must include every input that changes the result: tenant, user permissions, locale, query filters and representation version as appropriate. If authorization-sensitive data is cached under only a resource ID, one user's response can leak to another.

Do not cache secrets or sensitive data casually. Define encryption/access controls, TTL and deletion behavior. Monitor hit rate, miss rate, evictions, stale serves and backend load.

## 5. Rate-limiting algorithms

| Algorithm | Behavior | Trade-off |
|---|---|---|
| Fixed window | Counts requests in fixed time buckets | Simple; boundary bursts can double the effective rate |
| Sliding log | Tracks exact request timestamps | Accurate but memory-expensive |
| Sliding window counter | Estimates rolling usage from adjacent buckets | Lower memory, approximate |
| Token bucket | Tokens refill at a rate; bursts spend accumulated tokens | Allows controlled bursts |
| Leaky bucket | Smooths output at a fixed drain rate | Useful for shaping traffic, can add queueing |

A simple token bucket:

```js
function allowRequest(bucket, now, refillPerMs, capacity) {
  const elapsed = Math.max(0, now - bucket.updatedAt);
  bucket.tokens = Math.min(capacity, bucket.tokens + elapsed * refillPerMs);
  bucket.updatedAt = now;

  if (bucket.tokens < 1) return false;
  bucket.tokens -= 1;
  return true;
}
```

This is a learning implementation for one process. A distributed limiter needs atomic shared state (for example, a Redis script or equivalent) to avoid races between replicas. Choose the key carefully: user, tenant, API key, IP and operation cost may all matter. IP-only limits can unfairly affect users behind shared NATs.

## 6. Circuit breakers and bulkheads

A circuit breaker tracks failures to a dependency:
- **Closed:** requests flow normally while failures are monitored.
- **Open:** calls fail fast for a period after a failure threshold.
- **Half-open:** a limited number of probe requests test recovery.

A breaker prevents repeated calls to an unhealthy dependency, but it does not fix the dependency. Choose failure thresholds and open durations based on latency and traffic. Avoid treating all errors as dependency failures; caller validation errors should not trip a breaker.

Bulkheads isolate resource pools so one workload cannot consume all connections or workers. For example, separate pools for a slow reporting service and a latency-sensitive user API can protect the critical path.

## 7. Deadlines, bounded queues and load shedding

Resilience is also about refusing work when capacity is exhausted. Unbounded queues turn overload into memory growth and extreme latency. Use bounded queues, concurrency limits and deadlines. When the system is saturated, shed low-priority or excess work with a clear response instead of accepting work it cannot finish.

A request deadline should propagate to downstream calls. A downstream service should not continue expensive work long after the caller has timed out unless the work is intentionally durable and asynchronous.

## 8. Putting the controls together

```mermaid
flowchart TD
  A[Incoming request] --> B[Authentication / tenant context]
  B --> C[Rate limit and admission control]
  C --> D{Cache hit?}
  D -->|Yes| E[Return cached result]
  D -->|No| F[Bulkhead / bounded queue]
  F --> G[Circuit breaker]
  G --> H[Dependency with deadline]
  H --> I[Populate cache]
  I --> J[Response]
  C -->|Rejected| K[429 / overload response]
  G -->|Open| L[Fallback or controlled failure]
```

The order matters. Rate limiting early protects expensive authentication or business work, but some limits require authenticated identity. Cache lookups must not bypass authorization. Fallbacks must be semantically safe; serving stale product descriptions may be acceptable, while serving stale account balances may not be.

## 9. Common mistakes

- Caching without defining freshness and invalidation.
- Omitting tenant or authorization context from cache keys.
- Assuming an in-memory limiter works across replicas.
- Using fixed windows without considering boundary bursts.
- Letting cache misses trigger unbounded backend fan-out.
- Opening a circuit breaker for caller errors rather than dependency failures.
- Using unbounded queues during overload.
- Serving stale data without an explicit correctness policy.
- Assuming a cache is always available and correct.

## 10. Interview questions and answers

### 1. Compare cache-aside and write-through.

Cache-aside loads the source on a miss and populates the cache; it is simple but can produce stampedes and stale values. Write-through updates the cache and source as part of the write path, improving read freshness at the cost of write latency and coordination. Choose based on read/write ratio and consistency requirements.

### 2. What is a cache stampede?

Many requests miss the same expired key and concurrently load the same expensive source. This can overload the database exactly when a hot key expires. Use single-flight request coalescing, jittered TTL, background refresh or distributed coordination.

### 3. Compare token bucket and fixed-window rate limiting.

Fixed window counts requests in discrete intervals and is simple, but a client can burst near a boundary. Token bucket refills gradually and permits a bounded burst up to capacity while enforcing a long-term rate. Distributed implementations need atomic shared state.

### 4. How do circuit breakers and bulkheads improve resilience?

A circuit breaker stops repeatedly calling a failing dependency and allows recovery probes. A bulkhead isolates resource capacity so one slow dependency or workload cannot consume all workers/connections. Both limit cascading failure, but require metrics, thresholds and fallback policy.

### 5. How do you choose a cache key?

Include every input that affects the result or its authorization: tenant, user/role where relevant, query parameters, locale and schema version. Missing dimensions can leak data or return incorrect representations. Keep keys bounded and deterministic.

### 6. What should an API do when overloaded?

Use admission control and bounded queues, reject excess work quickly, prioritize critical traffic, propagate deadlines and shed optional work. Return an appropriate retry signal where useful. Do not accept unlimited work and let latency and memory grow without bound.

## 11. Practical exercises

1. Implement cache-aside with per-key single-flight coalescing and a bounded TTL.
2. Design a cache key for multi-tenant project data and write tests for cross-tenant isolation.
3. Implement a token bucket locally, then design an atomic distributed version.
4. Add a circuit breaker and bulkhead around a simulated slow dependency; test recovery and overload.
5. Run a load test with and without bounded admission control and compare tail latency, queue depth and errors.

## Key takeaways

Caching reduces repeated work but creates freshness and isolation concerns. Rate limiting and admission control protect capacity; circuit breakers and bulkheads contain dependency failures. Reliable systems combine these patterns with bounded queues, deadlines, observability and explicit fallback semantics.

## Further reading

- [Redis documentation](https://redis.io/docs/latest/)
- [Google SRE: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
