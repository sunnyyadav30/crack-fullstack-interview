# Chapter 01: Introduction to Node.js and Runtime Architecture

## Learning objectives

By the end of this chapter, you should be able to:

- Define Node.js and distinguish a runtime, language, engine and framework.
- Explain what capabilities Node adds to JavaScript outside a browser.
- Describe V8, Node's native bindings, libuv and the operating system.
- Trace a request through a Node HTTP server.
- Distinguish concurrency from parallelism.
- Explain why Node is effective for I/O-heavy workloads and where CPU-heavy work becomes problematic.
- Choose between the event-loop thread, worker threads, child processes and external workers at a high level.
- Discuss Node.js trade-offs in a product engineering interview.

## 1. What is Node.js?

### 1.1 Definition

**Node.js is an open-source, cross-platform JavaScript runtime environment.** It allows JavaScript programs to execute outside a web browser.

JavaScript is the programming language. A runtime supplies the execution engine and host APIs through which a program interacts with its environment.

A browser runtime exposes capabilities such as the DOM, window and browser events. Node.js instead provides APIs for:

- Reading and writing files.
- Creating HTTP servers and network clients.
- Managing operating-system processes and signals.
- Timers and asynchronous operations.
- Binary data and streams.
- Cryptographic operations.
- Command-line tools and background workers.

The following uses JavaScript language syntax:

~~~js
const message = 'Hello';
console.log(message);
~~~

The following uses a Node-provided API:

~~~js
import { readFile } from 'node:fs/promises';

const contents = await readFile('./notes.txt', 'utf8');
console.log(contents);
~~~

The import, const and await syntax are JavaScript. The node:fs/promises module is supplied by Node.

### 1.2 Runtime vs language vs engine vs framework

| Term | Meaning | Examples |
|---|---|---|
| Programming language | Defines syntax and semantics for expressing programs | JavaScript, TypeScript, Python |
| Engine | Implements execution of a language | V8, SpiderMonkey, JavaScriptCore |
| Runtime | Provides an engine plus host APIs and lifecycle | Node.js, browser JavaScript runtime, Deno |
| Framework | Provides abstractions and conventions for building applications | Express, NestJS, Next.js |

Node.js is not a programming language or a web framework. You can build an HTTP server with Node's built-in node:http module without Express or Fastify.

TypeScript is also not the Node.js runtime. TypeScript adds a type system and is handled by a toolchain or supported runtime features before or during execution, depending on the environment and project setup.

### 1.3 Why Node.js became popular

Traditional server architectures often used a thread-per-request or process-per-request approach. These models can work well, but a large number of mostly idle connections can consume substantial resources if every connection requires a dedicated thread and its associated scheduling and memory overhead.

Node popularized an event-driven approach for server-side JavaScript:

1. Run application JavaScript on an event-loop thread.
2. Initiate I/O without synchronously waiting for each operation to finish.
3. Let the operating system or runtime manage the waiting operation.
4. Run the corresponding callback or promise continuation when the operation completes.

This is particularly useful when a service spends much of its time waiting for databases, caches, files or other network services.

It does **not** mean Node.js is universally faster than other runtimes. Performance depends on workload, implementation, libraries, hardware and operational constraints.

## 2. What Node.js adds to JavaScript

### 2.1 Language features are not host APIs

The JavaScript language defines values, objects, functions, promises, modules and other language behavior. It does not define a universal filesystem API or TCP server API.

| API | Where it comes from |
|---|---|
| Array, Map, Promise, JSON | JavaScript built-ins |
| setTimeout | Host runtime API; available in Node and browsers with host-specific behavior |
| process | Node.js |
| Buffer | Node.js |
| node:fs | Node.js |
| document | Browser DOM |
| window | Browser environment |

A common interview mistake is saying that Node.js provides JavaScript itself. V8 executes JavaScript; Node integrates V8 with server-side host capabilities.

### 2.2 Node core modules

Node ships with built-in modules. Common examples include:

