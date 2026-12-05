# Chapter 04: JavaScript and Bundle Optimization

## Learning Objectives

- Explain how JavaScript affects download, parse, compile, execution, memory, and responsiveness.
- Read bundle analysis output and identify expensive dependencies.
- Apply tree shaking, code splitting, dynamic imports, and lazy loading appropriately.
- Reduce main-thread work and use Web Workers for suitable computation.
- Understand the trade-offs of splitting, preloading, and third-party dependencies.
- Establish repeatable bundle and runtime performance checks.

## 1. JavaScript Has Multiple Costs

JavaScript affects performance beyond its compressed download size. A browser may need to:
1. Transfer the script over the network.
2. Decompress it.
3. Parse and compile it.
4. Execute top-level and application code.
5. Allocate objects and retain memory.
6. Update the DOM and styles.
7. Perform garbage collection as memory pressure changes.

A 200 KB compressed bundle can expand significantly after decompression and can require substantial CPU time on a low-powered device. Download size is important, but it is not a complete performance metric.

### 1.1 Main-thread competition

The main thread coordinates much of the browser's document work, event handling, style calculation, layout, and rendering. Long-running JavaScript can delay input processing and visual updates.

The browser cannot interrupt arbitrary synchronous JavaScript in the middle of a task. A task that monopolizes the main thread can create long tasks and poor INP.

## 2. Bundle Anatomy and Analysis

A production bundle may contain:
- Application code.
- Framework runtime.
- Shared utilities.
- Dependencies.
- Polyfills.
- Route-specific code.
- CSS and generated assets.
- Duplicated modules from dependency or build configuration issues.

Use the bundler's analysis output to inspect module sizes and dependency relationships. Tools include webpack-bundle-analyzer, source-map-explorer, Rollup visualizers, and framework-specific analyzers.

A useful analysis process:
1. Record the current production build.
2. Identify the largest chunks.
3. Inspect which modules dominate each chunk.
4. Find duplicate packages and unexpectedly included code.
5. Check whether a dependency is imported from a broad entry point.
6. Compare compressed transfer size and parsed/compiled cost.
7. Make one change and compare the resulting graph.

Do not optimize a bundle based only on its largest package. A large library used on every route may be worth optimizing, while a larger dependency confined to a rare admin route may have little impact on first load.

## 3. Tree Shaking and Dead-Code Elimination

Tree shaking removes unused exports when the bundler can statically analyze module dependencies. It works best with static ES module imports and packages that expose side-effect information accurately.

```js
// Prefer a narrow import when the package supports it.
import { formatCurrency } from "./format-currency.js";

export function renderPrice(value) {
  return formatCurrency(value);
}
```

Potential barriers:
- CommonJS modules with dynamic export behavior.
- Dynamic property access that prevents static analysis.
- Incorrect `sideEffects` metadata.
- Importing broad entry points.
- Side-effectful module initialization.
- Runtime reflection that makes usage hard to determine.

Never mark a package as side-effect-free unless that claim is correct. Incorrect metadata can cause required CSS registration, polyfills, or initialization code to be removed.

### 3.1 Dynamic imports and dead code

Static imports define dependencies during module graph construction. Dynamic import creates an asynchronous boundary:

```js
async function openEditor() {
  const { Editor } = await import("./editor.js");
  return new Editor();
}
```

The module is fetched when needed and can be emitted as a separate chunk. This reduces initial work only if the deferred feature is not needed immediately and the loading delay is acceptable.

## 4. Code Splitting

### 4.1 Route-based splitting

Split code at navigation boundaries so users download code for the route they visit rather than the entire application.

In React:

```tsx
import { lazy, Suspense } from "react";

const ReportsPage = lazy(() => import("./ReportsPage"));

export function App() {
  return (
    <Suspense fallback={<p>Loading reports…</p>}>
      <ReportsPage />
    </Suspense>
  );
}
```

The fallback should preserve context and avoid large layout shifts. Error boundaries should handle chunk-load failures, including stale HTML referencing an old asset after deployment.

### 4.2 Component-level splitting

