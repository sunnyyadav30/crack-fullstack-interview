# 26. AWS Caching: ElastiCache, Redis and CloudFront

## Learning objectives
- Explain why caching reduces latency and backend load.
- Compare browser, CDN, application, distributed and database caching.
- Understand Amazon ElastiCache for Redis OSS/Valkey and Memcached options at a high level.
- Apply cache-aside, write-through and TTL strategies.
- Design invalidation, stampede protection, failure handling and cache security.

## 1. Why caching exists

A cache stores a reusable copy of data closer to the consumer. A cache hit avoids an expensive origin operation; a cache miss requires the application to fetch data from the source of truth and possibly populate the cache.

Caching is useful for read-heavy workloads, repeated computations, session data, rate-limit counters and static content. It introduces a consistency problem: the cached copy can become stale or be evicted.

## 2. Cache layers on AWS

| Layer | Example | Typical data |
|---|---|---|
| Browser | HTTP cache directives | Static assets and cacheable responses |
| Edge | Amazon CloudFront | Images, bundles, downloads and selected API responses |
| Application process | In-memory cache | Small, local, short-lived data |
| Distributed cache | Amazon ElastiCache for Redis OSS/Valkey or Memcached | Shared hot data, sessions, counters |
| Database acceleration | DynamoDB DAX | Eligible DynamoDB read workloads |

A cache is not automatically the source of truth. Durable business state generally remains in a database or object store.

## 3. Cache-aside pattern

```mermaid
sequenceDiagram
  participant C as Client
  participant A as Application
  participant R as Redis / ElastiCache
  participant DB as Database
  C->>A: Request product
  A->>R: GET product:123
  alt Cache hit
    R-->>A: Cached product
  else Cache miss
    R-->>A: Miss
    A->>DB: Query product 123
    DB-->>A: Product record
    A->>R: SET with TTL
  end
  A-->>C: Product response
```

Cache-aside is straightforward and lets the application control what is cached. The application must define TTLs, cache keys, invalidation and behavior when the cache is unavailable.

## 4. Amazon ElastiCache

ElastiCache provides managed in-memory caching engines. Redis OSS/Valkey-compatible deployments support data structures and capabilities such as strings, hashes, sets, sorted sets, streams and pub/sub, subject to engine and deployment configuration. Memcached is a simpler distributed in-memory cache with a different feature and operational model.

Important design dimensions:
- **Node-based or serverless options:** select based on workload shape, compatibility, scaling and operational needs.
- **Replication and failover:** consider Multi-AZ behavior and data loss semantics for the chosen engine and topology.
- **Sharding / cluster mode:** distributes key space and capacity across shards; key design affects distribution.
- **TLS and authentication:** encrypt traffic and apply supported authentication and network controls.
- **Subnet groups and security groups:** keep cache endpoints private and reachable only from intended workloads.
- **Eviction and memory:** monitor memory, evictions, fragmentation and hot keys.
- **Backups and persistence:** do not assume a cache has database-like durability; verify engine-specific recovery capabilities.

### Cache deployment topology

```mermaid
flowchart TB
  APP1[Application task A] --> EP[ElastiCache endpoint]
  APP2[Application task B] --> EP
  EP --> P[Primary node / shard]
  P -. replication .-> R1[Replica]
  P --> SHARD2[Additional shard when clustered]
  R1 --> MON[Monitoring and failover]
  SHARD2 --> MON
```

Exact topology depends on engine, cluster mode and service configuration. Replicas can improve availability and read distribution where supported; they do not make every write synchronously durable.

## 5. Cache patterns and trade-offs

### Cache-aside
Application reads cache, loads from database on miss and populates cache. Simple and common, but invalidation is application-owned.

### Write-through
Application updates cache as part of a write path, typically coordinating with the data store. It can keep hot data fresh but adds write-path complexity.

### Write-behind / write-back
Application writes to cache and asynchronously persists later. It can reduce write latency but risks data loss and ordering problems; use only when the durability model is explicitly acceptable.

### Read-through
A cache abstraction loads missing data from the backing store. It simplifies callers but requires a supported cache integration or application implementation.

## 6. TTL, invalidation and consistency

TTL bounds how long an entry may remain without refresh. Choose TTL based on freshness requirements and update frequency. TTL is not a substitute for invalidation when stale data is dangerous.

Common strategies:
- Delete or update cache entries after a successful database write.
- Use versioned keys for immutable or versioned content.
- Publish invalidation events to multiple application instances.
- Use short TTLs for rapidly changing data.
- Include tenant and authorization context in cache keys where results differ by user or tenant.

Never cache authorization-sensitive responses under a key that omits the identity or permission dimensions that affect the response.

## 7. Cache stampede and hot-key protection

When a popular key expires, many concurrent requests can all query the database. Mitigate with request coalescing, distributed locks where appropriate, early refresh, randomized TTL jitter, stale-while-revalidate and bounded concurrency.

