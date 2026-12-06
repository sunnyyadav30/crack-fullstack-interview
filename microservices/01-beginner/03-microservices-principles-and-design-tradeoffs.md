# 03. Microservices Principles and Design Trade-offs

## Learning objectives
- Explain cohesion, coupling, autonomy and independent deployability.
- Distinguish business boundaries from technical decomposition.
- Understand operational prerequisites for service independence.
- Evaluate latency, consistency, resilience and team ownership trade-offs.
- Identify signs of a distributed monolith.

## 1. Design principles

Microservices are useful when services evolve independently around meaningful business capabilities. These principles reinforce one another; optimizing one while ignoring the others creates fragile systems.

### High cohesion
A service should contain behavior and data that change together for a common business reason. Order validation, order state transitions and order history generally belong together when they enforce the same order invariants.

### Loose coupling
Services should depend on stable contracts rather than internal schemas, classes or deployment details. Coupling is not eliminated; it moves into API, event, data, operational and organizational contracts.

### Autonomy
A service should own its implementation, data changes, deployment and operational lifecycle. Consumers still constrain change through compatibility obligations.

### Independent deployability
A service can be released while compatible versions of consumers and providers coexist. This requires tolerant readers, additive changes, version policies, automated contract tests and safe migrations.

### Shared standards, local decisions
Teams need freedom to make local choices, while organizations need minimum standards for identity, telemetry, API contracts, deployment safety and incident response. Uncoordinated diversity creates complexity; centralized approval for every decision destroys autonomy.

## 2. Coupling has several forms

| Coupling type | Example | Better boundary |
|---|---|---|
| Code | Importing another service's internal library | Published API/client contract |
| Data | Multiple services write the same table | One authoritative writer |
| Temporal | Services must deploy together | Backward-compatible contracts |
| Runtime | Long synchronous dependency chain | Async workflow or safe fallback |
| Semantic | Consumer infers meaning from field names | Explicit domain contract |
| Organizational | Every change needs multiple teams | Clear ownership and decision rights |

A system can have low code coupling but high temporal coupling. Measure autonomy by whether teams can make and deploy changes safely, not merely by counting repositories.

## 3. Autonomy is not absence of dependencies

An Order service may depend on Inventory and Payment. The goal is to make those dependencies explicit and bounded.

~~~mermaid
flowchart TD
  Checkout[Checkout Workflow] --> Order[Order Capability]
  Order --> Inventory[Inventory Capability]
  Order --> Payment[Payment Capability]
  Order --> Customer[Customer Capability]
  Analytics[Analytics] -. consumes events .-> Order
  Analytics -. consumes events .-> Payment
~~~

Circular dependencies make change coordination difficult. If A requires B and B synchronously requires A to complete normal operations, revisit ownership and workflow design.

## 4. Distributed-systems cost model

Every service boundary can add network latency, serialization, workload authentication, timeouts, retries, uncertain outcomes, contract compatibility, distributed tracing, data duplication, consistency management, deployment, secrets, configuration and on-call ownership.

A boundary should buy something valuable: release autonomy, independent scaling, fault isolation, regulatory separation or clear team ownership.

### Request amplification

If one incoming request triggers four downstream calls, and each downstream call triggers three more, the system can create substantial fan-out. Retries multiply this further. Track downstream requests per user operation and bound fan-out and concurrency.

### Synchronous coupling

~~~mermaid
sequenceDiagram
  participant C as Client
  participant O as Order
  participant I as Inventory
  participant P as Payment
  participant S as Shipping
  C->>O: Place order
  O->>I: Reserve
  I-->>O: Reserved
  O->>P: Authorize
  P-->>O: Authorized
  O->>S: Create shipment
  S-->>O: Created
  O-->>C: Confirmed
~~~

The client waits for all required dependencies. This can be appropriate when immediate confirmation is essential, but each dependency contributes latency and availability risk. An asynchronous process may instead return a durable pending state and complete later.

## 5. Design contracts around business intent

A contract should express business meaning, not implementation detail.

Example command:

    {
      "orderId": "ord-1042",
      "items": [{ "sku": "sku-17", "quantity": 2 }],
      "idempotencyKey": "checkout-ord-1042"
    }

Example event:

    {
      "id": "evt-781",
      "type": "com.example.order.confirmed.v1",
      "subject": "orders/ord-1042",
      "data": { "orderId": "ord-1042", "customerId": "cust-84" }
    }

A command asks for an action; an event states that something happened. Consumers should not treat an event as permission to mutate the producer's database.

## 6. Ownership and team design

A service team should own business rules, data invariants, API/event contracts, build and release pipeline, security posture, dashboards, alerts, on-call, recovery, capacity and cost.

A platform team can provide paved roads and shared infrastructure, but should not become the hidden owner of every service's business behavior. A service without an operational owner is not autonomous in practice.

## 7. Common anti-patterns
- **Nano-services:** tiny services create more network and operational overhead than autonomy.
- **Shared database writes:** services bypass contracts and become schema-coupled.
- **Synchronous call maze:** normal requests require many services to be healthy simultaneously.
- **Distributed monolith:** independent processes still require coordinated releases.
- **Central business-logic gateway:** gateway becomes a bottleneck and hides service ownership.
- **Technology sprawl:** every service uses a different stack without a business reason.
- **No product ownership:** teams own code but not production outcomes.

## 8. Practical design checklist
1. What business capability does it own?
2. Which invariants and data does it authoritatively control?
3. Which contracts do consumers need?
4. What changes can its team deploy independently?
5. What happens when each dependency is slow or unavailable?
6. How are events retried, deduplicated and reconciled?
7. Who operates it and pays for its infrastructure?
8. What measurable benefit justifies this boundary?

## 9. Interview questions and answers

**Q1. What is high cohesion?**  
Related business behavior and data that change for the same reason are kept together. This reduces cross-service coordination.

**Q2. Does microservices eliminate coupling?**  
No. It changes coupling from in-process code to contracts, data, runtime dependencies, deployment and teams. The objective is explicit, manageable coupling.

**Q3. What does independent deployability require?**  
Compatibility across version skew, safe migrations, automated contract tests, observability and clear release ownership.

**Q4. Why are shared databases problematic?**  
Direct access to another service's tables creates hidden schema dependencies and bypasses business invariants. Shared physical infrastructure can be acceptable when logical ownership and permissions are enforced.

**Q5. What is a distributed monolith?**  
Multiple deployable processes that still need coordinated changes or depend on tightly coupled synchronous workflows and shared data.

**Q6. How do you decide whether a service is too small?**  
Evaluate whether it owns a coherent capability and whether autonomy exceeds network, deployment, security and operational cost. Service size should not be determined by lines of code.

## 10. Practical exercises
1. Given a checkout flow with eight downstream calls, identify which must be synchronous and which can be asynchronous.
2. For three services updating customer status, choose one authoritative owner.
3. Identify code, data, temporal and runtime coupling in a distributed monolith.
4. Write an ownership checklist for Inventory.
5. Design an event contract that does not expose database structure.

**Validation:** Explain how your proposal improves autonomy and what new trade-offs it introduces.

## Key takeaways
- Cohesion, explicit contracts and data ownership underpin useful service boundaries.
- Autonomy includes deployment and operational responsibility.
- Network boundaries create latency, failure and consistency costs.
- Shared standards and local ownership must be balanced.
- Measure architecture by outcomes, not service count.

## Further reading
- [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html)
- [Microservices.io — Decompose by business capability](https://microservices.io/patterns/decomposition/decompose-by-business-capability.html)
- [Team Topologies](https://teamtopologies.com/)