Split large features that are not needed for the initial view, such as rich text editors, maps, charts, or complex configuration panels. Avoid splitting tiny components into many requests because request overhead and scheduling can outweigh the savings.

### 4.3 Splitting trade-offs

| Benefit | Cost / risk |
|---|---|
| Smaller initial bundle | More requests or navigation-time loading |
| Feature code loaded on demand | User may wait when opening feature |
| Better route isolation | Shared dependencies may be duplicated |
| Less startup parsing | More complex chunk caching and deployment behavior |
| Reduced unused code | Requires accurate loading states and error recovery |

A good split follows user journeys and feature boundaries, not arbitrary file counts.

## 5. Preloading and Prefetching Code

- Preload a resource needed by the current page soon.
- Prefetch a resource likely to be used in a future navigation.
- Framework routers may prefetch route chunks based on viewport or intent.

Aggressive prefetching can waste bandwidth and compete with current content. Use it when the likelihood of navigation and the cost of a future wait justify the transfer.

## 6. Reduce Execution Work

### 6.1 Avoid expensive startup work

Avoid large computations, synchronous parsing of huge JSON payloads, and initialization of rarely used features during application startup. Initialize features when needed and cache results when correctness permits.

### 6.2 Break up long tasks

A large loop can block rendering:

```js
function process(items) {
  for (const item of items) {
    expensiveOperation(item);
  }
}
```

For non-urgent work, yield between batches:

```js
async function processInBatches(items, batchSize = 100) {
  for (let i = 0; i < items.length; i += batchSize) {
    const batch = items.slice(i, i + batchSize);
    for (const item of batch) expensiveOperation(item);

    // Yield so the browser can process other work.
    await new Promise(resolve => setTimeout(resolve, 0));
  }
}
```

This is a simple teaching pattern. For scheduling work cooperatively, consider `scheduler.yield()` where supported and provide a fallback. A zero-delay timeout schedules a later task; it does not guarantee an immediate frame.

### 6.3 Debounce and throttle

Debounce delays execution until events stop arriving for a period, useful for search input. Throttle limits execution frequency, useful for scroll or resize handlers when work must occur periodically.

Neither should be used blindly. Input feedback should remain responsive, and modern browser APIs such as IntersectionObserver or ResizeObserver can avoid high-frequency polling in many cases.

## 7. Web Workers and Off-Main-Thread Work

Workers execute JavaScript in a separate global context and communicate with the main thread through messages. They are useful for CPU-bound work that can be separated from DOM access.

```js
// main.js
const worker = new Worker(
  new URL("./search.worker.js", import.meta.url),
  { type: "module" }
);

worker.postMessage({ query: "camera", items: largeDataset });

worker.addEventListener("message", (event) => {
  renderResults(event.data);
});
```

```js
// search.worker.js
self.addEventListener("message", (event) => {
  const { query, items } = event.data;
  const results = items.filter(item =>
    item.name.toLowerCase().includes(query.toLowerCase())
  );
  self.postMessage(results);
});
```

Workers cannot directly manipulate the document DOM. Message serialization or structured cloning has a cost; large data copies can offset the benefit. Transferable objects can move ownership of supported buffers instead of copying them.

Use workers for CPU-heavy parsing, filtering, image processing, or calculations when profiling demonstrates main-thread pressure.

## 8. Third-Party JavaScript

Analytics, chat widgets, advertising, experimentation, and embedded media can add network requests, execution cost, and privacy implications.

Inventory third-party scripts:
- Who owns the integration?
- Is it required for the current task?
- Does it block rendering or consume main-thread time?
- Can it load after consent or user intent?
- Can it be replaced with a lighter integration?
- What happens if it fails?

Use async loading where semantics allow, lazy-load embeds, and isolate optional features. Do not delay required security or consent behavior for a superficial performance score.

## 9. Bundle Optimization Workflow

1. Build production assets.
2. Capture initial and route-specific bundle sizes.
3. Analyze module composition and duplication.
4. Measure runtime startup and interaction traces.
5. Identify unused or rarely used dependencies.
6. Apply narrow imports, tree shaking, or code splitting.
7. Validate chunk loading, error recovery, and navigation.
8. Compare lab performance and field metrics.
9. Add CI budgets and regression alerts.

