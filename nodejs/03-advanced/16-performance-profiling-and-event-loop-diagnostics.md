# Performance Optimization, Profiling and Event-Loop Diagnostics

## Learning objectives

Performance engineering starts with a measurable user-visible symptom and ends with evidence that a change improved the system under realistic load. Optimizing a Node service without understanding its bottleneck can increase complexity while making latency or reliability worse.

After this chapter, you should be able to:
- Define service performance using latency, throughput and saturation.
- Interpret percentiles and distinguish application from dependency latency.
- Use CPU profiles, flame graphs, heap diagnostics and event-loop metrics.
- Design representative benchmarks and load tests.
- Apply optimization techniques without sacrificing correctness or operability.

## 1. Define the performance problem

Useful dimensions:
- **Latency:** time for one operation; examine p50, p90, p95 and p99.
- **Throughput:** completed requests or jobs per unit time.
- **Error rate:** failures and timeouts under load.
- **Saturation:** how close a constrained resource is to capacity (CPU, memory, connections, queue depth).
- **Efficiency:** resources consumed per unit of useful work.

Average latency can hide tail problems. A small percentage of requests waiting behind a blocked event loop, slow database query or saturated connection pool can dominate p99 while the mean looks acceptable.

## 2. Follow the request critical path

Instrument a request as a sequence of spans: queue wait, authentication, database acquisition, query, downstream HTTP, serialization and response write. The total latency is shaped by the critical path, not necessarily the sum of every parallel operation.

```mermaid
flowchart LR
  A[Request received] --> B[Auth]
  B --> C[DB acquire]
  C --> D[Query]
  B --> E[External API]
  D --> F[Merge / serialize]
  E --> F
  F --> G[Response]
```

If database acquisition is slow, optimizing JSON serialization will not solve the dominant wait. Use traces and structured timings to locate where the time is spent.

## 3. CPU profiling and flame graphs

A CPU profile samples stack traces while the process runs. A flame graph aggregates samples: wider stacks represent more sampled CPU time, not necessarily longer wall-clock latency for every request. Look for expensive functions, repeated serialization, hot loops, regex behavior, synchronous compression or excessive framework overhead.

A useful workflow:
1. Reproduce the issue with representative payloads and concurrency.
2. Capture a CPU profile during the workload.
3. Inspect the widest relevant stacks and call paths.
4. Form a hypothesis and change one factor.
5. Repeat the same workload and compare throughput and latency percentiles.

Do not optimize a function merely because it appears in a flame graph; determine whether it is on the critical path and whether the cost is avoidable.

## 4. Event-loop delay and utilization

Event-loop delay measures how late the loop runs relative to expected scheduling. It can reveal long synchronous callbacks, CPU contention or pauses that delay callback execution.

```js
import { monitorEventLoopDelay, performance } from 'node:perf_hooks';

const delay = monitorEventLoopDelay({ resolution: 20 });
delay.enable();

let previous = performance.eventLoopUtilization();

setInterval(() => {
  const current = performance.eventLoopUtilization();
  const interval = performance.eventLoopUtilization(current, previous);
  previous = current;

  console.log({
    p99DelayMs: delay.percentile(99) / 1e6,
    maxDelayMs: delay.max / 1e6,
    eventLoopUtilization: interval.utilization
  });
  delay.reset();
}, 10_000).unref();
```

Interpret these metrics with CPU, request latency and dependency timings. High event-loop utilization may be expected for a CPU-heavy workload; high delay indicates scheduling lag. A low event-loop delay does not prove the service is healthy if it is waiting on a saturated database or worker pool.

## 5. Memory and allocation profiling

Heap snapshots help identify retained objects and retaining paths. Allocation profiling helps find high allocation rates and churn. Compare heapUsed, external, arrayBuffers and RSS. Large temporary allocations can cause GC pressure even if the process does not leak.

Heap snapshots can pause the process and contain sensitive data. Use controlled environments, access controls and secure retention policies.

## 6. Common Node performance bottlenecks

