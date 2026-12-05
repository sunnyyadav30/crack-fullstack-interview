# 01. Introduction to Microservices Architecture

## Learning objectives

By the end of this chapter, you should be able to:

- Define microservices and distinguish an architectural style from a framework, deployment tool or communication protocol.
- Explain why organizations adopt microservices and what problems they are intended to solve.
- Understand independently deployable, business-capability-oriented services.
- Trace a request through a simple microservices application.
- Explain service autonomy, decentralized data ownership and bounded contexts at an introductory level.
- Identify the operational and distributed-systems complexity introduced by service boundaries.
- Recognize when a modular monolith is a better choice.
- Describe the core concepts explored in the later chapters.

## 1. What are microservices?

Microservices architecture is an approach to building an application as a set of small, independently deployable services. Each service owns a focused business capability and communicates with other services through explicit contracts, commonly APIs or messages.

A service is more than a process or container. It is a boundary around business responsibilities, data ownership, behavior and team ownership. A service may be implemented using Node.js, Java, Go or another technology; it may run in a container, virtual machine or serverless environment. The architecture is defined by boundaries and interactions, not by a particular programming language or hosting platform.

Consider an e-commerce application. Its business capabilities may include:

- **Catalog:** product descriptions, categories and product availability information.
- **Customer:** customer profile and preferences.
- **Order:** order lifecycle and order status.
- **Payment:** payment authorization, capture and refund workflows.
- **Inventory:** stock levels and reservations.
- **Shipping:** shipment creation, tracking and delivery status.
- **Notification:** email, SMS and in-app notification delivery.

A microservice architecture tries to align service boundaries with cohesive business responsibilities. It does not mean every database table, controller or function should become a separate service.

### 1.1 A simple architecture view

~~~mermaid
flowchart TD
  Client[Web / Mobile Client] --> Gateway[API Gateway]
  Gateway --> Catalog[Catalog Service]
  Gateway --> Customer[Customer Service]
  Gateway --> Order[Order Service]
  Order --> Payment[Payment Service]
  Order --> Inventory[Inventory Service]
  Order --> Shipping[Shipping Service]
  Order --> Broker[Message Broker]
  Broker --> Notify[Notification Service]
  Catalog --> CatalogDB[(Catalog Data)]
  Customer --> CustomerDB[(Customer Data)]
  Order --> OrderDB[(Order Data)]
  Payment --> PaymentDB[(Payment Data)]
  Inventory --> InventoryDB[(Inventory Data)]
~~~

The diagram shows logical ownership, not a requirement that every service use a physically separate database cluster. The important rule is that services own their data and other services do not directly manipulate their private tables. Storage may be shared infrastructure, but schemas, credentials and access paths should preserve ownership boundaries.

### 1.2 Microservices are an architectural style

Microservices are not synonymous with:

| Term | What it actually means |
|---|---|
| Microservice | A deployable software unit organized around a business capability and explicit contract |
| REST | A style for designing network APIs; it can be used inside or outside microservices |
| gRPC | An RPC framework and protocol ecosystem for service communication |
| Docker container | A packaging and process-isolation mechanism; it does not create good service boundaries |
| Kubernetes | A container orchestration platform; it does not automatically make an application microservices-based |
| API Gateway | An entry point that routes and may apply cross-cutting API policies; it is not the whole architecture |
| Message broker | Infrastructure for asynchronous communication; it does not define business ownership |

A system may use containers, Kubernetes, REST and a broker but still have tightly coupled services with shared tables and coordinated releases. Conversely, a microservices architecture may use different runtime and deployment technologies.

## 2. Why did microservices become popular?

A traditional application often starts as one deployable unit. This is frequently a good choice: it is easy to develop, test and deploy, and local function calls are easier to reason about than network calls.

As an organization and product grow, one codebase can become difficult to change. Teams may conflict over shared modules, a small change may require a full application release, and one component's resource usage or failure can affect the entire process.

