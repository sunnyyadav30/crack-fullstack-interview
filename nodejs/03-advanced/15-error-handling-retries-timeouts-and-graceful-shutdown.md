# Error Handling, Retries, Timeouts and Graceful Shutdown

## Learning objectives

Build services that fail predictably and release resources safely.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- Distinguish programmer errors (invariant violations, bugs) from operational failures (network timeout, unavailable dependency, invalid user input). Handle expected failures at explicit boundaries; do not silently continue after corrupted process state.
- Preserve error causes and attach safe context. Avoid returning internal stack traces to clients. Centralize HTTP error mapping without erasing domain-specific meaning.
- Retries amplify load. Retry only transient failures, use exponential backoff with jitter, enforce an overall deadline and retry budget, and avoid retrying non-idempotent operations without protection.
- On SIGTERM, stop accepting new work, drain in-flight requests, close database and message-broker clients, and exit before the platform's termination deadline. A forced kill remains possible.

## Internal working

```text
SIGTERM -> mark unready -> stop accepting traffic
        -> drain requests / finish or reject jobs
        -> close dependencies -> exit
        -> deadline exceeded? terminate
```

## Practical example

```js
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 2_000);
try {
  const response = await fetch(url, { signal: controller.signal });
  console.log(response.status);
} finally {
  clearTimeout(timer);
}
```

## Production considerations and trade-offs

Use timeouts at every network boundary. Propagate cancellation with AbortSignal where supported. Avoid unhandled rejections and avoid using `uncaughtException` as a normal recovery mechanism.

## Interview questions

1. **Operational versus programmer errors?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **Why are retries dangerous during an outage?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **How do idempotency and retries work together?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **Describe a safe SIGTERM shutdown sequence for an API server.**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Add request deadlines, retry only selected transient errors with jitter, and test shutdown while requests and background jobs are in flight.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- Process signals: https://nodejs.org/api/process.html
- AbortController: https://nodejs.org/api/globals.html#class-abortcontroller
