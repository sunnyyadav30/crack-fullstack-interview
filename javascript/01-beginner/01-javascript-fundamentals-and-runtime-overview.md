# Chapter 01 — JavaScript Fundamentals and Runtime Overview

## Learning Objectives

By the end of this chapter, you should be able to explain what JavaScript is, distinguish the language from its runtime environments, understand the role of ECMAScript and JavaScript engines, and describe how source code becomes executable behavior.

## 1. The Language

### 1.1 What is JavaScript?

JavaScript is a high-level, dynamically typed, garbage-collected programming language standardized by ECMA International as ECMAScript. It is widely used for browser interfaces, servers, command-line tools, automation, and embedded scripting.

Important characteristics:

- **High-level:** the language abstracts machine-level memory and instruction details.
- **Dynamically typed:** values have types; variables can refer to values of different types over time.
- **Multi-paradigm:** supports imperative, object-oriented, and functional styles.
- **Prototype-based:** objects can delegate property lookup through prototypes.
- **Garbage-collected:** the runtime automatically reclaims unreachable memory.
- **Event-driven and asynchronous-capable:** language primitives and host APIs support non-blocking workflows.

JavaScript is not Java. The names are historically related, but the languages have different designs, type systems, and execution models.

### 1.2 ECMAScript versus JavaScript

ECMAScript is the language specification. JavaScript is the common name for implementations of that language, together with host-provided capabilities.

The specification describes language behavior such as:

- Values and types
- Expressions and statements
- Functions and objects
- Promise semantics
- Modules
- Iteration protocols
- Built-in objects

It does not require every host to provide the same APIs. For example, `document` is provided by browser environments, while `process` is provided by Node.js.

### 1.3 A first program

```js
const language = "JavaScript";

function greet(name) {
  return `Hello, ${name}!`;
}

console.log(greet(language));
```

Expected output:

```text
Hello, JavaScript!
```

A program is composed of declarations, expressions, statements, and function definitions. The runtime evaluates those constructs according to the ECMAScript specification.

### 1.4 Variables and declarations

```js
const applicationName = "Storefront"; // binding cannot be reassigned
let requestCount = 0;                 // binding can be reassigned
requestCount += 1;
```

Prefer `const` by default, then use `let` when reassignment is required. Avoid `var` in new code because its function-scoped behavior and hoisting rules are easier to misuse.

Remember: `const` prevents rebinding, not mutation of an object.

```js
const settings = { theme: "light" };
settings.theme = "dark"; // allowed
// settings = {};        // TypeError: cannot reassign the binding
```

## 2. Engines and Runtimes

### 2.1 JavaScript engine

An engine implements JavaScript language semantics. It typically parses source code, produces an internal representation such as bytecode or an intermediate representation, and executes it. Modern engines often profile hot code and optimize it.

Examples of engines include V8, SpiderMonkey, and JavaScriptCore.

A simplified model:

```mermaid
flowchart TD
    A[JavaScript source] --> B[Parser]
    B --> C[AST / internal representation]
    C --> D[Bytecode or baseline execution]
    D --> E[Runtime profiling]
    E --> F[Optimized machine code]
    F --> G[Execution]
```

This is a conceptual pipeline, not a promise that every engine uses the same stages or names.

### 2.2 Runtime environment

A runtime combines an engine with host services and platform APIs.

| Environment | Typical host capabilities |
|---|---|
| Browser | DOM, timers, fetch, events, storage, rendering integration |
| Node.js | File system, networking, process APIs, streams, timers |
| Deno | Web-standard APIs plus runtime-specific permissions and tooling |
| JavaScriptCore embedding | APIs supplied by the embedding application |

The engine evaluates language constructs. The host provides capabilities outside the language specification.

### 2.3 Browser versus Node.js

The same language feature can work in both environments:

```js
const total = [10, 20, 30].reduce((sum, value) => sum + value, 0);
console.log(total);
```

