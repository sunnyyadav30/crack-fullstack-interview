# 19. Cloud Observability, SRE and FinOps

## Learning objectives

- Distinguish monitoring from observability and use metrics, logs and traces together.
- Define SLIs, SLOs, SLAs and error budgets for user-facing services.
- Apply incident response, alerting and reliability engineering practices.
- Build cost visibility, allocation, optimization and unit-economics feedback loops.

## 1. Monitoring and observability

Monitoring evaluates known conditions using metrics, logs and alerts. Observability is the ability to infer internal system state from emitted evidence and investigate unknown failure modes.

Three common telemetry signals:
- **Metrics:** numeric time series such as request rate, latency, errors, CPU and queue age.
- **Logs:** timestamped event records, ideally structured and correlated.
- **Traces:** spans showing a request's path across services and dependencies.

```mermaid
flowchart TB
  APP[Application and infrastructure] --> M[Metrics]
  APP --> L[Structured logs]
  APP --> T[Distributed traces]
  M --> O[Telemetry backend]
  L --> O
  T --> O
  O --> DASH[Dashboards and investigation]
  O --> ALERT[Actionable alerts]
```

Use consistent service names, environment labels, trace IDs and deployment versions. Avoid high-cardinality metric labels such as raw user IDs or request IDs.

## 2. SLIs, SLOs and SLAs

- **SLI:** a quantitative measure of service behavior, such as successful requests divided by eligible requests.
- **SLO:** a target for an SLI over a time window, such as 99.9% successful requests over 30 days.
- **SLA:** an agreement with users/customers that may include remedies if commitments are missed.

Example: for a read API, define availability as successful valid requests divided by all eligible valid requests. Exclude client errors only when the definition is justified and documented. Define latency separately, such as the percentage of requests completing under a threshold.

Averages are insufficient for latency-sensitive services. Track p50, p95 and p99 and ensure the measurement population is representative.

## 3. Error budgets and reliability decisions

An error budget is the amount of unreliability permitted by the SLO. For a 99.9% SLO over a 30-day window, the budget is 0.1% of eligible requests or equivalent time-based allowance, depending on the SLI.

Use the budget to guide release risk:
- Healthy budget: continue planned delivery while maintaining safeguards.
- Rapid burn: investigate and reduce risky changes.
- Exhausted budget: prioritize reliability work and consider pausing risky releases according to team policy.

Error budgets are a decision framework, not a substitute for judgment or incident response.

## 4. Alerting and incident management

An alert should be actionable, have an owner and indicate user or business impact. Prefer symptom-based alerts (availability, latency, queue age, failed transactions) over pages for every CPU spike.

Incident response should define:
- Severity and incident commander.
- Communication channel and stakeholder updates.
- Triage, mitigation and decision log.
- Recovery validation and customer impact.
- Blameless post-incident review with tracked actions.

Runbooks should explain diagnosis, safe mitigation, escalation and rollback. Avoid alerts that nobody can act on or that repeatedly fire without new information.

## 5. Reliability engineering practices

- Capacity and load testing against realistic traffic.
- Dependency timeouts, retries, circuit breakers and bulkheads.
- Redundancy, backup and recovery testing.
- Progressive delivery and automated rollback signals.
- Game days and controlled failure experiments.
- Toil reduction through automation.
- Post-incident learning focused on system conditions, not blame.

Measure reliability from the user journey. Infrastructure health alone may not reveal broken checkout, delayed data processing or lost asynchronous work.

## 6. FinOps: cloud financial operations

FinOps is a collaborative operating practice that brings engineering, finance and business teams together to maximize the value of cloud spend. It is not simply cost cutting.

Core lifecycle:
1. **Inform:** allocate and understand cost.
2. **Optimize:** improve usage, architecture and commercial efficiency.
3. **Operate:** establish budgets, ownership, forecasting and continuous accountability.

Useful practices:
- Tag or otherwise allocate spend by product, team, environment and owner.
- Use budgets and anomaly detection with clear alert routing.
- Right-size from observed utilization and performance objectives.
- Schedule or shut down non-production resources when safe.
- Use storage lifecycle and retention policies.
- Evaluate commitment discounts against stable baseline demand.
- Track data transfer, managed-service requests and idle resources.
- Include reliability and security costs in architecture trade-offs.

## 7. Unit economics and cost per outcome

Aggregate spend can hide inefficient products. Define a unit metric such as cost per 1,000 API requests, per active customer, per processed event or per successful transaction.

Example: if a service costs $12,000 per month and processes 6 million successful transactions, cost per transaction is:

