# V8 Engine, Memory Model and Garbage Collection

## Learning objectives

Understand JavaScript execution, heap allocation and memory diagnosis in Node processes.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- V8 parses and compiles JavaScript, uses interpreter and optimizing compiler tiers, and manages JavaScript heap memory. Optimization depends on runtime feedback and can be invalidated by changing object shapes or unstable assumptions.
- The call stack tracks active execution frames; the heap stores dynamically allocated objects. Closures can retain references to objects longer than expected.
- Garbage collection reclaims unreachable objects. Modern V8 uses generational collection and multiple strategies to balance pause time and throughput. A memory leak is often reachable memory that is no longer useful, not memory the collector failed to find.
- Node memory also includes native allocations and external Buffer memory; heap metrics alone do not describe total resident memory.

## Internal working

```text
JavaScript source
   -> parse / bytecode
   -> execute and collect feedback
   -> optimize hot code
   -> deoptimize if assumptions fail

reachable objects survive GC; unreachable objects can be reclaimed
```

## Practical example

```js
const usage = process.memoryUsage();
console.log({
  heapUsed: usage.heapUsed,
  external: usage.external,
  arrayBuffers: usage.arrayBuffers,
  rss: usage.rss
});
```

## Production considerations and trade-offs

Compare heap used, external memory, array buffers and RSS. Use heap snapshots carefully in production because they can pause the process and contain sensitive data. Look for retaining paths, not just large object counts.

## Interview questions

1. **Explain stack versus heap in a Node process.**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **Why can a Buffer-heavy service have high RSS but modest V8 heap usage?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **What is a retaining path in a heap snapshot?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **How can object-shape instability affect optimization?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Create a controlled leak with a global Map, capture heap snapshots before and after growth, and identify the retaining path. Repeat with Buffer allocations.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- V8 docs: https://v8.dev/docs
- Node process: https://nodejs.org/api/process.html