| Module | Typical purpose |
|---|---|
| node:http | HTTP servers and clients |
| node:https | HTTPS servers and clients |
| node:fs / node:fs/promises | Filesystem access |
| node:path | Platform-aware path operations |
| node:os | Operating-system information |
| node:events | EventEmitter and event utilities |
| node:stream | Streaming data processing |
| node:buffer | Binary data |
| node:crypto | Cryptographic APIs |
| node:child_process | Spawn external processes |
| node:worker_threads | JavaScript worker threads |
| node:process | Process information and lifecycle |

The node: prefix makes it explicit that an import refers to a built-in module:

~~~js
import { createServer } from 'node:http';
import { readFile } from 'node:fs/promises';
~~~

These modules are explored in more detail in the later chapters on modules and runtime APIs.

## 3. Node.js runtime architecture

Node.js is not one single component. It combines several pieces with different responsibilities.

### 3.1 High-level architecture

~~~mermaid
flowchart TB
    APP[Application JavaScript]
    CORE[Node.js JavaScript APIs and core modules]
    BIND[Node C/C++ bindings]
    V8[V8 JavaScript engine]
    UV[libuv: event loop and worker pool]
    OS[Operating system: sockets, files, timers and processes]
    ADDON[Native addons / external native libraries]

    APP --> CORE
    CORE --> BIND
    BIND <--> V8
    BIND <--> UV
    UV <--> OS
    BIND <--> ADDON
~~~

This is a conceptual map, not a literal call path for every operation. Some APIs are implemented primarily in JavaScript, some cross into native code, and some use operating-system facilities through libuv or other bindings.

### 3.2 V8: the JavaScript engine

**V8 is Google's open-source JavaScript and WebAssembly engine.** It parses and executes JavaScript and manages the JavaScript heap.

At a high level, V8 performs work such as:

1. Parsing source code and checking syntax.
2. Producing an internal representation and bytecode for execution.
3. Executing code and collecting runtime feedback.
4. Optimizing frequently executed code when assumptions permit.
5. Managing memory and garbage collection.

Modern V8 uses multiple execution and optimization tiers. Code can begin execution without waiting for the entire program to be ahead-of-time compiled, and hot code can later be optimized based on observed behavior.

V8 does **not** provide Node's filesystem, HTTP server or process APIs. Those are part of the host runtime.

### 3.3 Node.js core and native bindings

Node provides the APIs that make JavaScript useful for server-side and operating-system work.

For example:

~~~js
import { readFile } from 'node:fs/promises';

const data = await readFile('./report.txt', 'utf8');
~~~

The JavaScript-facing API is implemented by Node. Its implementation can cross native bindings and interact with libuv or operating-system facilities.

The exact implementation differs by API and platform. It is inaccurate to say that every asynchronous Node API is executed by the libuv thread pool.

### 3.4 libuv

**libuv is a cross-platform library used by Node for its event loop and asynchronous I/O abstractions.** It also provides a worker pool for operations that cannot conveniently use the same readiness-based approach across supported platforms.

Important responsibilities include:

- Event-loop management.
- Timers and event-loop polling.
- Integration with operating-system I/O mechanisms.
- A worker pool used by selected operations.
- Cross-platform abstractions for asynchronous work.

Two distinctions matter:

- Network socket I/O is generally coordinated using operating-system readiness/completion mechanisms; it is not normally one libuv-pool thread per socket.
- Many filesystem operations and selected other operations use the libuv worker pool.

The worker pool is finite. Saturating it can increase latency for other work that depends on it. The event-loop and libuv chapters explain these mechanisms in detail.

### 3.5 Operating system

The operating system provides the underlying mechanisms for processes, threads, files, sockets, memory, scheduling and network communication.

When a Node server listens on a TCP port, Node ultimately relies on operating-system networking facilities. When a file is read, the runtime obtains data through OS-level filesystem operations.

Node gives application developers a consistent API across platforms, but underlying behavior can still differ by operating system.

## 4. The Node.js execution model

### 4.1 Is Node.js single-threaded?