Microservices attempt to address specific organizational and technical pressures:

### 2.1 Independent deployment

A service with a stable contract can be changed and released without rebuilding and deploying the entire product. This can reduce coordination when teams own distinct business capabilities.

Independence is real only when contracts remain compatible and deployment dependencies are managed. If service A requires service B to deploy in the same release window, the services are not fully independent in practice.

### 2.2 Independent scaling

Different capabilities may have different resource profiles. Catalog reads may need caching and read capacity, while image processing may need CPU-heavy workers and payment processing may need strict concurrency limits.

Independent deployment units can be scaled differently. However, a service that scales independently may still overload a shared database, broker or downstream dependency. Scaling a caller does not automatically scale the whole request path.

### 2.3 Fault isolation

A failure in one service need not crash every other service when boundaries, timeouts, resource limits and fallback behavior are designed properly.

Network-based isolation is not automatic. A slow dependency can exhaust request threads, connection pools or queues in its callers. Resilience patterns such as timeouts, circuit breakers and bulkheads are necessary; they are covered in Chapter 13.

### 2.4 Team autonomy and ownership

A team can own a service from design through production operation. This can reduce cross-team coordination and make accountability clearer.

The architecture should follow stable business boundaries and team responsibilities. Creating services that require constant cross-team changes may increase coordination rather than reduce it.

### 2.5 Technology flexibility

A capability can use a technology that fits its workload or team expertise. But polyglot architecture has costs: more build pipelines, libraries, security practices, observability integrations and operational skills to maintain. Technology diversity should solve a real problem, not be an objective by itself.

## 3. Core characteristics of a microservice

There is no single universally accepted checklist, but mature microservice systems commonly exhibit the following characteristics.

### 3.1 Business-capability alignment

Services are organized around business capabilities rather than technical layers alone. For example, an Order Service owns order state transitions and business rules; a generic Database Service or Controller Service usually represents a technical layer rather than a cohesive business capability.

A business capability is a stable activity the organization performs, such as pricing, fulfillment, billing or customer management.

### 3.2 Independent deployability

A service can be built, tested and deployed without requiring all other services to be released at the same time. This requires stable interfaces, compatibility policies, ownership of configuration and safe database migrations.

Independent deployability does not mean there are no dependencies. It means dependencies are managed through contracts and compatibility rather than synchronized deployment.

### 3.3 Decentralized data ownership

A service is the authoritative owner of its business data. Other services access that data through an API or consume published events rather than querying the owner's private database tables directly.

This prevents hidden coupling to schema details and allows a service to evolve its data model. It also makes cross-service queries and transactions harder, which is a deliberate trade-off explored in Chapters 10 and 11.

### 3.4 Explicit communication contracts

Services communicate over defined contracts. An API contract describes operations, request and response schemas, errors, authentication and compatibility expectations. An event contract describes event identity, type, version and payload semantics.

Internal implementation details should not leak into the contract. Consumers should not need to know the producer's table names or programming language.

### 3.5 Failure is expected

A network request can time out, a process can restart, a broker can be unavailable, a message can be delivered twice, or a downstream system can respond slowly. A local method call generally does not have these exact failure characteristics.

Microservices require explicit deadlines, timeouts, retry policies, idempotency, observability and recovery procedures.

### 3.6 Automation and operational maturity

More deployable units create more pipelines, configuration, secrets, dashboards, alerts, on-call ownership and security boundaries. Automated testing, deployment, provisioning and operational tooling are essential to keep the system manageable.

## 4. How a request flows through microservices

Suppose a customer places an order.

1. The browser sends an HTTPS request to the public application endpoint.
2. An API Gateway validates the request's entry-level requirements and forwards it to the Order Service.
3. The Order Service authenticates/authorizes the operation, validates the business command and checks required customer or product information through service contracts.
4. The Order Service persists an order in its own data store.
5. The workflow coordinates inventory reservation and payment authorization, often using a Saga rather than one database transaction across all services.
6. Events are published so independent consumers can perform activities such as notification or analytics.
7. The API returns an appropriate response, potentially with an accepted/pending state when the workflow is asynchronous.
8. The customer can query order status while downstream work completes.

