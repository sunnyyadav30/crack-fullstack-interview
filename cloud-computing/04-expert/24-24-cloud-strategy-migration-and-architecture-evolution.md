# 24. Cloud Strategy, Migration and Architecture Evolution

## Learning objectives

By the end of this chapter, you should be able to:

- Plan cloud adoption and workload migration as a business and engineering transformation, not a server relocation.
- Explain the core mechanisms and how they affect application behavior.
- Apply the concepts to a production-oriented architecture.
- Evaluate reliability, security, cost and operational trade-offs.

## 1. Core concepts and internal workings

A cloud strategy defines business outcomes, workload placement principles, operating model, security, skills, financial model and governance. Migration approaches often include rehost, replatform, refactor, repurchase, retain and retire; choice depends on value, risk and constraints.

Assess application dependencies, data gravity, licensing, compliance, performance, operational readiness and exit requirements. Migrate in waves, establish landing zones, test data transfer and rollback, validate performance and cost, and retire old infrastructure only after evidence-based acceptance.

## 2. Architecture and practical application

Example: rehost a legacy service to reduce data-center exit risk, replatform its database to a managed offering later, then refactor selected components when business value justifies the investment.

## 3. Trade-offs and design decisions

Rehosting is faster but may preserve technical debt. Refactoring can unlock cloud capabilities but costs more and adds delivery risk. A migration factory improves repeatability but must allow workload-specific exceptions.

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

Plan cloud adoption and workload migration as a business and engineering transformation, not a server relocation. A strong answer should define the concept, explain its mechanism and connect it to a real workload.

### Q2. What trade-offs should an engineer evaluate?

Rehosting is faster but may preserve technical debt. Refactoring can unlock cloud capabilities but costs more and adds delivery risk. A migration factory improves repeatability but must allow workload-specific exceptions. Compare alternatives against workload requirements rather than assuming one pattern is universally best.

### Q3. How would you apply this in production?

Start with requirements and constraints, draw the request/data flow, identify failure domains and trust boundaries, then explain deployment, monitoring, recovery and cost controls.

### Q4. What common mistake should be avoided?

Treating a cloud feature as a substitute for sound application design, clear ownership and operational testing. Explain the specific failure mode and mitigation for this chapter's subject.

## 6. Practical exercises

1. Create a migration plan for three workloads: a legacy monolith, a stateless API and an analytics pipeline. Prioritize waves and define success metrics, rollback and decommission criteria.
2. Create an architecture diagram and annotate critical dependencies, trust boundaries and failure scenarios.
3. Compare at least two design alternatives in a decision record. Include assumptions, benefits, drawbacks and a condition that would change your decision.

## 7. Key takeaways

- Plan cloud adoption and workload migration as a business and engineering transformation, not a server relocation.
- Architecture decisions must be grounded in measurable requirements and explicit assumptions.
- Production readiness includes security, observability, recovery, cost and ownership—not just successful deployment.

## Further reading

- AWS Cloud Adoption Framework (as one provider example); Google Cloud Architecture Framework; FinOps Framework
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [Google Site Reliability Engineering](https://sre.google/books/)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
