# Chapter 03: Microservice Decomposition and Domain-Driven Design Fundamentals

## Learning objectives
- Explain the architectural terms and the problem each addresses.
- Identify service and domain boundaries from a realistic business workflow.
- Describe the impact on data, communication, delivery and operations.
- Recognize when a simpler design is preferable.

## 1. Core concepts

Decomposition is the process of identifying cohesive business capabilities that can evolve with limited coordination. Domain-Driven Design (DDD) provides language and modeling tools—domains, subdomains, ubiquitous language and bounded contexts—to reason about those boundaries.

Do not equate a deployment unit with a domain model. A good boundary groups behavior and rules that belong together while minimizing the number of reasons teams must coordinate. Names and boundaries should reflect the business language, not just technical layers.

## 2. How it works

A domain is the business problem space. Subdomains may be core, supporting or generic. A bounded context is an explicit boundary within which a model and language have consistent meaning. Context maps describe relationships between contexts, such as customer/supplier, conformist or anti-corruption layer.

### Boundary discovery workflow

```mermaid
flowchart TD
 A[Understand business goals] --> B[Map workflows and domain language]
 B --> C[Identify invariants and change coupling]
 C --> D[Assign behavior and data ownership]
 D --> E[Define contracts and dependencies]
 E --> F[Validate against real change scenarios]
 F -->|unclear| B
 F -->|cohesive| G[Document and implement boundary]
```

## 3. Practical example

In commerce, Product Catalog, Pricing, Inventory, Ordering and Fulfillment have different rules and vocabularies. “Available” may mean sellable stock in Inventory but a display estimate in Search. Keep those meanings inside their contexts and define explicit translation at boundaries.

### Example design

Event storming can reveal commands, domain events, policies, aggregates and external systems. Map business workflows, identify invariants and data ownership, then group behaviors that change together. A service boundary should align with a cohesive capability, not a table or CRUD noun.

The example is intentionally small. A production design also needs access control, schema migration, error semantics, telemetry, test strategy and a named operational owner.

## 4. Decision framework

A decomposition candidate should own a meaningful business capability, have a clear data authority, expose a small stable contract and have a team capable of operating it. Consider transaction boundaries, change coupling, runtime coupling and security boundaries together.

| Signal | What to examine |
|---|---|
| Cohesion | Do the rules and data change together? |
| Coupling | How many synchronous calls and coordinated releases are required? |
| Consistency | Which invariants require one local transaction? |
| Ownership | Can one team own the capability and its on-call responsibility? |
| Scale | Does this capability have distinct workload or availability needs? |
| Evolution | Are the concepts and contracts stable enough to separate? |

## 5. Common mistakes and pitfalls

Too-small services create chatty calls and cross-service transactions. Too-large services preserve hidden coupling. Organizational charts alone are insufficient. DDD is not a requirement to create one service per aggregate or bounded context.

Other warning signs include boundaries drawn around database tables, sharing internal models across services, exposing implementation details in APIs, and splitting before the domain language is understood. If every business change requires updates to many services, revisit the decomposition.

## 6. Best practices
- Model business workflows before drawing service boxes.
- Make ownership of behavior, data and operations explicit.
- Keep contracts small and express business meaning, not persistence structure.
- Prefer a modular monolith when distribution does not deliver a clear benefit.
- Reassess boundaries using real change, incident and dependency evidence.
- Record assumptions and revisit them as the domain evolves.

## 7. Interview questions and answers

### Q1. What is the main idea?

**Answer:** Decomposition is the process of identifying cohesive business capabilities that can evolve with limited coordination. Domain-Driven Design (DDD) provides language and modeling tools—domains, subdomains, ubiquitous language and bounded contexts—to reason about those boundaries. The purpose is to reduce change coupling while keeping related invariants together—not to maximize the number of services.

### Q2. How do you identify a good boundary?

**Answer:** A domain is the business problem space. Subdomains may be core, supporting or generic. A bounded context is an explicit boundary within which a model and language have consistent meaning. Context maps describe relationships between contexts, such as customer/supplier, conformist or anti-corruption layer. Examine business language, workflows, invariants, data ownership, change coupling and team capability. Validate the proposed boundary against several real change scenarios.

### Q3. Why not create one service per database table?

**Answer:** Tables are storage structures, not necessarily cohesive business capabilities. A single workflow may span several tables, while one table may contain data used by distinct contexts. Table-based splitting creates chatty interfaces and distributed transactions.

### Q4. What is the role of data ownership?

**Answer:** The owner enforces invariants and controls schema evolution. Other services consume supported APIs/events rather than writing its tables. This prevents hidden coupling and establishes an authoritative source for each business fact.

### Q5. When would you keep a monolith?

