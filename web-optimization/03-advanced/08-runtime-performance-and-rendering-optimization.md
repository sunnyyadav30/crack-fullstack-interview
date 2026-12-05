# Chapter 08: Runtime Performance and Rendering Optimization

## Learning Objectives

- Explain the browser main thread, event loop, tasks, microtasks, and rendering opportunities.
- Identify long tasks and understand their effect on responsiveness.
- Optimize DOM, style, layout, and animation work.
- Use scheduling, workers, virtualization, and containment appropriately.
- Diagnose memory growth and avoid common leaks.
- Reason about runtime performance trade-offs in interactive applications.

## 1. Runtime Performance Is More Than Rendering Speed

After a page loads, every interaction can trigger JavaScript, style calculation, layout, paint, and compositing. Runtime performance describes how efficiently the application continues to respond while users interact.

Important resources:
- Main-thread time.
- CPU utilization.
- Memory and garbage collection.
- DOM size and rendering complexity.
- Network activity.
- GPU and compositor work.

A page can have excellent LCP and still feel slow when opening a menu or filtering a large table.

## 2. Main Thread and Event Loop

The browser main thread runs JavaScript tasks and coordinates much of DOM interaction, style calculation, layout, and event processing.

A simplified event loop model:

```mermaid
flowchart TD
  A[Task queue] --> B[Run task]
  B --> C[Run microtasks]
  C --> D{Rendering opportunity?}
  D -->|Yes| E[Style / Layout / Paint]
  D -->|No| F[Next task]
  E --> F
  F --> A
```

This is a teaching model; browser scheduling is more complex and can involve multiple task sources, rendering updates, and implementation-specific priorities.

### 2.1 Tasks and microtasks

Tasks include script execution, event callbacks, and timers. Microtasks include Promise reactions and queueMicrotask callbacks. The browser generally drains the microtask queue after a task before proceeding to a rendering opportunity.

A recursively replenished microtask queue can starve rendering:

```js
function starve() {
  queueMicrotask(starve);
}
// Do not run this: it can prevent the browser from reaching rendering.
```

Use microtasks for short follow-up work that should occur before the next task, not as a way to yield to rendering.

### 2.2 Long tasks

A long task occupies the main thread for an extended interval (commonly identified by the Long Tasks API as over 50 ms). It can delay input processing and frame presentation.

Break work into smaller chunks, use workers for suitable computation, or schedule non-urgent work during idle periods. The best approach depends on whether work is required for correctness or user feedback.

## 3. Scheduling Work

### 3.1 Yielding between batches

```js
async function processRecords(records) {
  for (let i = 0; i < records.length; i += 200) {
    processBatch(records.slice(i, i + 200));

    if (globalThis.scheduler?.yield) {
      await scheduler.yield();
    } else {
      await new Promise(resolve => setTimeout(resolve, 0));
    }
  }
}
```

The feature check is illustrative; production code should use the supported API shape and target-browser strategy. A timeout yields to a later task but does not guarantee the browser paints immediately.

### 3.2 requestAnimationFrame

Use requestAnimationFrame for work that must synchronize with the next rendering update, such as animation state changes. Do not use it as a general background-work scheduler.

### 3.3 requestIdleCallback

Idle callbacks are useful for low-priority work when supported, but may be delayed under sustained load and are not a guarantee that work will run promptly. Provide a fallback and never schedule critical user-visible work only in an idle callback.

## 4. DOM and Rendering Efficiency

### 4.1 Keep DOM work proportional

A large DOM can increase style calculation, layout, memory, and accessibility traversal costs. Avoid unnecessary wrappers and repeated subtree replacement. Use stable keys in UI frameworks and update only the content that changes.

### 4.2 Batch updates

Group related DOM mutations and avoid read-write alternation. Use DocumentFragment or framework batching when creating many nodes.

```js
const fragment = document.createDocumentFragment();

for (const item of items) {
  const li = document.createElement("li");
  li.textContent = item.label;
  fragment.append(li);
}

document.querySelector("#results").replaceChildren(fragment);
```

This reduces repeated insertion into the live document. The browser still has to calculate and render the final structure.

### 4.3 CSS containment

Containment can limit the scope of layout, paint, or style effects when component boundaries are well-defined.

```css
.widget {
  contain: layout paint;
}
```

Containment changes layout and painting behavior. It can affect stacking, containing blocks, and overflow, so apply it only after testing the component's positioning and visual behavior.

### 4.4 content-visibility

For long content, `content-visibility: auto` can let the browser skip rendering work for off-screen sections. Combine with `contain-intrinsic-size` to reserve approximate space and avoid large scroll jumps.

## 5. Animation and Frame Budget

At 60 Hz, a display refreshes approximately every 16.7 ms; at 120 Hz, approximately every 8.3 ms. The browser has less than the full interval for application work because other rendering and system tasks also consume time.

Prefer animating transform and opacity when they can be composited efficiently. Avoid repeatedly animating width, height, top, and left when a transform can achieve the same effect.

```css
.card {
  transition: transform 160ms ease, opacity 160ms ease;
}

.card:hover {
  transform: translateY(-2px);
}
```

Respect reduced-motion preferences:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

A blanket override may need refinement for essential motion and application-specific transitions. The key is to reduce non-essential motion while preserving usable feedback.

## 6. Virtualization for Large Collections

Rendering thousands of rows can increase DOM, layout, paint, and memory cost. Virtualization renders only visible items plus a buffer.

```mermaid
flowchart TD
  A[Large data set] --> B[Viewport and scroll position]
  B --> C[Calculate visible index range]
  C --> D[Render visible rows + overscan]
  D --> E[Update range on scroll]
```

