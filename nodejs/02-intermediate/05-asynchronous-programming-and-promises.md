# Asynchronous Programming, Callbacks and Promises

## Learning objectives

Asynchronous programming lets a Node.js process coordinate work that completes later—network requests, filesystem operations, timers and database queries—without holding the JavaScript call stack open while waiting. The hard part is not syntax; it is controlling ordering, failures, cancellation, concurrency and resource usage.

After this chapter, you should be able to:
- Explain callbacks, promises and async/await in terms of state and continuation.
- Compose independent and dependent operations correctly.
- Distinguish fail-fast aggregation from collecting every outcome.
- Bound fan-out, propagate cancellation and implement timeouts.
- Diagnose unhandled rejections and common async control-flow bugs.

## 1. What asynchronous means in Node

JavaScript executes one piece of JavaScript at a time on an isolate's main thread. An asynchronous API starts or registers work and returns control to the caller. When the operation completes, the runtime arranges for a callback or promise continuation to run later.

Asynchronous does not mean that the JavaScript callback is running in parallel with other JavaScript. The underlying work may be performed by the operating system, a libuv worker thread, a remote service or another process. The distinction matters: asynchronous I/O can support high concurrency, but CPU-heavy JavaScript still occupies the event loop.

## 2. Callbacks and error-first convention

A callback is a function supplied to another function to be invoked when an operation reaches a particular point.

```js
import { readFile } from 'node:fs';

readFile('settings.json', 'utf8', (error, text) => {
  if (error) {
    console.error('Could not read settings:', error);
    return;
  }
  console.log(JSON.parse(text));
});
```

Node's traditional error-first convention passes an error as the first argument and result values after it. The caller must handle the error before using the result. Nested callbacks can become difficult to follow when each step depends on the previous result; this is often called callback nesting or callback hell. The deeper problem is fragmented control flow and inconsistent error propagation, not the number of indentation levels alone.

## 3. Promises as state machines

A Promise represents a result that may not be available yet. It is either pending, fulfilled with a value, or rejected with a reason. A settled promise does not settle again.

```js
import { readFile } from 'node:fs/promises';

readFile('settings.json', 'utf8')
  .then(text => JSON.parse(text))
  .then(settings => console.log(settings.port))
  .catch(error => console.error('Startup configuration failed', error));
```

Calling `.then()` returns a new promise. A returned value fulfills the next promise; a thrown exception or returned rejected promise rejects it. This is how a chain propagates results and errors. A common mistake is starting asynchronous work inside `.then()` without returning its promise, which detaches it from the chain.

## 4. async and await

An `async` function always returns a promise. Returning a value fulfills that promise; throwing rejects it. `await` pauses the async function's continuation until the awaited value settles. It does not block the entire event loop.

```js
async function loadProfile(userId) {
  const user = await getUser(userId);
  if (!user) return null;

  const preferences = await getPreferences(user.id);
  return { user, preferences };
}
```

This is sequential because the second operation depends on the first result. If the calls are independent, sequential awaits unnecessarily add their latencies:

```js
async function loadDashboard(userId) {
  const [user, notifications] = await Promise.all([
    getUser(userId),
    getNotifications(userId)
  ]);
  return { user, notifications };
}
```

Use `try/catch` where you can meaningfully handle or translate an error. Do not catch an error only to log it and return a success-shaped fallback unless that is an explicit product requirement.

## 5. Promise combinators and their semantics

| API | Settlement behavior | Typical use |
|---|---|---|
| `Promise.all` | Rejects on first rejection; otherwise fulfills with values in input order | All required independent operations |
| `Promise.allSettled` | Waits for every input and reports each outcome | Best-effort fan-out or batch reporting |
| `Promise.race` | Settles with the first settled input | Competing completion signals, often timeout wrappers |
| `Promise.any` | Fulfills with first fulfillment; rejects with AggregateError if all reject | Redundant replicas or fallback endpoints |

Fail-fast is not cancellation. If one promise passed to `Promise.all` rejects, sibling operations continue unless their APIs are explicitly cancelled. This is a critical production detail: a failed request can leave expensive downstream work running.

## 6. Bounded concurrency

Launching one promise per item is dangerous when the collection is large. A batch of 100,000 records can create 100,000 simultaneous HTTP requests, consume memory and overwhelm the downstream service. Use a worker pool or concurrency limiter.

```js
async function mapWithConcurrency(items, limit, mapper) {
  if (!Number.isInteger(limit) || limit < 1) {
    throw new RangeError('limit must be a positive integer');
  }

  const results = new Array(items.length);
  let nextIndex = 0;

  async function worker() {
    while (true) {
      const index = nextIndex++;
      if (index >= items.length) return;
      results[index] = await mapper(items[index], index);
    }
  }

  await Promise.all(
    Array.from({ length: Math.min(limit, items.length) }, () => worker())
  );
  return results;
}
```

This preserves input order in the results and caps active mapper calls. If a mapper rejects, the aggregate rejects, but other workers already running are not automatically cancelled. Production implementations may need a shared AbortController, a policy for collecting errors, and a queue that stops scheduling new work after failure.

