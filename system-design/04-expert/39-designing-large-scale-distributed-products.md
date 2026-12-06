# 39. Designing Large-Scale Distributed Products

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Large products combine multiple subsystems and business workflows. A useful design must connect user journeys to data ownership, distributed coordination, regional strategy, cost and operational readiness.

**Chapter goal:** reason about end-to-end product architectures where workflows, geography, external providers and business invariants interact.

## 2. Core concepts and internal workings

### Video and music streaming

Media platforms ingest source assets, transcode multiple renditions, package segments, distribute through CDNs and manage entitlement. Playback startup, adaptive bitrate, catalog search, recommendations and licensing are separate workloads. DRM and regional rights affect delivery.

### Ride-hailing and food delivery

These systems combine geospatial discovery, matching, real-time location, pricing, dispatch, payments and state machines. Location freshness and matching latency matter, while trip/order state transitions require idempotency and auditability.

### E-commerce and marketplace

Catalog, search, cart, inventory, order, payment, seller and fulfillment capabilities have different read/write profiles. Inventory reservation and payment workflows need explicit consistency and compensation. Seller and product skew create hot partitions.

### Payments and ticket booking

Payments need idempotency, ledger correctness, reconciliation, fraud controls and external-provider uncertainty. Ticketing requires inventory holds, expiration, queue fairness and protection against overselling during flash demand.

### Global file and job platforms

File storage needs metadata, chunking, deduplication, synchronization and access control. Job scheduling needs durable queues, leases, retries, priority, tenant fairness and fencing against duplicate workers.

## 3. Architecture and execution model

Decompose the product into user journeys and business invariants. For each journey, identify the source of truth, synchronous critical path, asynchronous side effects, consistency boundary, abuse surface and recovery process. Use capacity estimates to prioritize deep dives rather than attempting to fully optimize every subsystem at once.

~~~mermaid
flowchart TD
  Client[Client applications] --> Edge[Global edge and identity]
  Edge --> Domain[Domain APIs and workflow orchestration]
  Domain --> Data[(Transactional state)]
  Domain --> Events[Durable event backbone]
  Events --> Workers[Async processing and integrations]
  Workers --> External[External providers / partners]
  Domain --> Search[Search and derived views]
  Domain --> Obs[Observability and SLOs]
  Workers --> Obs
  Data --> Recovery[Backup, replication and recovery]
~~~

Use the diagram to explain ownership and the control/data path. For a production design, add deployment boundaries, data classification, protocols, timeouts and recovery procedures where they affect the system's guarantees.

## 4. Worked system design example

A ticketing platform opens a high-demand event sale. Users enter a virtual waiting room; admission is rate-limited and fair. Inventory is represented as seat state with short-lived holds. Checkout uses an idempotent reservation and payment workflow; a hold expires if payment is not confirmed within its lease. The system uses a single authoritative write path per event or partition to avoid overselling, while read replicas and caches serve seat maps with explicit freshness indicators.

~~~mermaid
sequenceDiagram
  participant Client
  participant Edge as Global Edge
  participant Domain as Domain Workflow
  participant State as Authoritative State
  participant Events as Event Backbone
  participant Worker as Async Worker
  participant Partner as External Partner
  Client->>Edge: User journey request
  Edge->>Domain: Authenticate and route
  Domain->>State: Commit invariant-preserving transition
  Domain->>Events: Publish durable event
  Events->>Worker: Deliver event
  Worker->>Partner: External side effect with idempotency key
  Partner-->>Worker: Result or ambiguous timeout
  Worker->>State: Record outcome / reconcile
~~~

This is an iterative engineering loop. A production architecture should be validated through workload tests, failure exercises, security review and operational evidence—not only design-time reasoning.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Fair queue vs. maximum throughput | A waiting room protects the backend and fairness but adds queue state and user experience complexity. |
| Strong inventory consistency vs. regional latency | A single write authority protects oversell invariants; regional replicas improve reads but must be treated as potentially stale. |
| Adaptive bitrate vs. media quality | Lower bitrate reduces buffering under constrained networks but can reduce visual quality. |
| External payment dependency vs. local reservation | A reservation can be held locally, but provider authorization has ambiguous outcomes and needs idempotency and reconciliation. |

A sound decision is conditional. State the workload, business invariants, failure assumptions and operational capabilities under which the selected option is preferable.

## 6. Failure modes and common mistakes

- Designing subsystems independently without tracing end-to-end business invariants.
- Allowing caches or read replicas to authorize scarce inventory.
- Ignoring abuse, bots, fraud and fairness in high-demand products.
- Assuming external providers return definitive results before timeout.
- Failing to define reconciliation for payments, deliveries or bookings.

Review the design for partial completion, stale derived state, duplicate operations, overload, regional or dependency failure, security boundary bypass and recovery. Assign an owner to each operationally significant risk.

## 7. Interview questions and answers

### Q1. How would you prevent overselling in ticket booking?

**Answer:** Use an authoritative inventory state transition with conditional updates or serialized ownership per event/seat, short-lived holds, idempotent checkout and explicit expiry/reconciliation. Caches are for display, not final allocation.

### Q2. How does adaptive bitrate streaming work?

**Answer:** The client measures throughput and buffer state and selects among encoded renditions/segments to balance quality and rebuffer risk. Packaging and CDN distribution make segments available near users.

### Q3. Why do ride-hailing systems need geospatial indexing?

**Answer:** They need to find nearby eligible drivers efficiently. Spatial cells/geohashes or specialized indexes narrow candidates, after which routing, availability and dispatch policy select a match.

## 8. Practical exercises

1. Design a ticket booking system for a flash sale. Include waiting room, inventory holds, payment ambiguity, fairness and bot mitigation.
2. Design a ride-hailing dispatch workflow. Include location updates, nearby-driver search, offer expiry, acceptance races and trip state transitions.

For each exercise, produce a concise design brief, architecture diagram, critical data flow, decision record and failure/recovery analysis. State what you would measure after launch to validate the design.

## 9. Key takeaways

- Begin with product outcomes, invariants and workload assumptions.
- Make authoritative state and ownership boundaries explicit.
- Understand the internal mechanism and operational failure modes of each pattern.
- Evaluate architecture through measurable reliability, latency, security and cost outcomes.
- Prefer incremental, reversible decisions when uncertainty is high.
- Treat production validation and operational ownership as part of the design.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design for the workload. Make trade-offs explicit. Lead through evidence.**
