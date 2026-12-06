# 04. Domain-Driven Design: Strategic Design

## Learning objectives
- Explain domain, subdomains and ubiquitous language.
- Distinguish core, supporting and generic subdomains.
- Understand bounded contexts and context boundaries.
- Read and design context maps.
- Use strategic DDD to inform service decomposition without equating every context to a service.

## 1. Why domain understanding comes first

A microservice boundary is a business design decision. Splitting only by technical layers or database tables can create services that constantly coordinate.

Domain-Driven Design (DDD) models complex software around the business domain. Strategic DDD helps teams understand the problem space and define boundaries before selecting implementation technologies.

A **domain** is the area of business knowledge and activity the software supports. In e-commerce, it may include product discovery, pricing, ordering, payment, inventory and fulfillment.

## 2. Subdomains

A large domain can be divided into subdomains: distinct areas of business capability.

| Type | Meaning | Example |
|---|---|---|
| Core | Differentiates the business | Personalized pricing algorithm |
| Supporting | Necessary but not differentiating | Supplier onboarding |
| Generic | Common capability available as a standard solution | Email delivery |

Classification is relative to the business. Identity may be generic for one company and core for a security vendor.

Invest domain expertise in core subdomains, keep supporting subdomains appropriately simple, and consider standard solutions for generic capabilities when safer and cheaper than building.

A subdomain is a problem-space concept; a service is an implementation and deployment boundary. Do not create a service automatically for every subdomain.

## 3. Ubiquitous language

A ubiquitous language is a shared vocabulary used by domain experts and developers within a model boundary.

The word **available** may mean different things:
- Catalog: a product is listed and can be offered.
- Inventory: a quantity is physically or logically available for reservation.
- Checkout: the item can be accepted into the current purchase under pricing and policy rules.

One overloaded field called available may encode conflicting meanings. Name concepts precisely and document them in their context.

A domain workshop asks which business events occur, which commands cause them, which policies or invariants govern them, which terms are ambiguous, and which team owns each fact.

## 4. Bounded contexts

A **bounded context** is an explicit boundary within which a domain model and its language are consistent.

~~~mermaid
flowchart LR
  subgraph Sales[Sales Context]
    Cart[Cart]
    SalesOrder[Sales Order]
    Offer[Offer]
  end
  subgraph Inventory[Inventory Context]
    Stock[Stock Item]
    Reservation[Reservation]
    Warehouse[Warehouse]
  end
  subgraph Finance[Finance Context]
    Invoice[Invoice]
    Ledger[Ledger Entry]
    Refund[Refund]
  end
  Sales -->|Reservation request| Inventory
  Sales -->|Settlement facts| Finance
~~~

The same real-world concept may have different representations in different contexts. A Sales Order is not necessarily the same model as a Finance Invoice or Warehouse Fulfillment Order.

A bounded context is not the same as a microservice:
- A context defines a model boundary.
- A service is a deployment and operational unit.
- A context may be implemented by one service, several services or modules inside a monolith.
- Deployment boundaries should also consider autonomy, scale, security and operational cost.

## 5. Context mapping

A context map describes relationships between bounded contexts and their integration arrangements.

| Pattern | Meaning | Typical use |
|---|---|---|
| Partnership | Teams coordinate changes | Interdependent contexts |
| Shared Kernel | Small shared model | Limited coordinated model sharing |
| Customer-Supplier | Downstream depends on upstream | Provider plans for consumer needs |
| Conformist | Downstream adopts upstream model | No practical influence over provider |
| Anti-Corruption Layer | Translate external model | Protect internal model from legacy semantics |
| Open Host Service | Stable published interface | Multiple consumers |
| Published Language | Agreed interchange model | Event or API contracts |
| Separate Ways | No integration | Integration cost exceeds value |

~~~mermaid
flowchart LR
  Legacy[Legacy ERP Context] --> ACL[Anti-Corruption Layer]
  ACL --> Order[Order Context]
  Order -->|Published event| Analytics[Analytics Context]
  Catalog[Catalog Context] -->|Open API| Checkout[Checkout Context]
~~~

