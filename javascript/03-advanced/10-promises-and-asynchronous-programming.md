# Chapter 10 — Promises and Asynchronous Programming

## Learning Objectives

Understand why asynchronous programming is necessary, model Promise states, compose asynchronous operations, use async/await correctly, and handle failures and cancellation boundaries.

## 1. Synchronous and Asynchronous Work

### 1.1 Blocking versus waiting

A synchronous operation completes before the next statement proceeds. An asynchronous API allows the current call to return while work completes later.

Network and disk operations can take much longer than computation. Blocking the main execution thread while waiting would make interactive applications unresponsive.

```js
console.log("start");

setTimeout(() => {
  console.log("later");
}, 0);

console.log("end");
```

Output:

```text
start
end
later
```

The timer callback is scheduled for later execution, even with a zero-millisecond delay.

### 1.2 Callback-based APIs

```js
function loadUser(callback) {
  setTimeout(() => {
    callback(null, { id: 1, name: "Asha" });
  }, 100);
}

loadUser((error, user) => {
  if (error) {
    console.error(error);
    return;
  }
  console.log(user.name);
});
```

Callbacks work, but deeply nested asynchronous operations can become difficult to compose and handle consistently.

## 2. Promise Fundamentals

### 2.1 Promise states

A Promise represents the eventual completion or failure of an asynchronous operation.

A Promise is:
- **Pending:** not yet settled.
- **Fulfilled:** completed successfully with a value.
- **Rejected:** completed unsuccessfully with a reason.

A settled promise cannot change to a different state.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Fulfilled: resolve
    Pending --> Rejected: reject
    Fulfilled --> [*]
    Rejected --> [*]
```

### 2.2 Creating a Promise

```js
const promise = new Promise((resolve, reject) => {
  const succeeded = true;

  if (succeeded) {
    resolve({ id: 1 });
  } else {
    reject(new Error("Operation failed"));
  }
});
```

The executor runs synchronously during Promise construction. Reactions registered with then/catch/finally are scheduled asynchronously as jobs.

### 2.3 then chaining

```js
fetchUser()
  .then(user => fetchOrders(user.id))
  .then(orders => calculateTotal(orders))
  .then(total => console.log(total))
  .catch(error => console.error("Failed:", error));
```

Each call to then returns a new Promise. The next promise adopts the result of the handler:
- Returning a plain value fulfills the next promise with it.
- Returning a Promise or thenable makes the next promise adopt its eventual state.
- Throwing rejects the next promise.

### 2.4 Error propagation

```js
loadSettings()
  .then(settings => {
    if (!settings.enabled) throw new Error("Feature disabled");
    return loadDashboard(settings);
  })
  .catch(error => {
    console.error(error);
    return getFallbackDashboard();
  });
```

A catch handler can recover by returning a value, or continue failure by throwing/rejecting.

### 2.5 finally

`finally` runs after settlement regardless of fulfillment or rejection. It is useful for cleanup and usually preserves the original outcome unless the finally handler itself throws or returns a rejected promise.

```js
showSpinner();

loadData()
  .then(render)
  .catch(showError)
  .finally(hideSpinner);
```

## 3. Promise Combinators and async/await

### 3.1 Promise.all

Resolves when all inputs fulfill; rejects as soon as one input rejects.

```js
const [profile, orders] = await Promise.all([
  fetchProfile(),
  fetchOrders()
]);
```

It preserves input order in the result array, not completion order.

### 3.2 Promise.allSettled

Waits until every input settles and returns a result record for each input.

```js
const results = await Promise.allSettled([
  syncProfile(),
  syncPreferences(),
  syncNotifications()
]);
```

Useful when partial success is meaningful.

### 3.3 Promise.race and Promise.any

- `Promise.race`: settles with the first input to settle, fulfilled or rejected.
- `Promise.any`: fulfills with the first fulfilled input; rejects with AggregateError if all reject.

### 3.4 async functions

An async function always returns a Promise.

```js
async function getUserName() {
  const user = await fetchUser();
  return user.name;
}
```

Returning a plain value fulfills the returned Promise with that value. Throwing rejects it.

### 3.5 await

`await` pauses the surrounding async function until the awaited value settles, then resumes the function in a later continuation. Awaiting a non-Promise value behaves like awaiting an already fulfilled value.

```js
async function loadDashboard() {
  const user = await fetchUser();
  const orders = await fetchOrders(user.id);
  return { user, orders };
}
```

Sequential awaits are appropriate when the second operation depends on the first. Independent operations should often be started together with Promise.all.

### 3.6 Sequential versus concurrent requests

```js
// Sequential
const profile = await fetchProfile();
const settings = await fetchSettings();

// Concurrent
const [profile, settings] = await Promise.all([
  fetchProfile(),
  fetchSettings()
]);
```

Concurrency does not imply parallel JavaScript execution. It means independent operations are in progress during overlapping periods.

## 4. Robust Async Design

### 4.1 Avoid floating promises

A floating promise is started but not awaited, returned, or otherwise handled.

```js
async function saveAndNotify() {
  await saveRecord();
  await sendNotification(); // failure is part of this function's result
}
```

If fire-and-forget is intentional, handle rejection and document ownership:

```js
void refreshMetrics().catch(reportBackgroundFailure);
```

### 4.2 Cancellation with AbortController

Promises do not have a universal built-in cancellation operation. APIs may support cancellation through an AbortSignal.

```js
const controller = new AbortController();