The most accurate short answer is:

**JavaScript in a typical Node.js application runs on one main thread per V8 isolate, but the Node.js process is not limited to one thread.**

A Node process can include:

- The main JavaScript thread and its event loop.
- libuv worker-pool threads.
- Worker threads, each with its own JavaScript execution environment.
- Native threads created by runtime components or native libraries.

The important distinction is that application callbacks running on one isolate's main JavaScript thread do not execute simultaneously with one another. A long synchronous callback prevents that event loop from processing other callbacks.

### 4.2 Concurrency vs parallelism

- **Concurrency** means multiple tasks can make progress during overlapping periods. A task may pause while waiting for I/O, allowing another task to run.
- **Parallelism** means multiple tasks are executing at the same instant, typically on different CPU cores or hardware execution contexts.

A single event-loop thread can coordinate many concurrent I/O operations. It does not execute two JavaScript callbacks simultaneously on that same thread.

~~~mermaid
flowchart LR
    subgraph Main["One JavaScript event-loop thread"]
      A[Start request A] --> B[Start request B]
      B --> C[Run callback for B]
      C --> D[Run callback for A when ready]
    end
    subgraph External["Work can progress outside the JS callback"]
      IOA[Network / OS operation A]
      IOB[Network / OS operation B]
    end
    A -. initiates .-> IOA
    B -. initiates .-> IOB
    IOA -. completion .-> D
    IOB -. completion .-> C
~~~

The diagram is conceptual: completion notifications become eligible for processing, and the event loop runs JavaScript callbacks when scheduling rules allow.

### 4.3 Why asynchronous I/O helps

Suppose an endpoint needs to fetch a user record and then fetch that user's orders.

A synchronous waiting model would keep the executing thread occupied while the database response is pending. With asynchronous I/O, the handler can start the operation and yield control until the result is ready.

~~~js
import { readFile } from 'node:fs/promises';

async function loadSettings() {
  const contents = await readFile('./settings.json', 'utf8');
  return JSON.parse(contents);
}

console.log('Before');
const settings = await loadSettings();
console.log(settings);
console.log('After');
~~~

The await expression pauses the continuation of loadSettings until its promise settles. It does **not** freeze the entire Node process while the filesystem operation is pending.

The event loop can continue to process other eligible work. When the file operation completes, the async function's continuation becomes runnable.

This is the foundation of Node's I/O concurrency model. The detailed scheduling rules are covered in Chapter 06.

### 4.4 Why CPU-heavy JavaScript is different

Consider a synchronous CPU-intensive loop:

~~~js
function calculate() {
  let total = 0;

  for (let i = 0; i < 5_000_000_000; i++) {
    total += i;
  }

  return total;
}

console.log(calculate());
~~~

While this function is executing on the main JavaScript thread:

- Other JavaScript callbacks on that event loop cannot run.
- Timers cannot have their callbacks processed.
- Completed I/O callbacks wait for the event loop to regain control.
- Requests sharing the process can experience increased latency.

This is called **event-loop blocking**.

The problem is not that Node.js cannot handle CPU work. The problem is where that work runs. CPU-intensive work may be moved to worker threads, child processes or a separate job-processing service depending on isolation, durability and deployment needs.

## 5. What happens when a Node.js server receives a request?

The following example uses the built-in HTTP module. It deliberately avoids a framework so the runtime's role remains visible.

### 5.1 A minimal HTTP server

~~~js
// server.mjs
import { createServer } from 'node:http';

const server = createServer((request, response) => {
  if (request.url === '/health' && request.method === 'GET') {
    response.writeHead(200, {
      'content-type': 'application/json'
    });

    response.end(JSON.stringify({ status: 'ok' }));
    return;
  }

  response.writeHead(404, {
    'content-type': 'application/json'
  });

  response.end(JSON.stringify({ error: 'NOT_FOUND' }));
});

server.listen(3000, () => {
  console.log('Server listening on http://localhost:3000');
});
~~~

Run it with a Node version that supports the syntax used:

