# Introduction to Node.js and Runtime Architecture

## Learning objectives

Understand what Node.js is, what problems it solves, and how its runtime is assembled.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- Node.js is an open-source, cross-platform JavaScript runtime. It lets JavaScript execute outside a browser, especially for network services, command-line tools, automation and streaming workloads.
- Node.js is not a language or a web framework. JavaScript is the language; V8 executes JavaScript; Node.js adds host capabilities such as files, networking, processes, cryptography and timers.
- The main runtime pieces are V8, Node's C/C++ bindings, libuv, the operating-system APIs and the JavaScript standard library. V8 executes JavaScript on an isolate's main thread. libuv coordinates the event loop and selected asynchronous operations.

## Internal working

```text
Application JavaScript
        |
 Node.js APIs (fs, http, crypto, process)
        |
 C/C++ bindings ---- V8 engine
        |                  |
       libuv <-------------+
        |
 OS: sockets, files, timers, threads
```

## Practical example

```js
console.log(process.version);
console.log(process.platform);
console.log(typeof fetch); // availability depends on Node version
```

## Production considerations and trade-offs

Node is well suited to I/O-heavy services because a process can coordinate many waiting operations without dedicating one JavaScript thread to each connection. It is not automatically ideal for CPU-heavy work: long synchronous computation blocks that process's event loop.

## Interview questions

1. **What is Node.js? Explain it as a runtime, not a framework.**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **Why can Node handle many concurrent connections despite JavaScript running on one main thread?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **When would you avoid doing CPU-intensive work on the event-loop thread?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Build a small CLI that prints runtime version, platform, process arguments and environment mode. Draw the path from an HTTP request to the operating system and back.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- Official documentation: https://nodejs.org/en/learn/getting-started/introduction-to-nodejs
- Runtime APIs: https://nodejs.org/docs/latest/api/