The complete implementation is not necessarily one synchronous chain. Synchronous calls are useful when an immediate answer is required; asynchronous messages are useful for decoupling and work that can complete later. The choice affects latency, availability and consistency.

~~~mermaid
sequenceDiagram
  participant C as Client
  participant G as API Gateway
  participant O as Order Service
  participant I as Inventory Service
  participant P as Payment Service
  participant B as Event Broker
  participant N as Notification Service
  C->>G: POST /orders
  G->>O: Create order request
  O->>O: Validate and persist order
  O->>I: Reserve inventory
  I-->>O: Reservation result
  O->>P: Authorize payment
  P-->>O: Payment result
  O->>B: Publish OrderConfirmed
  B-->>N: Deliver event
  N->>N: Send notification
  O-->>G: Order response
  G-->>C: 201 Created / accepted state
~~~

This simplified flow omits authentication internals, idempotency, retries and compensation. The later chapters explain these production concerns. Also note that publishing an event after a database commit creates a dual-write risk unless an outbox or equivalent reliable publication mechanism is used.

## 5. Microservices and the database-per-service principle

Each service should own the data model and invariants for its business capability. For example:

| Service | Owns | Other services should |
|---|---|---|
| Order | Order lifecycle, order items and status | Use order APIs or consume order events |
| Payment | Payment attempts, authorization and refund state | Use payment contracts; never update payment tables |
| Inventory | Stock and reservation state | Request reservation and consume stock events |
| Customer | Customer profile and preferences | Use approved customer APIs or published data contracts |
| Catalog | Product descriptions and catalog metadata | Use catalog APIs or product events |

Database per service is primarily an ownership rule, not always a requirement for one physical database server per service. Small systems may share a database cluster while using separate databases or schemas, separate credentials and strict access controls. The dangerous design is allowing multiple services to directly read and write each other's tables.

### 5.1 Why direct database sharing creates coupling

Imagine the Payment Service reads `orders.status` from the Order Service's tables. The Order Service renames the column or changes the state model. Payment can fail even though no API contract changed. This is a hidden dependency.

A service API or event provides a deliberate contract. It lets the owner evolve storage independently and makes the meaning of the data explicit.

## 6. Microservices vs a modular monolith: first decision

A microservices architecture is not automatically better than a monolith. A modular monolith can provide clear modules and internal interfaces while keeping one deployable application and often one transactional database.

Prefer a modular monolith when:

- The domain boundaries are not yet understood.
- The engineering team is small or lacks production platform maturity.
- Most use cases require frequent cross-module transactions.
- Independent scaling and deployment do not provide measurable benefits.
- Operational complexity would outweigh the value of distribution.

Consider extracting a service when a business capability has a stable boundary, a team can own it, independent scaling/release or fault isolation is valuable, and the organization can operate networked services safely.

The detailed comparison and decision framework are in Chapter 02. Do not split a monolith merely to achieve a certain service count.

## 7. Advantages and disadvantages

| Potential advantages | Costs and risks |
|---|---|
| Independent deployment and scaling | Network latency and partial failures |
| Clear ownership around business capabilities | More operational components and pipelines |
| Fault isolation when designed correctly | Failure can propagate through dependency chains |
| Technology flexibility | Higher skill, tooling and maintenance burden |
| Teams can work with clearer boundaries | Cross-service workflows and data consistency are harder |
| Smaller codebases per service | Debugging requires logs, metrics and distributed traces |
| Independent lifecycle and evolution | API and event contracts require governance |

Microservices trade local simplicity for distributed autonomy. Their value depends on whether the organization can use that autonomy to improve product delivery, reliability or scaling.

## 8. Common misconceptions