~~~bash
node server.mjs
~~~

In another terminal:

~~~bash
curl -i http://localhost:3000/health
~~~

Expected response body:

~~~json
{ "status": "ok" }
~~~

The server creates a listening socket through Node's HTTP and networking APIs. When a request is available, Node makes the request handler runnable. The handler executes JavaScript on the server's event-loop thread.

### 5.2 Request lifecycle at a high level

~~~mermaid
sequenceDiagram
    participant C as Client
    participant OS as Operating System
    participant N as Node / libuv
    participant JS as JavaScript handler
    C->>OS: Establish connection and send HTTP bytes
    OS-->>N: Socket readiness / data available
    N->>JS: Invoke request handling
    JS->>JS: Validate and run application logic
    JS->>N: Write response
    N->>OS: Send response bytes
    OS-->>C: Response received
~~~

This is simplified. Real HTTP handling includes parsing, connection management, TLS where applicable, buffering, streaming, error paths and potentially multiple requests on a reused connection.

### 5.3 A request that waits for I/O

Consider an endpoint that reads a file asynchronously:

~~~js
import { createServer } from 'node:http';
import { readFile } from 'node:fs/promises';

const server = createServer(async (_request, response) => {
  try {
    const contents = await readFile('./message.txt', 'utf8');

    response.writeHead(200, {
      'content-type': 'text/plain; charset=utf-8'
    });
    response.end(contents);
  } catch {
    response.writeHead(500, {
      'content-type': 'text/plain; charset=utf-8'
    });
    response.end('Unable to read message');
  }
});

server.listen(3000);
~~~

The request handler begins on the event-loop thread. When it reaches await readFile(...), its continuation is suspended. Node can process other eligible callbacks while the filesystem operation is pending. Once the operation completes, the continuation resumes and writes the response.

This demonstrates asynchronous control flow, not a recommendation to read a file for every production request. A real service would consider caching, file lifecycle, error classification, resource limits and whether the data belongs in a database or object store.

## 6. Where Node.js is a good fit

Node is often a strong option when a service spends substantial time coordinating I/O and when JavaScript or TypeScript is already productive for the team.

### 6.1 Common use cases

| Use case | Why Node can fit |
|---|---|
| HTTP APIs and backend-for-frontend services | Coordinates many concurrent I/O operations |
| Real-time applications | Event-driven networking and long-lived connections |
| API gateways and aggregation services | Many outbound calls and response composition |
| Streaming and file transfer | Stream APIs process data incrementally |
| Command-line tools | Access to filesystem and process APIs |
| Build tools and developer tooling | JavaScript ecosystem and cross-platform runtime |
| Background workers | Suitable for I/O-heavy jobs and integration workflows |

### 6.2 Real-world example: API aggregation

Imagine a product page that needs information from three independent services: product catalog, inventory and pricing.

If the calls are independent, the Node service can initiate them concurrently rather than waiting for each one sequentially.

~~~js
async function getProductPage(productId) {
  const [product, inventory, price] = await Promise.all([
    catalogClient.getProduct(productId),
    inventoryClient.getAvailability(productId),
    pricingClient.getPrice(productId)
  ]);

  return { product, inventory, price };
}
~~~

This can reduce total waiting time when dependencies are independent. It also raises production questions:

- What happens if one dependency fails?
- Should the response degrade gracefully?
- What are the timeout budgets?
- Can calls be cancelled if the client disconnects?
- Is concurrency bounded across a large batch of product requests?
- How do we avoid overloading a struggling dependency?

Promise.all alone does not solve resilience or capacity management. Those topics are developed in later chapters.

## 7. Where Node.js may be a poor fit

Node can run CPU-heavy code, but a single event-loop thread is a poor place for long-running synchronous computation when the process also serves latency-sensitive requests.

Potentially problematic workloads include:

- Large synchronous data transformations.
- CPU-heavy image or video processing.
- Expensive compression or encryption performed directly on the event loop.
- Complex numerical simulations.
- Unbounded regular expressions or algorithms with unexpectedly high complexity.

