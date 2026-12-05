# Chapter 20: Microservices Architecture Patterns: CQRS, Event Sourcing and Materialized Views

## Learning objectives
- Explain the architectural motivation and the guarantees it does—and does not—provide.
- Design a realistic workflow with explicit data ownership and failure handling.
- Compare alternatives using business, technical and organizational constraints.
- Defend an evolutionary implementation and operational plan.

## 1. Concept and motivation

CQRS separates the model used to change state from the model used to query it. Event sourcing persists the sequence of domain events as the source of truth. Materialized views project those events into query-optimized representations. These patterns solve specific read/write, audit and temporal requirements; they are not default microservice ingredients.

Expert architecture is about choosing the smallest set of mechanisms that satisfy explicit constraints. A pattern is not a goal in itself. State the invariant, failure model and measurable outcome before selecting it.

## 2. Internal model and mechanics

In conventional CRUD, current state is stored and updated in place. In event sourcing, commands are validated against aggregate state and append immutable events to an event store. Projections consume events and build read models. CQRS can exist without event sourcing, and event sourcing can be used without a distributed microservice architecture.

### Architecture flow

```mermaid
flowchart TD
 A[Business requirement] --> B[Domain boundaries and invariants]
 B --> C[Contracts and owned state]
 C --> D[Runtime workflow]
 D --> E[Telemetry and outcome validation]
 E --> F[Iterate: evolve, simplify or retire]
 D -. partial failure .-> G[Recovery / reconciliation]
 G --> E
```

## 3. Worked scenario

A financial ledger needs auditable history and balances by account. Account commands append MoneyDeposited or MoneyWithdrawn events after invariant checks. A projection builds account balance views for fast reads. The projection is eventually consistent and can be rebuilt from the event stream.

### Implementation sketch

Command path: command → load aggregate history/state → validate invariants → append events with expected version. Query path: read projection → return purpose-built DTO. Projection handler must be idempotent, track offsets and handle replay, schema evolution and poison events.

```ts
undefined
```

The sketch highlights the decision boundary. A real system also requires versioned contracts, security controls, durable state, tests, observability and a runbook.

## 4. Failure modes and hard problems

Use CQRS when read and write workloads or models diverge significantly. Use event sourcing when history, auditability, temporal reconstruction or domain event semantics justify its cost. A simple CRUD model is preferable for ordinary business entities.

Ask what happens when a process crashes between two steps, a caller repeats a request, a deployment overlaps versions, a dependency is unavailable, or a tenant/customer requests deletion or export of data. For every ambiguous state, define an authoritative owner and a reconciliation method.

## 5. Alternatives and trade-offs

A projection handler should process events idempotently and checkpoint only after durable projection updates. Rebuild into a new projection generation, validate counts/invariants, then atomically switch readers to the rebuilt generation.

| Decision axis | Questions |
|---|---|
| Business value | Which customer or business outcome improves? |
| Domain model | Where do invariants live, and who owns the data? |
| Consistency | What staleness/conflict is acceptable? |
| Operability | Can teams deploy, observe, debug and recover it independently? |
| Economics | What is the total cost: infrastructure, platform, on-call and coordination? |
| Evolution | Can the decision be reversed or migrated incrementally? |

## 6. Architecture and leadership practices

- Write architecture decision records with context, alternatives, consequences and revisit triggers.
- Prefer explicit service ownership and domain-aligned boundaries over arbitrary technical layers.
- Establish compatibility, security, SLO, cost and deprecation guardrails.
- Automate repeatable policy checks; reserve human review for genuinely contextual decisions.
- Measure lead time, deployment frequency, change failure rate, recovery time, service ownership gaps and operational toil.
- Revisit architecture when evidence changes; consolidation is as valid an evolution as extraction.

## 7. Common mistakes

1. Treating a named pattern as proof of a good architecture.
2. Optimizing service count rather than team autonomy and domain cohesion.
3. Ignoring operational ownership, migration cost and total cost of ownership.
4. Assuming eventual consistency is invisible to users or business workflows.
5. Making irreversible decisions without recording assumptions and exit paths.

## 8. Interview questions and answers

### Q1. What is the central problem this architecture addresses?

**Answer:** CQRS separates the model used to change state from the model used to query it. Event sourcing persists the sequence of domain events as the source of truth. Materialized views project those events into query-optimized representations. These patterns solve specific read/write, audit and temporal requirements; they are not default microservice ingredients. It is appropriate only when its costs are justified by a concrete requirement.

### Q2. Explain the key internal mechanics.

**Answer:** In conventional CRUD, current state is stored and updated in place. In event sourcing, commands are validated against aggregate state and append immutable events to an event store. Projections consume events and build read models. CQRS can exist without event sourcing, and event sourcing can be used without a distributed microservice architecture. The interviewer should hear where state lives, how transitions occur, what is durable and how failures are handled.

### Q3. What are the hardest trade-offs?

**Answer:** A projection handler should process events idempotently and checkpoint only after durable projection updates. Rebuild into a new projection generation, validate counts/invariants, then atomically switch readers to the rebuilt generation. A strong answer compares alternatives against scale, consistency, delivery speed, security, operational burden and team topology.

### Q4. How do you handle partial failure?

**Answer:** Identify commit boundaries and ambiguous outcomes. Use idempotency, durable workflow state, compensation or reconciliation as appropriate. Do not assume a timeout means rollback.

### Q5. How do you validate the design?

