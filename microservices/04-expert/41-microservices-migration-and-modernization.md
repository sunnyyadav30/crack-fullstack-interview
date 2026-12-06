# 41. Microservices Migration and Modernization

## Learning objectives
- Evaluate whether migration to microservices is justified.
- Explain Strangler Fig and branch-by-abstraction patterns.
- Plan incremental extraction, data migration and traffic cutover.
- Manage dual-run, rollback and reconciliation.
- Recognize rewrite and distributed-monolith risks.

## 1. Start with the problem, not the target architecture

Migration should solve measurable constraints: release coordination, scaling bottlenecks, ownership conflicts, fault isolation or technology lifecycle. A rewrite to microservices is not automatically modernization.

Establish baseline measures such as lead time, deployment frequency, change failure rate, recovery time, scaling cost and incident patterns.

## 2. Strangler Fig pattern

The Strangler Fig pattern gradually routes selected functionality from a legacy system to new services while the old system continues to operate.

~~~mermaid
flowchart TD
  Client --> Router[Routing / Facade]
  Router -->|Legacy capability| Legacy[Legacy Application]
  Router -->|Extracted capability| New[New Service]
  New --> NewDB[(New Service Data)]
  Legacy --> OldDB[(Legacy Data)]
~~~

Over time, more capabilities move to the new system and the legacy application shrinks. The routing layer must be observable and reversible.

## 3. Branch by abstraction

Introduce an abstraction around a legacy capability, route calls through it, implement a new version behind the same interface, compare behavior and switch traffic gradually. This can reduce risky large-scale code changes before a separate service exists.

## 4. Data migration

Data is often harder than code. Define authoritative ownership, initial backfill, ongoing CDC/replication, dual-read strategy, write cutover, consistency checks, rollback and legacy retirement.

Avoid uncontrolled dual writes. Prefer one authoritative write source plus outbox/CDC replication. If a temporary dual-write phase is unavoidable, use operation IDs, idempotency, divergence monitoring and repair procedures.

## 5. Incremental extraction workflow

1. Select a capability with clear boundaries and measurable benefit.
2. Move business rules and writes behind a module interface.
3. Define API/event contracts and ownership.
4. Add contract, integration and migration tests.
5. Backfill and synchronize data.
6. Route a small cohort or percentage to the new implementation.
7. Compare correctness and performance.
8. Shift writes and reads under a controlled plan.
9. Remove legacy access only after adoption and rollback window.
10. Retire old code, data and credentials.

## 6. Dual run and reconciliation

Running old and new implementations in parallel can reveal behavioral differences, but do not execute irreversible side effects twice. Use shadow reads or compare-only execution where safe. Reconcile outputs with business invariants, not only row counts.

## 7. Rollback and cutover

A rollback plan must consider data written after cutover. Switching traffic back to legacy may be unsafe if legacy cannot understand new data. Use expand-and-contract schemas, compatibility adapters, write freeze or forward repair depending on requirements.

Define cutover authority, success criteria, abort thresholds and communication plan before migration.

## 8. Common mistakes
- Big-bang rewrite.
- Migrating by technical layer rather than business capability.
- Copying tables without moving write ownership.
- Dual writes with no reconciliation.
- Running shadow commands that charge or notify twice.
- No consumer inventory or compatibility window.
- Measuring migration completion by service count.
- Never retiring legacy paths.

## 9. Interview questions and answers

**Q1. What is Strangler Fig?**  
A gradual migration pattern where a routing/facade layer directs selected functionality to new components while legacy functionality remains operational.

**Q2. What is branch by abstraction?**  
Introducing an interface around existing behavior, then replacing its implementation behind that interface without a large one-time rewrite.

**Q3. Why is data migration difficult?**  
Data invariants, concurrent writes, history, ownership, consistency and rollback must all be preserved while old and new systems coexist.

**Q4. How do you avoid dual-write inconsistency?**  
Use one authoritative write path with outbox/CDC replication, or a controlled migration protocol with idempotency, durable operation IDs and reconciliation.

**Q5. How do you test shadow traffic safely?**  
Use read-only or side-effect-suppressed execution, compare outputs and avoid duplicating payments, emails or irreversible actions.

**Q6. What determines migration success?**  
Improved business outcomes such as delivery speed, reliability, scaling or ownership—not number of services created.

## 10. Practical exercises
1. Plan extraction of Inventory from a legacy commerce application.
2. Draw Strangler routing and rollback paths.
3. Design CDC backfill and live synchronization.
4. Define a safe shadow comparison for pricing.
5. Write cutover and retirement checklists.

**Validation:** Include business boundary, authoritative writes, compatibility, reconciliation, abort criteria and measurable outcomes.

## Key takeaways
- Migration should be driven by measurable constraints.
- Strangler Fig and branch by abstraction enable incremental change.
- Data ownership and cutover are usually harder than moving code.
- Dual writes and shadow side effects require strict controls.
- Retire legacy paths and measure outcomes.

## Further reading
- [Martin Fowler — Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html)
- [Martin Fowler — Branch by Abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)