- **A microservice must be tiny.** Service size is less important than cohesive business responsibility and manageable boundaries.
- **Each service must use a different database engine.** Data ownership matters; polyglot persistence is optional and introduces operational cost.
- **Microservices require Kubernetes.** Orchestration is a deployment concern, not the definition of the architecture.
- **All services must communicate asynchronously.** Synchronous APIs remain useful for queries and commands requiring immediate outcomes.
- **Microservices eliminate coupling.** They replace some code-level coupling with API, data, operational and organizational coupling.
- **A service failure cannot affect other services.** Failure isolation requires bounded resources, timeouts, bulkheads and graceful degradation.
- **A distributed transaction is just a database transaction over HTTP.** Networked workflows require explicit consistency and compensation design.
- **More services mean better scalability.** Too many fine-grained services can add network hops, coordination and operational overhead.

## 9. A practical example: decomposing an online store

Start with a modular application containing modules for catalog, customer, order, inventory and payment. Before extracting anything, map business responsibilities and data ownership.

A reasonable initial extraction sequence might be:

1. Identify a capability with clear ownership and limited synchronous dependencies.
2. Define its API and event contracts.
3. Move writes and invariants for its data behind the module boundary.
4. Remove direct database access from other modules.
5. Add contract and integration tests.
6. Deploy it as an independent process only when the operational value justifies the additional runtime.
7. Add dashboards, alerts, tracing, authentication and recovery procedures.
8. Measure whether the extraction improved delivery, scaling or fault isolation.

This gradual approach avoids turning a single application into a distributed monolith where every request requires synchronous calls to many services.

## 10. Interview questions and answers

### Q1. What is microservices architecture?

**Answer:** It is an architectural style in which an application is composed of independently deployable services organized around business capabilities. Services communicate through explicit contracts and own their business behavior and data. The goal is independent evolution and ownership, while accepting the complexity of network communication and distributed state.

### Q2. What makes a service a microservice instead of just another backend API?

**Answer:** An HTTP API alone does not establish a microservice boundary. A meaningful service has cohesive business responsibility, explicit ownership of behavior and data, a stable contract and an independently managed lifecycle. A collection of thin APIs that share tables and must deploy together is still tightly coupled.

### Q3. Why is independent deployability important?

**Answer:** It allows a team to release a capability without coordinating a full-system release. It depends on backward-compatible APIs and events, automated tests, configuration ownership and safe data migrations. If consumers break whenever a provider deploys, the contract or release process is not sufficiently independent.

### Q4. Does microservices architecture require a database per service?

**Answer:** It requires data ownership per service. Physical databases may share a cluster in some environments, but services should not directly manipulate another service's private tables. Separate credentials, schemas and controlled access can preserve ownership while keeping infrastructure costs reasonable.

### Q5. Why do microservices increase complexity?

**Answer:** Local function calls become network calls that can fail or time out. Data is distributed across stores, so cross-service transactions and queries are harder. Deployment, configuration, service discovery, security, observability, testing and incident response also involve more components. These costs need to be justified by independent ownership, scaling or release benefits.

### Q6. Can a microservices system use synchronous communication?

**Answer:** Yes. REST or gRPC is appropriate when a caller needs an immediate response or a query result. However, synchronous dependencies create runtime coupling: if a downstream service is slow or unavailable, callers can be affected. Use deadlines, bounded retries, circuit breakers and consider asynchronous workflows when immediate completion is unnecessary.

### Q7. Can microservices share one database cluster?

**Answer:** Yes, particularly early in an architecture or for cost reasons. The critical requirement is logical ownership: each service controls its schema and writes, and other services use contracts. Direct cross-service table access creates hidden schema coupling and weakens independent deployment.

### Q8. What is a distributed monolith?

**Answer:** It is a set of separately deployed services that are still tightly coupled. Examples include services that must be released together, share mutable database tables, make long synchronous call chains or coordinate every change across teams. It pays the operational cost of distribution without gaining meaningful autonomy.