But host APIs differ:

```js
// Browser
console.log(window.location.href);

// Node.js
console.log(process.version);
```

Do not assume browser globals exist in a server runtime, or that Node.js modules are available in a browser.

## 3. Scripts, Modules and Strict Mode

### 3.1 Script versus module

A classic script and an ECMAScript module have different loading and scope semantics.

| Feature | Classic script | ES module |
|---|---|---|
| Top-level declarations | May interact with global environment according to declaration type | Module-scoped |
| Strict mode | Not automatically strict | Always strict |
| Imports/exports | Not native static module syntax | Supported |
| Loading | Depends on script attributes and host | Module graph, deferred evaluation in browsers |
| Top-level `this` | Commonly global object in browser classic scripts | `undefined` |

Browser example:

```html
<script src="/scripts/legacy.js"></script>
<script type="module" src="/scripts/app.js"></script>
```

Modules are the preferred foundation for modern application code because they make dependencies explicit and isolate module scope.

### 3.2 Strict mode

Strict mode removes or changes some historically permissive behaviors and turns certain silent failures into errors.

```js
"use strict";

function updateProfile() {
  // undeclaredName = "value"; // ReferenceError
}
```

ES modules are automatically strict. For legacy scripts, the directive can enable strict mode.

### 3.3 Feature support and compatibility

A language feature being standardized does not imply every deployed runtime supports it. Compatibility depends on browser or runtime versions, build targets, and deployment constraints.

Use compatibility data and tests to decide whether to:
- Use the feature directly.
- Transform syntax with a build tool.
- Provide a runtime polyfill when an API is missing.
- Choose a simpler supported implementation.

A transpiler can transform syntax, but it cannot automatically reproduce every missing host capability.

## 4. Specification and Observable Semantics

### 4.1 Why specifications matter

The ECMAScript specification defines abstract operations and algorithms that explain observable behavior. You rarely need to read the full specification during day-to-day development, but you should know how to use it when behavior appears surprising.

A useful debugging method:

1. Reduce the example to the smallest reproducible program.
2. Identify the relevant language feature.
3. Separate language semantics from host APIs.
4. Check the specification or a trusted compatibility reference.
5. Verify behavior in the actual target runtimes.

### 4.2 Language guarantees versus implementation details

The language defines the result of operations, but generally does not mandate one engine's exact parser architecture, bytecode format, garbage collector, or optimization strategy.

Avoid relying on:
- Exact memory addresses or object layout.
- Engine-specific optimization thresholds.
- Microbenchmark results from a single machine.
- Incidental ordering that the specification does not guarantee.

### 4.3 Common misconceptions

- JavaScript is not interpreted in one simple, universal way; engines use different execution strategies.
- JavaScript is single-threaded in many common execution contexts, but modern runtimes can use workers and parallel host facilities.
- The event loop is not itself the JavaScript language specification; scheduling is coordinated with the host environment.
- The browser is not the JavaScript engine. It contains an engine plus networking, rendering, storage, and other subsystems.

## 5. Practical Example: Detecting the Environment

Do not use user-agent strings as a primary capability check. Prefer feature detection.

```js
function supportsStructuredClone() {
  return typeof globalThis.structuredClone === "function";
}

console.log({
  globalObjectAvailable: typeof globalThis !== "undefined",
  structuredCloneAvailable: supportsStructuredClone()
});
```

Feature detection checks the capability the code needs rather than guessing from the platform name.

## 6. Best Practices

- Write modern code using `const`, `let`, and ES modules.
- Treat ECMAScript language features and host APIs as separate layers.
- Test on the runtimes and versions that production supports.
- Prefer feature detection over environment-name checks.
- Use standards documentation for precise language semantics.
- Avoid depending on engine-specific internals unless profiling proves a need.

## 7. Common Mistakes

