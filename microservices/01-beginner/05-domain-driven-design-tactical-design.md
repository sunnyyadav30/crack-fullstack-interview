# 05. Domain-Driven Design: Tactical Design

## Learning objectives
- Distinguish entities, value objects, aggregates and domain services.
- Explain aggregate roots and consistency invariants.
- Understand repositories, domain events and application services.
- Model business operations without leaking persistence or transport concerns.
- Recognize tactical DDD overengineering.

## 1. Strategic and tactical DDD

Strategic DDD identifies subdomains, bounded contexts and relationships. Tactical DDD provides building blocks for implementing a domain model inside a context. These patterns are not mandatory classes to create in every service. Use them when they clarify business rules and consistency boundaries.

## 2. Entities

An entity is defined by identity and lifecycle rather than only by attributes. Two customers may have identical names and addresses but remain different customers because their identities differ.

An Order entity has a stable order ID and controlled state transitions. Methods such as confirm or cancel should protect invariants rather than expose unrestricted mutable fields.

## 3. Value objects

A value object is defined by its values, commonly immutable and without independent identity. Examples include Money, Address, DateRange and Percentage.

For Money, represent amounts with a defined currency and precision. Avoid floating-point arithmetic for financial amounts; use integer minor units or a decimal type with explicit rounding rules.

| Entity | Value object |
|---|---|
| Has stable identity | Defined by attributes |
| Lifecycle matters | Usually immutable |
| Equality by identity | Equality by value |
| Example: Order | Example: Money |

## 4. Aggregates and aggregate roots

An aggregate is a cluster of domain objects treated as a consistency boundary. The aggregate root is the only object external callers use to mutate that aggregate.

~~~mermaid
flowchart TD
  Order[Order Aggregate Root]
  Order --> Lines[Order Lines]
  Order --> Address[Shipping Address Value Object]
  Order --> Total[Order Total Value Object]
~~~

The root protects invariants such as an order cannot be confirmed with no valid items, a cancelled order cannot be shipped, and the total must equal permitted line amounts and adjustments.

Keep aggregates small enough to load and update efficiently. A giant aggregate spanning customers, inventory and payment creates contention and falsely suggests that remote services share one local transaction.

### 4.1 Concurrency

A typical aggregate is persisted atomically within one service transaction. Optimistic concurrency uses a version field:

    UPDATE orders
    SET status = 'CONFIRMED', version = version + 1
    WHERE id = :id AND version = :expected_version;

If no row is updated, another operation changed the aggregate. Reload and re-evaluate the command rather than silently overwriting concurrent work. An aggregate is not a substitute for a distributed transaction across services.

## 5. Domain services

A domain service expresses a domain operation that does not naturally belong to one entity or value object. Examples include a pricing policy involving multiple concepts or a domain calculation over several values.

A domain service should express domain logic, not HTTP calls, database queries or framework orchestration.

## 6. Repositories

A repository provides a domain-oriented way to retrieve and persist aggregates while hiding persistence mechanics.

A repository should generally load and save aggregate roots, not expose arbitrary table operations that bypass invariants. Avoid a generic repository abstraction for every table if it adds no domain value.

## 7. Domain events

A domain event records a meaningful fact that occurred within a domain model, typically named in the past tense: OrderPlaced, OrderConfirmed, PaymentAuthorized or InventoryReserved.

Distinguish:
- **Domain event:** internal model-level fact.
- **Integration event:** externally published contract intended for other services.

An integration event needs a stable schema, compatibility policy and reliable publication. Do not serialize internal domain objects directly as public event contracts.

~~~mermaid
sequenceDiagram
  participant App as Application Service
  participant Repo as Repository
  participant Agg as Order Aggregate
  participant DB as Database and Outbox
  App->>Repo: Load order
  Repo-->>App: Order
  App->>Agg: confirm()
  Agg-->>App: OrderConfirmed domain event
  App->>Repo: Save state and event record
  Repo->>DB: Commit transaction
~~~

The outbox pattern is explored in Chapter 25.

## 8. Application services

An application service coordinates a use case. It loads aggregates, invokes domain behavior, persists changes and coordinates external interfaces. It should not become the place where all business rules live.

A clean flow:
1. Receive a command at the application boundary.
2. Validate transport shape and authorization.
3. Load the aggregate through a repository.
4. Invoke domain behavior.
5. Persist aggregate and relevant event/outbox records transactionally.
6. Return an application result.

Keep domain code independent of HTTP controllers, ORM annotations and broker clients where practical.

## 9. Common mistakes
- Anemic domain model: entities are data bags and rules live elsewhere.
- Giant aggregates: unrelated data shares one transaction boundary.
- One aggregate per table: persistence dictates the domain model.
- Public mutable fields: callers bypass invariants.
- Domain events used as public contracts without versioning.
- Repositories for every table, adding ceremony without domain value.
- Domain services performing infrastructure orchestration.
- Cross-service aggregate pretending remote services share ACID.

## 10. Interview questions and answers

**Q1. What is an entity?**  
An object with identity and lifecycle. Two entities with equal attributes may still be different because their identities differ.

**Q2. What is a value object?**  
An object defined by its values, usually immutable, such as Money or Address. Equality is based on attributes.

**Q3. What is an aggregate root?**  
The entry point for changing an aggregate. It protects invariants and controls access to contained objects.

**Q4. Why keep aggregates small?**  
Large aggregates increase loading cost, lock contention and concurrent update conflicts. They can also create false expectations of atomicity across capabilities.

**Q5. Difference between domain and integration events?**  
A domain event records a fact inside a model. An integration event is a versioned external contract for other systems and should not expose internal implementation details.

**Q6. What is a repository?**  
A domain-oriented abstraction for retrieving and persisting aggregates while hiding storage mechanics.

**Q7. Where should business logic live?**  
In entities, value objects, aggregates and domain services where it expresses domain rules. Application services coordinate use cases and infrastructure boundaries.

## 11. Practical exercises
1. Model an Order aggregate with OrderLine entities and Money value objects.
2. Define invariants for confirming, cancelling and shipping an order.
3. Implement optimistic concurrency for an aggregate version.
4. Identify which facts should be domain events and which should become integration events.
5. Design a repository interface that persists an aggregate without exposing ORM details.

**Validation:** Demonstrate that invalid state transitions are rejected by the domain model, and explain which invariants are local versus distributed.

## Key takeaways
- Tactical DDD provides implementation building blocks inside a bounded context.
- Entities have identity; value objects have value-based equality.
- Aggregates protect local invariants through a root and consistency boundary.
- Domain and integration events have different audiences and compatibility needs.
- Application services coordinate use cases; domain objects enforce business rules.

## Further reading
- [Domain-Driven Design Reference](https://domainlanguage.com/ddd/reference/)
- [Microsoft — DDD-oriented microservice](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice)
- [Martin Fowler — Value Object](https://martinfowler.com/bliki/ValueObject.html)
- [Martin Fowler — Domain Event](https://martinfowler.com/eaaDev/DomainEvent.html)