### Q9. How would you decide whether to extract a service from a monolith?

**Answer:** Identify a stable business capability and measure the pain being addressed: release coordination, scaling bottleneck, fault isolation or ownership conflicts. Verify that data invariants can move behind the new boundary, define contracts and estimate operational costs. Extract incrementally and measure the outcome. Do not split purely by code size or organizational trend.

### Q10. Are microservices always more scalable?

**Answer:** No. They can scale individual capabilities independently, but introduce network hops, duplicated work and shared dependency bottlenecks. A monolith can scale horizontally as a whole and may be more efficient for small or uniform workloads. Scalability depends on the workload, data model and bottlenecks, not the number of services.

### Q11. What role does an API Gateway play?

**Answer:** It provides a managed entry point for client-facing traffic and may handle routing, TLS termination, authentication integration, rate limiting and request policies. It should not become a home for all business logic or a central point through which every internal service call must pass. Internal service communication may use direct discovery or a service mesh depending on requirements.

### Q12. What is the difference between service autonomy and technology independence?

**Answer:** Service autonomy means a team can change and deploy its service while honoring published contracts. Technology independence means it can select a suitable runtime or storage technology. Technology diversity is optional; a system can be autonomous while using one standard stack across all services.

### Q13. What does eventual consistency mean in a microservices workflow?

**Answer:** A change in one service may be reflected in other services after asynchronous events are processed, rather than at the same instant. Consumers must tolerate temporary stale views and provide meaningful pending or processing states. Eventual consistency is acceptable only when the business workflow can tolerate the delay and reconciliation behavior is defined.

### Q14. How do you prevent a failure in one service from cascading?

**Answer:** Bound every network call with deadlines and timeouts, use bounded retries with backoff and jitter, isolate resources with bulkheads, apply circuit breakers and limit concurrency. Provide safe fallbacks or degrade optional features. Observe dependency health and avoid retrying non-idempotent operations blindly. Chapter 13 covers these patterns in depth.

### Q15. What is the first thing to design when decomposing a monolith?

**Answer:** Understand the business domain, invariants, workflows and data ownership. Identify cohesive capabilities and their boundaries before selecting transport, containers or databases. A poor boundary creates chatty communication and distributed transactions that no deployment platform can fix.

## 11. Practical exercises

### Exercise 1: Identify capabilities

For an e-commerce application, list at least six business capabilities. For each one, specify its responsibility, data it owns, commands it accepts and events it publishes.

**Validation:** A capability should have a cohesive business purpose and should not need routine writes to another capability's private data.

### Exercise 2: Draw a first microservices architecture

Draw an architecture for catalog, customer, order, inventory and payment. Include an API entry point, data stores and at least one asynchronous communication path.

**Validation:** Label service ownership, synchronous calls and events separately. Identify at least one possible failure point.

### Exercise 3: Find hidden coupling

Consider a system where Order, Payment and Shipping services all query and update the same orders database tables.

Tasks:
- Identify at least four forms of coupling.
- Propose clear data ownership boundaries.
- Define the contracts that replace direct table access.
- Explain how an existing report that joins all tables could be migrated.

### Exercise 4: Choose monolith or microservices

For each scenario, recommend a modular monolith or microservices and justify your decision:

1. A three-person team building a new product with an evolving domain.
2. A mature company with independent catalog and media teams and very different scaling needs.
3. A highly regulated payment workflow with strict consistency and a small team.
4. A platform with multiple business capabilities and independent release schedules.

**Validation:** Discuss organizational maturity, deployment autonomy, data consistency, operational overhead and measurable benefits.

### Exercise 5: Trace the order workflow

Describe what happens when an order is created and inventory reservation succeeds but payment authorization times out.

**Validation:** Identify what is known, what is uncertain, what state must be persisted and why a timeout does not prove that payment failed. Do not assume that retrying the payment request is always safe.

## 12. Key takeaways