`$12,000 / 6,000,000 = $0.002`

Compare unit cost with latency, availability and business value. A cheaper architecture that causes more failed transactions may be more expensive in business terms.

## 8. Observability and cost together

Telemetry itself has a cost. Control log volume, retention and cardinality; sample traces intelligently; retain high-value audit records according to compliance requirements. Do not reduce critical security or incident telemetry simply to lower ingestion cost.

Connect cost to architecture: cross-region replication, chatty service calls, over-provisioned clusters and excessive data scans often appear in both performance and financial telemetry.

## 9. Common mistakes

- Treating dashboards as observability without useful context or correlation.
- Paging on infrastructure metrics with no user-impact interpretation.
- Defining SLOs without a precise eligible-request population.
- Using averages that hide tail latency.
- Blaming individuals instead of addressing systemic incident causes.
- Optimizing cost without accounting for reliability and engineering time.
- Relying on tags without validating coverage and ownership.
- Deleting useful logs indiscriminately to reduce telemetry cost.

## 10. Interview questions and answers

### Q1. Distinguish monitoring and observability.
**Answer:** Monitoring checks known conditions through dashboards and alerts. Observability is the ability to infer internal system state from emitted telemetry such as metrics, logs and traces, including questions not anticipated in advance.

### Q2. Compare metrics, logs and traces.
**Answer:** Metrics are numerical time series suited to trends and alerting; logs are discrete events with context; traces connect spans across a request path. Correlation among all three speeds diagnosis.

### Q3. What is an SLI, SLO and SLA?
**Answer:** An SLI is a measured indicator of service behavior; an SLO is an internal target for that indicator over a window; an SLA is a formal agreement that may include consequences. SLOs should reflect user experience.

### Q4. What is an error budget?
**Answer:** It is the tolerated unreliability implied by an SLO over a period. Teams use it to balance release velocity and reliability investment; repeated budget exhaustion should trigger risk reduction.

### Q5. How should alerts be designed?
**Answer:** Alert on user-impacting symptoms and actionable conditions, not every metric fluctuation. Include severity, ownership, runbook and deduplication; use multi-window burn-rate alerts for fast and slow SLO degradation where appropriate.

### Q6. What is cardinality in metrics, and why can it be dangerous?
**Answer:** Cardinality is the number of distinct label combinations. Unbounded labels such as user IDs or request IDs create excessive time series, cost and query load. Keep high-cardinality identifiers in logs or traces.

### Q7. What is distributed tracing useful for?
**Answer:** It shows the sequence and timing of operations across services, revealing where latency or errors occur. Propagate trace context and sample intelligently while preserving enough data for critical paths.

### Q8. Explain toil in SRE.
**Answer:** Toil is repetitive, manual, automatable operational work that scales with service growth and provides little enduring value. SRE teams reduce toil through engineering and automation while preserving necessary human judgment.

### Q9. What is FinOps?
**Answer:** FinOps is an operating practice that brings engineering, finance and business teams together to maximize technology value through shared cost visibility, accountability, forecasting and optimization.

### Q10. How do you optimize cloud cost without harming reliability?
**Answer:** Start with unit economics and workload profiles, then remove idle resources, right-size, improve storage lifecycle and commitments where predictable. Validate changes against latency, availability, capacity headroom and recovery requirements.

### Q11. Why is cost allocation important?
**Answer:** Tags, accounts/projects and ownership metadata connect spend to products and teams. Reliable allocation enables showback, prioritization and accountability; shared platform costs need a transparent allocation method.

### Q12. What should an incident review contain?
**Answer:** User impact, timeline, contributing conditions, detection and response gaps, what went well, corrective actions with owners and due dates, and learning without blame. Actions should improve system defenses rather than merely remind individuals.

## 11. Practical exercises

1. Define SLIs and SLOs for a web API and asynchronous worker. Specify eligible events, time windows and error-budget policy.
2. Design a dashboard with request rate, error rate, latency percentiles, saturation, queue age and business completion.
3. Write an incident runbook for elevated API latency caused by database connection exhaustion.
4. Build a monthly FinOps review: allocate spend, identify anomalies, calculate cost per successful transaction and propose optimizations with risk controls.

## Key takeaways

- Metrics, logs and traces are complementary evidence for understanding distributed systems.
- SLOs and error budgets connect reliability engineering to product decisions.
- Alerts and runbooks should focus on actionable user impact.
- FinOps optimizes value and unit economics, not just the monthly invoice.

## Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [FinOps Framework](https://www.finops.org/framework/)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
