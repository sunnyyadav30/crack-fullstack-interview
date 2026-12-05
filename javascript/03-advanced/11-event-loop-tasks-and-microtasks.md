# Chapter 11 — Event Loop, Tasks and Microtasks

## Learning Objectives

Explain how JavaScript coordinates synchronous execution with asynchronous callbacks, distinguish tasks from microtasks, predict common scheduling examples, and understand the boundary between ECMAScript jobs and host event loops.

## 1. Why an Event Loop?

JavaScript code in a typical browser main thread runs one job at a time. The host environment coordinates timers, user input, networking, rendering, and other work around JavaScript execution.

The event loop helps the environment decide when runnable work can proceed.

## 2. The Core Pieces

### 2.1 Call stack

Synchronous code executes through nested calls. The current job runs until it completes or yields through a host-defined mechanism.

### 2.2 Tasks

Browsers schedule task work from sources such as timers, user interaction, and other host activities. A task runs to completion before another task is selected.

### 2.3 Microtasks

Microtasks include Promise reaction jobs and queueMicrotask callbacks in browsers. After the current JavaScript execution reaches a microtask checkpoint, queued microtasks are processed before the event loop proceeds to another task, subject to host scheduling rules.

```mermaid
flowchart TD
    A[Run current task] --> B[JavaScript stack completes]
    B --> C[Microtask checkpoint]
    C --> D{Microtasks pending?}
    D -->|Yes| E[Run next microtask]
    E --> C
    D -->|No| F[Host may render / select next task]
    F --> A
```

This is a simplified browser-oriented model; rendering and task selection details are host-defined.

### 2.4 A common ordering example

```js
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve().then(() => console.log("C"));

queueMicrotask(() => console.log("D"));

console.log("E");
```

Typical browser ordering:

```text
A
E
C
D
B
```

Synchronous code completes first. Promise reactions and queueMicrotask callbacks run at the microtask checkpoint. The timer callback runs as a later task. Do not generalize exact ordering across every host API without checking its scheduling contract.

## 3. Scheduling Details

### 3.1 Promise jobs

Promise handlers are not called inline at the moment then is registered, even if the Promise is already fulfilled. The reaction is scheduled as a Promise job.

```js
const ready = Promise.resolve();

ready.then(() => console.log("reaction"));
console.log("synchronous");
```

Output:

```text
synchronous
reaction
```

### 3.2 Microtask starvation

A microtask that continuously queues another microtask can prevent the host from progressing to later tasks and rendering opportunities.

```js
function keepQueueBusy() {
  queueMicrotask(keepQueueBusy);
}

// Do not execute on the main thread: it can starve the page.
```

Use tasks, yielding strategies, or workers for long-running work rather than recursively scheduling endless microtasks.

### 3.3 Rendering and requestAnimationFrame

Browsers coordinate rendering opportunities with event-loop processing. `requestAnimationFrame` schedules a callback before a repaint opportunity; it is not simply equivalent to a timer.

For visual updates, batch DOM writes and use animation-frame callbacks when synchronization with rendering is needed. DOM APIs are host-provided and outside the ECMAScript language itself.

### 3.4 Long tasks

A long synchronous task delays input handling and rendering. Break large computations into chunks, schedule yielding points, or move CPU-heavy work to a Web Worker where supported.

### 3.5 Browser versus Node.js

Node.js has its own event loop and phases, with timers, poll, check, and other runtime mechanisms. Its scheduling details are not identical to the browser event loop. Promise microtasks and process-specific scheduling APIs also require careful distinction.

Do not apply browser timing rules mechanically to Node.js.

## 4. Reasoning About Scheduling

### 4.1 Output prediction method

For a scheduling question:
1. Execute the synchronous statements in source order.
2. Record tasks scheduled by host APIs.
3. Record Promise reactions and microtasks.
4. Finish the current call stack.
5. Process the microtask checkpoint.
6. Consider which host task can run next.
7. Account for host-specific scheduling guarantees.

### 4.2 Event loop does not mean everything is single-threaded

A JavaScript agent processes its execution jobs in order, but hosts can perform network, file, rendering, and worker operations through other threads or processes. The callback later returns to the relevant JavaScript agent.

### 4.3 Concurrency versus parallelism

- **Concurrency:** multiple operations make progress over overlapping periods.
- **Parallelism:** multiple computations execute at the same instant on multiple execution resources.

Promises are useful for concurrency coordination. CPU parallelism generally requires workers or host-specific facilities.

### 4.4 Avoid timing assumptions

