# Chapter 04: Service Boundaries, Bounded Contexts and Database Ownership

## Learning objectives
- Explain the architectural terms and the problem each addresses.
- Identify service and domain boundaries from a realistic business workflow.
- Describe the impact on data, communication, delivery and operations.
- Recognize when a simpler design is preferable.

## 1. Core concepts

A service boundary defines which behavior, rules and data a service owns. A bounded context defines the model's semantic boundary; a service is one possible deployment boundary for that context. Database ownership means only the owning service changes its authoritative data.

Do not equate a deployment unit with a domain model. A good boundary groups behavior and rules that belong together while minimizing the number of reasons teams must coordinate. Names and boundaries should reflect the business language, not just technical layers.

## 2. How it works

Ownership includes schema evolution, invariants, access control, retention, migrations and publication of changes. Other services interact through APIs or events. A service may internally use multiple storage technologies, but each business fact needs a clear authoritative owner.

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

Order owns order lifecycle and totals after placement; Payment owns payment attempts and settlement status; Inventory owns stock and reservations. Order may store a snapshot of agreed line-item prices, but it must not update Payment or Inventory tables.

### Example design

A cross-context workflow uses commands/events. For a query spanning services, compose API responses or build a read projection. The projection is derived, has a freshness contract and can be rebuilt; it does not become an unowned second source of truth.

The example is intentionally small. A production design also needs access control, schema migration, error semantics, telemetry, test strategy and a named operational owner.

## 4. Decision framework

Use data ownership to enforce business invariants locally. Use stable IDs and explicit contracts. Document which service owns each field, who may read it, how changes propagate and how consumers handle delayed or duplicate updates.

| Signal | What to examine |
|---|---|
| Cohesion | Do the rules and data change together? |
| Coupling | How many synchronous calls and coordinated releases are required? |
| Consistency | Which invariants require one local transaction? |
| Ownership | Can one team own the capability and its on-call responsibility? |
| Scale | Does this capability have distinct workload or availability needs? |
| Evolution | Are the concepts and contracts stable enough to separate? |

## 5. Common mistakes and pitfalls

A shared database can appear simpler but permits accidental coupling, cross-domain joins and coordinated schema changes. Separate databases introduce eventual consistency and more operations. Logical ownership should precede physical database separation.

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

**Answer:** A service boundary defines which behavior, rules and data a service owns. A bounded context defines the model's semantic boundary; a service is one possible deployment boundary for that context. Database ownership means only the owning service changes its authoritative data. The purpose is to reduce change coupling while keeping related invariants together—not to maximize the number of services.

### Q2. How do you identify a good boundary?

**Answer:** Ownership includes schema evolution, invariants, access control, retention, migrations and publication of changes. Other services interact through APIs or events. A service may internally use multiple storage technologies, but each business fact needs a clear authoritative owner. Examine business language, workflows, invariants, data ownership, change coupling and team capability. Validate the proposed boundary against several real change scenarios.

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


## Deep dive: ownership is broader than "one database"

A service owns its data rules, write model, schema changes, retention, access controls, events derived from state and recovery procedures.

| Business fact | Authoritative owner | Consumers | Consumer-side copy |
|---|---|---|---|
| Stock/reservations | Inventory | Order, Catalog | Availability projection/cache |
| Payment authorization/capture | Payment | Order, Finance | Payment status snapshot |
| Order lifecycle | Order | Fulfillment, Customer | Order summary projection |
| Product title/category | Catalog | Search, Order | Search index; order-line snapshot |

A derived projection or snapshot is not automatically a violation. Search can copy product text and rebuild from Catalog events. Order can preserve the price accepted at checkout. Neither becomes the owner of the current catalog title or payment settlement.

### Why direct table access is a hidden contract

Analytics reads Order's `status` values `NEW`, `PAID`, `CANCELLED`. Order introduces `PAYMENT_PENDING`; Analytics may misclassify records even though no API changed. The database schema was the actual contract, but nobody versioned it.

```json
{
  "eventId": "evt-1038",
  "type": "OrderPaymentAuthorized",
  "orderId": "ord-932",
  "occurredAt": "2026-12-05T10:30:00Z"
}
```

### Cross-service query strategies

- **API composition:** fresh request-time reads, but adds fan-out latency and owner availability.
- **Materialized view:** event-driven local query model, but introduces lag/replay/reconciliation.
- **Analytics pipeline:** suitable when minutes of staleness are acceptable.

### Moving ownership safely

Keep the old owner authoritative until the new owner has verified data. Backfill, capture ongoing changes, compare business invariants, perform controlled read/write cutover and define rollback/forward recovery. Unmanaged dual writes are unsafe because neither store can atomically commit both.

### Interview deep dive

**Q7. Is a consumer-owned read replica a violation?** Not necessarily. A projection populated from supported APIs/events is consumer-owned derived state; source remains authoritative and the projection can be rebuilt. Direct reads of private tables are the coupling.

**Q8. Snapshot versus projection?** A snapshot preserves facts at a business moment (price/address at order placement). A projection is a derived query model updated as events arrive (current order summary).

**Q9. How query across services?** API composition for fresh bounded reads, materialized views for read scale/availability and analytics pipelines for reports. Make staleness explicit.

**Q10. Safe ownership migration?** Inventory readers/writers, introduce a seam, backfill, replicate ongoing changes, reconcile counts/invariants, switch reads, then switch the single authoritative writer. Keep rollback explicit.
