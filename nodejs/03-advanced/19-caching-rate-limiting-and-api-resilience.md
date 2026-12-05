# Caching, Rate Limiting and API Resilience

## Learning objectives

Reduce load and protect Node APIs with caching, admission control and resilience patterns.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- Caches reduce repeated work but introduce freshness, invalidation, consistency and stampede problems. Define TTL, cache key, ownership and invalidation strategy explicitly.
- Cache-aside loads from the source on miss and stores the result. Write-through and write-behind have different consistency and failure trade-offs. Negative caching can reduce repeated misses but must use careful TTLs.
- Rate limiting can use fixed windows, sliding windows, token buckets or leaky buckets. Distributed deployments need shared or coordinated state; local in-memory limits are per process.
- Circuit breakers stop repeated calls to an unhealthy dependency. Bulkheads isolate resource pools. Timeouts and bounded queues prevent overload from accumulating.

## Internal working

```text
request -> rate limit -> cache lookup
                         | hit -> response
                         ` miss -> dependency
                                      |
                              timeout / breaker
                                      |
                                 cache result
```

## Practical example

```js
function tokenBucket(bucket, now, rate, capacity) {
  const elapsed = Math.max(0, now - bucket.updatedAt);
  bucket.tokens = Math.min(capacity, bucket.tokens + elapsed * rate);
  bucket.updatedAt = now;
  if (bucket.tokens < 1) return false;
  bucket.tokens -= 1;
  return true;
}
```

## Production considerations and trade-offs

Do not cache authorization-sensitive data under incomplete keys. Prevent stampedes with request coalescing or jittered expiry. Apply limits by identity, tenant and expensive operation, not only source IP.

## Interview questions

1. **Compare cache-aside and write-through.**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **What is a cache stampede and how do you mitigate it?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **Compare token bucket and fixed-window rate limiting.**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **How do circuit breakers and bulkheads improve resilience?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Implement an in-memory token bucket for learning, then design a distributed version using shared atomic operations. Add cache stampede protection.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- Node timers: https://nodejs.org/api/timers.html
