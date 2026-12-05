# Concurrency: Worker Threads, Child Processes and Cluster

## Learning objectives

Node's event loop makes I/O concurrency efficient, but a single JavaScript isolate cannot execute two JavaScript callbacks simultaneously. CPU-intensive tasks can therefore delay unrelated requests. Node offers worker threads and child processes, while cluster provides a process-based way to run multiple server workers.

After this chapter, you should be able to:
- Distinguish concurrency from parallelism.
- Choose worker threads, child processes, cluster or an external job system.
- Understand message passing, structured cloning and shared memory.
- Design bounded worker pools with timeouts and crash handling.
- Measure the cost and benefit of parallel execution.

## 1. Concurrency versus parallelism

Concurrency means multiple tasks make progress over overlapping periods. A single event loop can coordinate many pending I/O operations, running each JavaScript callback serially. Parallelism means work is executing simultaneously, typically on multiple CPU cores.

```text
One event loop:     task A | task B | task C | task D
Multiple workers:   task A runs alongside task B on another thread
```

Adding async/await does not make a synchronous CPU calculation parallel. It only changes how a function waits for asynchronous results.

## 2. Worker threads

Worker threads execute JavaScript in separate threads with separate V8 isolates. They are useful for CPU-heavy work such as image processing, parsing large datasets, compression or specialized calculations. Workers can communicate through message passing and can share memory through SharedArrayBuffer when synchronization is handled correctly.

```js
// main.mjs
import { Worker } from 'node:worker_threads';

const worker = new Worker(new URL('./worker.mjs', import.meta.url), {
  workerData: { input: 42 }
});

worker.once('message', result => console.log('result:', result));
worker.once('error', error => console.error('worker failed:', error));
worker.once('exit', code => {
  if (code !== 0) console.error('worker exited unexpectedly:', code);
});
```

```js
// worker.mjs
import { parentPort, workerData } from 'node:worker_threads';

function calculate(input) {
  return input * input;
}

parentPort.postMessage(calculate(workerData.input));
```

This minimal example starts one worker for one task. A production service should normally reuse a bounded pool because worker startup and isolate initialization have cost.

## 3. Message passing and memory

Worker messages use structured cloning for supported values. Transferrable objects such as ArrayBuffers can transfer ownership, avoiding a copy in supported cases. SharedArrayBuffer allows multiple threads to access the same memory, but requires synchronization (for example, Atomics) to prevent races.

Use message passing as the default because ownership is easier to reason about. Shared memory is a specialized optimization; it introduces low-level concurrency hazards and should be justified by profiling.

## 4. Bounded worker pools

Do not create one worker per HTTP request. A pool should define:
- Fixed or controlled worker count.
- Bounded waiting queue and admission policy.
- Task timeout and cancellation behavior.
- Worker crash detection and replacement policy.
- Task serialization and result-size limits.
- Graceful pool shutdown and observability.

If the queue is full, reject or shed work instead of allowing unbounded memory growth. A worker pool improves CPU parallelism but does not make the system infinitely scalable.

## 5. Child processes

Child processes provide stronger isolation than worker threads because they have separate process memory and can execute another program. Node's `child_process` APIs include spawn, exec, execFile and fork.

- `spawn` streams stdio and is suitable for long-running commands or large output.
- `exec` runs through a shell and buffers output; shell interpolation of untrusted input is dangerous.
- `execFile` runs an executable without a shell by default and accepts an argument array.
- `fork` starts another Node process with an IPC channel.

Processes have separate heaps and can crash independently, but they consume more memory and IPC/serialization has overhead. Use least privilege, fixed executable paths and argument arrays for subprocess work.

## 6. Cluster and multi-process servers

Cluster allows multiple Node processes to share a server port through Node's cluster mechanisms. Each worker is a separate process with its own event loop and memory. This can use multiple cores for HTTP workloads, but it introduces process management and shared-state requirements.

In modern deployments, a container orchestrator or external process manager may run multiple independent Node processes instead. This often provides clearer isolation and scaling boundaries. Do not choose cluster simply because it exists; compare it with the deployment platform's process model.

## 7. Choosing the execution model

