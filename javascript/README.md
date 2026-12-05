# JavaScript

A structured, interview-focused learning path for understanding JavaScript as a programming language — from syntax, values, and functions to execution semantics, asynchronous programming, runtime behavior, and advanced language design.

The track contains **14 chapters** across four progressive learning levels. Each chapter combines conceptual explanations, language internals, practical code examples, relevant diagrams, trade-offs, common mistakes, interview questions with answers, and exercises.

## Learning Path

| Level | Focus | Chapters |
|---|---|---:|
| [01. Basic](#1-basic) | Language foundations, values, expressions, control flow, and functions | 4 |
| [02. Intermediate](#2-intermediate) | Scope, execution, closures, objects, prototypes, and this | 4 |
| [03. Advanced](#3-advanced) | Asynchronous JavaScript, event loop, modules, and error handling | 4 |
| [04. Expert](#4-expert) | Memory, performance, metaprogramming, and language-level design | 2 |
| **Total** | | **14** |

---

## 1. Basic

Build a strong mental model of JavaScript syntax, values, expressions, control flow, and reusable functions.

| Chapter | Title | Key areas |
|---|---|---|
| 01 | [JavaScript Fundamentals and Runtime Overview](01-basic/01-javascript-fundamentals-and-runtime-overview.md) | JavaScript history and standards, ECMAScript, engines and runtimes, scripts, strict mode, execution environments |
| 02 | [Values, Types and Type Coercion](01-basic/02-values-types-and-type-coercion.md) | Primitives, objects, typeof, null, undefined, NaN, equality, truthiness, conversion and coercion |
| 03 | [Expressions, Operators and Control Flow](01-basic/03-expressions-operators-and-control-flow.md) | Expressions and statements, operators, precedence, branching, loops, iteration, optional chaining, nullish coalescing |
| 04 | [Functions and Functional Fundamentals](01-basic/04-functions-and-functional-fundamentals.md) | Declarations, expressions, arrow functions, parameters, rest/spread, defaults, callbacks, pure functions, higher-order functions |

## 2. Intermediate

Understand how JavaScript evaluates code, resolves identifiers, creates functions, and models object behavior.

| Chapter | Title | Key areas |
|---|---|---|
| 05 | [Scope, Hoisting and the Temporal Dead Zone](02-intermediate/05-scope-hoisting-and-temporal-dead-zone.md) | Lexical scope, global/function/block scope, var/let/const, hoisting, TDZ, environment records |
| 06 | [Execution Context, Call Stack and Memory Model](02-intermediate/06-execution-context-call-stack-and-memory-model.md) | Creation and execution phases, lexical environments, identifier resolution, call stack, recursion, stack overflow |
| 07 | [Closures and Lexical Environments](02-intermediate/07-closures-and-lexical-environments.md) | Lexical capture, closure lifetime, private state, factories, callbacks, loops and closures, memory considerations |
| 08 | [Objects, Prototypes and Inheritance](02-intermediate/08-objects-prototypes-and-inheritance.md) | Object model, property descriptors, prototype chain, delegation, constructors, classes, inheritance, Object.create |

## 3. Advanced

Master the behavior that matters in real applications: receiver binding, asynchronous execution, concurrency, modules, and robust failure handling.

| Chapter | Title | Key areas |
|---|---|---|
| 09 | [The this Keyword and Function Invocation](03-advanced/09-this-keyword-and-function-invocation.md) | Call-site binding, implicit/explicit/new binding, arrow-function lexical this, call, apply, bind |
| 10 | [Promises and Asynchronous Programming](03-advanced/10-promises-and-asynchronous-programming.md) | Promise states, chaining, assimilation, thenables, combinators, async/await, error propagation, cancellation patterns |
| 11 | [Event Loop, Tasks and Microtasks](03-advanced/11-event-loop-tasks-and-microtasks.md) | Runtime agents, job queues, task sources, microtasks, timers, rendering coordination, Node.js distinctions |
| 12 | [JavaScript Modules and Error Handling](03-advanced/12-javascript-modules-and-error-handling.md) | ES modules, live bindings, imports/exports, dynamic import, module graphs, exceptions, custom errors, debugging |

## 4. Expert

Connect language semantics with runtime constraints, performance engineering, and advanced capabilities.

| Chapter | Title | Key areas |
|---|---|---|
| 13 | [Memory Management, Garbage Collection and Performance](04-expert/13-memory-management-garbage-collection-and-performance.md) | Reachability, roots, garbage collection, generational strategies, leaks, weak references, profiling, optimization pitfalls |
| 14 | [Advanced JavaScript: Iterators, Generators, Proxies and Metaprogramming](04-expert/14-advanced-javascript-iterators-generators-proxies-and-metaprogramming.md) | Iteration protocols, iterables, generators, async iteration, proxies, reflection, symbols, property control, metaprogramming |

---

## Chapter Format

Each chapter follows a consistent learning structure:

1. **Learning objectives and prerequisites** — what the chapter covers and how it connects to earlier material.
2. **Beginner foundations** — terminology, mental models, and small examples.
3. **Intermediate application** — practical patterns, implementation, and common use cases.
4. **Advanced internals** — specification concepts, runtime behavior, edge cases, and debugging.
5. **Expert perspective** — design trade-offs, performance, portability, and production implications.
6. **Diagrams and walkthroughs** — Mermaid diagrams or step-by-step traces where they improve understanding.
7. **Practical examples** — runnable JavaScript snippets with expected behavior.
8. **Interview questions and answers** — conceptual, output-prediction, coding, and scenario-based questions.
9. **Exercises and key takeaways** — hands-on tasks and a concise recap.

## Scope and Boundaries

To keep the repository organized and avoid duplicating material:

- JavaScript language semantics and core built-ins belong here.
- DOM manipulation, browser events, storage, fetch, workers, and other browser APIs belong in browser-focused material where appropriate.
- Browser rendering and CSS internals belong in HTML & CSS and Web Fundamentals.
- Accessibility patterns and assistive-technology behavior belong in Web Accessibility.
- XSS, CSRF, CSP, CORS, and secure application practices belong in Web Security.
- Node.js-specific runtime APIs, streams, process behavior, and server architecture belong in Node.js.
- Type-system concepts and compile-time checking belong in TypeScript.
- Framework-specific rendering, state, and component models belong in React.js and Next.js.

This section focuses on the language itself and distinguishes ECMAScript guarantees from host-environment behavior.

## Recommended Learning Order

Follow **Basic → Intermediate → Advanced → Expert**. Do not skip execution context and lexical scope before closures, or promises before the event loop. Practice by predicting outputs, then running snippets in a modern JavaScript runtime and explaining why the result occurs.

---

[← Back to the repository home](../README.md)
