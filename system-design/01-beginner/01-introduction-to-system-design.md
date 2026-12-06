# 01. Introduction to System Design

## Learning objectives

By the end of this chapter, you should be able to:

- Define system design and explain why it is an engineering activity rather than just drawing architecture diagrams.
- Distinguish Low-Level Design (LLD) from High-Level Design (HLD).
- Explain the relationship between requirements, constraints, quality attributes and architecture.
- Identify the major building blocks of a typical software system.
- Describe a repeatable process for approaching a system design problem.
- Compare common architecture styles and recognize when each is appropriate.
- Explain why trade-offs, failure handling and operational concerns must be part of a design.
- Structure a clear discussion of a system design problem in an interview.

## 1. What is system design?

System design is the process of defining the architecture, components, interfaces, data flows and operational characteristics required to satisfy a set of product and engineering requirements.

It answers questions such as:

- What are the system's responsibilities and boundaries?
- Which components are required, and what does each component own?
- How do clients and components communicate?
- Where is data stored, and who is authoritative for it?
- How will the system handle growth, failures and changing requirements?
- What security, reliability, performance and cost constraints must be satisfied?
- Which trade-offs are acceptable for this product and workload?

A system design is not simply a collection of technologies. Choosing PostgreSQL, Redis, Kafka, Kubernetes or a cloud provider does not by itself produce a good architecture. A good design explains **why** a component is needed, what responsibility it owns, how it interacts with other components and what happens when it fails.

### 1.1 A simple example

Consider an online shopping application. A first version might allow a customer to browse products, place an order and receive a confirmation.

A design discussion must identify more than the screens and endpoints:

- Product data must be stored and retrieved.
- Orders must be validated and persisted.
- Payment processing must interact with an external provider.
- Inventory must not be oversold.
- Customers must receive a useful response even if a non-critical notification provider is temporarily unavailable.
- The application must protect customer and payment-related data.
- The architecture must handle expected traffic and growth.

These concerns influence the system's boundaries, APIs, storage, communication patterns and failure handling.

### 1.2 System design as a set of connected decisions

~~~mermaid
flowchart TD
    P[Product goals and use cases] --> R[Requirements and constraints]
    R --> Q[Quality attributes]
    Q --> A[Architecture and component boundaries]
    A --> D[Data and communication design]
    D --> O[Operational and failure design]
    O --> V[Validation and trade-off review]
    V -->|Feedback and changed assumptions| R
~~~

The process is iterative. A capacity estimate may reveal that a proposed database design is too expensive. A security requirement may change the API boundary. A failure analysis may show that a synchronous dependency needs to become asynchronous or that the feature must degrade gracefully.

## 2. Why system design matters

System design becomes important when a software product must satisfy multiple requirements at the same time.

### 2.1 Managing complexity

A system may contain user interfaces, APIs, background workers, databases, caches, message brokers, external integrations and operational tooling. Architecture divides this complexity into components with explicit responsibilities and contracts.

Without clear boundaries, components can become tightly coupled. A change in one area may unexpectedly affect unrelated functionality.

### 2.2 Supporting growth

A design that works for a small workload may not work when traffic, data volume, team size or geographic reach increases.

System design helps identify likely bottlenecks and choose an evolution path. It does not require every application to begin with a globally distributed architecture. It requires understanding which constraints exist now and which future constraints are credible.

### 2.3 Improving reliability

Failures are normal in real systems. Processes crash, networks become slow, dependencies time out, disks fill and deployments introduce defects.

A sound design considers detection, isolation, recovery and degraded behavior. Reliability is not achieved merely by adding more servers.

### 2.4 Balancing competing goals

Engineering goals can conflict:

- Stronger consistency may increase latency or reduce availability during a network partition.
- More replicas may improve read capacity but increase operational complexity and replication lag.
- More caching may reduce database load but introduce invalidation and staleness problems.
- Multi-region deployment may improve geographic availability but increase cost and data-consistency complexity.

System design makes these trade-offs explicit so that decisions can be evaluated against product requirements.

## 3. High-Level Design (HLD) vs. Low-Level Design (LLD)

System design discussions commonly operate at two complementary levels.