Choose a concurrency limit based on downstream capacity, rate limits, connection-pool size, memory and latency. A fixed number is a starting point; measure and tune it.

## 7. Timeouts and cancellation

A timeout is a deadline policy, not necessarily an operation cancellation. Racing a promise against a timer stops waiting but does not stop the underlying operation.

Use APIs that accept an AbortSignal when available:

```js
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 2_000);

try {
  const response = await fetch('https://service.example.test/data', {
    signal: controller.signal
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return await response.json();
} finally {
  clearTimeout(timer);
}
```

Cancellation is cooperative. The callee must observe the signal and stop work. For a database driver or third-party SDK, verify whether cancellation actually interrupts the query or merely abandons the result. Propagate request cancellation to downstream calls when the caller disconnects, but avoid cancelling work that must complete for correctness (for example, a committed financial operation).

## 8. Error handling and unhandled rejections

An async function that rejects must be awaited, returned, or deliberately handled. This is easy to miss in event listeners, timers and fire-and-forget tasks.

```js
// Deliberately detach, but make failure handling explicit.
void refreshCache().catch(error => {
  logger.error({ error }, 'Cache refresh failed');
});
```

A top-level request handler should translate expected domain errors into stable HTTP responses and allow unexpected failures to reach centralized error handling. Avoid swallowing errors, and avoid exposing stack traces or secrets to clients.

## 9. Common mistakes and engineering guidance

- Awaiting independent work sequentially when concurrency is safe.
- Using unbounded `Promise.all(items.map(...))` for large or externally limited workloads.
- Assuming `Promise.all` cancels other work after rejection.
- Creating a timeout race without cancelling the underlying request.
- Forgetting to return a promise from a `.then()` callback.
- Using empty catches that hide failures.
- Starting background promises without logging and lifecycle ownership.
- Retrying every error immediately, creating retry storms. Retry only transient failures, with backoff, jitter, a deadline and idempotency.

## 10. Interview questions and answers

### 1. Does await block the event loop?

No. It suspends the current async function's continuation and returns control to the caller. Once the awaited promise settles, the continuation is scheduled to resume. The underlying operation may use OS I/O or a worker pool. However, CPU work before or after the await still runs synchronously and can block the event loop.

### 2. Compare Promise.all and Promise.allSettled.

`all` is appropriate when every result is required; it rejects as soon as an input rejects. `allSettled` waits for all inputs and returns a status/value or status/reason record for each. Neither automatically cancels sibling work. Choose based on whether partial success is meaningful.

### 3. Why does Promise.all not cancel sibling operations?

Promises are a representation of eventual outcomes, not a universal cancellation protocol. The combinator observes the promises but has no generic way to stop the work that created them. Cancellation requires cooperation from the underlying APIs, commonly through AbortSignal or a library-specific cancellation method.

### 4. How would you process 100,000 records safely?

Use a bounded worker pool or a streaming queue, not one promise per record. Limit active work based on downstream quotas and memory. Add backpressure, deadlines, cancellation, retry policy and metrics. Decide whether one failed record should stop the batch or be collected as a per-item failure.

### 5. What is the difference between concurrency and parallelism?

Concurrency means multiple operations make progress during overlapping time intervals; they may take turns on one JavaScript thread while I/O is pending. Parallelism means work executes simultaneously on multiple cores or execution contexts. Node can coordinate concurrent I/O in one process and achieve CPU parallelism with workers or separate processes.

### 6. How should you implement retries?

Retry only errors that are plausibly transient, such as selected network failures or rate limits. Use exponential backoff with jitter, a maximum attempt count and an overall deadline. Ensure the operation is idempotent or protected by an idempotency key; otherwise a retry after an ambiguous timeout can duplicate a side effect.

### 7. What is an unhandled rejection?

It is a promise rejection that has no rejection handler attached within the runtime's relevant handling window. It commonly occurs when code starts an async operation and neither awaits nor returns nor catches it. Treat it as a defect: attach explicit handling and monitor process-level diagnostics rather than relying on global behavior as application control flow.

## 11. Practical exercises

1. Convert a nested callback workflow into a promise chain and then into async/await; compare error paths.
2. Implement a bounded concurrency mapper and test it with delayed tasks that record peak simultaneous work.
3. Add AbortSignal support and verify that timed-out HTTP requests are actually aborted.
4. Build a batch processor that collects per-record failures while preserving successful results.
5. Design retry behavior for an idempotent GET and a non-idempotent payment POST; explain why the policies differ.

## Key takeaways

Asynchronous code is about scheduling continuations and managing resources while operations are pending. Correct production code makes dependencies, concurrency limits, cancellation, deadlines and failure policy explicit.

## Further reading

- [Node.js asynchronous work](https://nodejs.org/en/learn/asynchronous-work/)
- [Promises](https://developer.mozilla.org/docs/Web/JavaScript/Guide/Using_promises)
- [AbortController](https://nodejs.org/api/globals.html#class-abortcontroller)
- [Node.js errors](https://nodejs.org/api/errors.html)