## 10. Common Mistakes and Best Practices

**Mistakes:** equating compressed bytes with execution cost; splitting every component; prefetching every route; trusting tree shaking without checking output; marking side-effectful packages as pure; moving tiny tasks to workers; ignoring chunk deployment failures; loading third-party scripts without ownership.

**Best practices:** profile before changing dependencies; split at meaningful route/feature boundaries; measure parse and execution cost; lazy-load optional heavy features; use workers for isolated CPU work; keep chunks cacheable; test slow networks and stale deployments.

## 11. Interview Questions and Answers

### Q1. Why does JavaScript affect performance beyond download size?
It must be decompressed, parsed, compiled, executed, and may allocate memory and trigger rendering work. CPU time on slower devices can dominate even when transfer size is modest.

### Q2. What is tree shaking?
A bundler optimization that removes unused statically analyzable exports from the dependency graph. It works best with ES modules and accurate package side-effect metadata.

### Q3. What is code splitting and when is it useful?
It separates code into chunks loaded at different times, commonly by route or feature. It reduces initial download and execution when deferred code is not needed immediately, but can introduce later navigation waits and additional requests.

### Q4. What is the difference between lazy loading and prefetching?
Lazy loading defers resource loading until it is needed or approached. Prefetching fetches a resource ahead of an expected future need. Both should be guided by user behavior and bandwidth competition.

### Q5. How do Web Workers improve responsiveness?
They move suitable CPU-bound work off the main thread, allowing the main thread to process input and rendering. Communication and data transfer have costs, and workers cannot directly access the DOM.

### Q6. How would you identify a duplicated dependency?
Inspect bundle analyzer output and module graphs for repeated package versions or modules in multiple chunks. Then examine dependency versions, import paths, and bundler configuration before applying deduplication.

### Q7. Why can excessive code splitting hurt performance?
It can create additional requests, delay feature navigation, duplicate shared modules, and increase scheduling overhead. Split around meaningful user journeys and measure the result.

### Q8. How should third-party scripts be managed?
Inventory them, assign ownership, measure their cost, load them only when needed, defer optional integrations, and define behavior when they fail. Include consent and privacy requirements.

### Q9. What is a long task?
A task that occupies the main thread for an extended period and delays other work such as input processing and rendering. Break suitable work into smaller tasks or move CPU-heavy work to a worker.

### Q10. How do you validate a bundle optimization?
Compare production bundle composition and transfer size, parse/execute cost, route navigation, interaction metrics, and field performance. Also test chunk loading and cache behavior after deployment.

## 12. Practical Exercises

1. Analyze a production bundle and identify its five largest modules.
2. Replace a broad import with narrow imports and verify actual tree-shaking output.
3. Split a chart or editor feature with dynamic import and measure initial route impact.
4. Implement a worker for filtering a large dataset and compare main-thread responsiveness.
5. Build a route-based lazy-loading example with loading and error states.
6. Inventory third-party scripts on a page and propose an evidence-based loading policy.

## Key Takeaways

- JavaScript cost includes transfer, parse, compile, execution, memory, and rendering.
- Bundle analysis reveals dependency composition and duplication.
- Tree shaking depends on static analyzability and accurate side-effect metadata.
- Code splitting reduces initial work but can move latency to later interactions.
- Workers help with isolated CPU-heavy work, not DOM manipulation.
- Third-party code must be measured and governed like first-party code.

## Further Reading

- [web.dev: Reduce JavaScript Payloads with Code Splitting](https://web.dev/articles/reduce-javascript-payloads-with-code-splitting)
- [MDN: JavaScript Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
- [MDN: Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)
- [webpack: Code Splitting](https://webpack.js.org/guides/code-splitting/)
- [Rollup: Tree Shaking](https://rollupjs.org/)
- [Chrome DevTools: Coverage](https://developer.chrome.com/docs/devtools/coverage/)

---
**Next chapter:** Network, Resource Loading and Delivery Optimization.
