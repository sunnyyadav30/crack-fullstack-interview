# 33. Multi-Tenant and SaaS Architecture

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

SaaS platforms share compute and often storage to improve utilization, but tenant data, configuration and workloads must remain isolated. A noisy tenant can degrade service for others if resource limits and scheduling are not designed.

**Chapter goal:** serve multiple customers on shared infrastructure while enforcing isolation, fair usage and tenant lifecycle controls.

## 2. Core concepts and internal workings

### Tenancy models

A shared database and schema offers high density but requires tenant-scoped access everywhere. Separate schema improves logical separation but complicates migrations. Database-per-tenant offers stronger isolation and customization at greater cost and operational overhead. Hybrid models are common.

### Tenant context and authorization

Resolve tenant identity from trusted authentication context, not arbitrary request parameters. Propagate tenant context through APIs, jobs, events, cache keys, object paths and logs. Enforce tenant scope in repositories and database policies where appropriate.

### Noisy-neighbor control

Apply per-tenant quotas, concurrency limits, queue partitions, storage budgets and priority policies. Monitor per-tenant latency, errors, resource consumption and cost. Global capacity planning must account for correlated bursts and large-tenant skew.

### Provisioning and lifecycle

Tenant onboarding may create configuration, keys, database placement, default roles and billing state. Lifecycle includes upgrade, suspension, export, deletion, retention and legal hold. Automate workflows and make them resumable and auditable.

### Tenant migration and data residency

Moving a tenant between shared and dedicated infrastructure requires data copy, change capture, validation, routing cutover and rollback. Residency constraints must apply to backups, logs, analytics, support access and disaster recovery.

## 3. Architecture and execution model

Make tenant identity a first-class part of every data and resource boundary. Define the tenancy model per workload, not necessarily one model for the whole product. Design onboarding, metering, isolation tests, noisy-neighbor controls, migration and deletion before the tenant count becomes large.

~~~mermaid
flowchart TD
  Request[Authenticated request] --> Context[Trusted tenant context]
  Context --> Policy[Authorization and tenant policy]
  Policy --> Router[Tenant placement directory]
  Router --> Shared[Shared tenant pool]
  Router --> Dedicated[Dedicated tenant cell]
  Shared --> DataA[(Tenant-scoped data)]
  Dedicated --> DataB[(Dedicated data)]
  Shared --> Meter[Per-tenant metering]
  Dedicated --> Meter
  Meter --> Quota[Quota and billing controls]
~~~

Use the diagram to explain ownership and the control/data path. For a production design, add deployment boundaries, data classification, protocols, timeouts and recovery procedures where they affect the system's guarantees.

## 4. Worked system design example

A SaaS analytics product starts with shared tenant partitions. Each request carries a verified tenant context; all database queries, cache keys and object paths include tenant scope. A high-volume customer is moved to a dedicated cell through snapshot plus change-data capture, followed by validation and routing cutover. The placement directory records the tenant's region and cell.

~~~mermaid
sequenceDiagram
  participant Client
  participant Auth
  participant Router as Tenant Placement Router
  participant Cell as Tenant Cell
  participant Meter as Usage Meter
  Client->>Auth: Authenticate
  Auth-->>Client: Verified subject and tenant claims
  Client->>Router: Request with verified identity
  Router->>Cell: Route to assigned shared or dedicated cell
  Cell->>Meter: Record tenant-scoped resource usage
  Cell-->>Client: Tenant-authorized response
~~~

This is an iterative engineering loop. A production architecture should be validated through workload tests, failure exercises, security review and operational evidence—not only design-time reasoning.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Shared schema vs. dedicated database | Shared schema improves utilization but demands rigorous tenant scoping; dedicated databases improve isolation but increase cost and fleet operations. |
| Single deployment vs. tenant cells | One fleet simplifies rollout; cells limit blast radius and support residency but require placement and fleet management. |
| Strict isolation vs. cost efficiency | Stronger isolation can increase infrastructure spend; risk classification and customer requirements should drive the model. |
| Synchronous quotas vs. local counters | Central quotas are accurate but add latency; local counters are faster but may overshoot. |

A sound decision is conditional. State the workload, business invariants, failure assumptions and operational capabilities under which the selected option is preferable.

## 6. Failure modes and common mistakes

- Trusting tenant IDs supplied directly by clients.
- Forgetting tenant scope in background jobs, caches, search indexes or object storage.
- Measuring only platform-wide metrics and missing one tenant's resource abuse.
- Building tenant deletion without backups, replicas and derived data.
- Migrating tenants without dual-write or change-capture validation.

Review the design for partial completion, stale derived state, duplicate operations, overload, regional or dependency failure, security boundary bypass and recovery. Assign an owner to each operationally significant risk.

## 7. Interview questions and answers

### Q1. Which tenancy model is best?

**Answer:** There is no universal best model. Shared schema maximizes density; separate schema or database increases isolation at operational cost. Choose based on compliance, customization, scale, customer expectations and operational maturity.

### Q2. How do you prevent noisy neighbors?

**Answer:** Use per-tenant quotas, concurrency and queue limits, workload isolation, fair scheduling and per-tenant observability. Dedicated cells may be justified for large or regulated tenants.

### Q3. Why must tenant context propagate to background jobs?

**Answer:** Jobs execute outside the original request and may access data later. If tenant identity is lost or untrusted, the job can process or expose another tenant's data.

## 8. Practical exercises

1. Design tenant isolation for a B2B SaaS product with shared and dedicated deployment tiers. Trace tenant context through API, queue, cache and object storage.
2. Plan migration of one large tenant from a shared database to a dedicated database. Include capture, validation, cutover and rollback.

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
