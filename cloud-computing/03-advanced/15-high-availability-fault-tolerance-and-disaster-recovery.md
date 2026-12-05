# 15. High Availability, Fault Tolerance and Disaster Recovery

## Learning objectives

- Distinguish availability, reliability, resilience, fault tolerance and durability.
- Calculate availability budgets and understand dependency effects.
- Design redundancy, health detection, failover, backup and disaster recovery.
- Define RTO/RPO and validate recovery through realistic exercises.

## 1. Reliability vocabulary

- **Availability:** whether a service is usable when needed.
- **Reliability:** probability that a system performs correctly over a period.
- **Resilience:** ability to withstand and recover from disruption.
- **Fault tolerance:** ability to continue providing defined service despite specified faults.
- **Durability:** likelihood that stored data remains intact and is not lost.

High availability is not synonymous with zero downtime. Define which user journeys and failure modes are included in the objective.

## 2. Availability objectives and error budgets

Availability is often expressed as a percentage over a time window. Approximate allowed downtime for a 30-day month:

| Availability target | Approximate downtime |
|---|---:|
| 99% | 7 hours 12 minutes |
| 99.9% | 43 minutes 12 seconds |
| 99.95% | 21 minutes 36 seconds |
| 99.99% | 4 minutes 19 seconds |

The exact budget depends on the measurement window and definition of an eligible request. An SLO of 99.9% means the service can consume its error budget; it does not mean every component must independently meet the same percentage.

## 3. Dependency availability

For a serial request path where every dependency must succeed, and assuming independent failures, approximate availability is the product of component availabilities.

If an API (99.95%), database (99.99%) and identity service (99.9%) are all required:

`0.9995 × 0.9999 × 0.999 ≈ 99.84%`

Real failures are often correlated, so this model is only a first approximation. Redundancy can improve availability when failover is independent and works correctly.

## 4. Redundancy and failover patterns

- **Active-active:** multiple instances serve traffic concurrently.
- **Active-passive:** a standby takes over after failure.
- **N+1 capacity:** enough spare capacity remains after losing one component.
- **Health-based routing:** traffic avoids targets that fail defined health checks.
- **Bulkheads:** isolate resource pools so one workload cannot exhaust all capacity.
- **Graceful degradation:** preserve critical functions while optional features are disabled.

```mermaid
flowchart TB
  U[Users] --> G[Health-aware traffic routing]
  G --> A[Primary region]
  G -. failover .-> B[Recovery region]
  A --> DB1[(Primary data)]
  DB1 -. replication / backup .-> DB2[(Recovery data)]
  OPS[Runbook + responders] --> G
  OPS --> DB2
```

Failover must account for application capacity, data consistency, DNS/client caching, identity, secrets, certificates, network paths and third-party dependencies.

## 5. Disaster recovery objectives

- **RTO (Recovery Time Objective):** maximum targeted time to restore a service after disruption.
- **RPO (Recovery Point Objective):** maximum targeted amount of data loss measured in time.

Common strategies:
- Backup and restore: lowest standby cost, often longest RTO.
- Pilot light: core data and minimal infrastructure remain ready.
- Warm standby: scaled-down environment is continuously available.
- Hot standby / active-active: fastest recovery potential, highest cost and complexity.

The right strategy is determined by business impact, data semantics and tested recovery capability—not by a provider's marketing label.

## 6. Backup and restore design

A robust plan includes:
- Automated backups and point-in-time recovery where supported.
- Independent copies across failure domains or accounts/projects.
- Immutable or protected retention to resist accidental deletion and ransomware.
- Encryption and restricted backup administration.
- Documented retention and legal hold requirements.
- Periodic restore tests that measure actual RTO and data correctness.

Replication is not a backup: it can propagate corruption, deletion or malicious writes. A successful backup job is not evidence that restore will work.

## 7. Failure detection and recovery

Use explicit health signals, synthetic user journeys and dependency-aware checks. Detection should distinguish a dead process from an unavailable dependency. Automatic failover can make incidents worse if health checks are noisy or both environments share the same failure.

A recovery runbook should identify:
1. Trigger and decision authority.
2. Impact assessment and communication.
3. Traffic isolation or failover action.
4. Data promotion, replay or restore steps.
5. Validation of critical user journeys.
6. Backlog and reconciliation handling.
7. Failback criteria and post-incident review.

## 8. Testing resilience

Test component failure, zone loss, regional recovery, expired credentials, unavailable DNS, exhausted quotas, corrupted data and operator error. Chaos experiments should be scoped, observable, reversible and approved; begin in non-production and define abort conditions.