### 3.1 High-Level Design

High-Level Design describes the system's major components and their relationships.

It typically covers:

- System boundaries and external actors.
- Major services or application modules.
- API and communication boundaries.
- Databases, caches, queues and object storage.
- Data flow and request flow.
- Deployment topology and trust boundaries.
- Scalability, availability and major failure-handling strategies.

Example: For a URL shortener, HLD identifies the client, API service, key-generation component, database, cache and redirect flow.

### 3.2 Low-Level Design

Low-Level Design describes how an individual component or module is implemented.

It typically covers:

- Classes, interfaces and module responsibilities.
- Methods and function contracts.
- Data structures and algorithms.
- Database tables and constraints.
- Validation and error-handling behavior.
- Object relationships and design patterns.
- Detailed state transitions.

Example: For the URL shortener's key-generation component, LLD may define the interface, collision-handling strategy, encoding algorithm and unit-test cases.

### 3.3 Comparison

| Dimension | High-Level Design | Low-Level Design |
|---|---|---|
| Primary concern | System architecture | Component implementation |
| Main focus | Components and interactions | Classes, methods and data structures |
| Typical artifacts | Architecture and sequence diagrams | Class diagrams, schemas and pseudocode |
| Key questions | What components are needed and why? | How should a component work? |
| Decisions | Service boundaries, storage, protocols, deployment | Interfaces, algorithms, validation and object behavior |
| Main quality concerns | Scalability, availability, security and operability | Correctness, maintainability and local performance |

Neither level replaces the other. HLD without sufficient LLD can leave important implementation behavior undefined. LLD without HLD can produce locally elegant components that do not fit the system's requirements.

### 3.4 How HLD and LLD fit together

~~~mermaid
flowchart TB
    subgraph HLD[High-Level Design]
        Client[Client] --> API[Application API]
        API --> Domain[Domain Component]
        Domain --> DB[(Database)]
        Domain --> Queue[Message Broker]
        Queue --> Worker[Background Worker]
    end
    subgraph LLD[Low-Level Design: inside Domain Component]
        Interface[Component Interface] --> Validation[Validation]
        Validation --> Rules[Business Rules]
        Rules --> Repository[Repository]
    end
    Domain -. detailed implementation .-> Interface
~~~

The HLD shows where the domain component sits. The LLD expands the internal responsibilities and collaboration inside that component.

## 4. Core building blocks of a software system

Most application architectures combine a subset of the following building blocks. Not every system needs every component.

### 4.1 Clients

Clients are the consumers of system capabilities. They may be web browsers, mobile applications, desktop applications, command-line tools, partner systems or other services.

A client communicates through a defined interface, usually an API or a real-time connection. Clients should not need direct access to internal databases.

### 4.2 Entry points and API layer

An API layer exposes system capabilities and provides a controlled boundary between clients and application logic.

Depending on scale and requirements, it may include:

- Reverse proxy or load balancer.
- API gateway.
- Authentication and authorization checks.
- Request validation and routing.
- Rate limiting and request-size limits.
- API versioning and response shaping.

These responsibilities should be placed deliberately. An API gateway should not become an unstructured location for all business logic.

### 4.3 Application or domain components

Application components implement use cases and business rules. They coordinate access to data and external capabilities while keeping responsibilities cohesive.

A component may be a module inside a monolith or an independently deployed service. Deployment topology is a separate decision from logical responsibility.

### 4.4 Data stores

Data stores persist application state. Common categories include:

- Relational databases for structured data and transactional workloads.
- Document databases for document-oriented data models.
- Key-value stores for simple key-based access.
- Wide-column stores for particular large-scale access patterns.
- Graph databases for relationship-centric queries.
- Object storage for files and unstructured objects.
- Search indexes for text retrieval and relevance-oriented queries.

Storage selection should follow access patterns, consistency needs, data relationships, scale and operational constraints—not popularity.

### 4.5 Cache

A cache stores reusable data closer to the component that needs it, reducing latency and load on the source of truth.

Caching introduces additional design questions: expiration, invalidation, consistency, eviction, hot keys and behavior when the cache is unavailable. A cache should generally be treated as a performance layer rather than the only durable copy of critical data.