A zero-delay timer does not mean immediate execution. It means the callback becomes eligible according to timer and event-loop rules. Actual execution can occur later due to current work, throttling, or other tasks.

## 5. Best Practices

- Keep main-thread tasks short.
- Use microtasks for small scheduling work, not long-running loops.
- Batch visual work around rendering opportunities.
- Use workers for CPU-heavy parallelizable work.
- Do not assume timer precision or immediate execution.
- Learn the host event loop relevant to the application.
- Avoid infinite microtask production.

## 6. Common Mistakes

- Saying Promise handlers execute immediately.
- Treating setTimeout(0) as immediate.
- Confusing tasks and microtasks.
- Assuming browsers and Node.js have identical event-loop phases.
- Assuming Promises create parallel threads.
- Forgetting that microtask starvation can block rendering and tasks.
- Treating requestAnimationFrame as a fixed-rate timer.

## 7. Interview Questions and Answers

### Foundational questions
**1. What is the event loop?**  
A host scheduling mechanism that coordinates execution of queued work with the JavaScript agent.

**2. What is a task?**  
A unit of host-scheduled work, such as a timer or user interaction callback in browsers.

**3. What is a microtask?**  
A high-priority queued unit such as a Promise reaction or queueMicrotask callback processed at a microtask checkpoint.

**4. What runs first: synchronous code or Promise then callbacks?**  
Synchronous code in the current job completes first.

**5. Does setTimeout with zero delay run immediately?**  
No. It schedules a callback for a later task when eligible.

### Applied understanding questions
**6. What is the usual ordering between a Promise reaction and a timer callback?**  
The Promise reaction microtask generally runs at the microtask checkpoint before the next timer task.

**7. What is queueMicrotask?**  
A host API that queues a microtask callback.

**8. Why do Promise callbacks run asynchronously?**  
Promise reactions are scheduled as jobs rather than invoked inline.

**9. What is microtask starvation?**  
An endless or excessive microtask chain prevents the host from progressing to other tasks or rendering opportunities.

**10. What does requestAnimationFrame do?**  
It schedules a callback in coordination with a browser rendering opportunity.

### Internals and debugging questions
**11. Are tasks and microtasks part of ECMAScript itself?**  
The ECMAScript specification defines jobs and Promise reaction behavior; task queues and event-loop integration are host-defined, especially in browser standards.

**12. Do browser and Node.js event loops match?**  
No. They share JavaScript and Promise semantics but have different host scheduling architectures and phases.

**13. What is the difference between concurrency and parallelism?**  
Concurrency is overlapping progress; parallelism is simultaneous execution.

**14. Why can long synchronous work freeze a UI?**  
It occupies the main JavaScript execution thread and delays input handling and rendering.

**15. How can you prevent a large computation from monopolizing the main thread?**  
Chunk and yield, use an appropriate scheduler, or move CPU-heavy work to a worker.

### Engineering scenario questions
**16. Why is an event-loop diagram necessarily simplified?**  
Task selection, rendering, lifecycle processing, and host integrations have detailed rules that vary by environment.

**17. How would you explain the output of a mixed timer and Promise example?**  
Trace current synchronous execution, enqueue microtasks and tasks, process the microtask checkpoint, then follow host task scheduling rules.

**18. Can Promise operations execute in parallel?**  
Promise coordination alone does not create parallel JavaScript execution; underlying host work or workers may run concurrently or in parallel.

**19. What makes a recursive queueMicrotask loop dangerous?**  
It can keep the microtask checkpoint busy and starve rendering and later tasks.

**20. Why should code avoid relying on exact timer delays?**  
Timers provide scheduling thresholds, not precise guarantees of execution time.

## 8. Practical Exercises

1. Predict and verify the ordering of sync logs, Promise reactions, queueMicrotask, and timers.
2. Add nested Promise.then handlers and trace the microtask queue.
3. Compare setTimeout and requestAnimationFrame in a browser.
4. Build a small demonstration of microtask starvation in a disposable page and stop it safely.
5. Chunk a large loop into small tasks.
6. Move a CPU-heavy calculation to a Web Worker.
7. Compare browser event-loop behavior with Node.js timers and immediate scheduling.
8. Draw a timeline for a network request followed by a Promise continuation.

## Key Takeaways

- Current synchronous execution completes before queued callbacks run.
- Promise reactions and queueMicrotask callbacks use microtask scheduling.
- Timers schedule later tasks; zero delay does not mean immediate.
- Hosts coordinate event loops and rendering differently.
- Promises provide async composition, not automatic CPU parallelism.
