# Performance Optimization, Profiling and Event-Loop Diagnostics

## Learning objectives

Measure bottlenecks and optimize Node services using evidence rather than intuition.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- Measure latency percentiles, throughput, error rate, CPU, memory, event-loop delay and dependency latency. Averages can hide tail-latency problems; compare p50, p95 and p99.
- CPU profiles and flame graphs show where CPU time is spent. Heap snapshots and allocation profiles help identify memory retention and allocation churn. Event-loop delay helps identify callbacks that block progress.
- Optimize the bottleneck: algorithmic complexity, serialization, regex behavior, synchronous I/O, excessive logging, connection reuse, batching or downstream latency.
- Benchmark with representative payloads, concurrency, warm-up, realistic dependencies and controlled environments. Compare before and after; include regressions and confidence limits.

## Internal working

```text
symptom -> instrument -> form hypothesis
       -> profile / reproduce -> change one factor
       -> benchmark -> canary -> verify production metrics
```

## Practical example

```js
import { monitorEventLoopDelay } from 'node:perf_hooks';
const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();
setInterval(() => {
  console.log({ p99Ms: histogram.percentile(99) / 1e6 });
  histogram.reset();
}, 10_000).unref();
```

## Production considerations and trade-offs

Do not optimize based on a single local benchmark. Protect the system with load shedding and resource limits before pushing throughput. Watch tail latency and saturation, not only average response time.

## Interview questions

1. **How would you diagnose high p99 latency with normal CPU utilization?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **What does a flame graph show?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **How can logging cause performance problems?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **How do you design a representative load test?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Create a CPU-bound endpoint, capture a CPU profile, optimize it and compare throughput, p95/p99 and event-loop delay.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- Performance hooks: https://nodejs.org/api/perf_hooks.html
- Diagnostics: https://nodejs.org/api/diagnostics_channel.html
