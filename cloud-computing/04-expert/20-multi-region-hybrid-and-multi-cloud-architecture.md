# 20. Multi-Region, Hybrid and Multi-Cloud Architecture

## Learning objectives
- Distinguish multi-region, hybrid-cloud and multi-cloud patterns and when each is justified.
- Design global traffic steering, connectivity, identity, data placement, replication and failover.
- Reason about consistency, latency, sovereignty, correlated failures and operational complexity.
- Build and test recovery strategies against measurable RTO and RPO targets.

## 1. Architecture patterns

**Multi-region** deploys a workload in multiple geographic regions of one provider. **Hybrid cloud** integrates public cloud with private cloud or on-premises systems. **Multi-cloud** uses more than one provider. These patterns solve different problems and may be combined.

Drivers include user latency, regional resilience, data residency, legacy dependencies, acquisitions, provider-specific capabilities and commercial strategy. Having accounts at two providers does not by itself create portability or resilience.

## 2. Global architecture building blocks

| Concern | Design questions |
|---|---|
| Traffic steering | DNS, anycast, global load balancing, health checks, locality and failover |
| Connectivity | Private links, VPN, routing, bandwidth, latency, egress and path diversity |
| Identity | Federation, workload identity, role mapping, break-glass access and audit |
| Data | System of record, replication mode, conflict policy, residency and recovery |
| Operations | Deployment consistency, telemetry, incident ownership and runbooks |
| Security | Trust boundaries, key ownership, policy parity and secrets |

A global load balancer cannot make a system recoverable if its database, identity provider, secrets service or deployment pipeline remains a single-region dependency.

## 3. Active-active and active-passive

**Active-passive** serves production traffic from a primary site and keeps a secondary site ready. It is usually simpler to reason about, but failover takes time and standby capacity costs money.

**Active-active** serves traffic from multiple sites concurrently. It can improve locality and utilization, but requires explicit handling for writes, duplicate requests, conflict resolution, cache consistency and partial regional failure.

~~~~mermaid
flowchart TB
  U[Global users] --> G[Global traffic manager]
  G --> R1[Region A application]
  G --> R2[Region B application]
  R1 --> D1[(Regional data)]
  R2 --> D2[(Regional data)]
  D1 <-->|Replication policy| D2
  R1 --> O[Central observability]
  R2 --> O
~~~~

### Data consistency choices

- **Single writer:** route writes to an authoritative region and replicate outward. Conflict handling is simpler, but remote writes pay network latency and the home region is critical.
- **Leader-based replication:** a leader orders writes; followers may serve reads according to consistency guarantees.
- **Multi-writer replication:** regions accept writes independently. The application must define conflict resolution or partition ownership by key/tenant.
- **Asynchronous replication:** lower write latency, but failover may lose acknowledged data not yet replicated.
- **Synchronous replication:** stronger cross-replica durability, but adds latency and may reduce availability when quorum is unavailable.

Never claim zero data loss without specifying acknowledgement semantics, replication scope, failure assumptions and tested recovery behavior.

## 4. Hybrid and multi-cloud connectivity

Hybrid connectivity commonly combines site-to-site VPN for encrypted connectivity with dedicated private connectivity for predictable bandwidth and latency. Design redundant circuits, diverse paths, routing boundaries, DNS resolution, MTU, asymmetric routing and failure detection.

Similarly named services across providers may differ in IAM, networking, database semantics, encryption, quotas, SLAs and observability. Open protocols, containers and portable data formats can help, but abstraction has a cost: the lowest common denominator may sacrifice native capabilities. Prefer **selective portability** where business value justifies it.

## 5. Resilience engineering and failover

- **RTO:** maximum acceptable time to restore a service.
- **RPO:** maximum acceptable data loss measured in time.
- **SLO:** target reliability or latency experienced by users.
- **Failback:** controlled return to the preferred operating state.

A failover runbook specifies detection, decision authority, traffic changes, write fencing, data validation, dependency readiness, communication and failback criteria.

Test regional loss, network partition, stale DNS, identity outage, exhausted quotas, corrupted replication, unavailable key management and failed deployment during recovery. Record observed RTO/RPO rather than relying on estimates.

## 6. Decision framework and trade-offs

| Pattern | Strengths | Costs and risks | Good fit |
|---|---|---|---|
| Single region plus backups | Lowest complexity | Slower regional recovery | Non-critical workloads |
| Multi-region active-passive | Clear write ownership | Standby cost and failover process | Critical workloads with moderate write complexity |
| Multi-region active-active | Locality and concurrent capacity | Conflict and operational complexity | Globally distributed, partitionable workloads |
| Hybrid | Gradual migration and proximity to private systems | Network and identity dependencies | Transitional or constrained estates |
| Multi-cloud | Provider choice for selected needs | Duplicate skills, tooling and data transfer | Explicit strategic or regulatory need |

Multi-region or multi-cloud is not automatically more reliable. Shared identity, software defects, bad configuration and common control planes can create correlated failures. Capture requirements, assumptions, alternatives, failure behavior, cost and revisit triggers in an architecture decision record.

## 7. Security and operational practices

- Federate identities with short-lived credentials; avoid long-lived cross-cloud keys.
- Define data classification, residency, encryption, key custody, retention and deletion across locations.
- Use infrastructure as code and policy as code to reduce drift.
- Standardize telemetry, trace context, ownership and incident severity.
- Model network egress and inter-region/inter-cloud transfer costs.
- Keep independent recovery access and tested break-glass procedures.
- Review quotas and regional service availability before depending on a service.