Possible alternatives:

| Option | Appropriate when | Trade-off |
|---|---|---|
| Worker threads | CPU-intensive JavaScript needs parallel execution within an application | Worker lifecycle, message passing and memory coordination add complexity |
| Child processes | Stronger process isolation or another executable is useful | Higher process and communication overhead |
| Separate worker service | Jobs need independent scaling, deployment or failure isolation | Requires queueing, monitoring and distributed-systems design |
| Another runtime/language | Workload, libraries or team constraints favor a different execution model | More operational and organizational complexity |

Do not choose another language solely because a workload is CPU-intensive. First measure the bottleneck and evaluate offloading, batching, native libraries or a separate worker tier.

## 8. Advantages and trade-offs

### Advantages

1. **I/O concurrency:** The event-driven model is effective for services that spend much of their time waiting for network or filesystem operations.
2. **JavaScript and TypeScript ecosystem:** Teams can share language knowledge, validation models and some libraries across frontend and backend systems.
3. **Rich package ecosystem:** npm provides reusable packages, subject to dependency-quality and supply-chain considerations.
4. **Streaming support:** Streams help process large payloads without loading the entire payload into memory.
5. **Developer tooling:** Node is widely used for CLIs, build tools, automation and application services.

### Trade-offs and limitations

1. **Event-loop blocking:** Long synchronous work can delay unrelated requests in the same process.
2. **Asynchronous complexity:** Cancellation, timeouts, retries and error propagation require deliberate design.
3. **Dependency risk:** A large package ecosystem increases the need for dependency review and updates.
4. **Memory and runtime behavior:** V8 heap, native allocations, Buffers and garbage collection affect memory and latency.
5. **Operational architecture:** CPU-heavy work, durable background jobs and horizontal scaling may require workers, queues or separate services.

### Node.js vs a thread-per-request server model

This is a conceptual comparison, not a claim that every server framework follows exactly one model.

| Dimension | Event-driven Node process | Thread-per-request style |
|---|---|---|
| Request coordination | Event loop dispatches callbacks | A thread handles or participates in a request |
| Waiting for I/O | Often yields while I/O is pending | Thread may block or use async APIs |
| CPU-bound JavaScript | Can block the event loop | Work may execute on separate request threads |
| Shared mutable state | Main isolate callbacks execute serially, but other threads/processes still create concurrency concerns | Concurrent request threads can access shared state |
| Scaling | Multiple processes/instances and worker models | Thread pools, processes and instances |
| Main engineering concern | Avoid blocking the event loop and unbounded async work | Manage thread utilization, synchronization and resource limits |

Neither model is automatically superior. Modern runtimes and frameworks often combine event-driven I/O, thread pools and multiple processes.

## 9. Common misconceptions and mistakes

### Misconception 1: “Node.js is single-threaded.”

**Correction:** JavaScript callbacks on a typical main isolate execute on one thread, but the process can use worker-pool threads, worker threads and other native threads.

### Misconception 2: “Async means parallel.”

**Correction:** Asynchronous means the caller does not synchronously wait for completion. The operation may be handled by the OS, a worker pool or another mechanism. It does not imply JavaScript code is executing simultaneously on multiple cores.

### Misconception 3: “Every asynchronous API uses libuv's thread pool.”

**Correction:** Different APIs use different mechanisms. Network I/O is generally coordinated through OS event notification; many filesystem operations and selected other operations use the worker pool.

### Misconception 4: “Node.js is only for web servers.”

**Correction:** Node is a general-purpose runtime used for command-line tools, build systems, automation, workers, desktop tooling and more.

### Misconception 5: “Node.js is always faster because it is non-blocking.”

**Correction:** Non-blocking I/O is useful for I/O-heavy workloads. CPU cost, algorithms, serialization, garbage collection, dependency latency and deployment architecture still determine performance.

### Misconception 6: “Using async/await prevents blocking.”

