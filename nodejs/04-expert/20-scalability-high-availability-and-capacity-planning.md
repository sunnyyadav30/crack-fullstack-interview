# Scalability, High Availability and Capacity Planning

## Learning objectives

A Node.js service scales when it can handle increasing demand without violating latency, correctness or availability goals. Adding replicas is only one part of the problem: shared databases, caches, queues and external APIs often become the limiting resources.

After this chapter, you should be able to:
- Explain vertical and horizontal scaling and their trade-offs.
- Estimate service capacity from workload and resource budgets.
- Design stateless replicas, health checks and failure domains.
- Protect systems during overload with admission control and graceful degradation.
- Reason about autoscaling delays, downstream capacity and high availability.

## 1. Scaling dimensions

**Vertical scaling** increases CPU, memory or I/O capacity on one instance. It is operationally simple initially but has hardware/instance limits and can create a larger failure unit.

**Horizontal scaling** adds instances. It increases aggregate capacity and can improve availability, but requires load balancing, shared state strategy, distributed coordination and careful deployment.

Node can use multiple cores through multiple processes or worker threads, but the right choice depends on workload. For an HTTP service, multiple independent replicas behind a load balancer are often the simplest scaling unit. Keep request handlers stateless where possible; store sessions, jobs and durable state in shared systems.

## 2. Capacity planning begins with assumptions

Estimate:
- Average and peak requests per second (RPS).
- Request mix and payload sizes.
- CPU time per request and expected CPU utilization target.
- Memory per process and per in-flight request.
- Concurrent connections and connection lifetimes.
- Database queries and connection limits.
- Cache hit rate and backend load.
- Queue production/consumption rate.
- Peak-to-average ratio, burst duration and growth.

A first-order CPU estimate:

```text
CPU cores required ≈ (requests/second × CPU seconds/request) / target utilization
```

For example, 1,000 RPS at 4ms CPU per request consumes about 4 CPU-seconds per second, or roughly 4 fully utilized cores. At a 60% target utilization, the estimate is about 6.7 cores before headroom and workload variance. This estimate ignores I/O wait, GC, runtime overhead, request mix and throttling; validate with load tests.

## 3. Little's Law and concurrency

Little's Law relates average in-system work to throughput and time:

[
L = lambda W
]

If a service handles 500 requests per second and average time in the system is 200ms, average in-flight requests are approximately 100. This helps estimate concurrency and memory/connection demand. Use consistent units and understand that averages do not describe burst peaks or tail behavior.

## 4. Aggregate downstream capacity

Each Node replica may have a database pool. If 10 replicas each allow 30 connections, the service can attempt 300 connections. Autoscaling the API may therefore overload the database even while improving frontend request capacity.

Capacity planning must include all replicas, worker processes, scheduled jobs and other services that use the same dependency. Use connection budgets, rate limits and separate workload pools.

## 5. High availability and failure domains

Availability requires more than multiple replicas. Consider:
- Instance and process failure.
- Availability-zone and regional failure.
- Load balancer and DNS dependencies.
- Database primary/replica behavior and failover.
- Cache and broker availability.
- Deployment and configuration errors.
- Credential, certificate and secret-store availability.

Replicas in one failure domain do not protect against a zone outage. Redundancy also introduces consistency and failover complexity. Choose availability targets based on product requirements and cost.

## 6. Liveness, readiness and startup

- **Liveness:** is the process alive and able to make progress? A failed liveness probe may trigger restart.
- **Readiness:** should this instance receive new traffic? An instance may be alive but not ready because it is starting, draining or missing a critical dependency.
- **Startup probe:** allows slow initialization without prematurely failing liveness checks.

Do not make liveness depend on every downstream service. If a database outage causes all replicas to fail liveness and restart continuously, the system may turn a dependency outage into a restart storm. Readiness should reflect whether the instance can safely serve its intended traffic.

## 7. Overload protection and autoscaling

Autoscaling reacts after metrics cross thresholds and takes time to provision capacity. It cannot handle every sudden burst. Use:
- Bounded queues and concurrency.
- Admission control and per-tenant quotas.
- Load shedding for low-priority work.
- Backpressure on streams and background jobs.
- Rate limits on expensive operations.
- Graceful degradation for optional dependencies.
- Circuit breakers and deadlines.

Prefer failing quickly with a clear response over accepting unlimited work that will time out and consume resources.

## 8. Graceful degradation

Degrade optional capabilities rather than core correctness. Examples:
- Serve cached public catalog data if the catalog source is temporarily unavailable.
- Disable nonessential recommendations when the recommendation service fails.
- Queue a report-generation job instead of performing it synchronously.
- Reject new low-priority batch jobs when the queue is saturated.

Never serve stale or partial data where correctness or safety requires current authoritative state, such as financial balances or authorization decisions.

## 9. Interview questions and answers

### 1. How would you scale a stateful Node application horizontally?

Identify state held in process memory: sessions, caches, in-flight jobs and websocket presence. Move durable/shared state to appropriate external systems, use sticky sessions only when justified, and ensure idempotent request handling. Add replicas behind a load balancer, then measure database, cache and queue capacity as replicas increase.

### 2. How do you estimate the number of replicas?

Estimate CPU demand from RPS and CPU time per request, then account for target utilization and headroom. Check memory per replica, concurrent connection limits and downstream capacity. Validate with realistic load tests and p95/p99 latency. Replica count is constrained by the first saturated resource, not CPU alone.

### 3. Why can aggressive autoscaling worsen a database outage?

New replicas create more connection pools and more concurrent queries. If the database is already overloaded, scaling the API can increase pressure and prolong recovery. Use aggregate connection budgets, admission control, circuit breakers and scaling signals that include downstream health.

### 4. How do you design graceful degradation?

Classify dependencies as critical or optional, define fallback semantics and freshness requirements, and isolate optional work with bulkheads. Serve stale data only where product correctness permits it. Make degradation visible through metrics and clear client behavior.

### 5. Why are readiness and liveness different?

Liveness determines whether a process should be restarted; readiness determines whether it should receive traffic. A process can be alive but not ready during startup or shutdown. Coupling liveness to a shared dependency can cause mass restarts during a dependency outage.

### 6. How does Little's Law help capacity planning?

It relates average in-flight work to throughput and average time in the system. It helps estimate concurrent requests and resource needs. It does not capture burst peaks or tail latency, so combine it with load tests and percentile measurements.

## 10. Practical exercises

1. Capacity-plan an API for a stated peak RPS and CPU/request budget; estimate cores, replicas and headroom.
2. Calculate aggregate database connections for a fleet with API replicas, workers and background jobs.
3. Design liveness/readiness/startup probes and explain their behavior during a database outage and graceful shutdown.
4. Load-test an API with a bounded queue and compare it with an unbounded queue under overload.
5. Create a failure-mode table for instance, zone, database, cache and broker failures with expected degradation behavior.

## Key takeaways

Scale the complete system, not only the Node process. Capacity estimates must include downstream limits, concurrency and failure domains. Horizontal scaling works best with explicit state ownership, health semantics, overload protection and tested degradation paths.

## Further reading

- [Node.js Cluster](https://nodejs.org/api/cluster.html)
- [Google SRE: Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Google SRE: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
