# Node.js

A structured Node.js learning path for software engineering interviews, from runtime fundamentals to production architecture and technical leadership.

The curriculum is designed for **Junior, Mid-level, Senior and Lead-level** preparation, with a strong focus on product-based engineering interviews. Difficulty is expressed by chapter folders; each chapter focuses on one subject rather than repeating Beginner/Intermediate/Advanced/Expert sections.

## Learning path

| Level | Focus | Chapters |
|---|---|---:|
| Beginner | Runtime fundamentals, project setup, modules and core APIs | 4 |
| Intermediate | Async execution, event loop, libuv, streams, networking and API foundations | 8 |
| Advanced | V8, concurrency, reliability, performance, security and data access | 7 |
| Expert | Scalability, distributed systems, operations, system design and technical leadership | 5 |
| **Total** | | **24** |

## Chapters

### 01 — Beginner
1. [Introduction to Node.js and Runtime Architecture](01-beginner/01-introduction-and-runtime-architecture.md)
2. [Installation, Project Setup and Development Workflow](01-beginner/02-installation-project-setup-and-workflow.md)
3. [Modules: CommonJS, ES Modules and Resolution](01-beginner/03-modules-commonjs-esm-and-resolution.md)
4. [Core Modules, Process and Runtime APIs](01-beginner/04-core-modules-process-and-runtime-apis.md)

### 02 — Intermediate
5. [Asynchronous Programming, Callbacks and Promises](02-intermediate/05-asynchronous-programming-and-promises.md)
6. [Event Loop, Call Stack and Task Queues](02-intermediate/06-event-loop-call-stack-and-task-queues.md)
7. [libuv, Thread Pool and Operating-System Integration](02-intermediate/07-libuv-thread-pool-and-os-integration.md)
8. [Events, EventEmitter and Event-Driven Design](02-intermediate/08-events-eventemitter-and-event-driven-design.md)
9. [Buffers, Streams and Backpressure](02-intermediate/09-buffers-streams-and-backpressure.md)
10. [HTTP Server, TCP, Networking and WebSockets](02-intermediate/10-http-tcp-networking-and-websockets.md)
11. [Backend API Design, Routing, Middleware and Validation](02-intermediate/11-api-design-routing-middleware-and-validation.md)
12. [Authentication, Authorization and API Security](02-intermediate/12-authentication-authorization-and-api-security.md)

### 03 — Advanced
13. [V8 Engine, Memory Model and Garbage Collection](03-advanced/13-v8-engine-memory-model-and-garbage-collection.md)
14. [Concurrency: Worker Threads, Child Processes and Cluster](03-advanced/14-concurrency-worker-threads-child-processes-and-cluster.md)
15. [Error Handling, Retries, Timeouts and Graceful Shutdown](03-advanced/15-error-handling-retries-timeouts-and-graceful-shutdown.md)
16. [Performance Optimization, Profiling and Event-Loop Diagnostics](03-advanced/16-performance-profiling-and-event-loop-diagnostics.md)
17. [Node.js Security Hardening and Threat Modeling](03-advanced/17-nodejs-security-hardening-and-threat-modeling.md)
18. [Database Integration, Transactions and Connection Management](03-advanced/18-database-integration-transactions-and-connection-pooling.md)
19. [Caching, Rate Limiting and API Resilience](03-advanced/19-caching-rate-limiting-and-api-resilience.md)

### 04 — Expert
20. [Scalability, High Availability and Capacity Planning](04-expert/20-scalability-high-availability-and-capacity-planning.md)
21. [Distributed Systems, Messaging and Event-Driven Workflows](04-expert/21-distributed-systems-messaging-and-event-driven-workflows.md)
22. [Testing, Observability and Production Operations](04-expert/22-testing-observability-and-production-operations.md)
23. [Node.js System Design and Architecture Interviews](04-expert/23-nodejs-system-design-and-architecture-interviews.md)
24. [Technical Leadership, Architecture Evolution and Engineering Ownership](04-expert/24-technical-leadership-architecture-evolution-and-engineering-ownership.md)

## Interview preparation coverage

The chapters cover common interview dimensions:

- **Fundamentals:** runtime architecture, module systems, core APIs, HTTP and asynchronous programming.
- **Runtime internals:** V8, libuv, event-loop phases, thread pool, memory and garbage collection.
- **Practical backend engineering:** API contracts, authentication, authorization, database pools, transactions and caching.
- **Concurrency and performance:** worker threads, process isolation, streams, backpressure, profiling and event-loop delay.
- **Reliability and security:** timeouts, retries, idempotency, graceful shutdown, SSRF, dependency risk and overload protection.
- **Senior and Lead scope:** system design, capacity planning, distributed workflows, SLOs, incident leadership, architecture decisions and cross-team technical direction.

## Chapter learning standard

Each chapter includes learning objectives, conceptual explanations, internal execution or architecture flows where useful, practical examples, production considerations, trade-offs, interview questions and exercises. Examples are illustrative; verify API availability against the Node.js version used by your project.

## Scope boundaries

- JavaScript language semantics are covered in the [JavaScript](../javascript/README.md) subject; this track focuses on Node runtime behavior.
- General HTTP and networking foundations are cross-referenced with [Web Fundamentals](../web-fundamentals/README.md); Node-specific server APIs belong here.
- Broad application security concepts are covered in [Web Security](../README.md#10-web-security); Node-specific hardening is included here.
- SQL internals belong in the PostgreSQL & SQL track; Node database integration and connection management belong here.
- Distributed-systems theory belongs in System Design and Microservices; Node implementation and operational examples belong here.

## Official references

- [Node.js Learn](https://nodejs.org/en/learn)
- [Node.js API documentation](https://nodejs.org/docs/latest/api/)
- [Node.js previous releases](https://nodejs.org/en/about/previous-releases)
- [libuv documentation](https://docs.libuv.org/en/v1.x/)
- [V8 documentation](https://v8.dev/docs)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [Google SRE Workbook](https://sre.google/workbook/)