### 4.6 Message broker and background workers

A message broker allows producers and consumers to communicate asynchronously. Background workers process tasks outside the immediate request-response path.

This can improve responsiveness and isolate workloads, but requires decisions about retries, duplicate delivery, ordering, dead-letter handling and idempotency.

### 4.7 External dependencies

Payment providers, identity platforms, email services, maps, analytics and partner APIs are external dependencies. A design should account for their latency, availability, quotas, security requirements and failure behavior.

### 4.8 Observability and operations

Production systems need telemetry and operational controls, including:

- Metrics for traffic, errors, latency and resource use.
- Structured logs for investigation.
- Distributed traces for following requests across components.
- Alerts tied to user impact and service objectives.
- Deployment, rollback, backup and recovery procedures.

### 4.9 A basic application architecture

~~~mermaid
flowchart LR
    User[Browser / Mobile / Partner] --> Edge[DNS / CDN / Load Balancer]
    Edge --> API[API Layer]
    API --> App[Application Components]
    App --> DB[(Primary Data Store)]
    App --> Cache[(Cache)]
    App --> Broker[Message Broker]
    Broker --> Worker[Background Workers]
    Worker --> Object[(Object Storage)]
    Worker --> External[External Providers]
    App -. telemetry .-> Obs[Logs / Metrics / Traces]
    Worker -. telemetry .-> Obs
~~~

This is a logical overview. A real deployment may combine components, split them across processes or use managed infrastructure. The design should be driven by requirements rather than by the diagram's apparent complexity.

## 5. Common architecture styles

An architecture style describes a recurring way of organizing system responsibilities and interactions.

### 5.1 Monolithic architecture

A monolithic application is deployed as one unit. Its modules may be well-structured internally, but they share a deployment boundary.

**Advantages**
- Simple deployment and local development.
- In-process calls are fast and straightforward.
- Easier transactions across modules when using one database.
- Fewer distributed-system failure modes.

**Limitations**
- Independent scaling and deployment are constrained.
- Poor module boundaries can create a tightly coupled codebase.
- Large builds and coordinated releases may become costly.

A monolith is often an excellent starting point when the domain and workload are still evolving.

### 5.2 Layered architecture

A layered architecture separates responsibilities, commonly into presentation, application, domain and data-access layers.

It improves separation of concerns when dependencies are controlled. However, excessive layering can create pass-through abstractions and make simple behavior difficult to trace.

### 5.3 Modular monolith

A modular monolith keeps one deployable application while enforcing clear internal module boundaries.

It can provide a useful balance: simpler operations than distributed services with stronger code ownership and dependency rules than an unstructured monolith.

### 5.4 Microservices architecture

A microservices architecture organizes an application into independently deployable services, usually aligned with business capabilities and explicit contracts.

It can support independent ownership and scaling, but introduces network communication, distributed data management, observability and operational complexity. It is not automatically better than a modular monolith.

### 5.5 Event-driven architecture

In event-driven architecture, components publish and consume events representing facts or state changes. Producers and consumers can be decoupled in time and deployment.

It is useful for asynchronous workflows, fan-out and integration, but introduces eventual consistency, event-schema evolution, duplicate delivery and debugging challenges.

### 5.6 Choosing an architecture style

| Situation | Reasonable starting point | Important consideration |
|---|---|---|
| Small product or early-stage team | Modular monolith | Keep module boundaries explicit |
| Complex domain with cohesive modules | Modular monolith or layered monolith | Avoid premature distribution |
| Independent teams and capabilities | Microservices where justified | Account for operational maturity |
| Background workflows and event fan-out | Event-driven components | Define delivery and replay behavior |
| Strictly transactional workflow | Cohesive transactional boundary | Avoid unnecessary distributed transactions |

Architecture styles can be combined. For example, a modular monolith may publish events to background workers, while a larger platform may use microservices for some capabilities and a monolith for others.

## 6. A repeatable system design process

A disciplined process makes design discussions easier to follow and reduces the risk of jumping to technologies too early.

### Step 1: Clarify the problem

Identify the users, primary use cases, system boundary, expected behavior and out-of-scope features.

Ask clarifying questions instead of silently assuming requirements.

