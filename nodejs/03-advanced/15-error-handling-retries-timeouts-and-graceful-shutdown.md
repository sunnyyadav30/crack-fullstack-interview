# Error Handling, Retries, Timeouts and Graceful Shutdown

## Learning objectives

Reliable services are not services that never fail; they are services that detect failures, bound their impact and recover without corrupting state. Node applications must define how errors cross asynchronous boundaries, how long operations may wait, when retries are safe and how a process exits.

After this chapter, you should be able to:
- Classify expected operational failures and programming defects.
- Preserve error context and map failures to stable API responses.
- Design deadlines, cancellation, retries and idempotency.
- Implement graceful shutdown with bounded draining.
- Explain why uncaught exceptions are not a normal recovery mechanism.

## 1. Error categories and boundaries

Useful categories include:
- **Input/domain errors:** invalid request, missing resource, business rule conflict. These should be represented and handled at a known boundary.
- **Operational errors:** dependency unavailable, timeout, rate limit, connection reset, disk full. The system may recover or return a controlled failure.
- **Programming errors:** invariant violation, null dereference, unexpected state. These usually indicate a defect and should not be silently converted into success.
- **Process-level failures:** out-of-memory termination, native crash, uncaught exception. The process may no longer be in a safe state.

Do not classify errors only by their message strings. Use error types/codes and preserve causes.

## 2. Error context and propagation

Use `Error` objects and the `cause` option when translating an error while retaining the original failure:

```js
try {
  await repository.save(order);
} catch (cause) {
  throw new Error('Could not persist order', { cause });
}
```

At the HTTP boundary, map known domain errors to stable status codes and safe response bodies. Log unexpected failures with a request/correlation ID and structured context, but do not expose stack traces, SQL, internal URLs or secrets to clients.

Avoid catching errors at every layer just to rethrow them unchanged. Catch where you can add meaningful context, perform cleanup, retry safely or translate to a boundary-specific response.

## 3. Deadlines and timeouts

A timeout bounds how long a caller is willing to wait. A deadline is an absolute time budget that can be propagated across multiple operations. For example, if an API request has 800ms remaining, it should not start a downstream call with a 5-second timeout.

```js
async function fetchWithDeadline(url, timeoutMs) {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), timeoutMs);

  try {
    const response = await fetch(url, { signal: controller.signal });
    if (!response.ok) throw new Error(`Upstream returned ${response.status}`);
    return await response.json();
  } finally {
    clearTimeout(timer);
  }
}
```

A timeout race that merely stops awaiting a promise does not cancel the underlying work. Use AbortSignal or a driver-specific cancellation API and verify its semantics. Even when the client is cancelled, a database operation may already have committed.

## 4. Retry policy

Retries can improve resilience to transient failures, but they also amplify load during an outage. If every service retries immediately, a struggling dependency receives even more traffic.

A robust retry policy defines:
- Retryable error classes/status codes.
- Maximum attempts and total deadline.
- Exponential backoff and random jitter.
- Retry budget per process or service.
- Idempotency behavior for side effects.
- Whether a Retry-After response should be respected.

```js
function backoffMs(attempt, base = 100, cap = 2_000) {
  const upper = Math.min(cap, base * (2 ** attempt));
  return Math.random() * upper; // full jitter
}
```

The function illustrates full jitter; production policy must also cap total elapsed time and classify failures. Do not retry validation errors or permanent authorization failures. For an ambiguous timeout after a payment request, the server may have completed the payment; use an idempotency key or query operation status before repeating.

## 5. Idempotency and duplicate work

An operation is idempotent when repeating it has the same intended effect as performing it once. HTTP methods have defined semantics, but application behavior must still enforce them.

For a payment or order-creation API, an idempotency key identifies one logical operation. Store the key and result atomically with the business transaction. Handle concurrent requests using a unique constraint or transaction so two requests cannot both perform the side effect.

Retries without idempotency can duplicate orders, charges, emails or jobs. Idempotency does not mean every operation is naturally safe to repeat; it is an explicit system design.

## 6. Graceful shutdown

Orchestrators commonly send SIGTERM before terminating a container. The application should become unready, stop accepting new work, drain or reject in-flight requests, stop background consumers, close dependencies and exit before the termination grace period ends.

```mermaid
sequenceDiagram
  participant O as Orchestrator
  participant A as Node API
  participant Q as Queue consumer
  participant D as Database
  O->>A: SIGTERM
  A->>A: Mark readiness false
  A->>A: Stop accepting new connections
  A->>Q: Stop fetching new jobs
  A->>A: Drain in-flight requests (deadline)
  A->>Q: Finish / release current job
  A->>D: Close pool
  A-->>O: Exit before grace deadline
```

