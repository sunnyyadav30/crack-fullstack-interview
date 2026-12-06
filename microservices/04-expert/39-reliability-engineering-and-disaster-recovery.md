# 39. Reliability Engineering and Disaster Recovery

## Learning objectives
- Define SLIs, SLOs, SLAs and error budgets.
- Design service and user-journey reliability measures.
- Understand incident response and postmortems.
- Explain RTO, RPO, backup and regional recovery.
- Apply chaos engineering and resilience validation.

## 1. Reliability as a user outcome

A service may report 99.99% uptime while a user workflow fails because a downstream dependency, identity provider or broker is unavailable. Measure critical user journeys as well as individual services.

## 2. SLIs, SLOs and SLAs

- SLI: a measured indicator, such as successful request ratio or p99 latency.
- SLO: a target for an SLI over a time window.
- SLA: an external agreement with consequences when commitments are missed.
- Error budget: tolerated unreliability implied by the SLO.

Example: 99.9% of valid checkout requests complete successfully within a defined latency threshold over a rolling 30-day window. Define exclusions carefully and ensure measurement reflects user-visible outcomes.

## 3. Error budgets

An error budget balances feature delivery and reliability. If the budget is consumed quickly, teams may pause risky releases and invest in reliability. The policy should be explicit and shared, not used as a punitive metric.

## 4. Incident response

A mature incident process includes detection, triage, severity classification, incident command, mitigation, communication, recovery and learning.

Postmortems should be blameless and focus on contributing conditions, detection gaps, recovery friction and actionable prevention. Avoid assigning root cause to one person or writing recommendations without owners.

## 5. Disaster recovery metrics

- RTO: target time to restore service.
- RPO: acceptable data-loss window measured in time.

~~~mermaid
flowchart LR
  Primary[Primary Region] --> Replication[Data Replication]
  Replication --> Secondary[Recovery Region]
  Backup[Backups] --> Secondary
  Runbook[Failover Runbook] --> Secondary
~~~

A low RPO may require synchronous replication and higher latency; asynchronous replication has lag and potential data loss. A recovery region is not useful unless dependencies, identity, networking, secrets, DNS, capacity and operators are ready.

## 6. Backup and restore

Backups must be isolated from accidental deletion/ransomware, encrypted, retained according to policy and regularly restore-tested. Define point-in-time recovery, consistency across databases and replay of event streams. A backup's existence does not prove recoverability.

## 7. Multi-region strategies

- Active-passive: one region serves traffic, another is ready for failover.
- Active-active: multiple regions serve traffic, requiring conflict/consistency strategy.
- Pilot light/warm standby: partial capacity maintained in recovery region.

Choose based on RTO/RPO, data residency, latency, cost and application consistency. DNS failover alone does not handle split-brain writes or data conflicts.

## 8. Chaos engineering

A chaos experiment states a hypothesis, injects a controlled fault, measures behavior and has abort conditions. Start in test/staging or a limited production blast radius. Examples: dependency latency, instance termination, zone failure, broker unavailability and expired credentials.

## 9. Common mistakes
- SLOs based only on host uptime.
- No error-budget policy.
- Backups never restored.
- RTO/RPO not tested.
- Active-active without conflict strategy.
- DR plan ignores identity, secrets and external dependencies.
- Chaos tests without hypothesis or abort controls.
- Blameless postmortem replaced by vague action items.

## 10. Interview questions and answers

**Q1. SLI vs SLO vs SLA?**  
SLI is the measurement, SLO is the internal target, SLA is an external commitment with consequences.

**Q2. What is an error budget?**  
The allowed unreliability implied by the SLO over its measurement window.

**Q3. RTO vs RPO?**  
RTO is target recovery time; RPO is acceptable data-loss window.

**Q4. Active-active vs active-passive?**  
Active-active serves traffic in multiple regions and needs conflict/consistency design. Active-passive has a primary and a standby region, generally simpler but with failover delay.

**Q5. Why test restores?**  
To verify backup integrity, dependencies, credentials, procedures and actual recovery time rather than assuming files are usable.

**Q6. What makes chaos engineering responsible?**  
A hypothesis, bounded blast radius, observability, steady-state metrics, abort conditions and learning-oriented review.

## 11. Practical exercises
1. Define checkout SLIs and a 30-day SLO.
2. Calculate error budget for a 99.9% target.
3. Write incident response and postmortem templates.
4. Design DR for RTO 1 hour and RPO 5 minutes.
5. Run a controlled dependency-failure experiment and define abort conditions.

**Validation:** Include user-journey measurement, error-budget policy, tested restore and recovery dependencies.

## Key takeaways
- Reliability should be measured from user outcomes.
- SLOs guide engineering priorities and error budgets.
- RTO/RPO must be backed by tested procedures.
- Multi-region introduces data and split-brain complexity.
- Chaos engineering is controlled experimentation, not random disruption.

## Further reading
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
