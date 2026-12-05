# Event Loop, Call Stack and Task Queues

## Learning objectives

The event loop is central to Node.js concurrency. Understanding it lets you predict asynchronous behavior, explain why a server can handle many I/O-bound requests with one JavaScript thread, and diagnose latency caused by long-running callbacks.

After this chapter, you should be able to:
- Explain the call stack, event loop phases and callback queues.
- Distinguish timers, poll callbacks, setImmediate, promise microtasks and process.nextTick.
- Predict common ordering examples without relying on timing folklore.
- Explain starvation and event-loop delay and how to measure them.

## 1. Call stack and run-to-completion

JavaScript executes synchronous code on a call stack. A function call pushes a frame; returning removes it. A callback cannot interrupt a currently running JavaScript function. This run-to-completion behavior makes ordinary synchronous code easier to reason about, but it also means a long loop or expensive JSON parse blocks other JavaScript callbacks in that isolate.

Asynchronous APIs arrange for a callback or promise continuation to become eligible later. The event loop coordinates when eligible callbacks run after the current JavaScript stack has cleared.

## 2. Node event-loop phases

At a high level, libuv's event loop advances through phases:

1. **Timers:** callbacks for timers whose thresholds have elapsed.
2. **Pending callbacks:** certain system-level callbacks deferred from a previous loop iteration.
3. **Idle/prepare:** internal phases.
4. **Poll:** retrieve new I/O events and run I/O-related callbacks; may wait when appropriate.
5. **Check:** callbacks registered by `setImmediate()`.
6. **Close callbacks:** some close events, such as socket close callbacks.

This is a useful conceptual model, not a promise that every callback runs at an exact wall-clock time. Timer delays are thresholds, not deadlines. Operating-system scheduling, callback duration and I/O readiness affect when work actually runs.

```mermaid
flowchart TD
  A[Timers] --> B[Pending callbacks]
  B --> C[Idle / prepare]
  C --> D[Poll: I/O callbacks and wait]
  D --> E[Check: setImmediate]
  E --> F[Close callbacks]
  F --> A
```

## 3. Microtasks and nextTick

Promise reactions (`.then`, `.catch`, `.finally`) are scheduled as microtasks. Node also provides `process.nextTick()`, a Node-specific queue with priority behavior relative to the normal event-loop phases. In typical Node execution, nextTick callbacks are processed before promise microtasks at the relevant checkpoint; both run before the loop proceeds to another phase.

```js
console.log('sync start');

process.nextTick(() => console.log('nextTick'));
Promise.resolve().then(() => console.log('promise'));

setTimeout(() => console.log('timer'), 0);
setImmediate(() => console.log('immediate'));

console.log('sync end');
```

The synchronous output is first. The nextTick and promise callbacks run before the event loop advances to timer/check callbacks. At top level, the relative order of a zero-delay timer and setImmediate is not a reliable synchronization contract. Inside an I/O callback, setImmediate commonly runs before a timer scheduled in that callback because the loop proceeds to the check phase after poll.

Do not write application logic that depends on a particular timer-versus-immediate ordering at top level.

## 4. Why recursive nextTick can starve I/O

Node drains the nextTick queue before moving on. If a callback continually schedules another nextTick callback, the queue may never empty, preventing the event loop from reaching I/O phases. Promise microtask chains can also create starvation if they continually enqueue more work.

```js
function starve() {
  process.nextTick(starve);
}
// Do not run this in a production process.
```

Use nextTick only when you need to defer work until the current operation has completed but before the event loop proceeds. For cooperative yielding, break CPU work into bounded chunks and schedule the next chunk with an appropriate mechanism, or move CPU work to a worker thread.

## 5. Timers are not precise clocks

`setTimeout(fn, 10)` means the callback becomes eligible after the delay threshold; it does not guarantee execution exactly ten milliseconds later. If the event loop is busy for 100ms, the callback cannot run until JavaScript becomes available. Use a monotonic clock such as `performance.now()` for elapsed-time measurement rather than wall-clock time, which can jump due to clock adjustments.

## 6. Event-loop blocking and tail latency

Suppose one request performs a 200ms synchronous computation. Every other request whose callback needs that same event-loop thread waits behind it, even if their network I/O has completed. This can create a sharp increase in p95/p99 latency while average CPU utilization appears moderate.

