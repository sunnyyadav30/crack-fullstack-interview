# 30. Multi-Region and Global System Architecture

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

A single region may be insufficient for global latency, data residency or disaster recovery. Multi-region design adds routing and redundancy but makes data ownership, consistency, failover and operations significantly more complex.

**Chapter goal:** place compute and data across regions to meet latency, availability, residency and recovery requirements.

## 2. Core concepts and internal workings

### Regional topology

A system can be single-region multi-zone, active-passive across regions or active-active. Compute replication is usually easier than state replication. Decide which services are global, regional or home-region authoritative.

### Traffic routing

Geo-DNS, latency-based routing, anycast and global load balancing direct clients to regions. DNS caches and client connections delay failover. Health checks must measure end-to-end ability to serve a request, not only region reachability.

### Data replication and ownership

Synchronous cross-region writes increase latency and depend on inter-region connectivity. Asynchronous replication reduces write latency but creates a recovery point and stale-read window. Single-writer ownership, partitioned ownership and conflict-free multi-writer models have different constraints.

### Residency and compliance

Data placement may be constrained by jurisdiction, contractual commitments or privacy law. Separate personal data, operational metadata and derived analytics; replication, backups, logs and support access can all move data across boundaries.

### Failover and failback

Failover requires detecting a regional failure, fencing old writers, routing traffic, validating replica state and managing dependencies. Failback is a separate controlled migration, not simply reversing DNS. Regular game days validate runbooks.

## 3. Architecture and execution model

Choose a data ownership model before choosing a routing model. For each entity, identify its write authority, replication direction, conflict policy, recovery point and failover procedure. Define regional health, client behavior, DNS/cache effects, secret/config distribution and observability continuity.

~~~mermaid
flowchart TD
  Global[Global traffic manager] --> Health{Region health}
  Health -->|Healthy| R1[Region A]
  Health -->|Failover| R2[Region B]
  R1 --> ComputeA[Regional compute]
  R2 --> ComputeB[Regional compute]
  ComputeA --> DataA[(Region A data)]
  ComputeB --> DataB[(Region B data)]
  DataA -->|Replication| DataB
  DataB -->|Controlled failback / resync| DataA
~~~

Use the diagram to explain ownership and the control/data path. For a production design, add deployment boundaries, data classification, protocols, timeouts and recovery procedures where they affect the system's guarantees.

## 4. Worked system design example

A SaaS application uses active-active stateless API capacity in two regions but assigns each tenant a home region for writes. Global routing sends users to a nearby API edge, which forwards tenant writes to the home region. Read replicas serve selected regional reads with freshness indicators. During failover, the system fences the former writer, promotes a validated replica and updates tenant routing metadata.

~~~mermaid
sequenceDiagram
  participant Client
  participant Global as Global Router
  participant A as Region A
  participant B as Region B
  participant Directory as Ownership Directory
  Client->>Global: Request for tenant T
  Global->>Directory: Resolve home region
  Directory-->>Global: Region A
  Global->>A: Route write to authoritative region
  A-->>Client: Result
  Note over A,B: Replication is monitored; failover fences old writer before promotion
  Global->>B: Route only after controlled ownership change
~~~

This is an iterative engineering loop. A production architecture should be validated through workload tests, failure exercises, security review and operational evidence—not only design-time reasoning.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Active-active vs. active-passive | Active-active uses both regions and can reduce failover time but requires conflict handling and operational discipline; active-passive is simpler but may have warm-up and capacity costs. |
| Local reads vs. global consistency | Local reads reduce latency but may be stale; strong global reads require coordination and cross-region latency. |
| Geo-routing vs. home-region routing | Geo-routing optimizes proximity; home-region routing preserves data authority but may add latency. |
| Aggressive failover vs. false failover | Fast detection reduces outage duration but risks split brain if a slow region is still accepting writes. |

A sound decision is conditional. State the workload, business invariants, failure assumptions and operational capabilities under which the selected option is preferable.

## 6. Failure modes and common mistakes

- Designing multi-region compute without a data replication and authority plan.
- Assuming DNS updates immediately move every client.
- Promoting a replica without fencing the previous writer.
- Ignoring data residency in backups, logs and analytics pipelines.
- Testing failover but not failback and reconciliation.

Review the design for partial completion, stale derived state, duplicate operations, overload, regional or dependency failure, security boundary bypass and recovery. Assign an owner to each operationally significant risk.

## 7. Interview questions and answers

### Q1. What is the difference between active-active and active-passive?

**Answer:** Active-active serves production traffic from multiple regions simultaneously. Active-passive keeps a standby region ready to take over after a controlled failover.

### Q2. Why is data replication harder than compute replication?

**Answer:** Compute instances can often be recreated from artifacts, while data has ordering, consistency, ownership, durability and conflict semantics that cannot be reconstructed automatically.

### Q3. What is split brain in a multi-region system?

**Answer:** Two regions both believe they are authoritative writers, potentially accepting conflicting updates. Fencing and explicit ownership are needed to prevent it.

## 8. Practical exercises

1. Design a two-region architecture for a SaaS application with tenant data residency. Define write authority, read routing, replication and failover.
2. Write a regional failover and failback runbook. Include writer fencing, data validation, routing, dependency checks and customer communication.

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
