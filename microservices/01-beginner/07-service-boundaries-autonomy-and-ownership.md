# 07. Service Boundaries, Autonomy and Ownership

## Learning objectives
- Define a service boundary in terms of behavior, data and operations.
- Distinguish logical ownership from physical infrastructure separation.
- Design contracts that protect service internals.
- Recognize shared-database and distributed-monolith failure modes.
- Establish team and operational ownership.

## 1. What is a service boundary?

A service boundary defines what a service is responsible for and what other components may ask it to do. It includes business capability and invariants, authoritative data and write permissions, published APIs/events and compatibility promises, security identity, and deployment, observability and recovery ownership.

A boundary is meaningful when internal implementation can change without forcing unrelated consumers to change.

## 2. Data ownership

The service that owns a business fact is the authoritative writer for that fact.

| Fact | Authoritative owner | Consumers |
|---|---|---|
| Order lifecycle | Order | Customer UI, Fulfillment, Analytics |
| Payment authorization | Payment | Order, Finance, Support |
| Available stock | Inventory | Catalog, Checkout, Order |
| Product description | Catalog | Search, Checkout, Customer UI |

Consumers may maintain local read models or projections, but should not directly mutate the owner's records.

### Logical versus physical separation

Database-per-service does not always require a separate physical server. A cluster may host multiple databases or schemas. Logical ownership still requires separate credentials and least-privilege grants, one service owning writes, no cross-service writes, controlled read interfaces or projections, and clear migration ownership.

Physical separation may be justified by security, performance, regulatory or failure-isolation requirements.

## 3. Contracts are the boundary surface

An API or event contract should define semantics, not expose storage internals.

Good contract properties:
- Stable business identifiers.
- Explicit required and optional fields.
- Clear error and retry semantics.
- Authentication and authorization requirements.
- Compatibility and deprecation policy.
- Correlation and idempotency information where appropriate.

Avoid leaking ORM entities, table names, internal enum values or framework-specific classes into public contracts.

## 4. Team ownership and you-build-it-you-run-it

A service team should be accountable for design, implementation, build and release pipeline, security patches, capacity and cost, dashboards and alerts, runbooks, incident response, restoration, and API/event lifecycle.

A platform team can provide paved roads and shared infrastructure, but should not become the hidden owner of every service's business behavior. A service without an operational owner is not autonomous in practice.

## 5. Dependency direction

A service should not need to know the internal model of its consumers. Avoid cycles where two services synchronously require one another to complete normal operations.

~~~mermaid
flowchart LR
  Checkout[Checkout] --> Order[Order]
  Order --> Inventory[Inventory]
  Order --> Payment[Payment]
  Order -->|Order events| Analytics[Analytics]
  Payment -->|Payment events| Analytics
~~~

Events can reduce runtime dependency, but they do not eliminate semantic coupling. Consumers still depend on event meaning and compatibility.

## 6. Shared database anti-pattern

~~~mermaid
flowchart TD
  Order[Order Service] --> Shared[(Shared Mutable Tables)]
  Payment[Payment Service] --> Shared
  Shipping[Shipping Service] --> Shared
~~~

This design allows one service's schema or write behavior to break another without changing a published contract.

A safer model:

~~~mermaid
flowchart TD
  Order[Order Service] --> ODB[(Order Data)]
  Payment[Payment Service] --> PDB[(Payment Data)]
  Shipping[Shipping Service] --> SDB[(Shipping Data)]
  Order -->|API / event| Payment
  Order -->|API / event| Shipping
~~~

A shared reporting requirement should use a read model, warehouse, CDC pipeline or API composition—not unrestricted access to operational tables.

## 7. Boundary validation checklist

For each proposed service, ask:
1. Does it own a cohesive business capability?
2. Which invariants does it enforce?
3. Which data is it authoritative for?
4. Are writes restricted to the owner?
5. Are contracts explicit and versioned?
6. Can consumers tolerate compatible provider changes?
7. Can the service be deployed and rolled back independently?
8. Who owns security, on-call and recovery?
9. What happens when dependencies fail?
10. Is the autonomy benefit worth the added runtime?

## 8. Common mistakes
- Equating a separate repository with a good service boundary.
- Sharing write access to operational tables.
- Giving every service broad database credentials.
- Letting the API Gateway become owner of business rules.
- Having no named team for production support.
- Treating event consumers as if they can never break.
- Creating circular synchronous dependencies.
- Using a shared library to distribute domain logic across services.

## 9. Interview questions and answers

**Q1. What does a service own?**  
Its business behavior, invariants, authoritative data, contracts and operational lifecycle.

**Q2. Does database-per-service require separate database servers?**  
No. Logical ownership can be enforced with schemas, credentials and write permissions. Physical isolation is a separate infrastructure decision.

**Q3. How should another service access owned data?**  
Through an API, published event or approved replicated read model. Direct writes to another service's tables should be avoided.

**Q4. What is a distributed monolith?**  
Services are separate processes but still share mutable state, coordinate releases or rely on tight synchronous dependencies.

**Q5. Who should operate a service?**  
The team accountable for its business capability should own production outcomes, supported by platform capabilities and organizational standards.

**Q6. How do you support cross-service reporting?**  
Use an analytical store, CDC-fed read model, event-driven projection or explicit API composition. Choose based on freshness, query complexity and ownership.

## 10. Practical exercises
1. Create an ownership matrix for Order, Payment, Inventory and Shipping.
2. Design database permissions that prevent Payment from writing Order tables.
3. Replace a cross-service SQL join with an API composition or projection design.
4. Write a service runbook ownership checklist.
5. Identify circular dependencies and propose a revised flow.

**Validation:** Show authoritative data owners, contracts, credentials, team ownership and a failure/recovery path.

## Key takeaways
- A service boundary combines business, data, contract, security and operational ownership.
- Logical data ownership is more important than physical database count.
- Consumers use contracts and projections rather than directly changing another service's private data.
- Autonomy requires team accountability and production readiness.
- Shared tables and circular dependencies are common sources of distributed monolith behavior.

## Further reading
- [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html)
- [Microservices.io — Database per service](https://microservices.io/patterns/data/database-per-service.html)
- [Team Topologies](https://teamtopologies.com/)