**Answer:** Define measurable success criteria, test invariants and compatibility, load/fault test critical paths, and verify recovery through game days or migration rehearsals.

### Q6. How do you evolve this architecture safely?

**Answer:** Prefer incremental and reversible changes, maintain compatibility during coexistence, measure the result and preserve a rollback or forward-recovery path. Record decisions and revisit triggers.

### Q7. What organizational factors matter?

**Answer:** Team ownership, domain expertise, on-call maturity, platform capabilities, governance model and cognitive load. The architecture should make ownership and delivery clearer, not merely distribute code.

### Q8. How would you explain why not to use the pattern?

**Answer:** If the simpler design meets requirements with lower operational and coordination cost, choose it. Explain what measurable change—scale, auditability, isolation, independent delivery—would justify adopting the pattern later.

### Q9. What metrics would demonstrate success?

**Answer:** Combine user-facing latency/availability and business correctness with delivery metrics, incident recovery, deployment risk, cost per workload/tenant and operational toil. Avoid optimizing a single metric at the expense of others.

### Q10. What would you do after a major architecture failure?

**Answer:** Stabilize users first, preserve evidence, identify contributing technical and organizational conditions, publish a blameless review, assign corrective actions with owners and dates, and verify that changes reduce recurrence rather than only adding process.

## 9. Practical exercises

1. **Architecture case:** Design a system for the scenario above. State requirements, assumptions, scale, invariants, service boundaries and APIs/events.
2. **Alternative analysis:** Compare at least two designs, including a modular monolith where relevant. Score consistency, latency, resilience, delivery autonomy, cost and operational burden.
3. **Failure walkthrough:** Trace timeout, duplicate work, dependency outage, data drift and mixed-version deployment. Define containment and recovery.
4. **Evolution plan:** Break implementation into reversible milestones with compatibility gates, telemetry and rollback criteria.
5. **Leadership review:** Write a one-page ADR and define metrics that would trigger a revisit.

**Completion criteria:** the design is defensible from requirements, failure behavior is explicit, ownership is clear, alternatives are fairly evaluated and the migration/operating plan is credible.

## 10. Key takeaways
- Architecture is a set of trade-offs tied to business constraints.
- Data ownership, team ownership and operational ownership must align.
- Prefer evolutionary change, measurable outcomes and reversible decisions.
- A simpler architecture is often the expert choice.

## References
- https://martinfowler.com/articles/microservices.html
- https://microservices.io/patterns/index.html
- https://teamtopologies.com/key-concepts-content/team-topologies
- https://sre.google/sre-book/table-of-contents/


## Deep dive: CQRS, event sourcing and projections are distinct

### CQRS without event sourcing

A system can write to a normalized relational model and update a separate search/read model from application events. The write model enforces invariants; the query model is optimized for retrieval. Both may use the same database technology. CQRS helps when read and write workloads/models diverge; it is not automatically faster.

### Event-sourcing command lifecycle

1. Receive command with actor, command ID and expected aggregate version.
2. Load current state by replaying events or snapshot plus later events.
3. Execute domain behavior and validate invariants.
4. Append events using optimistic concurrency (expected version).
5. Commit event append; publish via an outbox/stream.
6. Update projections asynchronously.

Expected version prevents two concurrent commands from silently overwriting the same aggregate history. One append wins; the other reloads and re-evaluates against new state.

### Event stream example

```json
[
  { "version": 1, "type": "AccountOpened", "data": { "accountId": "A-1" } },
  { "version": 2, "type": "MoneyDeposited", "data": { "minorUnits": 50000, "currency": "INR" } },
  { "version": 3, "type": "MoneyWithdrawn", "data": { "minorUnits": 12000, "currency": "INR" } }
]
```

Current balance is derived by folding events: 50,000 - 12,000 = 38,000 minor units. Event history preserves how the balance came to be, enabling audit and temporal reconstruction. Event meaning must remain stable for years.

### Projections and materialized views

A projection consumes events and builds a query model. It tracks offsets, processes duplicates idempotently, handles ordering/version and supports rebuild. Build a new generation, validate counts/invariants, catch up and switch readers. Avoid destructive rebuild over live projection unless downtime is acceptable.

### Snapshots and upcasters

Long histories can be expensive to replay. A snapshot stores derived aggregate state at a known stream version; replay continues from later events. Snapshot is an optimization, not source of truth. Upcasters transform historical event representations for current readers without pretending the stored historical event was rewritten.

### Hard constraints

PII erasure is difficult when personal data is embedded in immutable events. Prefer references or segregated/encrypted personal data with lifecycle controls. Retention, legal hold, key destruction and replay permissions need policy. Event sourcing requires tooling for inspection, correction events and operational repair.

### When not to use

For simple CRUD without strong audit, temporal or read/write divergence requirements, ordinary state storage is simpler. Event sourcing adds schema evolution, projections, replay, testing and operations.

### Interview deep dive

**Q11. Is CQRS the same as event sourcing?** No. CQRS separates command/write and query/read models. Event sourcing stores immutable state-change events as source of truth. Either can be used without the other.

**Q12. How prevent concurrent appends?** Use optimistic concurrency with expected aggregate version. If another command appended first, reload and re-evaluate instead of appending stale decisions.

**Q13. Are snapshots authoritative?** No. They are replay optimizations derived from event history and can be regenerated. Validate version and resume from the correct next event.

**Q14. How rebuild projection safely?** Build a new generation from known offset, make handlers idempotent, catch up, validate invariants/counts, switch readers atomically and retain previous generation until verified.