### Step 2: Define functional requirements

List what the system must do. Keep the initial scope focused on the most important user journeys.

Example for a URL shortener:
- Create a short URL from a long URL.
- Redirect a short URL to its destination.
- Optionally allow expiration and custom aliases.

### Step 3: Define non-functional requirements

Identify measurable quality goals and constraints such as availability, latency, throughput, durability, privacy, security and cost.

Avoid vague statements such as "the system must be fast." Define a target or explicitly record that it is an assumption to validate.

### Step 4: Estimate scale

Estimate request volume, read/write ratio, storage growth, bandwidth and peak load. Estimates do not need to be perfectly precise; they should reveal the order of magnitude and influence design decisions.

### Step 5: Define APIs and data model

Specify the main operations, request/response contracts, entities, relationships and data ownership. This helps expose missing requirements and consistency constraints.

### Step 6: Draw the high-level architecture

Identify components and their responsibilities. Show the main request and data flows, external dependencies and trust boundaries.

### Step 7: Deep-dive into critical components

Choose the components most likely to determine correctness, scale or reliability. Examples include a database write path, cache invalidation, message processing, search indexing or payment workflow.

### Step 8: Analyze failure modes

Ask what happens when a component is slow, unavailable, overloaded or returns an invalid response. Consider retries, timeouts, idempotency, isolation, fallback and recovery.

### Step 9: Evaluate trade-offs

Compare alternatives against the requirements. Explain why a simpler or more complex option is justified.

### Step 10: Validate and evolve

Review the design against requirements, estimates, security boundaries, operational needs and expected growth. Record assumptions and revisit them when workload or product needs change.

~~~mermaid
flowchart TD
    Start([Start]) --> Scope[Clarify problem and scope]
    Scope --> Req[Define functional requirements]
    Req --> NFR[Define quality attributes and constraints]
    NFR --> Estimate[Estimate workload and capacity]
    Estimate --> Model[Define APIs and data model]
    Model --> HLD[Create high-level architecture]
    HLD --> DeepDive[Deep-dive into critical components]
    DeepDive --> Failure[Analyze failure modes and security]
    Failure --> Tradeoffs[Compare alternatives and trade-offs]
    Tradeoffs --> Validate[Validate against requirements]
    Validate -->|Gap or changed assumption| Req
    Validate --> Done([Document design and decisions])
~~~

## 7. Quality attributes and trade-offs

Quality attributes describe how well a system performs its responsibilities.

| Attribute | Meaning | Example design question |
|---|---|---|
| Scalability | Ability to handle increased workload | Can application capacity grow horizontally? |
| Availability | Degree to which the system is usable | What happens if one instance or zone fails? |
| Reliability | Ability to operate correctly over time | Can the system recover without corrupting state? |
| Performance | Latency and throughput behavior | What is the expected P95 response time? |
| Durability | Ability to preserve committed data | How are data loss and recovery addressed? |
| Security | Protection of systems and information | Who can access this operation and data? |
| Maintainability | Ease of understanding and changing the system | Can a team change a module safely? |
| Operability | Ease of deploying and running the system | Can operators detect and diagnose failures? |
| Cost efficiency | Value delivered for resource expenditure | Is the reliability target worth the infrastructure cost? |

These attributes are not independent. Improving one may affect another. A design should prioritize them according to product needs rather than maximize every attribute without limit.

### 7.1 Example: synchronous vs. asynchronous processing

Suppose an order endpoint must persist an order and send a confirmation email.

**Synchronous approach:** The request waits for both order persistence and email delivery.

- Simple control flow.
- The client can receive immediate confirmation of both operations.
- Email-provider latency affects request latency.
- Email-provider failure may make the whole operation appear unsuccessful even if the order was saved.

**Asynchronous approach:** The request persists the order and records a message for a worker to send the email later.

- Faster request completion and better isolation from email-provider outages.
- Requires durable message handling, retries and monitoring.
- Email delivery becomes eventually consistent.
- The worker must handle duplicate messages safely.

Neither option is universally correct. The choice depends on whether email delivery is part of the immediate business transaction or a follow-up action.

## 8. Design for failure from the beginning

A common beginner mistake is to design only the successful request path. Production architecture must also describe what happens when dependencies fail.

For each important dependency, ask:

- Can it become slow without becoming completely unavailable?
- What timeout should callers use?
- Is retry safe, and is it bounded?
- Could retries amplify an outage?
- Can the workload be isolated with concurrency limits or bulkheads?
- Is there a safe degraded response?
- How is the failure detected and recovered?
- Can an operation be repeated without creating duplicate effects?

### 8.1 Example failure-aware request flow

~~~mermaid
sequenceDiagram
    participant C as Client
    participant A as Application API
    participant P as Payment Provider
    participant D as Order Database

    C->>A: Submit order (idempotency key)
    A->>D: Create pending order
    D-->>A: Order persisted
    A->>P: Authorize payment (bounded timeout)
    alt Payment authorized
        P-->>A: Authorization result
        A->>D: Record payment state
        A-->>C: Order accepted
    else Provider timeout or unavailable
        A->>D: Keep order pending / record outcome
        A-->>C: Processing status
    end
~~~

This is a simplified workflow. A production payment system must also handle ambiguous outcomes—for example, the provider may have authorized the payment even though the response was lost. Idempotency, reconciliation and explicit state transitions are important to prevent duplicate charges or incorrect order state.

## 9. System design vs. technology selection

A frequent mistake is starting a design by choosing fashionable technologies.

A better sequence is:

1. Understand the problem and its constraints.
2. Identify the required behavior and quality attributes.
3. Estimate the workload and data access patterns.
4. Identify the responsibilities and boundaries.
5. Choose the simplest architecture that satisfies the requirements.
6. Select technologies that fit those responsibilities.
7. Validate the design against failure, operational and cost constraints.

For example, "Use Kafka" is not a complete design decision. A useful decision explains why asynchronous event distribution is needed, what the event represents, how consumers handle duplicates, what ordering is required and how the system behaves when consumers fall behind.

## 10. Common system design mistakes

- **Jumping to technology choices:** Selecting databases, brokers or cloud services before understanding requirements.
- **Overengineering:** Introducing microservices, sharding or multi-region deployment without a justified need.
- **Ignoring non-functional requirements:** Designing features without defining latency, availability, durability or security goals.
- **Drawing boxes without contracts:** Showing components but not defining their responsibilities or communication.
- **Ignoring data ownership:** Allowing multiple components to update the same data without clear invariants.
- **Designing only the happy path:** Omitting timeouts, retries, partial failures and recovery.
- **Treating caching as a default fix:** Adding caches without a freshness, invalidation and failure strategy.
- **Ignoring operational complexity:** Omitting deployment, observability, backups, capacity and incident response.
- **Confusing scalability with performance:** A fast single instance is not necessarily a system that scales.
- **Failing to state assumptions:** Presenting estimates and design choices as facts when they depend on unknown workload details.

## 11. System design interview questions and answers

### Q1. What is system design?

**Answer:** System design is the process of defining a system's architecture, components, interfaces, data flows and operational behavior to satisfy functional requirements, quality attributes and constraints. It includes reasoning about scalability, reliability, security, performance, maintainability and cost.

### Q2. What is the difference between HLD and LLD?

**Answer:** HLD describes major components, boundaries, communication, storage and deployment relationships. LLD describes the internal implementation of a component, including interfaces, classes, methods, algorithms, schemas and state transitions. HLD establishes the structure; LLD explains how individual parts work.

### Q3. Is system design only required for large-scale applications?

**Answer:** No. Every non-trivial application has design decisions about responsibilities, data, interfaces, security and failure behavior. The scale and rigor of the process should be proportional to the system's complexity and risk. A small application may need a simple modular architecture rather than distributed infrastructure.

### Q4. What is the difference between functional and non-functional requirements?

**Answer:** Functional requirements describe what the system does, such as creating an order or searching products. Non-functional requirements describe qualities and constraints under which it must operate, such as response latency, availability, security, durability and cost.

### Q5. Why should requirements be clarified before drawing an architecture?

**Answer:** Architecture is a response to requirements. Without scope, workload and quality goals, it is impossible to determine which components or trade-offs are justified. Clarification also prevents solving a larger or different problem than the one requested.

