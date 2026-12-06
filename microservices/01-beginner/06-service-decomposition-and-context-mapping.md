# 06. Service Decomposition and Context Mapping

## Learning objectives
- Identify candidate service boundaries from business capabilities and workflows.
- Compare decomposition strategies and failure modes.
- Use domain events, data ownership and change patterns to validate boundaries.
- Understand context mapping and dependency direction.
- Plan incremental extraction from a monolith.

## 1. Decomposition is a business design problem

Decomposition decides which capabilities belong together and where independent ownership is valuable. A poor boundary creates chatty communication, shared data and distributed transactions. A good boundary contains cohesive behavior and minimizes unnecessary coordination.

Start with business workflows and invariants, not database tables or technical layers.

## 2. Decompose by business capability

A business capability describes what the organization does, such as pricing, order management, inventory planning or fulfillment.

~~~mermaid
flowchart TD
  Commerce[Commerce Domain]
  Commerce --> Sales[Sales]
  Commerce --> Catalog[Catalog Management]
  Commerce --> Inventory[Inventory Management]
  Commerce --> Payments[Payment Processing]
  Commerce --> Fulfillment[Fulfillment]
~~~

A candidate service should own the business rules and authoritative writes for its capability. A Controller Service or Database Service usually separates technical layers rather than business responsibilities.

## 3. Decompose by subdomain and bounded context

Strategic DDD helps identify model boundaries. A context may become a service, remain a module or be split further when scale or ownership requires it.

Validate a candidate boundary with consistent language and model, cohesive business rules and invariants, clear authoritative data, manageable consumers, independent change cadence and a team capable of owning it.

Do not assume one bounded context must always equal one deployable service.

## 4. Analyze workflows and invariants

Map a business workflow and ask where a rule must be enforced atomically.

Example checkout:
1. Cart submitted.
2. Price and promotions evaluated.
3. Inventory reserved.
4. Payment authorized.
5. Order confirmed.
6. Fulfillment requested.

Inventory reservation belongs with Inventory. Payment authorization state belongs with Payment. Order lifecycle belongs with Order. The workflow coordinating them must handle partial completion, retries and compensation.

If every step must share one immediate ACID transaction, splitting those responsibilities may be a poor first move—or the business requirement may need to be reframed.

## 5. Evaluate coupling and cohesion

Ask how often capabilities change together, how many consumers need the same data, which rules must be consistent at the same instant, whether a capability has a distinct scaling/security profile, whether teams can deploy independently and how many synchronous hops a boundary adds.

Frequent chatty calls may indicate that a boundary cuts through one cohesive workflow.

## 6. Context mapping

Context maps make relationships between bounded contexts explicit.

| Pattern | Relationship | Typical use |
|---|---|---|
| Customer-Supplier | Downstream depends on upstream | Provider publishes a supported contract |
| Anti-Corruption Layer | Translate external model | Protect internal model from legacy semantics |
| Open Host Service | Stable integration interface | Multiple consumers |
| Published Language | Shared interchange format | Events or schemas with agreed semantics |
| Partnership | Teams coordinate closely | Interdependent contexts |
| Shared Kernel | Small shared model | Limited coordinated model sharing |
| Conformist | Downstream adopts upstream model | No practical influence over provider |
| Separate Ways | No integration | Integration cost exceeds value |

~~~mermaid
flowchart LR
  Legacy[Legacy Billing] --> ACL[Anti-Corruption Layer]
  ACL --> Finance[Finance Context]
  Order[Order Context] -->|Published event| Analytics[Analytics Context]
  Catalog[Catalog Context] -->|Open API| Checkout[Checkout Context]
~~~

## 7. Decomposition workflow

~~~mermaid
flowchart TD
  A[Map business capabilities] --> B[Discover language and workflows]
  B --> C[Identify invariants and data ownership]
  C --> D[Propose bounded contexts]
  D --> E[Map dependencies and change frequency]
  E --> F[Estimate team and operational ownership]
  F --> G{Autonomy benefit exceeds cost?}
  G -- No --> H[Keep as module]
  G -- Yes --> I[Define service contracts]
  I --> J[Extract incrementally]
~~~

1. List business capabilities and subdomains.
2. Map workflows using commands, events and policies.
3. Identify invariants and the data that enforce them.
4. Draw bounded contexts and define their language.
5. Record dependencies and integration styles.
6. Compare change frequency and team ownership.
7. Estimate runtime, security, testing and on-call costs.
8. Select boundaries and document rejected alternatives.
9. Extract incrementally and validate with production measurements.

## 8. Example: split Order and Inventory

Suppose Order directly updates Inventory's stock count. This violates Inventory ownership.

A safer design:
- Inventory owns stock and reservation invariants.
- Order sends a ReserveItems command with a unique request identifier.
- Inventory returns a reservation result or emits an event.
- Order records workflow state.
- Compensation releases a reservation if payment later fails.
- Duplicate commands are handled idempotently.

The boundary clarifies ownership but introduces asynchronous failure and consistency concerns.

## 9. Common mistakes
- Decomposing by table or CRUD resource alone.
- Creating one service for every noun or bounded context.
- Ignoring data invariants and cross-service transaction frequency.
- Splitting a high-cohesion workflow into chatty services.
- Creating circular synchronous dependencies.
- Designing boundaries solely around reporting queries.
- Ignoring team ownership and operational cost.
- Treating event storming as an automatic service generator.

## 10. Interview questions and answers

**Q1. What are common service decomposition strategies?**  
By business capability, subdomain/bounded context, workflow ownership or operational characteristics such as scaling and isolation. Business/domain boundaries are usually the starting point.

**Q2. How do you know a boundary is wrong?**  
Frequent coordinated changes, shared writes, excessive synchronous calls, circular dependencies and invariants spanning the boundary are warning signs.

**Q3. Should each bounded context be a microservice?**  
Not necessarily. A context is a model boundary. It may be a module or one/multiple services depending on autonomy, scale and operational requirements.

**Q4. How do you handle a workflow across services?**  
Use explicit commands/events and a durable workflow such as a Saga when appropriate. Define intermediate states, idempotency, compensation and reconciliation.

**Q5. What is an anti-corruption layer?**  
A translation component that isolates a domain from an external or legacy model, mapping concepts and semantics at the integration boundary.

**Q6. What is the safest way to decompose a monolith?**  
Start with a clear capability, move its rules and authoritative writes behind a module boundary, define contracts, test compatibility, then extract the runtime when justified.

## 11. Practical exercises
1. Decompose a travel booking platform into candidate capabilities and identify authoritative data.
2. Draw a context map for Booking, Inventory, Payment and Customer Support.
3. Analyze checkout invariants that must be local versus eventually consistent.
4. Identify a boundary that creates too many synchronous calls and propose an alternative.
5. Write an extraction plan for moving Inventory out of a modular monolith.

**Validation:** Include a context map, ownership table, API/event boundaries, failure cases and reasons for keeping modules together.

## Key takeaways
- Decompose around cohesive business capabilities and invariants.
- Bounded contexts and services are related but distinct.
- Context maps expose dependencies and translation needs.
- Validate boundaries using change patterns, data ownership and team autonomy.
- Incremental extraction is safer than a large rewrite.

## Further reading
- [Microservices.io — Decompose by business capability](https://microservices.io/patterns/decomposition/decompose-by-business-capability.html)
- [Martin Fowler — Bounded Context](https://martinfowler.com/bliki/BoundedContext.html)
- [Domain-Driven Design Reference](https://domainlanguage.com/ddd/reference/)
