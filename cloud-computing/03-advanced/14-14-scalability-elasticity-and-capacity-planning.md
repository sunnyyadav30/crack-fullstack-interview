# 14. Scalability, Elasticity and Capacity Planning

## Learning objectives

By the end of this chapter, you should be able to:

- Distinguish scalability from elasticity and plan capacity using workload measurements and bottleneck analysis.
- Explain the core mechanisms and how they affect application behavior.
- Apply the concepts to a production-oriented architecture.
- Evaluate reliability, security, cost and operational trade-offs.

## 1. Core concepts and internal workings

Vertical scaling increases resources on one node; horizontal scaling adds nodes. Elasticity adjusts capacity as demand changes. Stateless application tiers scale more easily; shared databases, locks, sessions and external dependencies often become bottlenecks.

Use load tests to measure throughput, latency percentiles, saturation and error rate. Autoscaling may use CPU, queue depth, request concurrency or custom business metrics. Include warm-up time, cooldown, minimum capacity and quota limits.

## 2. Architecture and practical application

```mermaid
flowchart LR
  D[Demand signal] --> P[Scaling policy]
  P --> C[Capacity change]
  C --> M[Metrics and stabilization]
  M --> P
```
Queue-based workers can scale on backlog age/depth; APIs may scale on concurrency and latency.

## 3. Trade-offs and design decisions

Autoscaling reacts after a signal and cannot prevent every overload. Scale-out can increase pressure on a database. Overprovisioning costs more; aggressive scale-in risks churn. Capacity planning includes headroom, growth forecasts and load-test validation.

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

Distinguish scalability from elasticity and plan capacity using workload measurements and bottleneck analysis. A strong answer should define the concept, explain its mechanism and connect it to a real workload.

### Q2. What trade-offs should an engineer evaluate?

Autoscaling reacts after a signal and cannot prevent every overload. Scale-out can increase pressure on a database. Overprovisioning costs more; aggressive scale-in risks churn. Capacity planning includes headroom, growth forecasts and load-test validation. Compare alternatives against workload requirements rather than assuming one pattern is universally best.

### Q3. How would you apply this in production?

Start with requirements and constraints, draw the request/data flow, identify failure domains and trust boundaries, then explain deployment, monitoring, recovery and cost controls.

### Q4. What common mistake should be avoided?

Treating a cloud feature as a substitute for sound application design, clear ownership and operational testing. Explain the specific failure mode and mitigation for this chapter's subject.

## 6. Practical exercises

1. Given a service's traffic curve and load-test results, propose scaling signals, thresholds, cooldowns and a safe maximum. Identify the first likely bottleneck.
2. Create an architecture diagram and annotate critical dependencies, trust boundaries and failure scenarios.
3. Compare at least two design alternatives in a decision record. Include assumptions, benefits, drawbacks and a condition that would change your decision.

## 7. Key takeaways

- Distinguish scalability from elasticity and plan capacity using workload measurements and bottleneck analysis.
- Architecture decisions must be grounded in measurable requirements and explicit assumptions.
- Production readiness includes security, observability, recovery, cost and ownership—not just successful deployment.

## Further reading

- Google SRE Book — Handling Overload; Kubernetes autoscaling concepts
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [Google Site Reliability Engineering](https://sre.google/books/)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
