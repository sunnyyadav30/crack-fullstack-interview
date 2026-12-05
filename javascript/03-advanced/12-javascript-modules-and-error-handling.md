# Chapter 12 — JavaScript Modules and Error Handling

## Learning Objectives

Understand ES module boundaries, imports and exports, live bindings, dynamic loading, and robust synchronous/asynchronous error-handling strategies.

## 1. Why Modules?

A module organizes code into explicit files with controlled exports. Modules help:
- Separate responsibilities.
- Define public APIs.
- Reuse functionality.
- Avoid accidental global declarations.
- Make dependencies visible.

### 1.1 Named exports

```js
// math.js
export function add(left, right) {
  return left + right;
}

export const PI = Math.PI;
```

Import named exports:

```js
import { add, PI } from "./math.js";
```

### 1.2 Default exports

```js
// logger.js
export default function log(message) {
  console.log(message);
}
```

```js
import log from "./logger.js";
```

A module can have one default export and multiple named exports. Named exports often make usage and refactoring clearer.

## 2. Module Semantics

### 2.1 Module scope

Top-level declarations in a module are module-scoped. They do not automatically become properties of the global object. Modules are always strict mode.

### 2.2 Live bindings

Imports are read-only live bindings to exported values, not independent snapshots.

```js
// counter.js
export let count = 0;
export function increment() {
  count += 1;
}
```

```js
// consumer.js
import { count, increment } from "./counter.js";

console.log(count); // 0
increment();
console.log(count); // 1
```

The importing module cannot assign to the imported binding, but it observes updates from the exporting module.

### 2.3 Static imports

Static imports are declared at module top level and are analyzable before evaluation. They create dependencies in the module graph.

### 2.4 Dynamic import

`import()` loads a module asynchronously and returns a Promise.

```js
async function openEditor() {
  const module = await import("./editor.js");
  module.mountEditor();
}
```

Dynamic imports are useful for conditional or lazy-loaded features.

### 2.5 Re-exporting

```js
export { add, PI } from "./math.js";
export { default as Logger } from "./logger.js";
```

A barrel file can simplify imports but should not create confusing dependency cycles or hide module boundaries.

### 2.6 Circular dependencies

Modules can participate in cycles. Imports are live bindings, and evaluation order follows module graph rules. Cycles can be valid but may expose uninitialized bindings if a module reads a dependency too early.

Prefer dependency structures that are easy to reason about and avoid unnecessary cycles.

## 3. Error Handling

### 3.1 Error objects

Use Error or a subclass to represent exceptional conditions.

```js
throw new Error("Unable to save record");
```

Built-in error classes include TypeError, RangeError, ReferenceError, SyntaxError, and others.

### 3.2 try/catch/finally

```js
let connection;

try {
  connection = openConnection();
  performWork(connection);
} catch (error) {
  reportError(error);
  throw error;
} finally {
  connection?.close();
}
```

Finally runs during normal completion and abrupt completion, including return and throw, subject to control-flow semantics.

### 3.3 Custom errors

```js
class ValidationError extends Error {
  constructor(message, options) {
    super(message, options);
    this.name = "ValidationError";
  }
}
```

Use domain-specific errors when callers need to distinguish failure categories.

### 3.4 Error cause

```js
try {
  await repository.save(record);
} catch (error) {
  throw new Error("Could not persist record", { cause: error });
}
```

The cause preserves lower-level context while the new message adds domain meaning.

### 3.5 Async errors

A rejected Promise can be handled with catch or try/catch around await.

```js
async function loadPage() {
  try {
    return await fetchPageData();
  } catch (error) {
    return createErrorView(error);
  }
}
```

Do not assume try/catch catches a Promise rejection if the Promise is not awaited or returned inside the relevant async control flow.

## 4. Module Architecture and Error Policy

### 4.1 Dependency direction

Organize modules around cohesive responsibilities. Keep core domain logic independent from infrastructure where possible.

```mermaid
flowchart TD
    A[Application entry] --> B[Use cases]
    B --> C[Domain model]
    B --> D[Repository interface]
    E[Infrastructure adapter] --> D
```

This is one possible dependency direction, not a mandatory layout.

### 4.2 Error taxonomy

Separate failures by meaning:
- Validation errors: input does not satisfy domain rules.
- Not-found errors: requested resource is absent.
- Authorization errors: operation is not permitted.
- Infrastructure errors: database, network, or external dependency failure.
- Programmer errors: violated assumptions or incorrect use of APIs.

Map internal failures to safe external responses at the application boundary. Do not expose secrets, stack traces, or internal infrastructure detail to end users.