**Correction:** Await does not make synchronous code non-blocking. A CPU-heavy loop before or after an await still runs synchronously on the current JavaScript thread.

### Common implementation mistakes

- Performing synchronous filesystem operations in request handlers.
- Running unbounded CPU-heavy work on the event loop.
- Starting unlimited concurrent requests to a downstream service.
- Assuming a rejected promise cancels other work started by Promise.all.
- Ignoring request timeouts, cancellation and client disconnects.
- Treating a local EventEmitter as a durable distributed message queue.
- Choosing a framework before understanding underlying HTTP and runtime behavior.

## 10. Best practices

- Understand whether a workload is CPU-bound, I/O-bound or mixed before choosing an execution model.
- Keep request handlers short and avoid expensive synchronous work on the event loop.
- Bound concurrency when calling databases or external services.
- Set explicit timeouts and define cancellation behavior for outbound operations.
- Stream large payloads where possible and respect backpressure.
- Monitor latency percentiles, event-loop delay, CPU, memory and dependency saturation.
- Use worker threads or separate workers when measurements show CPU work should be isolated.
- Pin and regularly update supported Node.js versions and dependencies.
- Prefer built-in APIs where they meet the requirement, while still evaluating security and operational behavior.
- Read the official documentation for the exact Node version deployed in production.

## 11. Interview questions and detailed answers

### Q1. What is Node.js?

**Answer:**

Node.js is an open-source, cross-platform JavaScript runtime that allows JavaScript to execute outside a browser. It combines the V8 JavaScript engine with Node-provided APIs and native integrations for capabilities such as filesystem access, networking, processes, timers and cryptography.

It is commonly used for backend services, APIs, real-time applications, command-line tools and background workers.

**Important distinction:** Node.js is a runtime, not a language or web framework. JavaScript is the language; V8 is the engine; Express and NestJS are frameworks that can run on Node.

### Q2. Why was Node.js introduced, and what problem does its model address?

**Answer:**

Node.js made an event-driven, non-blocking I/O model widely accessible to JavaScript developers on the server. It is useful when a service handles many operations that spend significant time waiting for external resources.

Instead of dedicating a JavaScript execution thread to wait synchronously for every I/O operation, the application can initiate operations and continue processing other work. When an operation completes, its callback or promise continuation can run through the event loop.

This reduces the need to dedicate one application thread to every waiting connection. It does not mean Node has no threads or that it is the fastest choice for every workload.

### Q3. What is the difference between Node.js, V8 and libuv?

**Answer:**

- **V8** executes JavaScript and manages the JavaScript heap.
- **Node.js** provides runtime APIs and integrates the engine with native capabilities.
- **libuv** provides the event loop, asynchronous I/O abstractions and a worker pool for selected operations.

For example, application code calls Node's filesystem API. Node's implementation uses native integration and platform facilities to perform the work. V8 executes the JavaScript surrounding that call; libuv coordinates relevant asynchronous operations.

They work together, but they are not interchangeable components.

### Q4. Is Node.js single-threaded?

**Answer:**

A typical Node application runs its JavaScript callbacks on one main thread per V8 isolate. Those callbacks execute one at a time on that thread.

However, the overall process can use other threads. libuv has a worker pool for selected operations, and applications can create worker threads. Native components may also use threads.

A precise interview answer is: **the main JavaScript execution model is single-threaded per isolate, but the Node process itself is not necessarily single-threaded.**

### Q5. If JavaScript is single-threaded, how can Node handle many requests concurrently?

**Answer:**

The event loop coordinates work while I/O operations are pending.

For example, a request handler may start a database call and await its promise. The JavaScript continuation pauses. The database operation progresses independently of that JavaScript callback. During the wait, the event loop can process other ready callbacks.

When the database operation completes, the continuation becomes eligible to run.

This is concurrency through overlapping operations and efficient waiting, not simultaneous execution of multiple JavaScript callbacks on the same isolate thread.

### Q6. What is the difference between concurrency and parallelism?

**Answer:**

Concurrency means multiple tasks can make progress during overlapping periods. A task can pause while waiting, allowing another task to proceed.

