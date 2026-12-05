# 14. Scalability, Elasticity and Capacity Planning

## Learning objectives

- Distinguish scalability, elasticity, performance, throughput and capacity.
- Apply vertical and horizontal scaling patterns and understand their limits.
- Design autoscaling policies from workload signals and service objectives.
- Estimate capacity, identify bottlenecks and protect downstream dependencies.

## 1. Core terminology

- **Scalability:** ability of a system to handle increased workload by adding resources or improving efficiency.
- **Elasticity:** ability to provision and release resources as demand changes.
- **Performance:** how efficiently the system responds, commonly measured by latency and throughput.
- **Capacity:** maximum sustainable workload under defined service objectives and failure conditions.
- **Saturation:** a resource is fully utilized or queues are growing because demand exceeds service rate.

A system can be scalable but not elastic if capacity changes require manual intervention. It can be elastic but poorly scalable if adding instances does not increase useful throughput.

## 2. Vertical and horizontal scaling

**Vertical scaling** increases resources on one node (CPU, memory, IOPS). It is simple and may help stateful systems, but has hardware/service limits and can require restart or downtime.

**Horizontal scaling** adds nodes or replicas. It can increase aggregate capacity and fault tolerance, but requires load distribution, statelessness or partitioning, coordination and shared-state design.

```mermaid
flowchart TB
  D[Increasing demand] --> V[Vertical: larger instance]
  D --> H[Horizontal: more instances]
  H --> LB[Load balancer]
  LB --> A1[Instance 1]
  LB --> A2[Instance 2]
  LB --> A3[Instance N]
```

Neither approach is universally superior. A database may scale reads with replicas and writes with sharding or partitioning, while a stateless API often scales horizontally.

## 3. Bottlenecks and the end-to-end system

A request path may include load balancer, API, cache, database, queue and external APIs. The slowest or most constrained dependency can cap overall throughput.

If an API tier doubles from 100 to 200 requests/second but its database can sustain only 120, the database becomes the bottleneck. Adding more API instances may increase connection contention rather than useful throughput.

Use:
- Load and stress tests with realistic payloads and data distributions.
- p50, p95 and p99 latency, not averages alone.
- CPU, memory, disk I/O, network, connection pools and queue depth.
- Database lock waits, query latency and cache hit ratio.
- Dependency rate limits and quotas.

## 4. Autoscaling signals and policies

Common signals:
- CPU or memory utilization for compute-bound services.
- Requests per second per instance for web services.
- Queue depth or oldest-message age for workers.
- Concurrent requests, active connections or custom business metrics.
- Scheduled or predictive scaling for known demand patterns.

A useful autoscaling policy includes:
1. Minimum and maximum capacity.
2. Target metric and target value.
3. Scale-out and scale-in stabilization windows.
4. Cooldowns or rate limits to avoid oscillation.
5. Health-aware instance replacement.
6. Quota and downstream capacity checks.

Do not scale only on CPU if the bottleneck is database connections, queue age or external API throttling. Scale-in should be slower or more conservative when work is in flight.

## 5. Capacity planning example

Suppose expected peak load is 900 requests/second. A representative load test shows one instance sustains 150 requests/second while meeting the p95 latency target. With a 30% headroom factor:

`Required instances = ceil((900 / 150) × 1.30) = 8`

This is a starting estimate, not a guarantee. Re-test with one instance unavailable, realistic dependency limits, uneven traffic and deployment surge capacity. Include growth and burst assumptions.

## 6. Little's Law and queueing intuition

Little's Law states:

`L = λ × W`

Where:
- (L) is the average number of items in the system.
- (λ) is the average arrival/completion rate.
- (W) is average time spent in the system.

If a service receives 200 requests/second and average time in the system is 0.25 seconds, average in-flight requests are about 50. This helps estimate concurrency, but averages can hide tail latency and burst behavior.

When arrival rate persistently exceeds service rate, queues grow without bound unless work is shed, delayed or capacity increases.

## 7. Caching, partitioning and load shedding

Caching reduces repeated work but introduces invalidation, staleness and cache stampede risks. Use TTL jitter, request coalescing, bounded stale serving and explicit cache keys.

Partitioning distributes data or work across shards/partitions. Choose partition keys that avoid hot partitions and support query patterns. Repartitioning and cross-shard queries add complexity.

Load shedding protects critical operations when the system is saturated. Prefer explicit admission control, priority queues, rate limits and graceful degradation over allowing every request to time out.

## 8. Cost and scaling trade-offs

Autoscaling can reduce idle cost, but rapid scale-out may create expensive peaks or overwhelm dependencies. Consider:
- Minimum baseline and warm capacity.
- Instance startup and image-pull time.
- Reserved/committed capacity versus on-demand burst.
- Data transfer and per-request managed-service charges.
- Scale-to-zero latency and cold-start impact.
- Maximum concurrency and account quotas.

## 9. Common mistakes

- Assuming more application instances always increase throughput.
- Scaling on a metric unrelated to the bottleneck.
- Ignoring startup time and warm-up when defining scaling thresholds.
- Scaling consumers without increasing database or external-service capacity.
- Using aggressive scale-in while jobs are processing.
- Testing only average load and ignoring bursts, p99 latency and failure headroom.

## 10. Interview questions and answers

1. **Scalability vs elasticity?** Scalability is the ability to handle increased load; elasticity is automatic or rapid adjustment of resources as load changes.
2. **Vertical vs horizontal scaling?** Vertical adds resources to one node; horizontal adds nodes and distributes work.
3. **What is a hot partition?** A partition receiving disproportionate traffic, limiting throughput despite spare capacity elsewhere.
4. **How do you choose an autoscaling metric?** Select a metric correlated with user demand and the actual bottleneck, then validate with load tests.
5. **What is Little's Law?** Average in-system work equals arrival rate multiplied by average time in system.
6. **Why can autoscaling cause an outage?** Scale-out can overwhelm databases, quotas or downstream APIs; synchronized retries can amplify load.

## 11. Practical exercises

1. Given a service benchmark and a peak traffic forecast, calculate baseline capacity with headroom and one-node failure tolerance.
2. Design autoscaling for an API and a queue worker. Choose metrics, thresholds, min/max, stabilization and dependency safeguards.
3. Load-test a sample service and identify the first bottleneck using latency percentiles and resource telemetry.
4. Design graceful degradation and load shedding for a service whose recommendation dependency is unavailable.

## Key takeaways

- Capacity is an end-to-end property; the weakest dependency limits useful throughput.
- Horizontal scaling requires architecture that supports distribution and replacement.
- Autoscaling policies need meaningful signals, stabilization and downstream protection.
- Plan for headroom, failure, burst behavior and cost—not just average utilization.

## Further reading

- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
- [AWS Well-Architected Framework — Performance Efficiency](https://docs.aws.amazon.com/wellarchitected/latest/performance-efficiency-pillar/welcome.html)
