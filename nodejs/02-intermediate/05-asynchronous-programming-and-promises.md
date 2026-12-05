# Asynchronous Programming, Callbacks and Promises

## Learning objectives

Reason about asynchronous control flow, promise composition, errors and bounded concurrency.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- An asynchronous API allows a caller to continue while an operation is pending. This does not mean JavaScript code is executing in parallel.
- Callbacks are functions invoked after an operation completes. Error-first callbacks conventionally pass an error as the first argument. Promises represent eventual fulfillment or rejection and provide composable chains.
- `async` functions always return promises. `await` suspends that async function's continuation, not the entire JavaScript thread. Rejections propagate as exceptions at the await point.
- `Promise.all` is fail-fast and preserves input order in its result; it does not cancel remaining work. `allSettled` collects every outcome. `race` settles with the first settled input; `any` fulfills with the first fulfillment.

## Internal working

```text
start async operations
       |
   promise pending
       |
 operation settles
       |
 promise reaction queued
       |
 continuation runs
       |
 value returned / error thrown
```

## Practical example

```js
const [user, orders] = await Promise.all([
  getUser(userId),
  getOrders(userId)
]);
```

## Production considerations and trade-offs

Use sequential awaits when operations depend on one another and concurrent composition when independent. Bound concurrency when fan-out can overload a downstream service. Always define timeout, cancellation and error policies.

## Interview questions

1. **Does `await` block the event loop?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **Compare `Promise.all` and `Promise.allSettled`.**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **How would you process 100,000 records without starting 100,000 requests at once?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **Why does `Promise.all` not cancel sibling operations after one rejects?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Implement a concurrency limiter with a configurable maximum; add timeout and AbortSignal support; test partial failures.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- Node async work: https://nodejs.org/en/learn/asynchronous-work/