Parallelism means multiple tasks execute at the same instant, usually on different CPU cores.

A single Node event-loop thread can coordinate many concurrent network operations. Worker threads or multiple processes can provide parallel execution for CPU-intensive work.

### Q7. Why is Node.js suitable for I/O-heavy applications?

**Answer:**

I/O-heavy applications spend much of their time waiting for resources such as databases, caches, filesystems and remote APIs. Node can initiate asynchronous operations and continue processing other work while those operations are pending.

This model can support many concurrent connections without requiring a dedicated JavaScript thread for every waiting connection.

The benefit depends on the application remaining non-blocking and controlling resource usage. A service that starts unlimited downstream requests can still overload itself or its dependencies.

### Q8. Why is Node.js not always a good choice for CPU-intensive work?

**Answer:**

CPU-intensive synchronous JavaScript occupies the event-loop thread until it finishes. While that code runs, the event loop cannot process other JavaScript callbacks for that isolate.

As a result, unrelated requests, timers and I/O callbacks can experience delays.

The solution may be to move the work to worker threads, child processes or a separate job-processing service. The right choice depends on the CPU workload, isolation needs, task duration and whether work must survive process restarts.

### Q9. Does async/await make code run in parallel?

**Answer:**

No. Async and await provide syntax for working with promises. An await expression suspends the current async function's continuation until the awaited promise settles.

Independent operations can be started before awaiting them:

~~~js
const firstPromise = fetchFirst();
const secondPromise = fetchSecond();

const [first, second] = await Promise.all([
  firstPromise,
  secondPromise
]);
~~~

This allows the operations to overlap. Whether the underlying work is parallel depends on the APIs and execution mechanisms involved. The JavaScript continuations still run on their respective isolate threads.

### Q10. Does every asynchronous Node API use the libuv thread pool?

**Answer:**

No. Node uses different mechanisms depending on the operation.

Network socket I/O is generally coordinated through operating-system event notification mechanisms. Many filesystem operations and selected operations such as certain crypto and DNS work use the libuv worker pool.

This distinction matters when diagnosing latency. Thread-pool saturation can affect operations that share that pool, whereas event-loop blocking delays JavaScript callbacks more broadly.

### Q11. What happens when a Node.js process executes a long synchronous function?

**Answer:**

The function runs on the current JavaScript thread until it returns, throws or otherwise yields through a supported asynchronous boundary. During that time, the event loop cannot run other JavaScript callbacks on that isolate.

Completed I/O operations may be waiting for their callbacks to be processed. Timers may become eligible but their callbacks cannot run until the thread is available.

In production this can appear as increased tail latency, delayed health checks and event-loop delay. Profiling and event-loop monitoring help identify the cause.

### Q12. Can Node.js use multiple CPU cores?

**Answer:**

Yes. Common approaches include:

- Worker threads for parallel JavaScript execution inside one process.
- Multiple Node processes, potentially managed by a process manager or container orchestrator.
- A separate worker service for CPU-intensive or durable background jobs.

A single JavaScript callback on one isolate does not automatically spread across cores. The application must choose an execution model that distributes work.

### Q13. What is the difference between Node.js and a browser JavaScript runtime?

**Answer:**

Both execute JavaScript, but they provide different host APIs.

Browsers expose APIs such as the DOM, window, document events and browser storage. Node exposes APIs such as process, Buffer, filesystem access, TCP/HTTP server APIs and child processes.

Some APIs overlap, such as promises and timers, but their exact behavior and availability can vary by host and version. Code that assumes document exists will not work in a normal Node process unless a DOM implementation is supplied.

### Q14. Is Node.js always faster than Java, Go or Python for backend services?

**Answer:**

No language or runtime is universally fastest. Performance depends on the workload, algorithm, runtime implementation, libraries, concurrency model, memory behavior, deployment and operational constraints.

Node can be effective for I/O-heavy APIs and services that benefit from JavaScript/TypeScript ecosystem alignment. Other runtimes may be a better fit for certain CPU-heavy workloads, existing platform standards or specialized libraries.