A simplified HTTP close sequence:

```js
let shuttingDown = false;

async function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  readiness = false;

  const deadline = setTimeout(() => {
    logger.error('Shutdown deadline exceeded');
    process.exit(1);
  }, 25_000);
  deadline.unref();

  try {
    await stopQueueConsumer();
    await new Promise((resolve, reject) => {
      server.close(error => error ? reject(error) : resolve());
    });
    await databasePool.end();
    await flushTelemetry();
    process.exitCode = 0;
  } catch (error) {
    logger.error({ error, signal }, 'Shutdown failed');
    process.exitCode = 1;
  }
}

process.on('SIGTERM', () => void shutdown('SIGTERM'));
process.on('SIGINT', () => void shutdown('SIGINT'));
```

This is illustrative: real servers may need to close idle keep-alive connections, track in-flight requests and stop consumers with their own APIs. Coordinate the internal deadline with the orchestrator's grace period so cleanup has time to complete.

## 7. Uncaught exceptions and unhandled rejections

Do not use `uncaughtException` as a normal way to recover and continue serving traffic. An uncaught exception can leave in-memory state inconsistent. A process-level handler may log diagnostics and initiate shutdown, but the safer recovery boundary is usually process restart by a supervisor after the process exits.

Unhandled promise rejections usually indicate missing async error ownership. Await, return or deliberately catch promises. A global handler is useful for last-resort telemetry and controlled termination, not as a substitute for local error handling.

## 8. Common mistakes

- Retrying all errors without classification.
- Retrying side effects without idempotency.
- Using a timeout that abandons but does not cancel work.
- Setting every downstream timeout independently instead of propagating a request deadline.
- Swallowing exceptions and returning success-shaped data.
- Calling process.exit immediately during normal cleanup.
- Continuing after an uncaught exception as if the process were healthy.
- Failing to stop background consumers before closing their dependencies.

## 9. Interview questions and answers

### 1. Operational versus programming errors?

Operational errors arise from expected environmental conditions such as a network timeout or unavailable dependency. They may be handled with fallback, retry or controlled failure. Programming errors indicate defects or violated invariants. They should be surfaced, diagnosed and generally cause the affected process to restart rather than being silently ignored.

### 2. Why are retries dangerous during an outage?

Retries multiply incoming load on an already unhealthy dependency and can create a retry storm. Use bounded attempts, exponential backoff with jitter, retry budgets and circuit breakers. Retry only transient errors and only when the operation is safe to repeat.

### 3. How do idempotency and retries work together?

A retry can arrive after the server performed a side effect but before the client received the response. An idempotency key lets the server identify the repeated logical operation and return the stored result without repeating the side effect. The key/result must be persisted atomically and shared across instances.

### 4. Describe a safe SIGTERM sequence.

Mark readiness false, stop accepting new requests and jobs, drain in-flight work within a deadline, close database and broker clients, flush telemetry and exit. The shutdown handler should be idempotent and have a hard deadline shorter than the orchestrator's termination grace period.

### 5. Why is a timeout not always cancellation?

A timeout may only stop the caller waiting for a result. The underlying operation may continue and consume resources or commit a side effect. Cancellation requires cooperation from the API or driver, and even then may not undo work that has already completed.

### 6. What should happen after an uncaught exception?

The process should capture diagnostics and terminate in a controlled way rather than assuming internal state is safe. A process manager or orchestrator can restart it. The application should prevent recurrence through proper async error handling, tests and monitoring.

## 10. Practical exercises

1. Add a request deadline and propagate remaining time to two downstream calls.
2. Implement retries for a transient GET failure with exponential backoff and jitter; verify permanent errors are not retried.
3. Design an idempotent payment operation and test two concurrent requests with the same key.
4. Add graceful shutdown to an API with an in-flight request and a background consumer.
5. Simulate a dependency outage and compare immediate retries with bounded backoff and a retry budget.

## Key takeaways

Reliability comes from explicit failure policy. Bound waits with deadlines, propagate cancellation, retry only transient and safe operations, make side effects idempotent and treat shutdown as a normal lifecycle path. A process that has suffered an uncaught exception should not be assumed healthy.

## Further reading

- [Node.js Process](https://nodejs.org/api/process.html)
- [Node.js AbortController](https://nodejs.org/api/globals.html#class-abortcontroller)
- [Google SRE: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [AWS Builders' Library: Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