An anti-corruption layer translates an external model into internal concepts. For example, a legacy ERP may send status code 7 to mean shipment ready; Fulfillment may use READY_FOR_DISPATCH. Translate at the boundary rather than spreading ERP-specific codes throughout business logic.

## 6. Discovering boundaries with event storming

Event storming is a collaborative technique for exploring business processes using domain events, commands, policies and actors.

~~~mermaid
flowchart LR
  A[Cart Submitted] --> B[Order Accepted]
  B --> C[Inventory Reserved]
  C --> D[Payment Authorized]
  D --> E[Order Confirmed]
  C -->|Reservation rejected| F[Order Rejected]
  D -->|Payment declined| G[Reservation Released]
~~~

A workshop should uncover domain events expressed in past tense, commands and actors that trigger them, policies that react, aggregates or consistency rules protecting invariants, external systems and human decisions, and points where terminology or ownership changes.

Event storming is a discovery aid, not an algorithm that turns every event into a service.

## 7. From strategic model to service candidates

1. Map business capabilities and subdomains.
2. Identify domain experts and vocabulary.
3. Discover workflows, events and invariants.
4. Draw bounded contexts.
5. Map dependencies and integration relationships.
6. Identify data ownership and change patterns.
7. Evaluate team ownership and deployment autonomy.
8. Decide whether each context should be a module, service or combination.

A useful boundary signal is that a team can change its model without forcing unrelated contexts to change simultaneously.

## 8. Common mistakes
- Treating every noun as a service.
- Treating every bounded context as exactly one microservice.
- Building one universal customer, product or order model for every context.
- Ignoring language differences between business areas.
- Letting shared kernels grow into shared-model coupling.
- Designing boundaries solely from the current organization chart.
- Confusing event storming outputs with final architecture decisions.

## 9. Interview questions and answers

**Q1. What is DDD?**  
An approach to solving complex software problems by modeling the business domain collaboratively with domain experts. Strategic design defines boundaries and relationships; tactical design expresses the model in code.

**Q2. What is a subdomain?**  
A distinct area of business capability within a larger domain. It may be core, supporting or generic depending on strategic importance.

**Q3. What is a bounded context?**  
A boundary within which a domain model and its language are consistent. Different contexts may model the same real-world concept differently.

**Q4. Is a bounded context the same as a microservice?**  
No. A bounded context is a model boundary; a microservice is a deployment boundary. They often align, but a context may span multiple services or live inside a monolith.

**Q5. What is an anti-corruption layer?**  
A translation boundary that protects an internal domain model from an external or legacy model.

**Q6. When would you use a shared kernel?**  
When two contexts intentionally share a small stable model and can coordinate changes. It should remain small because shared changes create coupling.

**Q7. How does event storming help decomposition?**  
It reveals workflows, events, policies, actors, invariants and points where language or ownership changes. Those observations inform candidate boundaries; they do not mechanically determine services.

## 10. Practical exercises
1. Classify Catalog Search, Pricing, Tax Calculation, Fulfillment, Email Delivery and Fraud Detection as core/supporting/generic. State assumptions.
2. Define Product in Catalog, Inventory and Sales contexts.
3. Draw a context map for Checkout, Inventory, Payment and Finance.
4. Design an ACL translating a legacy shipment status into a modern Fulfillment model.
5. Run a paper event-storming exercise for subscription cancellation.

**Validation:** Separate problem-space subdomains, model boundaries, integration contracts and deployment decisions.

## Key takeaways
- Strategic DDD starts with business language and capabilities.
- Subdomains help prioritize investment; bounded contexts protect model consistency.
- Context maps make dependencies and integration styles explicit.
- Bounded contexts inform service boundaries but are not identical to deployable services.
- Event storming helps discover workflows, policies and ownership boundaries.

## Further reading
- [Domain-Driven Design Reference](https://domainlanguage.com/ddd/reference/)
- [Martin Fowler — Bounded Context](https://martinfowler.com/bliki/BoundedContext.html)
- [EventStorming](https://www.eventstorming.com/)
- [Microsoft — DDD-oriented microservice](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice)