A strong engineering decision uses representative benchmarks and operational requirements rather than language stereotypes.

### Q15. How would you decide whether a new backend service should use Node.js?

**Answer:**

I would evaluate:

1. **Workload:** Is it primarily I/O-bound, CPU-bound, streaming or connection-heavy?
2. **Latency and throughput:** What are the target p95/p99 latency and peak request rates?
3. **Dependencies:** Are the required database, messaging, observability and security libraries mature?
4. **Team capability:** Can the team build, debug and operate the service effectively?
5. **Architecture:** Will CPU-intensive jobs need a worker tier? Are there shared platform standards?
6. **Operations:** What are the deployment, memory, scaling and support requirements?

For an I/O-heavy API in an organization with strong TypeScript expertise, Node may be a sensible choice. For a specialized compute engine, a different runtime or separate compute service may be more appropriate. I would validate the decision with a small representative prototype and measurable criteria.

## 12. Practical exercises

### Exercise 1: Identify runtime APIs

For each API, identify whether it belongs to JavaScript, Node.js or a browser environment:

- Promise
- process
- Buffer
- document
- node:fs
- Map
- window
- node:http

Explain why the distinction matters when sharing code between frontend and backend.

### Exercise 2: Build a minimal HTTP server

Implement a server with:

- GET /health returning JSON.
- GET /time returning the current server time.
- Unknown paths returning a JSON 404.
- Correct content-type headers.

Then explain which parts are Node APIs and which parts are JavaScript language features.

### Exercise 3: Observe asynchronous I/O

Write a script that:

1. Starts an asynchronous filesystem read.
2. Prints a message immediately after starting the read.
3. Uses a timer to print another message.
4. Prints the file contents when the read completes.

Run it multiple times and explain why completion order should not be used as a synchronization guarantee.

### Exercise 4: Demonstrate event-loop blocking

Create a server with one fast endpoint and one endpoint that performs a deliberately expensive synchronous computation.

Send concurrent requests to both endpoints. Observe how the CPU-heavy request affects the fast endpoint's latency.

Then move the expensive computation to a worker thread and compare behavior. Do not use an unnecessarily large loop on a shared or production machine.

### Exercise 5: Architecture discussion

A product team is building a service that:

- Accepts HTTP requests.
- Calls three downstream APIs.
- Stores results in a database.
- Generates large PDF reports asynchronously.

Propose which work belongs in the request-serving process and which belongs in a worker. Explain timeouts, concurrency limits, failure handling, observability and scaling trade-offs.

## 13. Key takeaways

- Node.js is a JavaScript runtime, not a language or a web framework.
- V8 executes JavaScript; Node supplies host APIs; libuv coordinates the event loop and selected asynchronous work.
- JavaScript callbacks on a typical main isolate execute on one thread, but the Node process can use multiple threads.
- Asynchronous I/O allows concurrency; it does not automatically make JavaScript execution parallel.
- Long synchronous operations can block the event loop and increase latency for unrelated requests.
- Node is often a strong fit for I/O-heavy services, APIs, real-time applications and tooling.
- Worker threads, child processes and separate worker services provide options for CPU-intensive or isolated work.
- Engineering decisions should be based on workload, measurements, operational constraints and team capabilities.

## 14. Further reading

Use official documentation as the source of truth, and check the documentation for the Node.js version used by your project.

- [Node.js: Introduction to Node.js](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs)
- [Node.js Learn](https://nodejs.org/en/learn)
- [Node.js API documentation](https://nodejs.org/docs/latest/api/)
- [Node.js: The Node.js event loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
- [Node.js: Don't block the event loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop)
- [libuv design overview](https://docs.libuv.org/en/v1.x/design.html)
- [V8 documentation](https://v8.dev/docs)
- [Node.js worker threads](https://nodejs.org/api/worker_threads.html)
- [Node.js releases](https://nodejs.org/en/about/previous-releases)
