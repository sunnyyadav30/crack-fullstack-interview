# Chapter 23: Microservices System Design and Architecture Interviews

## Learning objectives
- Explain the architectural motivation and the guarantees it does—and does not—provide.
- Design a realistic workflow with explicit data ownership and failure handling.
- Compare alternatives using business, technical and organizational constraints.
- Defend an evolutionary implementation and operational plan.

## 1. Concept and motivation

A strong architecture interview is a structured reasoning exercise. The goal is not to draw many boxes or name fashionable patterns; it is to clarify requirements, establish boundaries, quantify scale, explain data ownership and reason through failures and trade-offs.

Expert architecture is about choosing the smallest set of mechanisms that satisfy explicit constraints. A pattern is not a goal in itself. State the invariant, failure model and measurable outcome before selecting it.

## 2. Internal model and mechanics

Work from requirements to architecture: identify actors and critical workflows; estimate traffic/storage; define latency, availability, consistency and compliance goals; identify domains and invariants; design APIs/events and data ownership; then address resilience, security, observability, deployment and cost. Make assumptions explicit and revise them when constraints change.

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

For an order platform, identify browse, checkout, payment, inventory and fulfillment. Checkout has stronger correctness needs than recommendations. Payment idempotency, inventory reservation expiry, order state transitions and reconciliation are central design constraints. Search/read models may be eventually consistent.

### Implementation sketch

Use a repeatable whiteboard sequence: requirements → scale estimates → domain boundaries → request/event flows → data model/ownership → failure paths → security → operations → trade-offs. Draw one normal path and at least one timeout/duplicate/recovery path.

```ts
undefined
```

The sketch highlights the decision boundary. A real system also requires versioned contracts, security controls, durable state, tests, observability and a runbook.

## 4. Failure modes and hard problems

Over-decomposition creates chatty networks and distributed transactions. Under-decomposition creates deployment and ownership coupling. Synchronous fan-out harms tail latency. Eventual consistency requires UX and reconciliation design. Multi-region and active-active should follow business RTO/RPO, not be default decorations.

Ask what happens when a process crashes between two steps, a caller repeats a request, a deployment overlaps versions, a dependency is unavailable, or a tenant/customer requests deletion or export of data. For every ambiguous state, define an authoritative owner and a reconciliation method.

## 5. Alternatives and trade-offs

Practice common systems as workflows and invariants, not memorized diagrams. Include estimates, bottlenecks, overload policy, observability, migration and operational ownership. Communicate uncertainty and trade-offs clearly.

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

**Answer:** A strong architecture interview is a structured reasoning exercise. The goal is not to draw many boxes or name fashionable patterns; it is to clarify requirements, establish boundaries, quantify scale, explain data ownership and reason through failures and trade-offs. It is appropriate only when its costs are justified by a concrete requirement.

### Q2. Explain the key internal mechanics.

**Answer:** Work from requirements to architecture: identify actors and critical workflows; estimate traffic/storage; define latency, availability, consistency and compliance goals; identify domains and invariants; design APIs/events and data ownership; then address resilience, security, observability, deployment and cost. Make assumptions explicit and revise them when constraints change. The interviewer should hear where state lives, how transitions occur, what is durable and how failures are handled.

### Q3. What are the hardest trade-offs?

**Answer:** Practice common systems as workflows and invariants, not memorized diagrams. Include estimates, bottlenecks, overload policy, observability, migration and operational ownership. Communicate uncertainty and trade-offs clearly. A strong answer compares alternatives against scale, consistency, delivery speed, security, operational burden and team topology.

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


## Deep dive: worked system-design exercise — order platform

### 1. Clarify requirements

Functional: browse catalog, view availability, place order, authorize payment, track order and notify customer. Non-functional: protect payment data, prevent duplicate orders/charges, preserve stock correctness, meet latency target and recover asynchronous work.

Ask whether checkout must return after payment authorization or may return a pending order. This changes architecture and consistency.

### 2. Illustrative scale estimate

Assume 100,000 orders/day: average write rate about 1.2/s. At 10× peak, approximately 12/s. Product reads may be two orders of magnitude higher. The point is not precision: Catalog read traffic and Checkout correctness have different profiles. State assumptions and revise if interviewer changes them.

### 3. Domains and authoritative state

Catalog owns product descriptions/pricing publication; Inventory owns stock/reservations; Order owns lifecycle and accepted item/price snapshots; Payment owns authorization/capture/refunds; Fulfillment owns shipment lifecycle; Notification owns delivery attempts.

### 4. Critical checkout flow

```mermaid
sequenceDiagram
 participant C as Client
 participant O as Order
 participant I as Inventory
 participant P as Payment
 participant B as Broker
 C->>O: PlaceOrder + idempotency key
 O->>O: Persist PENDING + outbox
 O->>I: ReserveStock(commandId)
 I-->>O: Reserved / Rejected
 O->>P: AuthorizePayment(commandId)
 P-->>O: Authorized / Declined
 O->>O: Confirm or compensate
 O->>B: Publish outcome via outbox
 O-->>C: Order ID + current state
```

Order returns `PENDING_CONFIRMATION` for asynchronous workflow. Inventory enforces stock invariant in its local transaction. Payment uses provider idempotency key. Saga stores transitions and handles timeout ambiguity by querying participant before compensation.

### 5. Read path and consistency

Catalog/search reads use cache/search projection. Order history may use customer-facing read model updated by events. Checkout stock validation must call Inventory/reservation operation; stale search results cannot guarantee stock.

### 6. Failure analysis

- Duplicate PlaceOrder: idempotency key returns existing order.
- Inventory timeout: query outcome or retry same command ID.
- Payment decline: release stock.
- Payment response lost after authorization: query provider/idempotency before retry or refund.
- Broker outage: outbox retains publication intent.
- Notification failure: retry asynchronously; do not fail confirmed checkout.
- Region outage: follow business RTO/RPO and single-writer failover policy.

### 7. Security and operations

Authenticate user; use workload credentials between services; authorize at owners; validate tenant/scope; rotate secrets; propagate trace context. Monitor checkout SLO, payment/stock outcomes, saga age, outbox/queue lag, retries, DLQ and DB saturation.

### Interview presentation structure

Requirements/assumptions → scale → domain ownership → API/event contracts → state/data model → normal sequence → failure sequence → security/observability → trade-offs. State what is intentionally omitted. A small defended design is stronger than a large unexplained diagram.

### Interview deep dive

**Q11. Why should Inventory own reservation correctness?** Inventory serializes competing stock claims against authoritative state. Catalog/search projection may be stale and cannot commit reservation.

**Q12. Why return pending order?** It honestly exposes asynchronous state instead of implying all participants completed. Provide status resource/event semantics and allowed state transitions.

**Q13. Critical payment timeout case?** Provider may have authorized despite lost response. Reuse idempotency key/query operation outcome before another capture or compensation.

**Q14. What makes design credible?** Explicit assumptions, one owner per invariant, duplicate/failure semantics, capacity estimates, operational telemetry and fair comparison with simpler options.
