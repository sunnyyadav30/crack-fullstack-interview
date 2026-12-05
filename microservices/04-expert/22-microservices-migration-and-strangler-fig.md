# Chapter 22: Microservices Migration, Strangler Fig and Legacy Modernization

## Learning objectives
- Explain the architectural motivation and the guarantees it does—and does not—provide.
- Design a realistic workflow with explicit data ownership and failure handling.
- Compare alternatives using business, technical and organizational constraints.
- Defend an evolutionary implementation and operational plan.

## 1. Concept and motivation

Modernization should reduce business risk while improving delivery and changeability. The Strangler Fig pattern incrementally routes selected capabilities from a legacy system to new services, allowing coexistence until the old path can be retired. Rewriting everything at once concentrates risk.

Expert architecture is about choosing the smallest set of mechanisms that satisfy explicit constraints. A pattern is not a goal in itself. State the invariant, failure model and measurable outcome before selecting it.

## 2. Internal model and mechanics

Start with business capability mapping, dependency discovery, data ownership and change-frequency analysis. Introduce an anti-corruption layer to translate legacy concepts. Route a bounded capability through a facade; migrate reads/writes with a controlled source of truth; compare outcomes; progressively shift traffic and retire duplicate paths.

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

For order fulfillment, keep the legacy order system authoritative initially. Extract shipment tracking behind a stable API, replicate required data via events or CDC, shadow-read and compare, then route selected traffic to the new service. Avoid dual writes without an explicit consistency/reconciliation design.

### Implementation sketch

Migration sequence: baseline behavior → establish characterization tests → place routing seam → extract one vertical capability → synchronize data → shadow/compare → canary traffic → switch ownership → remove legacy code. Each stage needs rollback and observable correctness criteria.

```ts
undefined
```

The sketch highlights the decision boundary. A real system also requires versioned contracts, security controls, durable state, tests, observability and a runbook.

## 4. Failure modes and hard problems

Choose extraction candidates by business value, coupling, risk and team readiness—not merely code size. Modularize before distributing if boundaries are unclear. Avoid a big-bang rewrite unless there is a compelling, bounded reason and an explicit migration plan.

Ask what happens when a process crashes between two steps, a caller repeats a request, a deployment overlaps versions, a dependency is unavailable, or a tenant/customer requests deletion or export of data. For every ambiguous state, define an authoritative owner and a reconciliation method.

## 5. Alternatives and trade-offs

Create a strangler facade with route rules and per-capability metrics. Keep old and new paths comparable through stable identifiers, sampled shadow traffic and reconciliation reports. Delete the legacy path only after consumers, data and operational ownership have moved.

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

**Answer:** Modernization should reduce business risk while improving delivery and changeability. The Strangler Fig pattern incrementally routes selected capabilities from a legacy system to new services, allowing coexistence until the old path can be retired. Rewriting everything at once concentrates risk. It is appropriate only when its costs are justified by a concrete requirement.

### Q2. Explain the key internal mechanics.

**Answer:** Start with business capability mapping, dependency discovery, data ownership and change-frequency analysis. Introduce an anti-corruption layer to translate legacy concepts. Route a bounded capability through a facade; migrate reads/writes with a controlled source of truth; compare outcomes; progressively shift traffic and retire duplicate paths. The interviewer should hear where state lives, how transitions occur, what is durable and how failures are handled.

### Q3. What are the hardest trade-offs?

**Answer:** Create a strangler facade with route rules and per-capability metrics. Keep old and new paths comparable through stable identifiers, sampled shadow traffic and reconciliation reports. Delete the legacy path only after consumers, data and operational ownership have moved. A strong answer compares alternatives against scale, consistency, delivery speed, security, operational burden and team topology.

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


## Deep dive: migration is a controlled transfer of behavior and authority

### Start with discovery

Identify workflows/invariants, all readers/writers, batch jobs, scheduled tasks, reports, partner integrations, operational procedures, compliance needs and baseline performance/failure. The most dangerous dependency may be an undocumented writer, not the visible API.

### Strangler routing

A facade routes a capability to legacy or new implementation. Initially route all traffic to legacy. Move a low-risk read path, compare outputs, canary writes only after authority is clear, then gradually retire old path.

```mermaid
flowchart TD
 Client --> Facade[Routing facade]
 Facade -->|legacy route| Legacy[Legacy application]
 Facade -->|extracted capability| New[New service]
 New --> NewDB[(New owner data)]
 Legacy --> OldDB[(Legacy data)]
 Legacy -. change capture .-> Sync[CDC / event replication]
 Sync --> New
```

During coexistence, define one authoritative writer. Dual writes are not atomic across databases. Shadow traffic must not perform side effects twice.

### Safe data transfer phases

1. Baseline behavior with characterization tests.
2. Create a seam around one capability.
3. Backfill historical records.
4. Capture ongoing changes with events/CDC.
5. Reconcile counts, fields and invariants.
6. Shadow-read/compare where safe.
7. Shift reads and monitor.
8. Switch write authority under controlled operation.
9. Retire old writers/readers and routing.

### Rollback is not always "point traffic back"

If new service accepted writes that legacy cannot interpret, routing back may corrupt data or lose updates. Define forward recovery, reverse replication or a no-return point before cutover. Make transforms idempotent and versioned.

### Anti-corruption layer

Legacy field names/state codes encode historical assumptions. An ACL translates them into new domain vocabulary. Copying legacy schema unchanged into a new database does not create a new domain model.

### Success measures

Track percentage on new path, shadow mismatch, reconciliation error, lead time, incident rate, latency, operations cost and remaining legacy consumers. Delete old path only when ownership/telemetry prove it unused.

### Interview deep dive

**Q11. Why is strangler safer than big-bang rewrite?** It limits blast radius and validates one capability at a time against real traffic/data. Coexistence and source-of-truth design are still essential.

**Q12. Why is dual writing dangerous?** Two stores cannot commit atomically without distributed transaction. One write can succeed while other fails. Use one authority plus event/CDC propagation and reconciliation.

**Q13. How use shadow traffic safely?** Duplicate side-effect-free reads, compare responses, avoid duplicate payment/email/order commands, redact data and rate-limit shadow load.

**Q14. When delete legacy path?** When telemetry shows no callers, jobs/data ownership moved, reconciliation is clean and operations/runbooks are owned by new team.
