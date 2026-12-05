# V8 Engine, Memory Model and Garbage Collection

## Learning objectives

Node executes JavaScript using the V8 engine. Runtime performance and memory behavior are influenced by parsing, compilation, object representation, garbage collection and native allocations. Understanding these internals helps diagnose latency, memory growth and performance regressions.

After this chapter, you should be able to:
- Explain V8's broad execution pipeline and optimization tiers.
- Distinguish stack, JavaScript heap, external memory and RSS.
- Explain reachability, generational garbage collection and retaining paths.
- Diagnose leaks and memory pressure with Node diagnostics.
- Recognize how code shape and allocation patterns affect performance.

## 1. Node and V8

Node embeds V8, the JavaScript engine, but Node is more than V8. V8 executes JavaScript and manages its heap; Node adds APIs for files, networking, processes, streams and other runtime facilities. Native modules and Buffers can allocate memory outside the ordinary V8 object heap.

A simplified execution pipeline:

```mermaid
flowchart TD
  A[JavaScript source] --> B[Parse and build internal representation]
  B --> C[Bytecode / interpreter execution]
  C --> D[Collect runtime feedback]
  D --> E[Optimize hot code]
  E --> F[Optimized machine code]
  F --> G{Assumptions still valid?}
  G -->|Yes| H[Continue optimized execution]
  G -->|No| I[Deoptimization]
  I --> C
```

This is intentionally simplified. V8 uses multiple tiers and sophisticated feedback mechanisms; the exact pipeline changes across releases. Avoid claiming that every function is always compiled into optimized machine code.

## 2. Execution stack and heap

The call stack tracks active function calls and local execution state. The heap stores dynamically allocated objects, arrays, closures and other values managed by V8. A reference from a live object or root can keep another object reachable.

A common leak is not an object the garbage collector cannot understand; it is an object that remains reachable through an unintended reference. Examples include:
- Global arrays or Maps that grow indefinitely.
- Event listeners retaining request-scoped closures.
- Caches without size or TTL limits.
- Timers that retain objects after the request is complete.
- Queues that accept work faster than consumers process it.

## 3. Garbage collection and generational behavior

Garbage collection reclaims memory that is no longer reachable from roots. V8 uses generational strategies because many objects are short-lived: newly allocated objects are managed differently from objects that survive collections. Long-lived objects may be promoted to older generations. Collection algorithms balance throughput, memory use and pause duration.

GC is not a substitute for lifecycle management. If an application retains an object in a global Map, the collector must keep it alive. The correct fix is to remove the reference or bound the cache, not to force more garbage collection.

GC can affect latency through pauses and CPU work. Inspect GC activity together with allocation rate, heap growth and request latency.

## 4. Node memory metrics

`process.memoryUsage()` reports several useful values:

- `heapUsed`: V8 heap currently used.
- `heapTotal`: V8 heap space allocated.
- `external`: memory associated with native objects bound to JavaScript objects.
- `arrayBuffers`: memory used by ArrayBuffer and SharedArrayBuffer allocations, including Buffer-related allocations.
- `rss`: resident set size for the process, including code, native allocations, heap and other resident pages.

```js
import process from 'node:process';

setInterval(() => {
  const m = process.memoryUsage();
  console.log({
    heapUsedMiB: Math.round(m.heapUsed / 1024 / 1024),
    externalMiB: Math.round(m.external / 1024 / 1024),
    arrayBuffersMiB: Math.round(m.arrayBuffers / 1024 / 1024),
    rssMiB: Math.round(m.rss / 1024 / 1024)
  });
}, 10_000).unref();
```

A Buffer-heavy service may show modest heapUsed but high external memory and RSS. Conversely, a heap leak may show a rising heapUsed baseline after repeated GC cycles. Always compare trends, not a single sample.

## 5. Heap snapshots and retaining paths

A heap snapshot captures object graph information. The important question is not merely which object type is large, but why those objects remain reachable. A retaining path shows the references connecting a GC root to the object.

A practical investigation:
1. Reproduce memory growth with representative traffic.
2. Capture a baseline snapshot at a controlled point.
3. Continue load and capture another snapshot after growth.
4. Compare object counts and retained sizes.
5. Inspect retaining paths for unexpected roots such as global collections or listeners.
6. Fix ownership/cleanup and verify the post-fix trend.