const request = fetch("/api/data", {
  signal: controller.signal
});

controller.abort();

try {
  await request;
} catch (error) {
  if (error.name === "AbortError") {
    console.log("Request cancelled");
  } else {
    throw error;
  }
}
```

Cancellation is cooperative: the underlying API must observe the signal.

### 4.3 Timeout wrapper

```js
function withTimeout(promise, milliseconds) {
  let timer;

  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error("Timed out")), milliseconds);
  });

  return Promise.race([promise, timeout])
    .finally(() => clearTimeout(timer));
}
```

This stops waiting for the original Promise but does not cancel the underlying operation. Pair timeout logic with an AbortController when the underlying API supports cancellation.

### 4.4 Retry and idempotency

Retries can amplify load and duplicate side effects. Use them selectively:
- Retry transient failures only.
- Use bounded attempts and backoff with jitter.
- Respect Retry-After where relevant.
- Make operations idempotent or use idempotency keys.
- Propagate cancellation and deadlines.

### 4.5 Async error boundaries

```js
async function loadAccount() {
  try {
    const account = await fetchAccount();
    return await enrichAccount(account);
  } catch (error) {
    throw new Error("Unable to load account", { cause: error });
  }
}
```

Handle errors at the layer that can make a meaningful decision. Avoid catching every error and silently returning an empty object.

## 5. Best Practices

- Return or await promises so failures remain observable.
- Use try/catch around awaited operations when local recovery is appropriate.
- Use Promise.all for independent required operations.
- Use allSettled when partial success is useful.
- Set timeouts and cancellation for long-running requests when supported.
- Retry only safe/transient operations and use bounded backoff.
- Keep async function contracts clear about rejection.
- Avoid unnecessary sequential waits.

## 6. Common Mistakes

- Forgetting to return a Promise from a then handler.
- Assuming the Promise executor is asynchronous.
- Confusing Promise.race with Promise.any.
- Using sequential awaits for independent work.
- Leaving rejections unhandled.
- Assuming Promise.race cancels losing operations.
- Retrying non-idempotent operations without protection.
- Catching errors without preserving context.

## 7. Interview Questions and Answers

### Foundational questions
**1. What is a Promise?**  
An object representing the eventual fulfillment or rejection of an asynchronous operation.

**2. What are the three Promise states?**  
Pending, fulfilled, and rejected.

**3. Does the Promise executor run asynchronously?**  
No. The executor runs synchronously when the Promise is constructed.

**4. What does then return?**  
A new Promise representing the result of the handler or adopted returned Promise.

**5. What does finally do?**  
It runs after settlement for cleanup and generally preserves the original outcome unless it fails.

### Applied understanding questions
**6. What happens when a then handler throws?**  
The Promise returned by then becomes rejected with that thrown value.

**7. What happens when a then handler returns another Promise?**  
The next Promise adopts that Promise's eventual state.

**8. What is the difference between Promise.all and allSettled?**  
All rejects on the first rejection; allSettled waits for every input to settle and reports each outcome.

**9. What is the difference between race and any?**  
Race returns the first settlement; any returns the first fulfillment or rejects if all inputs reject.

**10. Does async always return a Promise?**  
Yes. Return values fulfill it and thrown errors reject it.

### Internals and debugging questions
**11. What does await do?**  
It suspends the async function's continuation until the value settles, then resumes through Promise job scheduling.

**12. How do you run independent async operations concurrently?**  
Start them and await Promise.all, or a different combinator depending on failure semantics.

**13. Does Promise.race cancel the other operations?**  
No. It only determines which settlement controls the race result.

**14. How can fetch be cancelled?**  
Use AbortController and pass its signal to fetch.

**15. What is a floating Promise?**  
A Promise whose result is not returned, awaited, or handled, making completion and errors easy to lose.

### Engineering scenario questions
**16. Why are retries dangerous for writes?**  
The first attempt may have succeeded despite a lost response; retrying can duplicate side effects unless the operation is idempotent or protected.

**17. What is exponential backoff with jitter?**  
A retry delay that grows with attempt count and adds randomness to reduce synchronized retry storms.

**18. Does Promise concurrency mean JavaScript runs in parallel?**  
No. It overlaps asynchronous operations; CPU parallelism requires workers or host facilities.

**19. How should async errors be handled?**  
At the layer that can recover or provide useful context, while preserving the original cause and ensuring every rejection is observed.

**20. How do timeout and cancellation differ?**  
A timeout limits how long the caller waits. Cancellation asks the underlying operation to stop when it supports a cancellation protocol.

## 8. Practical Exercises

1. Convert a callback API into a Promise wrapper.
2. Chain three dependent asynchronous operations.
3. Compare Promise.all and Promise.allSettled with one failing input.
4. Write an async function that handles and rethrows an error with cause.
5. Run two independent operations concurrently and compare elapsed time with sequential execution.
6. Add AbortController cancellation to a fetch request.
7. Implement a bounded retry helper for an idempotent operation.
8. Create a timeout wrapper and explain why it does not cancel the original Promise.
9. Find and fix a floating Promise in a sample application.
10. Build a loader that always cleans up in finally.

## Key Takeaways

- Promises model eventual fulfillment or rejection.
- then creates a chain and adopts returned Promises.
- async/await is syntax built around Promise behavior.
- Choose Promise combinators based on dependency and failure semantics.
- Timeouts, cancellation, retries, and idempotency solve different problems.