**Answer:** When the team is small, domain boundaries are uncertain, deployment independence is not valuable or distributed operations would outweigh the benefit. A modular monolith can enforce boundaries without network overhead.

### Q6. What signals indicate a poor boundary?

**Answer:** Frequent coordinated releases, circular dependencies, synchronous call chains for basic operations, duplicated ownership of the same invariant and teams unable to deploy or operate independently.

### Q7. How do you handle cross-boundary data needs?

**Answer:** Use an API for a bounded live query, or events and a materialized read model when latency, scale or availability favors local reads. Document freshness and reconciliation behavior.

### Q8. Is a bounded context always a microservice?

**Answer:** No. A bounded context is a modeling boundary. It may be implemented as a module, a group of services or a service, depending on deployment, scaling and team constraints.

### Q9. How should a boundary evolve?

**Answer:** Use evidence from change coupling, incidents, scaling and ownership. Refactor inside a modular monolith or extract incrementally behind a stable contract. Avoid big-bang decomposition.

### Q10. How do you explain the trade-off to a team?

**Answer:** Compare expected autonomy, isolation and scale benefits with added network failure, consistency, deployment and on-call cost. Make the decision conditional on measurable requirements.

## 8. Practical exercises

1. Choose a familiar domain (commerce, banking or booking) and list its core workflows and business invariants.
2. Draw a context map and identify at least four candidate capabilities. Explain why each belongs together.
3. Create a service ownership table: capability, authoritative data, invariants, consumers, API/events and owning team.
4. Trace one workflow across proposed boundaries. Mark synchronous calls, events, failure points and consistency expectations.
5. Compare a modular monolith and microservices design for the same requirements. Record the assumptions that would justify extraction.

**Completion criteria:** each proposed boundary has a business purpose, an owner, a data authority, an explicit contract and a rationale for its deployment shape.

## 9. Key takeaways
- Boundaries should follow cohesive business capabilities and invariants.
- Bounded contexts are semantic boundaries, not automatic deployment instructions.
- Data ownership is essential to independent evolution.
- Microservices are a trade-off, not a default upgrade from a monolith.

## References
- https://martinfowler.com/articles/microservices.html
- https://domainlanguage.com/ddd/reference/
- https://microservices.io/patterns/index.html


## Deep dive: use DDD to discover boundaries

DDD is useful because software models encode assumptions about the business. If teams use the same word with different meanings, a shared model can hide conflicts.

- **Domain:** overall problem space, such as online retail.
- **Subdomain:** coherent capability area, such as pricing, fulfillment or identity.
- **Ubiquitous language:** terms used consistently by experts and developers within a model.
- **Bounded context:** boundary inside which a model and language are valid.
- **Context map:** relationships and integration patterns between contexts.

A bounded context is not an instruction to create one deployment per context. It can be a module, several services or a service plus workers.

### Example: "Customer" has different meanings

Identity cares about credentials and authentication factors; CRM cares about communication consent and support history; Orders cares about buyer identity and shipping details attached to a placed order. Editing a CRM profile should not silently rewrite an already placed order's address snapshot.

### Decompose from workflows, not database nouns

1. List commands: PlaceOrder, ReserveStock, CapturePayment.
2. Identify facts: OrderPlaced, StockReserved, PaymentCaptured.
3. Identify policies reacting to facts.
4. Find invariants that must be consistent in one transaction.
5. Group rules/data that change together.
6. Identify external systems and translation needs.
7. Validate boundaries against real changes and team ownership.

```mermaid
flowchart LR
 C[Place Order command] --> O[Order aggregate]
 O --> E[OrderPlaced event]
 E --> P[Reserve Inventory policy]
 P --> I[Inventory aggregate]
 I --> R[StockReserved event]
 R --> F[Start Fulfillment policy]
```

This is a domain exploration tool; it does not mean every event must use a broker.

### Context relationships

A customer/supplier relationship lets consumer requirements influence an upstream contract. A conformist accepts an upstream model. An anti-corruption layer translates external concepts so legacy/vendor vocabulary does not spread into the local domain.

### Interview deep dive

**Q7. Is a bounded context a microservice?** No. It defines model/language validity; a microservice defines an independently deployable runtime. They may align, but one-to-one mapping can over-split the system.

**Q8. Entity versus value object?** An entity has identity through changes (Order 932). A value object is defined by attributes and is commonly immutable (Money(1200, INR), an Address snapshot). Equality is by identity for entities and by value for value objects.

**Q9. Why use an anti-corruption layer?** It translates an upstream/legacy model at a boundary so foreign concepts do not spread through the local domain.

**Q10. How do you detect over-decomposition?** A feature crosses many services, requires multiple synchronous calls, shares invariants across boundaries and needs coordinated releases. Recombine capabilities or introduce a more cohesive workflow boundary.