Measure time to detect, time to mitigate, data loss, user impact and runbook accuracy. A failover exercise that only tests the load balancer is not a complete disaster-recovery test.

## 9. Trade-offs and common mistakes

- Redundancy increases cost and can introduce split-brain or consistency problems.
- Active-active requires conflict handling and careful write ownership.
- Backups need isolation and restore testing.
- Automatic failover reduces manual delay but can trigger on false positives.
- A second region is ineffective if identity, deployment or data dependencies remain single-region.

Common mistakes include confusing RTO with RPO, treating replication as backup, failing to test restoration, and designing to component availability rather than user journeys.

## 10. Interview questions and answers

### Q1. Distinguish availability, reliability, resilience and fault tolerance.
**Answer:** Availability measures whether a service is usable; reliability is the probability it performs correctly over time; resilience is its ability to withstand and recover from disruption; fault tolerance is continued operation despite specified faults. They overlap but are not interchangeable.

### Q2. What is the difference between redundancy and fault tolerance?
**Answer:** Redundancy provides duplicate components or paths. Fault tolerance requires the system to detect or mask failures and continue within defined behavior. Duplicate components without independent failure domains or tested failover may not improve resilience.

### Q3. How do you calculate availability for serial dependencies?
**Answer:** If all independent components must work, approximate system availability as the product of component availabilities. Real dependencies may be correlated, so the calculation is a model rather than a guarantee.

### Q4. Explain RTO and RPO with an example.
**Answer:** RTO is the target time to restore service after disruption; RPO is the maximum acceptable data-loss interval. For example, an RPO of five minutes requires recovery data no more than five minutes behind the agreed point, while an RTO of one hour sets the restoration target.

### Q5. Compare backup, replication and high availability.
**Answer:** Backups provide recoverable points in time; replication maintains copies for availability or locality; high availability uses redundancy and failover to reduce interruption. Replication may propagate corruption, so it does not replace backup.

### Q6. What is a single point of failure?
**Answer:** A component or dependency whose failure causes unacceptable service loss. Find them by tracing the full dependency graph, including DNS, identity, networking, databases, secrets, deployment systems and operators.

### Q7. Compare active-active and active-passive recovery.
**Answer:** Active-active serves traffic from multiple locations and may reduce failover time but adds consistency and conflict complexity. Active-passive has a standby target that must be promoted or activated, often with simpler normal operation but longer recovery.

### Q8. What is a quorum, and why does it matter?
**Answer:** A quorum is the minimum set of votes or replicas required to make a decision safely. It prevents conflicting leaders in many distributed systems, but loss of quorum can make writes unavailable to preserve consistency.

### Q9. How should a disaster-recovery test be conducted?
**Answer:** Define scope and success criteria, verify backups and prerequisites, simulate the selected failure, execute runbooks, validate application and data integrity, measure RTO/RPO, record gaps and remediate. Test failback as well as failover.

### Q10. What is graceful degradation?
**Answer:** The system preserves critical functions while reducing nonessential capabilities when dependencies fail or capacity is constrained. Examples include serving cached data, disabling recommendations or queuing noncritical work.

### Q11. How can retry logic reduce availability?
**Answer:** Unbounded or synchronized retries amplify load on a failing dependency and cause cascading failure. Use deadlines, exponential backoff with jitter, retry budgets and idempotency; do not retry non-transient errors blindly.

### Q12. How do you choose between multi-zone and multi-region resilience?
**Answer:** Match the design to business impact, regional failure probability, RTO/RPO, data consistency, regulatory placement, cost and operational capability. Multi-region is not automatically necessary or safer for every workload.

## 11. Practical exercises

1. Define SLO, RTO and RPO for a payments API and a non-critical reporting service. Explain the business rationale.
2. Draw an active-passive multi-region design and mark all failover dependencies and shared failure domains.
3. Write a database restore runbook, including point-in-time selection, validation, application cutover and rollback.
4. Plan a controlled zone-failure game day. Define hypotheses, blast radius, telemetry, abort criteria and success measures.

## Key takeaways

- Reliability objectives must be defined in terms of user-visible behavior.
- Redundancy only helps when failure domains are independent and failover is tested.
- RTO and RPO are business requirements translated into technical recovery design.
- Backups, restore exercises and operational runbooks are essential parts of architecture.

## Further reading

- [Google SRE Book — Embracing Risk](https://sre.google/sre-book/embracing-risk/)
- [NIST SP 800-34 Rev. 1 — Contingency Planning Guide](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
- [NIST SP 800-209 — Storage Infrastructure Security](https://csrc.nist.gov/pubs/sp/800/209/final)