- Confusing JavaScript with ECMAScript or with a particular runtime.
- Assuming every browser and server runtime provides identical globals.
- Believing transpilation automatically provides missing Web APIs.
- Treating a runtime's optimization strategy as a language guarantee.
- Assuming `const` makes an object immutable.

## 8. Interview Questions and Answers

### Foundational questions
**1. What is JavaScript?**  
JavaScript is a high-level, dynamically typed, multi-paradigm language standardized as ECMAScript and commonly used in browsers and server runtimes.

**2. Is JavaScript the same as Java?**  
No. They are separate languages with different type systems, runtime models, and design histories.

**3. What is ECMAScript?**  
It is the standardized specification defining JavaScript language behavior.

**4. What does dynamically typed mean?**  
A variable binding can refer to values of different types over time; the type belongs to the value, not a fixed variable declaration.

**5. What is the difference between `let` and `const`?**  
Both are block-scoped. `let` permits reassignment; `const` does not permit rebinding after initialization.

### Applied understanding questions
**6. What is a JavaScript engine?**  
It is an implementation that parses and executes JavaScript according to the language semantics, often with bytecode and optimization stages.

**7. What is a runtime?**  
A runtime combines an engine with host APIs and services such as the DOM in browsers or file-system APIs in Node.js.

**8. Name three JavaScript engines.**  
V8, SpiderMonkey, and JavaScriptCore.

**9. Can browser JavaScript run unchanged in Node.js?**  
Language syntax and built-ins often can, but browser-specific APIs such as `document` are not automatically available.

**10. Does `const` make an object immutable?**  
No. It prevents reassignment of the binding; object properties can still be changed unless separately restricted.

### Internals and debugging questions
**11. What is the difference between a script and an ES module?**  
Modules have their own scope, support imports/exports, and always execute in strict mode. Classic scripts have different global and loading semantics.

**12. Why are ES modules strict by default?**  
The module system defines strict semantics to provide more predictable behavior and better static analysis.

**13. What is transpilation?**  
It transforms source syntax into another syntax level, usually to support older targets. It does not inherently supply missing host APIs.

**14. Why is feature detection preferable to user-agent detection?**  
Feature detection checks the actual capability and is more robust to unusual or changing environments.

**15. Does ECMAScript specify V8's optimization pipeline?**  
No. It specifies observable language semantics, not an engine's internal implementation strategy.

### Engineering scenario questions
**16. How would you investigate behavior that differs across runtimes?**  
Create a minimal reproduction, isolate language behavior from host API behavior, consult the specification and compatibility references, then test all supported runtime versions.

**17. Is JavaScript single-threaded?**  
A JavaScript agent commonly executes one job at a time, but runtimes can provide workers and parallel host operations. The exact concurrency model depends on the environment.

**18. Why should application code avoid depending on engine internals?**  
Engine internals can change between versions and platforms. Observable language behavior is the stable contract.

## 9. Practical Exercises

1. Write a small program using declarations, functions, arrays, and objects.
2. Run the same language-only program in a browser console and Node.js.
3. Compare a classic script with a module and inspect top-level scope behavior.
4. Demonstrate that a `const` object can be mutated but not rebound.
5. Find one language feature and one host API in a browser program; explain which layer defines each.
6. Add a feature-detection check before using an optional API.
7. Pick a surprising language behavior and trace it to the ECMAScript specification.
8. Document the minimum runtime versions your sample application supports.

## Key Takeaways

- ECMAScript defines the language; runtimes add host capabilities.
- JavaScript engines implement language semantics and may use different internal strategies.
- Browser and server environments share the language but not every API.
- ES modules provide explicit dependencies and module scope.
- Distinguish specification guarantees from implementation details when debugging.

## Further Reading

- [ECMAScript Language Specification](https://tc39.es/ecma262/)
- [MDN JavaScript Guide](https://developer.mozilla.org/docs/Web/JavaScript/Guide)
- [MDN JavaScript reference](https://developer.mozilla.org/docs/Web/JavaScript/Reference)