Heap snapshots can pause the process, consume substantial memory and contain sensitive data. Capture them in staging or a controlled diagnostic environment where possible. Do not casually expose snapshots because they may contain credentials, user data or request contents.

## 6. Object shapes and optimization

V8 uses internal object-shape information (often discussed as hidden classes or maps) to optimize property access. Code that creates many objects with consistent property names and initialization order can be easier for the engine to optimize than code that repeatedly adds/deletes properties in unpredictable ways.

This is not a reason to contort application design around undocumented engine details. Measure before changing code. Stable data shapes, avoiding unnecessary polymorphism in hot paths and reducing allocation churn can help, but clarity and correctness remain primary.

## 7. Memory limits and container behavior

V8 heap limits are not identical to container memory limits. A process can be killed by the operating system or container runtime due to RSS or cgroup memory pressure before the JavaScript heap reaches its configured maximum. Native allocations, Buffer memory, worker threads and child processes all contribute to deployment memory.

When setting heap limits, leave headroom for external memory and runtime overhead. In a multi-worker deployment, account for the memory of every process and isolate.

## 8. Common mistakes

- Treating heapUsed as total process memory.
- Assuming GC can reclaim globally referenced objects.
- Increasing the heap limit without finding why memory grows.
- Capturing heap snapshots in a latency-sensitive production process without planning.
- Assuming every function is optimized or every deoptimization is a bug.
- Ignoring external Buffer memory and native addons.
- Measuring memory only at process startup rather than across load and GC cycles.

## 9. Interview questions and answers

### 1. Explain stack versus heap in a Node process.

The stack tracks active execution frames and call state; the heap stores dynamically allocated objects managed by V8. Reachable heap objects remain alive. Node also has native and external allocations outside the ordinary V8 heap, so process memory is broader than heap usage.

### 2. Why can a Buffer-heavy service have high RSS but modest heap usage?

Buffer data is backed by ArrayBuffer/external memory and contributes to process RSS without appearing as ordinary JavaScript object payload in heapUsed. Inspect external, arrayBuffers and RSS along with heap metrics to understand the full memory footprint.

### 3. What is a retaining path?

It is the reference chain from a garbage-collection root to an object. If a global Map points to a cache entry, that path keeps the entry alive. Heap snapshots use retaining paths to explain why objects cannot be collected and help locate the owner that should release them.

### 4. What is generational garbage collection?

It groups objects by age/lifetime assumptions. Many objects die young, so collecting a young generation frequently can be efficient. Objects that survive may be promoted and handled by older-generation collection strategies. This improves average efficiency but does not eliminate pauses or application-level leaks.

### 5. How can object-shape instability affect optimization?

V8 gathers feedback about property access and object shapes in hot code. Highly polymorphic access patterns or changing object layouts can make some optimized assumptions less effective or trigger deoptimization. Treat this as a profiling topic, not a blanket rule to make all objects identical.

### 6. How do you distinguish a heap leak from external-memory growth?

Track heapUsed, external, arrayBuffers and RSS over time, ideally after comparable GC cycles and workload. A rising heapUsed baseline suggests retained JavaScript objects; rising external/arrayBuffers with stable heapUsed suggests Buffer or native allocations. Inspect heap snapshots and allocation profiles for the relevant category.

## 10. Practical exercises

1. Create a controlled leak using a global Map and compare heap snapshots before and after growth.
2. Create a Buffer allocation workload and compare heapUsed, external, arrayBuffers and RSS.
3. Register listeners repeatedly without cleanup, inspect retaining paths, then fix the lifecycle.
4. Benchmark a hot function with stable versus changing object shapes; profile rather than relying on intuition.
5. Run the service under a container memory limit and document how RSS, heap limit and process termination interact.

## Key takeaways

V8 manages JavaScript execution and heap memory, but Node process memory includes native and external allocations. Diagnose memory by measuring all relevant categories and following retaining paths. Garbage collection reclaims unreachable objects; it cannot correct unbounded ownership or cache policies.

## Further reading

- [V8 documentation](https://v8.dev/docs)
- [Node.js process.memoryUsage](https://nodejs.org/api/process.html#processmemoryusage)
- [Node.js diagnostics](https://nodejs.org/en/learn/diagnostics/memory)
- [V8 garbage collection](https://v8.dev/blog/trash-talk)