Common blockers:
- Large synchronous JSON serialization or parsing.
- CPU-heavy loops and cryptographic operations called synchronously.
- Catastrophic regular-expression backtracking.
- Synchronous filesystem calls.
- Large batches of promise callbacks with no yielding.

The remedy depends on the workload: optimize or chunk the algorithm, use streams, move CPU-bound work to workers, or isolate it in another service.

## 7. Measuring event-loop delay

Node's `perf_hooks` module can measure event-loop delay:

```js
import { monitorEventLoopDelay } from 'node:perf_hooks';

const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();

setInterval(() => {
  console.log({
    meanMs: Number(histogram.mean) / 1e6,
    p99Ms: Number(histogram.percentile(99)) / 1e6,
    maxMs: Number(histogram.max) / 1e6
  });
  histogram.reset();
}, 10_000).unref();
```

This measures delay in nanoseconds; converting to milliseconds requires dividing by one million. Interpret it alongside request latency, CPU, GC pauses, worker-pool queueing and downstream latency. A single metric rarely identifies the root cause by itself.

## 8. Common mistakes

- Assuming setTimeout(0) means immediate execution.
- Treating top-level setImmediate/timer order as deterministic.
- Confusing promise microtasks with libuv's I/O phases.
- Using nextTick recursively as a general scheduling mechanism.
- Assuming asynchronous I/O prevents CPU-bound JavaScript from blocking the event loop.
- Diagnosing every latency issue as an event-loop issue without measuring downstream services and thread-pool contention.

## 9. Interview questions and answers

### 1. Explain the event loop phases.

The event loop is a libuv mechanism that coordinates timers, certain pending callbacks, polling for I/O, setImmediate callbacks and close callbacks. JavaScript callbacks run on the event-loop thread. The phases explain broad scheduling behavior, but actual execution time depends on callback duration, I/O readiness and OS scheduling.

### 2. Compare process.nextTick, Promise microtasks and setImmediate.

nextTick is a Node-specific queue processed at checkpoints before the loop proceeds; promise reactions use the microtask queue; setImmediate schedules a callback in the check phase. nextTick and microtasks can starve I/O if they continually enqueue more work. setImmediate is often useful to yield to the event loop after an I/O callback.

### 3. Why is setTimeout(fn, 0) not immediate?

Timers specify a minimum threshold before a callback becomes eligible. The callback still waits for the current JavaScript stack and scheduling rules. If the event loop is blocked or the system is busy, the callback runs later than the threshold.

### 4. Why can recursive nextTick callbacks starve I/O?

Node drains the nextTick queue before advancing to normal event-loop phases. A callback that continually schedules another nextTick keeps the queue non-empty, so poll and other phases do not get a chance to run. Break work into chunks and yield instead.

### 5. How do you diagnose event-loop blocking in production?

Measure event-loop delay and utilization, correlate them with request latency and CPU profiles, and capture flame graphs or diagnostic reports during load. Inspect synchronous APIs, large computations, regexes, serialization and GC. Compare with downstream latency and libuv pool metrics to avoid attributing every delay to the event loop.

### 6. Can two JavaScript callbacks execute simultaneously on one Node event loop?

No. A single JavaScript isolate executes one callback at a time on its event-loop thread. Parallel JavaScript execution requires separate isolates such as worker threads or separate processes. I/O operations may progress concurrently outside that JavaScript thread.

## 10. Practical exercises

1. Predict the output of snippets mixing synchronous logs, nextTick, promises, timers and setImmediate; explain which orderings are guaranteed.
2. Schedule setImmediate and setTimeout from inside an I/O callback and compare the result with top-level scheduling.
3. Measure event-loop delay while running a synchronous CPU loop; repeat after chunking the work.
4. Create a deliberately recursive microtask chain in a disposable process and observe how it affects a timer.
5. Profile a JSON-heavy endpoint under load and identify whether parsing or serialization dominates latency.

## Key takeaways

The event loop coordinates callbacks; it does not make CPU-heavy JavaScript parallel. Understand the queues and phases, but build correctness around explicit asynchronous dependencies rather than timing assumptions. Measure event-loop delay to identify when a process is unable to service ready work promptly.

## Further reading

- [Node.js event loop, timers and nextTick](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
- [Node.js timers API](https://nodejs.org/api/timers.html)
- [perf_hooks API](https://nodejs.org/api/perf_hooks.html)
- [libuv design overview](https://docs.libuv.org/en/v1.x/design.html)