| Workload or requirement | Likely fit | Why |
|---|---|---|
| High-concurrency network I/O | Async APIs on event loop | I/O can progress without one thread per request |
| CPU-heavy JavaScript task | Worker thread pool | Parallel JS execution on cores |
| Run external binary | Child process / spawn | Separate executable and process boundary |
| Fault isolation or different runtime | Child process / service | Separate address space and lifecycle |
| Scale HTTP replicas | Orchestrator/process manager; sometimes cluster | Multiple independent event loops |
| Durable work across restarts | External queue + workers | Persistence, retry and independent scheduling |

If the work must survive a process restart or be distributed across hosts, an in-process worker pool is not enough. Use a durable queue and idempotent job handlers.

## 8. Failure, cancellation and shutdown

A worker can throw, exit unexpectedly or stop responding. The parent should:
- Reject the task assigned to a failed worker.
- Decide whether it is safe to retry.
- Replace the worker with backoff if failures repeat.
- Enforce deadlines and stop accepting work during shutdown.
- Avoid retrying non-idempotent side effects without idempotency protection.

Cancellation is cooperative unless the worker is terminated. Terminating a worker can interrupt its work abruptly, so it is not equivalent to rolling back a database transaction.

## 9. Common mistakes

- Using workers for ordinary asynchronous I/O.
- Assuming async/await parallelizes CPU work.
- Creating an unbounded number of workers or child processes.
- Sending huge object graphs between workers without measuring clone/transfer cost.
- Using shared memory without synchronization.
- Ignoring worker errors and exit events.
- Retrying tasks that may already have committed side effects.
- Assuming process-local caches or sessions are shared across workers.

## 10. Interview questions and answers

### 1. Worker threads versus child processes?

Workers run JavaScript in separate threads and isolates within one process, with message passing and optional shared memory. Child processes have separate address spaces and can run arbitrary executables, providing stronger process isolation at higher memory and IPC cost. Use workers for CPU-heavy JS; use processes for external programs or stronger isolation.

### 2. Why doesn't async/await make CPU-bound JavaScript parallel?

Await only suspends an async function while an awaited promise is pending. A synchronous CPU loop still runs on the current isolate's event-loop thread. Parallel CPU execution requires a worker thread, another process or a separate compute service.

### 3. What failure modes must a worker pool handle?

Worker crashes, hung tasks, queue overload, task timeouts, serialization errors, duplicate execution, shutdown and replacement storms. A pool needs bounded admission, task ownership, metrics and a retry policy based on idempotency.

### 4. When is a queue-backed service better than in-process workers?

When jobs must survive process restarts, be distributed across hosts, support durable retry/dead-letter handling, or scale independently from API replicas. The broker adds latency and operational complexity but provides durable coordination that an in-memory pool cannot.

### 5. When would you use SharedArrayBuffer?

Only when profiling shows message-copy overhead is significant and the workload benefits from shared memory. Shared access requires synchronization with Atomics or another correct protocol. The complexity and risk of data races often outweigh the benefit for ordinary backend tasks.

### 6. How would you prevent CPU-heavy work from degrading API latency?

Separate the work from the request event loop using a bounded worker pool or external job queue. Apply admission control, task deadlines and queue limits, and return an asynchronous job identifier when the work is not suitable for a synchronous request. Measure API tail latency and worker saturation.

## 11. Practical exercises

1. Move a CPU-intensive calculation from the main thread to a worker and compare event-loop delay.
2. Implement a bounded worker pool with queue capacity, timeout and worker replacement.
3. Simulate a worker crash while processing tasks and define which tasks are safe to retry.
4. Compare worker threads and child processes for memory, startup latency and throughput.
5. Design a durable background-job architecture for video processing, including retries, idempotency and dead-letter handling.

## Key takeaways

Use the event loop for I/O concurrency, worker threads for CPU parallelism, child processes for executable/process isolation and durable queues for work that must survive process failure. Every parallel execution model needs bounded capacity, explicit failure handling and observable lifecycle.

## Further reading

- [Node.js Worker Threads](https://nodejs.org/api/worker_threads.html)
- [Node.js Child Processes](https://nodejs.org/api/child_process.html)
- [Node.js Cluster](https://nodejs.org/api/cluster.html)