- Microservices organize software around independently deployable business capabilities.
- Good service boundaries reflect domain responsibility, data ownership and team ownership.
- Explicit API and event contracts enable services to evolve independently.
- Network communication introduces partial failure, latency and distributed consistency concerns.
- Independent deployment and scaling are benefits only when dependencies and operations support them.
- A modular monolith is often a better starting point for an evolving product or small team.
- Microservices should be adopted to solve concrete organizational or technical problems, not because they are fashionable.

## Further reading

- [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html)
- [Martin Fowler — MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html)
- [Microsoft — Microservices Architecture](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/)
- [Microservices.io — Pattern Language](https://microservices.io/patterns/index.html)
- [Domain-Driven Design Reference](https://domainlanguage.com/ddd/reference/)

## Deep dive: what changes when an application is distributed?

A service boundary removes implicit in-process guarantees. A local function call usually returns or throws inside one process; a remote call can be lost after the server commits, arrive after the caller times out, be repeated by a retry, or fail in DNS, routing, TLS, proxying or the server. The caller may not know whether a side effect happened. Remote commands therefore need deadlines, stable idempotency keys and outcome lookup or reconciliation.

| Concern | Single deployable application | Independently deployed services |
|---|---|---|
| Invocation | In-process method | HTTP/RPC or message |
| Failure | Exception/process crash | Timeout, connection reset, partial result, duplicate delivery, partition |
| Consistency | Local ACID transaction can span modules | Local transactions plus workflow/compensation |
| Deployment | One artifact | Multiple artifacts and compatibility windows |
| Data | Shared tables possible | Exclusive write ownership and explicit contracts |
| Diagnosis | Stack trace and local logs | Correlated logs, metrics and traces |

### A request is a dependency graph

Suppose the gateway forwards an order request to Order. Order requires Inventory and Payment. Sequential calls add their latency; parallel calls contribute approximately the slowest branch latency. Every required dependency is another failure opportunity. For independent components, three required dependencies each at 99.9% availability yield approximately 99.7% availability for the chain. This simplified calculation excludes correlated failures and shared infrastructure, but explains why service uptime is not user-journey reliability.

### Define a service boundary with six answers

1. Capability: which business outcome does it own?
2. Invariants: what must hold for each valid state transition?
3. Authoritative data: which facts does it exclusively change?
4. Contract: which commands, queries and events can others use?
5. Operational ownership: who deploys, monitors, secures and restores it?
6. Independence reason: what measurable release, scale, security or fault-isolation benefit justifies the runtime?

### Example command and response

```json
{
  "customerId": "cust-84",
  "items": [{ "productId": "sku-17", "quantity": 2 }],
  "idempotencyKey": "checkout-2026-12-05-001"
}
```

The API may return a durable intermediate state:

```json
{
  "orderId": "ord-932",
  "status": "PENDING_CONFIRMATION",
  "statusUrl": "/orders/ord-932"
}
```

The status means Order accepted the command, but reservation/payment may still be in progress. The API defines how clients observe confirmation or rejection.

### Where microservices are a poor fit

A small team with one product and a rapidly changing domain may gain little from distribution. It acquires discovery, network security, deployment automation, tracing, contract tests, broker operations and on-call work. A modular monolith with enforced module boundaries may preserve extraction options with lower operational cost.

### Interview deep dive

**Q7. What is a distributed monolith?** A set of separate processes that still requires coordinated changes/releases. Shared table writes, synchronized upgrades and circular synchronous dependencies are common signs. It pays distributed-system costs without gaining autonomous ownership.

**Q8. What does independent deployability require?** Compatible contracts during version skew, automated verification, safe schema evolution and clear ownership. Use expand-and-contract: make consumers tolerant, introduce producer changes, observe adoption and remove old behavior only later.

**Q9. What should be extracted first?** A capability with stable semantics, a clear data owner, few consumers and a measurable reason to release or scale independently. Move business behavior and write ownership together, not merely a table or controller.
