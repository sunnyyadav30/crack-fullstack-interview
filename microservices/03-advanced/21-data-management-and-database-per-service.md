# 21. Data Management and Database per Service

## Learning objectives
- Explain service-owned data and database-per-service.
- Compare database sharing, API composition and replicated read models.
- Understand polyglot persistence and data duplication.
- Design cross-service queries without bypassing ownership.
- Plan schema migration and backup responsibilities per service.

## 1. Data ownership principle

Each service is authoritative for the data and invariants of its business capability. Other services should not directly read/write its private operational tables. This protects the owner's ability to change schema and behavior independently.

Database-per-service is primarily an ownership boundary, not a demand for one physical database server per service.

## 2. Logical and physical database separation

Possible levels:
- Separate tables with enforced ownership.
- Separate schemas and credentials within one database cluster.
- Separate databases within a shared cluster.
- Separate database instances or managed services.

The right level depends on security, workload isolation, failure domains, regulatory requirements and operational cost. Shared physical infrastructure can be acceptable when permissions enforce logical boundaries.

## 3. Cross-service queries

A customer screen may need order, payment and shipment information. Options include:

**API composition:** a caller fetches data from several owning services and combines it. It provides fresh data but adds fan-out, latency and partial failure.

**Replicated read model:** services publish changes and a projection stores the fields needed for a query. It improves read latency and query flexibility but is eventually consistent and requires projection maintenance.

**Analytical store:** CDC or events feed a warehouse/lake for reporting. It is appropriate for analytics, not usually the authoritative source for transactional decisions.

~~~mermaid
flowchart TD
  Order[Order Service] -->|Order events| Projector[Read Model Projector]
  Payment[Payment Service] -->|Payment events| Projector
  Shipping[Shipping Service] -->|Shipment events| Projector
  Projector --> View[(Customer Order View)]
  UI[Customer UI] --> View
~~~

## 4. Polyglot persistence

Different services may use storage technologies that fit their access patterns: relational databases for transactional invariants, document stores for aggregate documents, search engines for full-text retrieval, key-value stores for low-latency lookup and object storage for large blobs.

Technology diversity has costs: expertise, backup, security, observability, deployment and migration complexity. Use it only when the workload justifies it.

## 5. Data duplication

Duplication is often intentional. A Catalog projection in Search or a customer summary in an Order read model can reduce runtime dependencies. Define:
- Source of truth.
- Event/schema contract.
- Freshness objective.
- Rebuild and replay procedure.
- Deletion and privacy propagation.
- Reconciliation and drift detection.

Never let a projection become an ungoverned second authoritative writer.

## 6. Transactions and data lifecycle

Each service should own its local transactions, schema migrations, backups, restore tests, retention and data deletion behavior. Cross-service workflows coordinate local transactions and may temporarily expose intermediate states.

Schema changes should use expand-and-contract. Backups must be tested by restoration; a backup that has never been restored is an assumption, not a recovery plan.

## 7. Common mistakes
- Direct cross-service SQL joins against operational databases.
- Multiple services writing the same business fact.
- Treating replicated data as immediately consistent.
- Choosing a new database engine without operational capability.
- Failing to rebuild projections after schema changes.
- Ignoring data deletion, retention and privacy propagation.
- Assuming database-per-service means one database host per service.

## 8. Interview questions and answers

**Q1. What does database-per-service mean?**  
Each service owns its data model and controls writes. Physical databases may share infrastructure if logical access boundaries are enforced.

**Q2. How do services query combined data?**  
API composition for fresh bounded queries, replicated read models for predictable reads, and analytical stores for reporting.

**Q3. What is polyglot persistence?**  
Using different storage technologies for different service workloads. It offers fit but increases operational complexity.

**Q4. Why duplicate data?**  
To reduce runtime coupling and support read patterns. The projection must have a source of truth, freshness expectations and rebuild process.

**Q5. Why not join service databases directly?**  
It couples consumers to private schemas and availability, bypasses ownership and makes independent evolution difficult.

**Q6. How do you recover a read model?**  
Rebuild from retained events/CDC or a consistent snapshot plus change stream, then validate counts/checksums and resume live updates.

## 9. Practical exercises
1. Design storage ownership for Order, Payment, Catalog and Inventory.
2. Compare API composition with a customer order read model.
3. Define projection freshness, rebuild and reconciliation.
4. Propose a polyglot persistence choice and justify operational cost.
5. Design backup/restore responsibilities for a critical service.

**Validation:** Show source of truth, access controls, data flow, consistency and recovery plan.

## Key takeaways
- Ownership matters more than physical database count.
- Cross-service queries need composition or purpose-built projections.
- Data duplication is useful when its consistency lifecycle is explicit.
- Polyglot persistence adds operational obligations.
- Each service owns migrations, retention and recovery for its data.

## Further reading
- [Microservices.io — Database per service](https://microservices.io/patterns/data/database-per-service.html)
- [Microservices.io — API Composition](https://microservices.io/patterns/data/api-composition.html)
