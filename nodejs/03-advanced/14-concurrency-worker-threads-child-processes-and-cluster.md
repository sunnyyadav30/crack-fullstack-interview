# Concurrency: Worker Threads, Child Processes and Cluster

## Learning objectives

Choose the right execution model for CPU-bound work, isolation and multi-core utilization.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- A Node process can handle many I/O operations concurrently while JavaScript callbacks on one isolate execute serially. Concurrency is not synonymous with parallel execution.
- Worker threads run JavaScript in separate threads and can exchange messages or share selected memory. They are useful for CPU-intensive JavaScript when the cost of messaging and coordination is justified.
- Child processes provide process isolation and can run other programs. Cluster uses multiple processes that can share a server port, but introduces coordination, memory duplication and deployment complexity.
- Use bounded worker pools instead of creating a worker per request. Define cancellation, task timeouts, queue limits, crash recovery and serialization costs.

## Internal working

```text
main event loop -> bounded task queue
                       |
              +--------+--------+
              |        |        |
           worker 1 worker 2 worker N
              |        |        |
              +--- results/messages ---+
```

## Practical example

```js
// main.mjs
import { Worker } from 'node:worker_threads';
const worker = new Worker(new URL('./worker.mjs', import.meta.url));
worker.postMessage({ task: 'compute', value: 42 });
worker.once('message', result => console.log(result));
```

## Production considerations and trade-offs

Keep latency-sensitive request handling separate from CPU-heavy jobs. Prefer a durable external job queue when work must survive process restarts or be distributed across hosts.

## Interview questions

1. **Worker threads versus child processes?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **Why doesn't async/await make CPU-bound JavaScript parallel?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **What failure modes must a worker pool handle?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **When is a queue-backed service better than in-process workers?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Implement a bounded worker pool for CPU-intensive hashing; measure event-loop delay with and without workers and simulate worker crashes.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- Worker threads: https://nodejs.org/api/worker_threads.html
- Child processes: https://nodejs.org/api/child_process.html
- Cluster: https://nodejs.org/api/cluster.html
