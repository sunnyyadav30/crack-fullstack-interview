# 10. Caching Architecture and Strategies

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Repeated reads can overload an expensive source of truth. A cache stores derived or reusable data closer to consumers, but introduces invalidation, staleness, eviction and stampede problems.

**Chapter goal:** use caches to reduce latency and source load while controlling freshness and failure behavior.

## 2. Core concepts and internal workings

### Cache placement and hierarchy

Caches may exist in browsers, CDNs, application processes, shared in-memory stores and database buffer pools. Each layer differs in scope, invalidation control, durability and network cost. A cache key must include every input that changes the representation, including tenant and authorization context where relevant.

### Read strategies

Cache-aside loads from the source on a miss and then populates the cache. Read-through delegates loading to the cache abstraction. Refresh-ahead updates popular entries before expiry. Cache-aside is flexible but every caller must implement miss and error behavior consistently.

### Write strategies

Write-through updates cache and source as part of the write path; write-behind queues persistence and risks data loss or ordering complexity; write-around updates the source and lets later reads repopulate. Choose based on durability and read/write pattern.

### Invalidation and freshness

TTL bounds staleness but does not guarantee immediate consistency. Explicit invalidation can be triggered by writes or events but may fail or race with concurrent loads. Versioned keys and immutable content can simplify invalidation.

### Eviction and stampede control

LRU, LFU and TTL-based policies manage bounded memory. A hot key can overwhelm one node; simultaneous misses can stampede the source. Use request coalescing, jittered TTLs, stale-while-revalidate, rate limits and per-key coordination where justified.

## 3. Design model

For each cached object, document source of truth, key composition, freshness requirement, TTL, invalidation owner, cache-miss behavior and cache-outage behavior. Treat cache contents as disposable unless the cache is explicitly designed as durable storage. Never let a cache failure turn into unbounded source traffic.

~~~mermaid
sequenceDiagram
  participant U as Caller
  participant C as Cache
  participant DB as Source of Truth
  U->>C: GET key
  alt Cache hit
    C-->>U: Cached value
  else Cache miss
    C-->>U: Miss
    U->>DB: Read authoritative value
    DB-->>U: Value
    U->>C: Populate with TTL
    C-->>U: Stored
  end
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

A product detail endpoint uses cache-aside. The key includes product ID, locale and price-list context. On a miss, the service reads the product database and stores a compact representation for a short TTL. Product updates publish invalidation events. If the cache is unavailable, the service applies a concurrency limit and controlled fallback to the database rather than allowing every request to fan out freely.

~~~mermaid
sequenceDiagram
  participant App
  participant Cache
  participant DB
  App->>Cache: GET product:42
  Cache-->>App: MISS
  App->>DB: SELECT product 42
  DB-->>App: Product v7
  App->>Cache: SET product:42 v7 TTL
  Note over Cache,DB: Update path must invalidate or version stale entries
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Long TTL vs. freshness | Long TTL improves hit rate but increases potential staleness; use explicit freshness requirements. |
| Write-through vs. cache-aside | Write-through simplifies cache freshness for selected writes but couples write latency and availability to cache behavior. |
| Local vs. distributed cache | Local cache has low latency but per-instance duplication and invalidation challenges; distributed cache is shared but adds network dependency. |
| Stale serving vs. strict reads | Serving stale data can preserve availability for non-critical views but is unsafe for authorization, balances or inventory invariants. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Caching personalized data without tenant/user context in the key.
- Assuming TTL provides immediate invalidation.
- Allowing cache misses to overwhelm the database.
- Caching mutable business state without a clear source of truth.
- Treating a cache hit ratio as the only success metric.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. What is cache-aside?

**Answer:** The application checks the cache, reads the source of truth on a miss, then populates the cache. It offers flexibility but requires consistent miss, invalidation and fallback logic.

### Q2. Why is cache invalidation difficult?

**Answer:** Concurrent writes, stale in-flight reads, failed invalidation events and multiple cache layers can reintroduce old values. The correct strategy depends on consistency requirements and ownership.

### Q3. How do you prevent a cache stampede?

**Answer:** Coalesce concurrent misses, add TTL jitter, refresh popular entries asynchronously, serve bounded stale values when safe, and limit origin concurrency.

## 8. Practical exercises

1. Design cache keys and invalidation for a multi-tenant product catalog with locale-specific prices.
2. A cache outage increases database QPS by 8x. Propose a fallback plan that protects the database and explain which endpoints may serve stale responses.

For each exercise, include assumptions, a diagram, a brief decision record and at least one failure scenario. A useful answer explains why the design satisfies the requirements and what it deliberately does not optimize.

## 9. Key takeaways

- Start from requirements, workload and invariants rather than choosing technology first.
- Make ownership, contracts and authoritative state explicit.
- Understand the mechanism, not only the component's marketing-level purpose.
- Evaluate normal behavior, tail behavior and failure recovery.
- Prefer the simplest design that satisfies the stated constraints; add distribution or operational complexity only when justified.
- Measure the system and revisit assumptions as real workloads become visible.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