```mermaid
flowchart TD
  REQ[Concurrent requests for same key] --> CACHE{Cache hit?}
  CACHE -->|Yes| RETURN[Return cached value]
  CACHE -->|No| LOCK[Single-flight / refresh coordination]
  LOCK --> LOAD[One request loads source]
  LOAD --> SET[Populate cache with jittered TTL]
  SET --> RETURN
  LOCK -. other requests wait or receive safe stale value .-> RETURN
```

Locks need expiry and failure handling. Do not let a cache refresh lock become a new single point of failure.

## 8. CloudFront caching

CloudFront caches content at edge locations. Cache behavior is influenced by path patterns, allowed methods, cache policies, origin request policies, headers, cookies, query strings and TTLs.

A cache key should include every request dimension that changes the representation, but avoid unnecessary high-cardinality dimensions that destroy hit ratio. Incorrect cache keys can leak one user's personalized response to another user.

### CDN request path

```mermaid
flowchart LR
  USER[Browser] --> CF[CloudFront]
  CF --> KEY[Cache key evaluation]
  KEY -->|Hit| EDGE[Return cached object]
  KEY -->|Miss| ORIGIN[Origin: S3 / ALB / API]
  ORIGIN --> RESP[Origin response and cache headers]
  RESP --> STORE[Cache eligible response]
  STORE --> USER
```

Use Origin Access Control for private S3 origins where appropriate. Avoid caching authenticated or personalized responses unless the cache policy explicitly isolates all relevant identity dimensions and the security model is verified.

## 9. Failure behavior and observability

A cache outage should not automatically take down the application. Define:
- Whether to fail open to the database or fail closed.
- Maximum fallback concurrency and database protection.
- Connection and command timeouts.
- Retry limits and circuit breakers.
- Acceptable stale-data behavior.
- Cache hit ratio, latency, evictions, memory, connections and error metrics.

Failing open can overwhelm the database. Failing closed can make non-critical functionality unavailable. Decide per operation.

## 10. Common mistakes
- Treating cache contents as durable source-of-truth data.
- Using one global TTL for every data type.
- Forgetting tenant or authorization context in cache keys.
- Caching personalized responses incorrectly at CloudFront.
- Allowing cache stampedes after mass expiry.
- Retrying cache failures without bounds.
- Assuming replicas eliminate all data loss.
- Exposing cache endpoints publicly or skipping TLS/authentication.
- Scaling cache nodes without examining key distribution and hot keys.

## 11. Interview questions and answers

### Q1. What is cache-aside?
**Answer:** The application checks the cache first, reads the source of truth on a miss and populates the cache. It offers control but makes invalidation an application responsibility.

### Q2. What causes cache stampede?
**Answer:** Many requests miss or expire the same hot key simultaneously and overload the backing store. Use request coalescing, jitter, early refresh or stale responses.

### Q3. How do you invalidate cached data?
**Answer:** Delete or update keys after writes, publish invalidation events, use versioned keys or choose TTLs appropriate to freshness. The correct strategy depends on consistency requirements.

### Q4. Is ElastiCache a database?
**Answer:** It is an in-memory data service commonly used as a cache and for selected ephemeral or coordination workloads. Durability and recovery behavior depend on engine and configuration; do not assume it replaces a durable database.

### Q5. What is a CloudFront cache key?
**Answer:** It is the set of request attributes used to determine whether a cached representation can be reused. Missing a representation-changing dimension can cause incorrect responses or data leakage.

### Q6. How should an application behave if Redis is unavailable?
**Answer:** Apply a bounded fallback strategy, protect the database with concurrency limits and timeouts, and decide whether each feature can serve stale data or should fail gracefully.

### Q7. When is DAX useful?
**Answer:** For eligible DynamoDB workloads with read-heavy access patterns where in-memory caching can reduce read latency and repeated reads. It adds another consistency and operational layer.

### Q8. How do you avoid caching one tenant's data for another?
**Answer:** Include tenant and relevant authorization dimensions in the key or cache only tenant-independent data. Perform server-side authorization regardless of cache hit.

## 12. Practical exercises
1. Implement cache-aside for a product API using a Redis-compatible cache and database.
2. Add TTL jitter and request coalescing for a popular key.
3. Design cache invalidation for product price updates.
4. Configure a CloudFront behavior for immutable frontend assets and a separate non-cacheable authenticated API.
5. Simulate cache failure and verify that database fallback remains bounded.

## 13. Key takeaways
- Caches trade freshness and complexity for lower latency and backend load.
- ElastiCache and CloudFront solve different caching problems.
- Cache keys, TTLs and invalidation are correctness and security decisions.
- Stampede protection and bounded fallback protect the source of truth.
- Monitor hit ratio, latency, evictions and downstream impact.

## Further reading
- [Amazon ElastiCache documentation](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html)
- [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [DynamoDB Accelerator (DAX)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.html)
- [CloudFront cache policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html)