## 8. Worked example: global commerce API

A commerce API has users across continents, a transactional order database and regional catalog reads. A reasonable initial design uses regional application fleets and caches, with a single authoritative write region for orders and asynchronously replicated read models. If write latency or regional autonomy becomes a measured requirement, consider partitioning ownership by customer or geography before multi-writer transactions.

The design review must answer: what happens to checkout if the home region fails, how are duplicate payment requests prevented, what data may be stale, how is payment state reconciled, and who authorizes failover?

## 9. Interview questions and answers

### Q1. When is multi-region architecture justified?
**Answer:** When business requirements for regional failure recovery, latency, data locality or geographic scale cannot be met by a single region. The decision should be backed by RTO/RPO, user distribution, compliance and cost analysis.

### Q2. Compare active-active and active-passive multi-region patterns.
**Answer:** Active-active serves users from multiple regions and can reduce failover time, but requires careful data consistency, conflict handling and traffic control. Active-passive keeps a standby region and may simplify normal writes, but needs promotion, capacity and tested recovery procedures.

### Q3. How do you choose a data replication strategy?
**Answer:** Match synchronous or asynchronous replication to latency, consistency and RPO requirements. Synchronous replication can increase write latency and reduce availability during link failures; asynchronous replication improves latency but permits lag and data loss within the RPO.

### Q4. What is split-brain, and how can it be prevented?
**Answer:** Split-brain occurs when multiple nodes or regions believe they are authoritative writers. Use quorum or fencing, single-writer ownership, leases with safe expiry and explicit promotion procedures; DNS switching alone is not a correctness mechanism.

### Q5. What is the role of a global traffic manager?
**Answer:** It routes users based on health, latency, geography or policy. Health checks must reflect real service readiness, and routing changes must account for DNS caching, connection persistence and client behavior.

### Q6. How do you design hybrid connectivity?
**Answer:** Define address plans, redundant private links or VPNs, routing ownership, DNS resolution, identity federation, encryption and segmentation. Test failover paths and prevent accidental transitive routing between trust zones.

### Q7. Does multi-cloud eliminate provider dependency?
**Answer:** No. Each provider may expose distinct identity, networking, storage, database and operational APIs. Portability requires intentional abstractions and tests, and can increase cost and complexity.

### Q8. How do you handle data residency in a multi-region design?
**Answer:** Classify data, map legal and contractual constraints, constrain storage and processing locations, control replication and backups, and verify telemetry and support access. Residency applies to derived copies and metadata as well as primary records.

### Q9. What is a regional failover runbook expected to include?
**Answer:** Trigger criteria, decision authority, dependency checks, data replication status, writer fencing/promotion, traffic changes, capacity validation, customer communications, monitoring, rollback and failback steps.

### Q10. How do you test regional disaster recovery safely?
**Answer:** Run controlled game days or isolated drills, validate data integrity and dependencies, measure actual RTO/RPO, verify operator access and test failback. A tabletop exercise alone cannot validate technical recovery.

### Q11. What are common hidden dependencies that undermine regional resilience?
**Answer:** Global identity, DNS, certificate issuance, secrets, control-plane APIs, CI/CD, artifact registries, observability and external SaaS dependencies. Map them and decide whether they must be duplicated, cached or have documented fallback.

### Q12. How would you justify the cost of a second region?
**Answer:** Compare incremental infrastructure, replication, data transfer, licenses and operational staffing against expected business impact reduction and required recovery objectives. Present scenarios and assumptions rather than claiming resilience is free.

### Q13. How do you prevent conflicting writes in active-active systems?
**Answer:** Choose explicit conflict semantics: partition ownership, single-writer per entity, version checks, deterministic merge rules or application-level conflict resolution. Test concurrent updates and make conflict outcomes visible to users.

### Q14. What is data gravity, and how does it affect multi-cloud placement?
**Answer:** Large or frequently accessed datasets are expensive and slow to move. Place compute near authoritative data where possible, and include egress, replication lag, residency and synchronization cost in placement decisions.

### Q15. What is the difference between failover and failback?
**Answer:** Failover moves service from the primary environment to a recovery environment. Failback returns service after the primary is healthy, which may require reverse replication, data reconciliation, controlled traffic movement and another validation window.

## 10. Practical exercises

1. Design active-passive recovery for a relational application. Specify replication, write fencing, traffic behavior, RTO, RPO and failback.
2. Design a multi-region read-heavy service. Identify eventually consistent data and operations requiring strong consistency.
3. Create a hybrid network diagram with redundant paths, routing boundaries, DNS, identity and failure scenarios.
4. Compare single-region, multi-region and multi-cloud in an architecture decision record.
5. Run a tabletop regional-outage exercise and document gaps between target and observed recovery.

## 11. Key takeaways

- Choose topology from business requirements and failure analysis, not “more clouds is better.”
- Data ownership and consistency are often harder than deploying compute in another region.
- Resilience includes independent dependencies, tested runbooks, identity, observability and people.
- Quantify RTO, RPO, latency and cost; validate them through failure exercises.

## Further reading
- [Google SRE books](https://sre.google/books/)
- [NIST publications](https://csrc.nist.gov/publications)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