### 4.3 Avoid swallowing failures

```js
try {
  await saveRecord();
} catch (error) {
  logger.error({ error }, "Save failed");
  throw error;
}
```

If recovery is not possible at this layer, propagate the failure. Silent catches make systems appear successful when they are not.

### 4.4 Module initialization and side effects

Avoid expensive or environment-dependent work at module top level when it makes importing the module unpredictable. Prefer explicit initialization functions for connections, timers, and other long-lived resources.

### 4.5 Testing modules

Test public behavior and important boundaries. Mock or inject external dependencies rather than relying on import-time global state.

## 5. Best Practices

- Prefer explicit named exports for stable APIs.
- Keep modules cohesive and dependency direction understandable.
- Use dynamic import for deliberate lazy loading.
- Avoid unnecessary cyclic dependencies.
- Model expected failures with clear error types or result contracts.
- Preserve causes when adding context.
- Catch errors only when you can recover, translate, or add useful context.
- Keep secrets and internal stack details out of public error responses.

## 6. Common Mistakes

- Confusing import bindings with copied values.
- Assuming module top-level declarations become globals.
- Using dynamic import without handling its rejection.
- Creating large barrel files that obscure ownership.
- Reading cyclic dependencies before their bindings initialize.
- Swallowing errors with empty catch blocks.
- Expecting try/catch to catch an un-awaited rejected Promise.
- Performing fragile side effects during module import.

## 7. Interview Questions and Answers

### Foundational questions
**1. What is an ES module?**  
A JavaScript code unit with its own scope and explicit import/export interface.

**2. What is a named export?**  
An exported binding imported using its exported name, optionally aliased.

**3. What is a default export?**  
The module's designated default export, imported without braces.

**4. Are modules strict mode?**  
Yes. ES modules are always strict mode.

**5. Do module declarations become global properties?**  
No. They remain in module scope.

### Applied understanding questions
**6. What is a live binding?**  
An import reflects the current exported binding value rather than a one-time copied snapshot.

**7. What does dynamic import return?**  
A Promise that fulfills with the module namespace object or rejects if loading/evaluation fails.

**8. Why use dynamic import?**  
For conditional loading, lazy features, and code-splitting boundaries.

**9. What is a circular dependency?**  
A cycle in the module dependency graph where modules depend on each other directly or indirectly.

**10. Can circular dependencies work?**  
Yes, but evaluation order and early reads can expose uninitialized bindings.

### Internals and debugging questions
**11. What does finally do in try/catch?**  
It runs during completion of the try/catch construct, usually for cleanup.

**12. How do you preserve an original error while adding context?**  
Wrap it using an Error cause or retain it as structured metadata.

**13. Does try/catch catch every async rejection?**  
No. It catches a rejection only when it is awaited or otherwise converted into a throw within the try's control flow.

**14. When should an error be swallowed?**  
Only when the failure is intentionally handled and the caller's contract defines a valid fallback; otherwise propagate or report it.

**15. Why avoid module import side effects?**  
They make imports order-dependent, harder to test, and potentially environment-sensitive.

### Engineering scenario questions
**16. How would you structure module dependencies?**  
Keep modules cohesive, direct dependencies inward toward domain logic where useful, and isolate infrastructure behind interfaces or adapters.

**17. How would you expose internal errors safely through an API?**  
Translate them into stable public error codes/messages and avoid returning stack traces or sensitive details.

**18. How should circular dependencies be reduced?**  
Extract shared contracts or move orchestration into a higher-level module so lower-level modules do not import each other.

**19. What is a module namespace object?**  
An object-like namespace representing a module's exported bindings, returned by dynamic import and used by module namespace semantics.

**20. How do you test a module that performs I/O?**  
Inject dependencies or adapters and test the module's behavior separately from concrete infrastructure.

## 8. Practical Exercises

1. Split a utility file into named-export modules.
2. Create a default export and compare its import syntax.
3. Demonstrate live bindings across two modules.
4. Use dynamic import to load a feature on demand.
5. Create a circular dependency and observe safe versus unsafe reads.
6. Define a custom ValidationError class.
7. Wrap an infrastructure failure while preserving cause.
8. Fix a floating Promise rejection.
9. Refactor import-time initialization into an explicit start function.
10. Design a small error taxonomy for a CRUD service.

## Key Takeaways

- ES modules have explicit interfaces and module scope.
- Imported bindings are live and read-only to the importer.
- Dynamic import returns a Promise.
- Error handling should preserve context and recover only when appropriate.
- Clear module boundaries reduce coupling and improve testing.
