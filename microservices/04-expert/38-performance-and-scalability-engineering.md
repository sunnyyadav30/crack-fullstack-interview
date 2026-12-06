# 38. Performance and Scalability Engineering

## Learning objectives
- Analyze latency, throughput and tail behavior.
- Apply Little's Law and capacity reasoning.
- Understand fan-out, connection pools and queueing.
- Design caching, rate limiting and adaptive concurrency.
- Balance performance, reliability and infrastructure cost.

## 1. Performance dimensions

- Latency: time to complete an operation.
- Throughput: completed operations per unit time.
- Concurrency: operations in flight.
- Saturation: how close a resource is to capacity.
- Tail latency: slow percentiles such as p95 and p99.

Average latency can hide a small but important set of very slow requests. Measure distributions and correlate with dependency and queue time.

## 2. Little's Law

For a stable system: L = λW, where L is average number of items in the system, λ is throughput and W is average time in the system.

If a service handles 200 requests/second and average time in system is 0.1 seconds, average in-flight work is about 20. Increasing latency without controlling concurrency increases in-flight resource use.

Little's Law is a relationship, not a capacity guarantee. Systems must be stable and measurements must use consistent boundaries.

## 3. Fan-out and tail latency

A request that calls many services has a higher chance that at least one dependency is slow. Parallel fan-out reduces additive latency but increases concurrency and partial failure handling. Sequential fan-out increases total latency.

Reduce unnecessary calls, batch reads, use local projections and set an overall deadline.

## 4. Connection pools

Pools limit concurrent database/network connections. Too small a pool creates queueing; too large a pool can overload the database. Size pools across all service replicas, not per process in isolation.

If 30 replicas each open 40 database connections, the database may see 1,200 connections. Coordinate pool sizing, autoscaling and database capacity.

## 5. Caching

Common patterns:
- Cache-aside: application reads cache, loads source on miss and populates.
- Read-through: cache layer loads data.
- Write-through: writes update cache and source under defined semantics.
- Write-behind: cache buffers writes; durability and ordering risks are higher.

Handle TTL, invalidation, cache stampede, penetration and hot keys. Cache only data whose freshness and authorization scope are understood.

## 6. Rate limiting and adaptive concurrency

Rate limiting controls request rate, often with token bucket or leaky bucket algorithms. Distributed rate limiting needs shared state or partitioned quotas and must account for clock/consistency and failure policy.

Adaptive concurrency limits in-flight work based on latency or saturation signals. It can protect dependencies but requires stable control behavior and safe minimum/maximum bounds.

## 7. Capacity and cost

Load test realistic traffic, payloads, key distributions and downstream dependencies. Determine the first bottleneck, safe operating point and headroom. Include cost per request, storage retention, cross-zone traffic and observability overhead.

Autoscaling should not amplify a shared dependency bottleneck. More API pods can create more database connections and worsen overload.

## 8. Common mistakes
- Optimizing averages instead of tail latency.
- Ignoring queueing and in-flight concurrency.
- Over-provisioning database pools.
- Caching sensitive data without tenant-aware keys.
- Cache stampedes after synchronized expiry.
- Scaling callers without downstream capacity.
- Rate limits that reset unpredictably across replicas.
- Load tests that omit realistic data skew.

## 9. Interview questions and answers

**Q1. Latency vs throughput?**  
Latency measures time per operation; throughput measures completed operations per unit time. Improving one can worsen the other under saturation.

**Q2. What does Little's Law tell us?**  
Average in-flight work equals throughput times average time in system for a stable system.

**Q3. Why is p99 important?**  
It reveals slow tail behavior that averages conceal and often drives user-perceived reliability.

**Q4. What is cache stampede?**  
Many requests miss or refresh the same key simultaneously, overwhelming the source. Use request coalescing, jitter, stale-while-revalidate or controlled refresh.

**Q5. Why can larger connection pools hurt?**  
They increase concurrency against a finite database and can cause contention, memory pressure and context switching.

**Q6. What is adaptive concurrency?**  
A controller adjusts allowed in-flight requests based on observed latency/saturation to avoid overloading dependencies.

## 10. Practical exercises
1. Apply Little's Law to a service with measured throughput and latency.
2. Calculate total database connections across an autoscaled fleet.
3. Design a cache strategy for catalog data and user-specific pricing.
4. Implement a token bucket policy and discuss distributed coordination.
5. Run a load test to identify the saturation knee.

**Validation:** Report p50/p95/p99, throughput, concurrency, resource saturation and cost.

## Key takeaways
- Performance requires latency, throughput, concurrency and saturation analysis.
- Tail latency and fan-out shape user experience.
- Pools and autoscaling must be sized across the whole dependency graph.
- Caching needs freshness, invalidation and stampede controls.
- Optimize the bottleneck and include cost in capacity decisions.

## Further reading
- [Google SRE — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [Google SRE — Handling Overload](https://sre.google/sre-book/handling-overload/)
