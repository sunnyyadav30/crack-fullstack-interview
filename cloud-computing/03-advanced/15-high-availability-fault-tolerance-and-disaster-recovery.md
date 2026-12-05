# 15. High Availability, Fault Tolerance and Disaster Recovery

## Learning objectives

By the end of this chapter, you should be able to:

- Design systems that continue operating through component failures and recover within defined business objectives.
- Explain the core mechanisms and how they affect application behavior.
- Apply the concepts to a production-oriented architecture.
- Evaluate reliability, security, cost and operational trade-offs.

## 1. Core concepts and internal workings

High availability minimizes service interruption; fault tolerance masks or contains failures; disaster recovery restores service after a major disruption. Define RTO (maximum targeted recovery time) and RPO (maximum targeted data-loss window) with business owners.

Use redundancy across independent failure domains, health-based routing, replicated data, tested backups and documented recovery procedures. Active-active and active-passive are different operating modes, not guarantees by themselves.

## 2. Architecture and practical application

```mermaid
flowchart TB
  U[Users] --> G[Traffic manager]
  G --> A[Region A: app + data]
  G --> B[Region B: standby or active app + replicated data]
  A <--> R[Replication / recovery process]
  B <--> R
```
A backup is useful only if it can be restored within the required objectives.

## 3. Trade-offs and design decisions

Synchronous replication can reduce data loss but adds latency and can affect availability. Asynchronous replication improves distance tolerance but permits a non-zero RPO. Active-active improves failover speed but complicates conflict resolution and consistency.

Evaluate alternatives against explicit requirements: availability, latency, throughput, consistency, security, regulatory constraints, cost and team capability. Record assumptions and revisit them when the workload changes.

## 4. Production best practices

- Define ownership, service objectives and operational runbooks before production.
- Automate repeatable provisioning, deployment, policy enforcement and recovery.
- Use least privilege, managed identity and secure secret handling.
- Instrument critical user journeys with actionable telemetry.
- Test failure modes and recovery procedures regularly.
- Measure cost in relation to business outcomes, not only infrastructure utilization.

## 5. Interview questions and answers

### Q1. What is the central idea behind this topic?

Design systems that continue operating through component failures and recover within defined business objectives. A strong answer should define the concept, explain its mechanism and connect it to a real workload.

### Q2. What trade-offs should an engineer evaluate?

Synchronous replication can reduce data loss but adds latency and can affect availability. Asynchronous replication improves distance tolerance but permits a non-zero RPO. Active-active improves failover speed but complicates conflict resolution and consistency. Compare alternatives against workload requirements rather than assuming one pattern is universally best.

### Q3. How would you apply this in production?

Start with requirements and constraints, draw the request/data flow, identify failure domains and trust boundaries, then explain deployment, monitoring, recovery and cost controls.

### Q4. What common mistake should be avoided?

Treating a cloud feature as a substitute for sound application design, clear ownership and operational testing. Explain the specific failure mode and mitigation for this chapter's subject.

## 6. Practical exercises

1. Create a DR plan for an order service. Specify failure scenarios, RTO/RPO, backup retention, restore steps, traffic cutover and periodic test schedule.
2. Create an architecture diagram and annotate critical dependencies, trust boundaries and failure scenarios.
3. Compare at least two design alternatives in a decision record. Include assumptions, benefits, drawbacks and a condition that would change your decision.

## 7. Key takeaways

- Design systems that continue operating through component failures and recover within defined business objectives.
- Architecture decisions must be grounded in measurable requirements and explicit assumptions.
- Production readiness includes security, observability, recovery, cost and ownership—not just successful deployment.

## Further reading

- Google SRE Book; NIST contingency planning guidance
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [Google Site Reliability Engineering](https://sre.google/books/)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