Trade-offs:
- Lower DOM and rendering cost.
- More complex scroll and measurement logic.
- Dynamic row heights are harder.
- Find-in-page and screen-reader navigation need careful support.
- Focused items must not disappear unexpectedly.

Use established virtualization libraries for complex lists and test keyboard and assistive-technology behavior.

## 7. Memory and Garbage Collection

JavaScript engines manage memory automatically, but objects remain reachable while references exist. Common leaks:
- Event listeners attached to long-lived objects and never removed.
- Timers and observers that retain component state.
- Detached DOM nodes referenced by closures.
- Unbounded caches.
- Global arrays accumulating data.
- Subscriptions not cleaned up after route changes.

Use lifecycle cleanup:

```js
const controller = new AbortController();

window.addEventListener("resize", onResize, {
  signal: controller.signal
});

// When the feature is disposed:
controller.abort();
```

Use heap snapshots and allocation timelines to find retained objects. Garbage collection pauses and memory pressure can cause runtime instability, but forcing garbage collection is not a production optimization.

## 8. Runtime Performance APIs

- PerformanceObserver can observe longtask entries where supported.
- Event Timing entries expose interaction-related timing information.
- Long Animation Frames API can help identify slow rendering frames in supporting browsers.
- User Timing API provides marks and measures for application-specific milestones.

```js
performance.mark("filter-start");
applyFilter(data);
performance.mark("filter-end");
performance.measure("filter-work", "filter-start", "filter-end");

console.table(performance.getEntriesByName("filter-work"));
```

Use these APIs to answer a defined question. Avoid excessive instrumentation or high-cardinality labels.

## 9. Runtime Optimization Workflow

1. Reproduce the slow interaction.
2. Record a Performance trace.
3. Identify long tasks, scripting, layout, paint, and garbage collection.
4. Determine whether cost is CPU, DOM, layout, network, or memory related.
5. Form a focused hypothesis.
6. Apply batching, scheduling, virtualization, worker offload, or CSS changes as appropriate.
7. Retest with the same data and device profile.
8. Check accessibility and correctness.
9. Add a regression test or performance budget.

## 10. Common Mistakes and Best Practices

**Mistakes:** using microtasks to yield; scheduling critical work in idle callbacks; animating layout properties without need; virtualizing without keyboard testing; applying containment without understanding effects; keeping observers and listeners alive; assuming workers are free; optimizing from code inspection without a trace.

**Best practices:** profile representative interactions; keep tasks short; batch DOM reads and writes; use the right scheduling primitive; virtualize only when data size justifies it; clean up resources; respect reduced motion; validate accessibility and responsiveness after optimization.

## 11. Interview Questions and Answers

### Q1. Why does a long JavaScript task hurt INP?
It occupies the main thread, delaying event processing and the next visual update. The user experiences delayed response even if the network and initial load are fast.

### Q2. What is the difference between a task and a microtask?
Tasks include event callbacks and timers. Microtasks include Promise reactions and queueMicrotask callbacks and are generally drained after the current task before the browser proceeds to a rendering opportunity.

### Q3. Why can recursive Promise callbacks freeze rendering?
They continually enqueue microtasks. Since the browser drains microtasks before proceeding, a never-ending chain can prevent the event loop from reaching rendering or another task.

### Q4. When would you use a Web Worker?
For CPU-heavy work that can be separated from the DOM, such as filtering, parsing, or computation. Account for messaging and data-transfer overhead.

### Q5. What is virtualization?
Rendering only the visible portion of a large collection plus a buffer. It reduces DOM and rendering work but adds complexity around scrolling, variable sizes, focus, and accessibility.

### Q6. Why prefer transform and opacity for animation?
They can often be handled by compositing without repeated layout. This is not guaranteed for every element or browser, so verify with a performance trace.

### Q7. What is layout thrashing?
Repeated layout-dependent reads interleaved with DOM/style writes, forcing synchronous layout. Batch reads and writes to avoid repeated recalculation.

### Q8. How do you investigate a memory leak?
Take heap snapshots over repeated workflows, compare retained objects, inspect retaining paths, and check listeners, timers, observers, caches, and detached DOM nodes.

### Q9. What is CSS containment?
A way to limit certain layout, paint, or style effects to a component boundary. It can improve rendering isolation but changes containing and painting behavior, so test carefully.

### Q10. How would you optimize a slow filter interaction on a large table?
Profile the interaction, identify CPU and rendering costs, debounce only where appropriate, move expensive computation to a worker if suitable, virtualize rows, minimize DOM updates, and validate result correctness and keyboard access.

## 12. Practical Exercises

1. Create a long task and observe its effect on an interaction trace, then split it into batches.
2. Build a large list and compare normal rendering with virtualization.
3. Reproduce layout thrashing and refactor the code to batch measurements and writes.
4. Animate an element using top/left, then transform; compare layout and paint activity.
5. Create and fix a memory leak caused by an event listener or retained DOM node.
6. Add User Timing marks around a real application interaction and analyze the result.

## Key Takeaways

- Runtime performance depends on main-thread availability, DOM work, rendering, and memory.
- Long tasks delay input and visual updates.
- Microtasks are not a safe way to yield to rendering.
- Scheduling APIs serve different purposes.
- Virtualization and workers solve different classes of problems.
- Memory leaks often come from retained references and uncleaned resources.
- Profile before applying runtime optimizations.

## Further Reading

- [web.dev: Optimize Long Tasks](https://web.dev/articles/optimize-long-tasks)
- [MDN: Event Loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop)
- [MDN: requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)
- [MDN: PerformanceObserver](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceObserver)
- [MDN: CSS Containment](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment)
- [Chrome DevTools: Memory](https://developer.chrome.com/docs/devtools/memory-problems/)

---
**Next chapter:** Frontend Framework and Application Optimization.
