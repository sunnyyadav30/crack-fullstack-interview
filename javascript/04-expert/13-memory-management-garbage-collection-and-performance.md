# Chapter 13 — Memory Management, Garbage Collection and Performance

## Learning Objectives

Understand how JavaScript values remain reachable, how garbage collection reclaims unreachable memory, identify common retention patterns, and measure performance without premature optimization.

## 1. Memory and Reachability

### 1.1 Values and memory

JavaScript abstracts memory allocation and reclamation. Developers create primitives, objects, functions, and collections without manually allocating and freeing memory in the style of C.

The runtime tracks which values are still reachable and can reclaim memory that is no longer reachable.

### 1.2 Reachability

A value is reachable when the runtime can still access it through active roots and references. Typical roots include:
- Active execution state.
- Global bindings.
- Host-managed references.
- Other runtime-defined roots.

An object reachable from a root through a chain of references remains live.

```mermaid
flowchart TD
    A[Runtime roots] --> B[Application state]
    B --> C[User object]
    C --> D[Address object]
    A --> E[Global cache]
    E --> F[Cached response]
    G[Unreferenced object] -. unreachable .-> H[Eligible for collection]
```

Unreachable does not mean immediately deleted. Collection timing is controlled by the runtime.

### 1.3 Scope and lifetime

Local variables may become unreachable after a call completes. But if a closure retains access to a local binding, the associated reachable state must remain available.

```js
function createSession() {
  const metadata = { createdAt: Date.now() };
  return () => metadata.createdAt;
}
```

The returned function keeps access to the metadata it uses.

## 2. Garbage Collection Concepts

### 2.1 Mark and sweep

A common conceptual garbage-collection strategy:
1. Start from roots.
2. Traverse references and mark reachable objects.
3. Reclaim unmarked objects.

Modern engines use more sophisticated algorithms, but reachability remains a key concept.

### 2.2 Generational collection

Many garbage collectors use the observation that many objects become unreachable quickly. They separate objects by age or generation and collect young objects more frequently, while older objects may be collected less often.

Exact policies, thresholds, and implementation details differ across engines.

### 2.3 Incremental and concurrent collection

To reduce pauses, engines may divide GC work into increments or perform parts concurrently with application execution. This is an implementation strategy, not a language guarantee.

### 2.4 Common memory-retention patterns

**Unbounded cache**

```js
const cache = new Map();

function remember(key, value) {
  cache.set(key, value);
}
```

If unique keys continually accumulate, the cache can grow indefinitely.

**Detached DOM references**

A removed UI element can remain reachable through a JavaScript variable or callback. DOM is a browser host API; retaining a detached node may keep related data alive.

**Listeners and subscriptions**

A long-lived event source can retain callbacks, which in turn retain captured state. Dispose listeners when the owning component or resource ends.

**Timers**

Intervals and scheduled callbacks can keep closures and their captured values reachable until cancelled or completed.

### 2.5 WeakMap and WeakSet

Weak collections hold keys weakly and are useful for metadata associated with object identity.

```js
const metadata = new WeakMap();

function attachMetadata(object, value) {
  metadata.set(object, value);
}
```

WeakMap keys do not keep their objects alive solely because of the map entry. Weak collections are not enumerable because their contents can disappear as a result of garbage collection at unpredictable times.

## 3. Memory Diagnostics

### 3.1 Heap snapshots

Browser DevTools and Node.js tooling can take heap snapshots and show retained objects, dominators, and retaining paths.

A practical investigation:
1. Reproduce the workflow.
2. Capture a baseline snapshot.
3. Repeat the workflow several times.
4. Capture another snapshot.
5. Compare object counts and retained size.
6. Inspect retaining paths for objects that should have been released.
7. Fix ownership/disposal and repeat the measurement.

### 3.2 Allocation profiling

Allocation profiling helps find code paths creating many objects or allocating frequently. High allocation does not automatically indicate a leak; the objects may be short-lived and collected normally.

Distinguish:
- **Leak:** memory remains reachable unexpectedly.
- **High allocation rate:** many objects are created, possibly temporarily.
- **High peak memory:** workload genuinely requires a large live set.
- **Fragmentation/engine behavior:** implementation-specific memory layout issues.

### 3.3 Weak references and FinalizationRegistry

WeakRef exposes a weak reference to an object, and FinalizationRegistry can schedule cleanup notification after an object is collected. Neither provides deterministic lifetime or timing.

Do not use finalization for critical resource release. Use explicit close/dispose methods for files, sockets, subscriptions, and other resources.

## 4. Performance Engineering

### 4.1 Measure first

Performance optimization should be evidence-driven:
1. Define a user-visible or system-level metric.
2. Profile a representative workload.
3. Identify the dominant cost.
4. Change one factor.
5. Re-measure and compare.
6. Keep the change only if it improves the target metric without unacceptable trade-offs.

### 4.2 Time complexity versus allocation

Two algorithms may have similar time complexity but very different allocation patterns. Conversely, reducing allocations can make code less readable or increase retained memory.

Consider both throughput and memory footprint.

### 4.3 Avoid micro-optimization folklore

Do not assume:
- for is always faster than map.
- object pooling always helps JavaScript.
- a particular syntax always generates faster machine code.
- fewer lines mean less CPU work.
- benchmark results transfer across engines and workloads.

