# Event Loop, Call Stack and Task Queues

## Learning objectives

Predict asynchronous execution order and diagnose event-loop starvation.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- The call stack runs synchronous JavaScript. When the stack is empty, the runtime processes queued callbacks according to event-loop and microtask rules.
- Node's event loop has phases commonly described as timers, pending callbacks, idle/prepare, poll, check and close callbacks. The exact scheduling details depend on runtime version and context.
- Promise reactions use the microtask queue. `process.nextTick()` uses a Node-specific queue with priority behavior; recursive use can starve I/O. `setImmediate()` runs in the check phase; timers become eligible after a threshold, not at an exact guaranteed instant.
- Do not treat simplified browser task-queue diagrams as a complete Node scheduling specification. Top-level ordering can differ from ordering inside I/O callbacks.

## Internal working

```text
synchronous JavaScript
        |
   next-tick queue
        |
   promise microtasks
        |
 event-loop phase callbacks
        |
   repeat while work remains
```

## Practical example

```js
console.log('A');
setTimeout(() => console.log('timer'), 0);
setImmediate(() => console.log('immediate'));
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));
console.log('B');
// A, B, nextTick, promise, then timer/immediate order is context-dependent
```

## Production considerations and trade-offs

Never use timing assumptions as synchronization. Prefer promises, events, queues and explicit state. Event-loop delay is a production signal: synchronous parsing, compression, regexes or large loops can stall every request sharing that process.

## Interview questions

1. **Explain the event loop phases and the poll phase.**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **Compare `process.nextTick`, Promise microtasks and `setImmediate`.**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **Why can recursive `nextTick` callbacks starve I/O?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **How do you measure event-loop delay in production?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Write output-prediction snippets at top level and inside an I/O callback. Use `monitorEventLoopDelay` to observe the impact of a synchronous CPU loop.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- Event loop guide: https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick
