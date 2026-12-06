# 01. Introduction to Microservices Architecture

## Learning objectives

By the end of this chapter, you should be able to:

- Define microservices and distinguish an architectural style from frameworks, protocols and infrastructure tools.
- Explain why organizations adopt microservices and the trade-offs they accept.
- Identify the characteristics of a well-designed service.
- Trace a request through a simple microservices application.
- Explain service ownership, explicit contracts and distributed failure.
- Recognize when a modular monolith is a better choice.

## 1. What are microservices?

Microservices architecture is an approach to building an application as a collection of independently deployable services. Each service owns a cohesive business capability and interacts with other services through explicit contracts, commonly APIs, messages or events.

A service is more than a process, container or HTTP endpoint. It is a boundary around business responsibilities, behavior, data ownership and operational responsibility. A service may be implemented in Java, Go, Node.js or another language and may run in a container, virtual machine or managed runtime. Those technology choices do not define the architecture.

Consider an e-commerce platform:

- **Catalog:** product descriptions, categories and metadata.
- **Customer:** customer profiles and preferences.
- **Order:** order lifecycle, items and status.
- **Payment:** authorization, capture and refunds.
- **Inventory:** stock availability and reservations.
- **Shipping:** shipment creation, tracking and delivery.
- **Notification:** email, SMS and in-app delivery.

A microservices architecture aims to align service boundaries with cohesive business responsibilities. It does not mean every database table, controller or function should become a separate service.

### 1.1 High-level architecture

~~~mermaid
flowchart TD
  Client[Web / Mobile Client] --> Gateway[API Gateway]
  Gateway --> Catalog[Catalog Service]
  Gateway --> Customer[Customer Service]
  Gateway --> Order[Order Service]
  Order --> Inventory[Inventory Service]
  Order --> Payment[Payment Service]
  Order --> Broker[Message Broker]
  Broker --> Shipping[Shipping Service]
  Broker --> Notify[Notification Service]
  Catalog --> CatalogDB[(Catalog Data)]
  Customer --> CustomerDB[(Customer Data)]
  Order --> OrderDB[(Order Data)]
  Inventory --> InventoryDB[(Inventory Data)]
  Payment --> PaymentDB[(Payment Data)]
~~~

This is a logical view, not a requirement that every service has a separate physical database server. The important principle is ownership: a service controls the data and invariants for its capability. Other services use its contracts rather than directly changing its private tables.

### 1.2 Microservices are not a technology stack

| Term | Meaning |
|---|---|
| Microservice | A deployable unit organized around a cohesive business capability |
| REST | An architectural style commonly used to design HTTP APIs |
| gRPC | An RPC framework and protocol ecosystem |
| Docker | A container packaging and isolation technology |
| Kubernetes | A platform for orchestrating containerized workloads |
| API Gateway | An entry point that routes client traffic and may enforce edge policies |
| Message broker | Infrastructure that transports messages between producers and consumers |

A system can use Docker, Kubernetes, REST and Kafka yet remain tightly coupled. If services share mutable tables, require synchronized releases and cannot evolve independently, the architecture has not achieved meaningful service autonomy.

Microservices do not require Kubernetes, a particular language, a specific database engine or a message broker.

## 2. Why organizations adopt microservices

A monolithic application is often a sensible starting point. It is straightforward to develop, test and deploy, and in-process calls are easier to reason about than network calls.

As a product, organization or workload grows, a single deployable unit can create constraints:

- Many teams change the same codebase and coordinate releases.
- A small change may require deploying the entire application.
- Different workloads need different scaling characteristics.
- Shared modules become difficult to understand and change safely.
- A failure or resource bottleneck in one area may affect the whole application.

Microservices aim to address some of these pressures.

### 2.1 Independent deployment

A team can release a service without rebuilding and deploying the entire product, provided its contracts remain compatible with consumers. If Service A cannot be released until Service B is upgraded, they remain coupled through their contract or deployment process.

### 2.2 Independent scaling

Different capabilities can have different resource profiles. Catalog reads may need high read throughput and caching, while image processing may need CPU-heavy workers and payment processing may require strict concurrency limits.

Independent deployment units make it possible to scale capabilities separately. However, a service can still be constrained by a shared database, broker or downstream dependency. Scaling one caller does not automatically scale the complete request path.

### 2.3 Fault isolation

A failure in one service does not have to crash every other service. This requires deliberate controls such as timeouts, bounded concurrency, bulkheads and graceful degradation.

Network boundaries do not provide automatic fault isolation. A slow downstream dependency can consume connection pools or worker capacity in its callers and cause a wider outage. Resilience engineering is covered in Chapter 31.

### 2.4 Team ownership

A team can own a capability from design through production operation. Clear ownership can reduce coordination and make accountability more visible.

This works only when service boundaries reflect meaningful business responsibilities. Splitting one cohesive workflow across many teams can increase coordination rather than reduce it.

### 2.5 Technology choice

A service can use a technology suited to its workload. This flexibility is useful when there is a real technical or organizational reason.

Polyglot systems also increase the number of build pipelines, libraries, security practices, deployment configurations and operational skills that must be maintained. Technology diversity should solve a real problem, not become a goal by itself.

## 3. Core characteristics of a microservice

There is no single universally accepted checklist. Mature microservice systems commonly exhibit the following characteristics.

### 3.1 Business-capability alignment

Services are organized around business capabilities rather than technical layers alone. For example, an Order Service owns order state transitions and order-related business rules. A generic Controller Service or Database Service usually represents a technical layer, not a cohesive business capability.

### 3.2 Independent deployability

A service can be built, tested and released without requiring all other services to be released at the same time. This depends on stable contracts, backward-compatible changes, automated tests, safe data migrations and clear ownership of configuration and runtime behavior.

Independent deployability does not mean a service has no dependencies. It means those dependencies are managed through explicit contracts and compatibility policies.

### 3.3 Data ownership

A service is authoritative for the business data it owns. Other services should not directly read and write its private tables.

For example, Payment should request order information through an Order API or consume an Order event rather than querying and modifying the Order database directly. This reduces hidden schema coupling, but makes cross-service queries and transactions more challenging. Chapter 21 explores database-per-service and data ownership in depth.

### 3.4 Explicit communication contracts

An API contract defines operations, request and response schemas, errors, authentication expectations and compatibility rules. An event contract defines the meaning and structure of a published fact, including its identity, type and version.

Consumers should not need to know the producer's programming language, internal class names or table structure.

### 3.5 Operational ownership

Each service needs an owner and a way to build, deploy, configure, observe, secure and recover it. As service count increases, automation becomes essential. Without automated testing, deployment, provisioning, monitoring and incident response, operational burden can overwhelm the benefits of decomposition.

## 4. How a request flows through microservices

Suppose a customer places an order:

1. The client sends an HTTPS request to the application's public endpoint.
2. The API Gateway applies relevant edge policies and routes the request to Order.
3. Order validates the command and applies its business rules.
4. Order coordinates with Inventory to reserve stock.
5. Order coordinates with Payment to authorize payment.
6. The order workflow records its state and publishes relevant events.
7. Consumers such as Notification or Shipping react to those events.
8. The client receives the current order state and can query for updates if processing continues asynchronously.

~~~mermaid
sequenceDiagram
  participant C as Client
  participant G as API Gateway
  participant O as Order Service
  participant I as Inventory Service
  participant P as Payment Service
  participant B as Event Broker
  participant N as Notification Service
  C->>G: Submit order
  G->>O: Create order
  O->>O: Validate and persist
  O->>I: Reserve inventory
  I-->>O: Reservation result
  O->>P: Authorize payment
  P-->>O: Authorization result
  O->>B: Publish OrderConfirmed
  B-->>N: Deliver event
  N->>N: Send notification
  O-->>G: Order state
  G-->>C: Order response
~~~

This is a simplified flow. A production design must account for timeouts, duplicate requests, message delivery failures, partial completion and compensation. It must also avoid unsafe dual writes—for example, committing an order to a database and then assuming a separate event publish will always succeed. The outbox pattern is covered in Chapter 25.

Not every step needs to be synchronous. Use synchronous communication when the caller needs an immediate result. Use asynchronous messaging when work can complete later or producers and consumers should be decoupled. These choices affect latency, availability and consistency.

## 5. What changes when an application becomes distributed?

A local method call and a remote service call have different failure semantics. A remote call can time out even after the server has completed the operation. A response can be lost, a request can be retried, a process can restart, or a network partition can prevent two healthy processes from communicating.

| Concern | Single deployable application | Distributed services |
|---|---|---|
| Invocation | In-process method | HTTP, RPC or message |
| Failure | Exception or process failure | Timeout, connection failure, partial failure, duplicate delivery |
| Data consistency | Local transaction can span modules | Local transactions plus distributed workflow |
| Deployment | One artifact | Multiple artifacts and compatibility windows |
| Diagnosis | Stack trace and application logs | Correlated logs, metrics and distributed traces |

### 5.1 Partial failure and uncertain outcomes

Imagine Order sends a payment authorization request. Payment processes it successfully, but the response is lost. Order times out.

Order cannot conclude that payment failed. The operation may have succeeded even though the caller did not receive the response. A safe design needs an idempotency strategy, a way to query the operation's outcome and a reconciliation path for uncertain states. Retrying a non-idempotent command blindly can create duplicate side effects.

### 5.2 Latency and dependency chains

A request that depends on multiple remote services accumulates network latency. Sequential calls add their durations; parallel calls are bounded by the slowest required branch.

Every required dependency also creates another opportunity for failure. As a simplified illustration, if three independent required dependencies each have 99.9% availability, the probability that all three are available is:

\[
0.999 \times 0.999 \times 0.999 \approx 0.997
\]

That is approximately 99.7% availability for the dependency chain, before considering the caller, network or correlated failures. User-journey reliability is not the same as the uptime of any one service.

### 5.3 Distributed data and consistency

When each service owns its data, a business workflow may span several local transactions. The system may temporarily expose different views of the same business process.

For example, an Order may be in a PENDING_PAYMENT state while Payment is still processing an authorization. The application must define which intermediate states are valid, how they are exposed to users and how failed workflows are recovered. Distributed consistency and transaction patterns are covered in Chapters 23–27.

## 6. Microservices and modular monoliths

Microservices are not automatically better than monoliths. A modular monolith keeps one deployable application while enforcing clear internal module boundaries. Modules can own their business logic and data access without introducing network calls between every capability.

Prefer a modular monolith when:

- The domain boundaries are still evolving.
- The team is small or lacks production platform maturity.
- Most use cases require frequent cross-module transactions.
- Independent scaling and deployment do not provide measurable benefits.
- The operational cost of distribution would outweigh its value.

Consider extracting a service when a capability has a stable boundary, a team can own it, and independent deployment, scaling, security isolation or fault isolation provides a concrete benefit.

Do not split an application merely to achieve a target number of services. Chapter 02 provides a detailed comparison and decision framework.

## 7. Advantages and trade-offs

| Potential benefits | Costs and risks |
|---|---|
| Independent deployment | Contract compatibility and release coordination |
| Independent scaling | Shared infrastructure can remain a bottleneck |
| Clear business ownership | Boundary mistakes create excessive dependencies |
| Fault isolation | Failures can propagate through dependency chains |
| Technology flexibility | More tools, pipelines and skills to maintain |
| Smaller deployable units | More operational components and configuration |
| Team autonomy | Cross-service workflows and data consistency are harder |
| Independent evolution | Observability and debugging become more demanding |

Microservices trade local simplicity for distributed autonomy. Their value depends on whether the organization can use that autonomy to improve delivery, reliability, security or scaling.

## 8. Common misconceptions

- **A microservice must be tiny.** Cohesive business responsibility matters more than lines of code or process size.
- **Each service must use a different database engine.** Data ownership is essential; polyglot persistence is optional.
- **Microservices require Kubernetes.** Orchestration is a runtime concern, not the definition of the architecture.
- **All services must communicate asynchronously.** Synchronous APIs remain useful when an immediate answer is needed.
- **Microservices eliminate coupling.** They replace some code-level coupling with API, data, operational and organizational coupling.
- **A service failure cannot affect other services.** Isolation requires resource bounds, timeouts, backpressure and graceful degradation.
- **More services mean better scalability.** Excessive decomposition can create network hops, coordination and operational overhead.
- **A distributed workflow is one large database transaction.** Cross-service workflows require explicit consistency and recovery design.

## 9. A practical example: an online store

Start with a modular application containing Catalog, Customer, Order, Inventory and Payment modules. Before extracting anything, map their responsibilities, business invariants and data ownership.

An incremental extraction process is:

1. Identify a capability with a clear business responsibility.
2. Identify the data and invariants that capability must own.
3. Define the API and event contracts other modules will use.
4. Move writes and business rules behind the module boundary.
5. Remove direct access to the capability's private data from other modules.
6. Add automated contract and integration tests.
7. Deploy it independently when the operational benefit justifies the cost.
8. Add authentication, configuration, dashboards, alerts and recovery procedures.
9. Measure whether the extraction improved release speed, scaling or fault isolation.

This approach avoids creating a distributed monolith: separate processes that still share mutable data, require synchronized releases or depend on long chains of synchronous calls.

## 10. Interview questions and answers

### Q1. What is microservices architecture?

**Answer:** It is an architectural style in which an application is composed of independently deployable services organized around business capabilities. Services own cohesive responsibilities and interact through explicit contracts. The goal is independent evolution and ownership, while accepting the complexity of network communication and distributed state.

### Q2. What makes a service a microservice rather than just another backend API?

**Answer:** An HTTP endpoint alone does not establish a microservice boundary. A meaningful service has cohesive business responsibility, ownership of its behavior and data, an explicit contract and an independently managed lifecycle. Thin APIs that share mutable tables and must deploy together remain tightly coupled.

### Q3. Why is independent deployability important?

**Answer:** It allows a team to release a capability without coordinating a full-system release. It depends on backward-compatible contracts, automated tests, safe data migrations and clear ownership. If a consumer breaks whenever a provider deploys, the contract or release process needs improvement.

### Q4. Does microservices architecture require a database per service?

**Answer:** It requires data ownership per service, not necessarily a separate physical database server. Services may share a database cluster while keeping schemas, credentials and write access isolated. Other services should use contracts instead of directly modifying private tables.

### Q5. Why do microservices increase complexity?

**Answer:** In-process calls become network calls that can time out or fail independently. Data is distributed, so cross-service queries and transactions become harder. Deployment, configuration, security, observability, testing and incident response also involve more components.

### Q6. Can microservices use synchronous communication?

**Answer:** Yes. REST and gRPC are useful when a caller needs an immediate response. They introduce runtime dependency, so calls should have deadlines, bounded retries and appropriate isolation. Asynchronous messaging is useful when work can complete later or producer-consumer decoupling is valuable.

### Q7. Can multiple services share one database cluster?

**Answer:** Yes. The important requirement is logical ownership. Each service controls its schema and writes, and other services access its data through contracts. Direct cross-service table access creates hidden schema coupling.

### Q8. What is a distributed monolith?

**Answer:** It is a collection of separately deployed services that remain tightly coupled. Examples include services that must be released together, share mutable tables or require long synchronous call chains. It pays the operational cost of distribution without gaining meaningful autonomy.

### Q9. How would you decide whether to extract a service from a monolith?

**Answer:** Identify a stable business capability and a measurable problem such as release coordination, scaling constraints or fault isolation. Verify that its data invariants can move behind the new boundary, define contracts, estimate operational costs and extract incrementally. Do not split purely by code size.

### Q10. Are microservices always more scalable?

**Answer:** No. They can scale individual capabilities independently, but introduce network hops, duplicated work and shared dependency bottlenecks. A monolith may be more efficient for a small or uniform workload. Scalability depends on the workload and bottlenecks, not the number of services.

### Q11. What role does an API Gateway play?

**Answer:** It provides a managed entry point for client-facing traffic and may handle routing, authentication integration, rate limiting and other edge policies. It should not become the home of all business logic or a mandatory hop for every internal service call.

### Q12. What is the difference between service autonomy and technology independence?

**Answer:** Service autonomy means a team can change and deploy its service while honoring published contracts. Technology independence means choosing a suitable runtime or storage technology. A system can have autonomous services while standardizing on one technology stack.

### Q13. What does eventual consistency mean in a microservices workflow?

**Answer:** A change in one service may be reflected in other services after asynchronous events are processed, rather than immediately. Consumers must tolerate temporary stale views, and the business workflow must define intermediate states and reconciliation behavior.

### Q14. How can a service failure cascade to other services?

**Answer:** A slow dependency can consume the caller's connections, threads or queue capacity. Retries can amplify load and long synchronous chains can spread the failure. Deadlines, bounded retries, bulkheads, circuit breakers, backpressure and graceful degradation help contain it.

### Q15. What should be designed first when decomposing a monolith?

**Answer:** Understand the business domain, invariants, workflows and data ownership. Identify cohesive capabilities before selecting transport, containers or databases. Poor boundaries create chatty communication and distributed transactions that infrastructure cannot fix.

## 11. Practical exercises

### Exercise 1: Identify business capabilities

For an e-commerce application, list at least six business capabilities. For each, specify its responsibility, the data it owns, commands it accepts and events it might publish.

**Validation:** Each capability has a cohesive business purpose and does not routinely write to another capability's private data.

### Exercise 2: Draw a service architecture

Draw an architecture for Catalog, Customer, Order, Inventory and Payment. Include an API entry point, data stores and at least one asynchronous communication path.

**Validation:** Label service ownership, synchronous calls and events separately. Identify at least two possible failure points.

### Exercise 3: Find hidden coupling

Consider a system where Order, Payment and Shipping services all query and update the same order database tables.

1. Identify at least four forms of coupling.
2. Propose clear data ownership boundaries.
3. Define the contracts that replace direct table access.
4. Explain how an existing cross-table report could be migrated.

### Exercise 4: Choose an architecture

For each scenario, recommend a modular monolith or microservices and justify your decision:

1. A three-person team building a new product with an evolving domain.
2. A mature company with independent Catalog and Media teams and very different scaling needs.
3. A regulated payment workflow with strict consistency requirements and a small team.
4. A platform with multiple capabilities and independent release schedules.

**Validation:** Discuss team maturity, deployment autonomy, consistency requirements, operational overhead and measurable benefits.

### Exercise 5: Reason about an uncertain outcome

Order sends a payment authorization request. Payment processes it, but the response is lost and Order times out.

Explain why Order cannot assume payment failed, what information should be persisted, how an idempotency key helps, how the system can discover the final outcome, and why blindly retrying may be unsafe.

## 12. Key takeaways

- Microservices organize software around independently deployable business capabilities.
- Good boundaries reflect domain responsibility, data ownership and operational ownership.
- Explicit API and event contracts allow services to evolve independently.
- Network communication introduces partial failure, latency and distributed consistency concerns.
- Independent deployment and scaling are benefits only when contracts and operations support them.
- A modular monolith is often a better starting point for a small team or an evolving domain.
- Adopt microservices to solve concrete organizational or technical problems, not because they are fashionable.

## Further reading

- [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html)
- [Martin Fowler — MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html)
- [Microsoft — Microservices Architecture](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/)
- [Microservices.io — Pattern Language](https://microservices.io/patterns/index.html)
- [Domain-Driven Design Reference](https://domainlanguage.com/ddd/reference/)
