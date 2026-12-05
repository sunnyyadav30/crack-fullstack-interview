# Chapter 19: Microservices Reliability Engineering: SLOs, Failure Handling and Disaster Recovery

## Learning objectives
- Explain the problem, guarantees and limitations of the approach.
- Trace the runtime behavior and identify critical state transitions.
- Design for failure, security, observability and safe operations.
- Evaluate alternatives using measurable requirements.

## 1. Concept and motivation

Reliability engineering turns availability expectations into measurable objectives and operational practice. SLIs measure service behavior; SLOs set targets; error budgets quantify tolerated unreliability. Disaster recovery plans restore service and data within agreed RTO and RPO.

A distributed system is only as reliable as the end-to-end behavior users experience. Local success does not guarantee workflow success: downstream dependencies, network partitions, resource exhaustion and version skew must be considered explicitly.

## 2. Internal workings

An availability SLI may be successful valid requests divided by eligible requests. A latency SLI may be requests completed under a threshold. Error-budget burn rate measures how quickly budget is consumed. RTO is maximum acceptable recovery time; RPO is maximum acceptable data loss window.

### Operational lifecycle

1. Establish identity, contract and resource/deadline budget.
2. Execute bounded work and record relevant state transitions.
3. Classify success, business rejection and infrastructure failure separately.
4. Emit correlated telemetry and preserve enough evidence for diagnosis.
5. Recover, reconcile or degrade according to documented policy.

## 3. Production scenario

Define SLOs for user journeys such as checkout, not merely each microservice. A dependency can meet its own uptime while the journey fails. Run incident response with severity, roles, timeline, mitigation, communication, recovery and blameless learning.

### Architecture flow

```mermaid
flowchart TD
 A[Incoming work] --> B[Validate identity and budget]
 B --> C[Execute bounded operation]
 C --> D[Persist result / emit outcome]
 D --> E[Observe and report]
 C -. dependency or resource failure .-> F[Contain, recover or degrade]
 F --> E
```

### Practical example

DR design includes backup policy, replication topology, failover authority, infrastructure-as-code, secret/config recovery, DNS/traffic switching, data validation and failback. Test restores and regional failover; an untested backup is an assumption, not a recovery capability.

```ts
undefined
```

This is a focused illustration. A production implementation also needs configuration validation, typed failure handling, tests, structured telemetry, secrets management and operational ownership.

## 4. Failure modes and edge cases

Multi-region active-active improves some availability goals but adds conflict resolution, routing and operational complexity. Backups protect against corruption only if immutable/isolated and restore-tested. Replication can copy accidental deletion or ransomware.

Explicitly test: slow dependency; unavailable dependency; duplicate or concurrent work; process termination at a commit boundary; partial rollout with mixed versions; resource exhaustion; and recovery after the fault is removed. Document which outcomes are safe to retry, which require reconciliation and which must fail closed.

## 5. Design choices and trade-offs

Set objectives from business needs, allocate error budgets, run game days, test backup restoration and document degraded modes. Reliability is a product and organizational property, not a replica count.

| Concern | Questions to answer |
|---|---|
| Correctness | What is authoritative? Which invariants must never be violated? |
| Latency | What is the end-to-end budget, including fan-out and queueing? |
| Availability | What can degrade, and what must fail explicitly? |
| Capacity | What resource saturates first, and how is overload rejected? |
| Security | Who is the caller, what may it do, and what data may cross the boundary? |
| Operations | Who is on call? How are rollout, rollback, recovery and audit performed? |

## 6. Best practices
- Define measurable objectives and explicit ownership.
- Bound concurrency, time, memory, payload size and queue growth.
- Separate business errors from transport and infrastructure failures.
- Use least privilege, secret rotation and data minimization.
- Instrument user journeys and dependency behavior with correlated telemetry.
- Exercise recovery procedures before an incident.

## 7. Common mistakes
1. Treating infrastructure automation as a substitute for application-level correctness.
2. Measuring only average latency and missing tail behavior.
3. Creating alerts without a user-impact hypothesis or response runbook.
4. Assuming a healthy process is ready to receive production traffic.
5. Failing to test mixed-version deployments and recovery paths.

## 8. Interview questions and answers

### Q1. What problem does this discipline solve?

**Answer:** Reliability engineering turns availability expectations into measurable objectives and operational practice. SLIs measure service behavior; SLOs set targets; error budgets quantify tolerated unreliability. Disaster recovery plans restore service and data within agreed RTO and RPO. The mechanism is useful only when it supports a measurable user or business requirement; otherwise it adds cost and failure modes.

### Q2. Walk through its internal behavior.

**Answer:** An availability SLI may be successful valid requests divided by eligible requests. A latency SLI may be requests completed under a threshold. Error-budget burn rate measures how quickly budget is consumed. RTO is maximum acceptable recovery time; RPO is maximum acceptable data loss window. The key is to understand the state transitions and boundaries where work can be delayed, duplicated, rejected or partially completed.

### Q3. What is the most dangerous failure mode?

**Answer:** Multi-region active-active improves some availability goals but adds conflict resolution, routing and operational complexity. Backups protect against corruption only if immutable/isolated and restore-tested. Replication can copy accidental deletion or ransomware. The highest-risk case is often ambiguity: a caller cannot tell whether a remote side effect committed. Design explicit idempotency, outcome lookup or reconciliation for that case.