- Synchronous CPU work on the event loop.
- Large JSON parsing/serialization.
- Unbounded promise fan-out or queue growth.
- Missing stream backpressure.
- Connection pools that are too small (queueing) or too large (downstream overload).
- Repeated TLS/TCP setup instead of safe connection reuse.
- Excessive logging or synchronous log transports.
- Inefficient algorithms and repeated database queries.
- GC pressure from allocation churn or memory retention.
- Container CPU throttling and memory limits.

Choose the remedy based on evidence: algorithm improvement, batching, streaming, worker threads, caching, connection reuse, reduced allocation, query/index changes or admission control.

## 7. Benchmark design

A credible benchmark defines:
- Hardware/runtime/container and Node version.
- Dataset and payload distribution.
- Warm-up period and measurement duration.
- Concurrency model and request mix.
- Dependency behavior (real, mocked or controlled).
- Throughput, latency percentiles, errors and resource metrics.
- Repeated runs and variability.

Microbenchmarks are useful for isolated questions but can mislead due to JIT warm-up, dead-code elimination, CPU scaling, GC and unrealistic input distribution. Always validate the change with an end-to-end workload.

## 8. Optimize without destabilizing production

Use staged rollouts, canaries and rollback criteria. Protect dependencies with timeouts, bounded queues and load shedding. A faster endpoint that overwhelms the database or increases error rate is not an improvement.

Set performance budgets for critical paths and track regressions. Optimize the highest-value bottleneck first and avoid speculative micro-optimizations that make code harder to maintain.

## 9. Interview questions and answers

### 1. How would you diagnose high p99 latency with normal CPU utilization?

Break down request spans and compare event-loop delay, connection-pool wait, downstream latency, queue depth and network timing. The service may be waiting on I/O, a saturated pool or lock contention even when CPU is low. Compare percentiles per dependency and inspect traces for the slow tail.

### 2. What does a flame graph show?

It aggregates sampled stack traces. The width of a stack frame represents the proportion of samples containing that frame, which approximates CPU time. It helps identify hot call paths, but it does not directly show wall-clock latency or prove that a function is the root cause of a user-visible delay.

### 3. How can logging hurt performance?

Synchronous or high-volume logging can block the event loop, consume CPU, allocate large objects and saturate disk/network transports. Logging every request body can also leak sensitive data. Use structured, bounded, asynchronous transports where appropriate, sample high-volume events and avoid expensive serialization on hot paths.

### 4. How do you design a representative load test?

Model realistic request mix, payload sizes, concurrency, think time and downstream behavior. Warm the runtime, run long enough to observe GC and steady state, measure percentiles, throughput, errors and saturation, and repeat under controlled conditions. Test overload and recovery, not only peak throughput.

### 5. What is the difference between event-loop delay and utilization?

Delay measures how late the event loop executes scheduled work; utilization estimates the fraction of time the loop is active. High utilization can be expected under busy workloads. High delay indicates work is not being serviced promptly. Both need context from CPU and I/O metrics.

### 6. When should CPU work move to worker threads?

When profiling shows CPU-intensive JavaScript is blocking the event loop and the work can be partitioned with acceptable messaging overhead. Use a bounded pool and compare end-to-end latency. Worker threads do not solve a slow database or an unbounded request queue.

## 10. Practical exercises

1. Create a CPU-heavy endpoint and capture a CPU profile; identify the dominant call path.
2. Add event-loop delay and utilization metrics; compare under I/O-heavy and CPU-heavy workloads.
3. Introduce a slow database dependency and determine why p99 rises while CPU remains low.
4. Benchmark a streaming implementation against whole-file buffering using representative data.
5. Run a canary-style experiment comparing two implementations and define rollback thresholds based on latency and errors.

## Key takeaways

Measure the critical path before optimizing. Percentiles, traces, profiles, event-loop metrics and saturation indicators reveal different bottlenecks. Validate improvements with representative workloads and protect production through staged rollout and explicit resource limits.

## Further reading

- [Node.js Performance Hooks](https://nodejs.org/api/perf_hooks.html)
- [Node.js Diagnostics](https://nodejs.org/en/learn/diagnostics)
- [Node.js Profiling](https://nodejs.org/en/learn/getting-started/profiling)
- [Clinic.js](https://clinicjs.org/)
- [Google SRE Workbook: Eliminating Toil and Performance](https://sre.google/workbook/)