### Q6. Does adding more servers always make a system more scalable?

**Answer:** No. Additional application instances help only when the workload can be distributed and shared bottlenecks are addressed. A saturated database, hot partition, centralized lock, external API quota or network bottleneck may still limit the system. Scaling requires identifying and removing the actual constraint.

### Q7. When should you choose a monolith over microservices?

**Answer:** A monolith or modular monolith is often preferable when the domain is evolving, the team is small, deployment independence is not yet valuable, or operational maturity is limited. Microservices become useful when independent ownership, deployment or scaling provides enough benefit to justify distributed-system complexity.

### Q8. Why are trade-offs important in system design?

**Answer:** System qualities often conflict. For example, stronger consistency may increase latency or reduce availability during partitions, while caching improves response time but can serve stale data. A good design makes these costs explicit and chooses based on business priorities.

### Q9. What should a system design diagram communicate?

**Answer:** It should show system boundaries, major responsibilities, important dependencies, communication paths and data stores. For deeper discussions, it should also expose trust boundaries, asynchronous flows and failure behavior. A diagram should help explain decisions rather than merely decorate the document.

### Q10. How do you approach an unfamiliar system design interview question?

**Answer:** Clarify scope and users, identify functional and non-functional requirements, estimate scale, define APIs and data entities, draw a simple high-level design, then deep-dive into the most critical components. Discuss bottlenecks, failure modes, security and trade-offs, and state assumptions throughout.

## 12. Practical exercises

### Exercise 1: Decompose a simple application

Choose a task management application and identify:

- Its users and main use cases.
- The system boundary and external dependencies.
- The main logical components.
- The data each component owns.
- The APIs or events exchanged between components.

**Expected result:** A one-page context diagram and a short explanation of component responsibilities.

### Exercise 2: Compare architecture styles

Design the same task management application as:

1. A layered monolith.
2. A modular monolith.
3. A microservices-based application.

For each design, compare deployment complexity, data consistency, scaling, team ownership and operational overhead.

**Expected result:** Three simple diagrams and a trade-off table explaining which design you would choose for a small team and why.

### Exercise 3: Identify quality attributes

For an online banking application, rank the importance of correctness, security, availability, latency, durability and cost efficiency.

Explain which requirements are non-negotiable and where trade-offs may be acceptable.

**Expected result:** A prioritized quality-attribute list with measurable example targets and assumptions.

### Exercise 4: Design a failure-aware workflow

Design a checkout flow involving an application API, order database and external payment provider.

Describe what happens when:
- The database is unavailable.
- The payment provider times out.
- The payment succeeds but the response is lost.
- The client retries the request.
- A confirmation notification cannot be delivered.

**Expected result:** A sequence diagram showing success and failure paths, plus a list of idempotency and recovery requirements.

### Exercise 5: Run a mini system design interview

Spend 30–40 minutes designing a URL shortener.

Follow this order:
1. Clarify scope and requirements.
2. Estimate read and write traffic.
3. Define create and redirect APIs.
4. Propose a data model.
5. Draw the high-level architecture.
6. Explain key generation, caching and redirect behavior.
7. Discuss bottlenecks, failure handling and trade-offs.

**Expected result:** A concise design document that another engineer can review and challenge.

## 13. Key takeaways

- System design translates product requirements and engineering constraints into an architecture.
- HLD explains the system's major components and interactions; LLD explains component internals.
- Requirements and quality attributes should guide architecture and technology choices.
- Common building blocks include clients, APIs, application components, data stores, caches, brokers, workers and observability systems.
- Monoliths, modular monoliths, microservices and event-driven systems are options with different trade-offs—not maturity levels that every product must follow.
- Scalability, availability, reliability, security, performance and cost must be considered together.
- Production designs must include failure paths, recovery and operational ownership.
- A good design is not the most complicated design; it is the simplest design that satisfies the requirements and can evolve safely.

## 14. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [Designing Data-Intensive Applications — Martin Kleppmann](https://dataintensive.net/)
- [The Twelve-Factor App](https://12factor.net/)

---

**Start with the problem. Make the boundaries clear. Design for the real workload.**