### Q4. How would you make the design observable?

**Answer:** Instrument request rate, latency distributions, errors and saturation, plus domain-specific state and dependency signals. Propagate trace context, use bounded-cardinality metric labels and define alerts around SLO impact.

### Q5. How do you test it under failure?

**Answer:** Inject latency, connection loss, process termination, duplicate requests/messages and resource pressure. Assert business invariants and recovery behavior, not just that an exception was thrown.

### Q6. What are the trade-offs?

**Answer:** Set objectives from business needs, allocate error budgets, run game days, test backup restoration and document degraded modes. Reliability is a product and organizational property, not a replica count. Choose based on workload, consistency, latency, blast radius, cost and team operational maturity.

### Q7. What security controls are required?

**Answer:** Authenticate user and workload identities, authorize at the resource owner, apply least privilege, validate untrusted input, protect secrets, encrypt traffic and avoid logging sensitive payloads.

### Q8. How would you operate this in production?

**Answer:** Define service ownership, dashboards, SLOs, alerts, runbooks, capacity thresholds, release gates, rollback and recovery tests. Review incidents and remove recurring failure causes.

### Q9. When is a simpler design preferable?

**Answer:** When the additional isolation, scale or deployment flexibility is not needed, a modular monolith or platform-native primitive may provide the required properties with lower operational burden.

### Q10. How would you prove the implementation is safe to release?

**Answer:** Combine automated unit, component, integration and contract tests with security checks, load/fault tests, migration compatibility checks and a progressive rollout monitored against user-facing SLOs.

## 9. Practical exercises
1. Draw the request/resource/state flow and mark trust boundaries, capacity limits and failure points.
2. Implement a small representative service or policy with typed errors and structured telemetry.
3. Create automated tests for success, authorization denial, timeout, dependency outage and process restart.
4. Run a load or fault experiment; record p50/p95/p99, saturation and recovery behavior.
5. Write an operational runbook with detection, mitigation, recovery and validation steps.

**Completion criteria:** the design is testable, failure behavior is explicit, security is enforced at the correct boundary, telemetry supports diagnosis, and trade-offs are documented.

## 10. Key takeaways
- Design for the failure modes inherent in independent processes.
- Measure end-to-end behavior and preserve business invariants.
- Bound resource consumption and make recovery deliberate.
- Operational readiness is part of the architecture.

## References
- https://sre.google/sre-book/table-of-contents/
- https://opentelemetry.io/docs/
- https://microservices.io/patterns/index.html


## Deep dive: turn reliability targets into engineering controls

### SLI, SLO and error budget

An **SLI** measures user-visible behavior, such as successful valid checkouts divided by eligible checkout attempts. An **SLO** sets a target over a window, such as 99.9% successful attempts over 30 days. The **error budget** is the allowed failure fraction: 0.1% at 99.9%.

Define exclusions carefully. Do not exclude real dependency failures as "invalid requests". A latency SLI may count requests completed under a threshold rather than average latency, because averages hide slow tails.

### Error-budget burn rate

Burn rate compares current failure rate with the rate that would consume the budget over its window. Fast-burn alerts identify incidents that threaten the objective before the full monthly budget is exhausted. Multi-window alerts distinguish severe short outages from persistent regressions. An exhausted budget can justify pausing risky feature releases and prioritizing reliability work.

### RTO and RPO

- **RTO:** target maximum duration to restore service after disruption.
- **RPO:** target maximum data loss measured in time.

A 2-hour RTO and 15-minute RPO mean the recovery plan must restore capability within two hours and recover data no older than 15 minutes. Backup/replication design and restore tests must support those targets.

### Recovery design

1. Backup schedule, encryption, immutability and retention.
2. Replication topology and authoritative write region.
3. Infrastructure/configuration/secrets recovery.
4. Traffic/DNS failover and operator authority.
5. Data validation and reconciliation.
6. Application dependency ordering and degraded mode.
7. Failback procedure and split-brain prevention.

Replication may copy accidental deletion or corruption. Backups should be isolated from ordinary production credentials and restore-tested.

### Incident management lifecycle

Detect → declare severity → assign commander/communications/operations roles → mitigate customer impact → restore → validate correctness and reconcile delayed work → communicate resolution → conduct blameless review → track corrective actions. Stabilization and clear ownership matter more than perfect root-cause certainty during an incident.

### Example service objective

For checkout, define eligible requests, success criteria, latency threshold, window and source. Count success only when the business outcome is confirmed, not simply when HTTP 200 is returned. This prevents a service from meeting availability objectives while orders never reserve stock.

### Interview deep dive

**Q11. Why should SLOs be user-journey based?** A flow can fail while every service health endpoint is green. End-to-end objectives include routing, dependencies and business completion.

**Q12. RTO versus RPO?** RTO limits restoration time; RPO limits data loss. Failover/automation supports RTO; backup frequency, replication and log recovery support RPO.

**Q13. Why aren't replicated databases enough for DR?** Replication can copy corruption/deletion and share regional blast radius. You need isolated backups, restore tests, config/secret recovery and failover/failback procedures.

**Q14. What makes a blameless postmortem useful?** It reconstructs conditions and contributing factors, assigns improvements with owners/dates and verifies outcomes. It avoids individual blame that hides systemic causes.