Modern engines optimize hot paths dynamically. Profile the actual environment.

### 4.4 Avoid retaining unnecessary data

- Bound caches and queues.
- Remove event listeners when no longer needed.
- Clear timers and subscriptions.
- Avoid storing entire request/response payloads when only a few fields are needed.
- Release references when resource ownership ends.
- Prefer streaming or incremental processing for very large data sets when supported.

### 4.5 Resource lifecycle

Memory is not the only resource. File handles, sockets, subscriptions, workers, and observers need explicit lifecycle management.

Use clear ownership:
- Who creates the resource?
- Who uses it?
- Who is responsible for disposing it?
- What happens if initialization partially fails?

## 5. Best Practices

- Diagnose with heap snapshots and allocation profiles.
- Distinguish leaks from high but temporary allocation.
- Use bounded caches.
- Dispose listeners, timers, observers, and subscriptions.
- Prefer explicit resource cleanup over finalizers.
- Use WeakMap for object-associated metadata where weak key semantics fit.
- Profile representative user workflows.
- Optimize measured bottlenecks, not assumed ones.

## 6. Common Mistakes

- Assuming garbage collection runs immediately after a reference is removed.
- Treating WeakRef or FinalizationRegistry as deterministic cleanup.
- Calling every memory increase a leak.
- Ignoring closures retained by global callbacks or caches.
- Keeping detached objects in long-lived collections.
- Relying on microbenchmarks from a different runtime.
- Optimizing code before identifying the bottleneck.

## 7. Interview Questions and Answers

### Foundational questions
**1. Does JavaScript require manual memory management?**  
Ordinary JavaScript objects are managed by automatic garbage collection.

**2. What does reachable mean?**  
A value can be accessed through runtime roots and references.

**3. When can an object be collected?**  
When it becomes unreachable, it is eligible for collection; exact timing is not guaranteed.

**4. What is garbage collection?**  
Automatic identification and reclamation of memory that is no longer needed by the program.

**5. Can a closure retain memory?**  
Yes. A reachable closure can retain access to captured bindings and referenced objects.

### Applied understanding questions
**6. Explain mark-and-sweep.**  
The collector marks values reachable from roots and reclaims unmarked objects.

**7. What is generational GC?**  
A strategy that collects young objects more frequently based on the observation that many objects have short lifetimes.

**8. How can event listeners cause memory leaks?**  
Long-lived event sources can retain callbacks, and callbacks can retain large object graphs.

**9. What is the purpose of WeakMap?**  
It associates values with object keys without keeping those keys alive solely through the map.

**10. Why are weak collections not enumerable?**  
Their entries can disappear due to garbage collection at unpredictable times, so stable enumeration would be misleading.

### Internals and debugging questions
**11. How do you distinguish a leak from high allocation?**  
A leak involves unexpected retained reachability; high allocation can consist of short-lived objects that are collected normally.

**12. What does a heap snapshot show?**  
A view of heap objects and their references, retained sizes, and retaining paths at a point in time.

**13. Should FinalizationRegistry release important resources?**  
No. Finalization timing is nondeterministic. Use explicit disposal.

**14. What is allocation profiling useful for?**  
Finding code paths that create many objects or contribute to allocation pressure.

**15. How can a cache cause memory growth?**  
If entries are never evicted or bounded, each unique key can retain associated values indefinitely.

### Engineering scenario questions
**16. How would you investigate a production memory leak?**  
Reproduce a representative workload, compare heap snapshots, inspect retaining paths, identify ownership failures, fix disposal or references, and repeat the measurement.

**17. Why is object pooling not automatically beneficial?**  
It can retain objects longer, add management complexity, and fight the engine's optimized allocation and garbage collection strategies.

**18. What is the difference between memory usage and retained size?**  
Memory usage is an overall measurement; retained size estimates memory that would become reclaimable if a given object and its exclusively retained subgraph were removed.

**19. Why are weak references unsuitable for deterministic caches?**  
Collection timing is unpredictable and entries can disappear at any time; use explicit size and eviction policies for deterministic cache behavior.

**20. What is a sound optimization workflow?**  
Measure a representative workload, locate the dominant cost, make a targeted change, and verify the result under the same conditions.

## 8. Practical Exercises

1. Create a closure that retains a large object and inspect its reachability.
2. Build an unbounded Map cache, observe growth, then add a maximum size.
3. Attach and dispose event listeners in a repeatable UI workflow.
4. Compare heap snapshots before and after repeated component mount/unmount cycles.
5. Use allocation profiling to find a frequently allocating function.
6. Associate metadata with objects using WeakMap.
7. Explain why FinalizationRegistry cannot be a correctness mechanism.
8. Benchmark two implementations using representative data and multiple runs.
9. Document resource ownership and disposal for a worker or subscription.
10. Write a short memory investigation report with evidence and a regression test.

## Key Takeaways

- Garbage collection is based on reachability, not lexical scope alone.
- Closures, caches, listeners, and timers can retain object graphs.
- Weak collections have useful but deliberately limited semantics.
- Heap snapshots and allocation profiles answer different questions.
- Performance work should be driven by representative measurements.
