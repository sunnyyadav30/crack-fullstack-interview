# 23. Cloud Architecture Reviews and System Design Interviews

## Learning objectives

By the end of this chapter, you should be able to:

- Structure cloud architecture decisions and communicate trade-offs in senior engineering interviews and design reviews.
- Explain the core mechanisms and how they affect application behavior.
- Apply the concepts to a production-oriented architecture.
- Evaluate reliability, security, cost and operational trade-offs.

## 1. Core concepts and internal workings

A strong design begins with functional requirements, workload assumptions and measurable non-functional requirements. Estimate traffic, storage and growth; identify critical paths, dependencies, trust boundaries, failure domains and operational ownership.

Use an iterative design: clarify requirements, estimate scale, draw high-level components, trace critical requests, identify bottlenecks, define failure behavior, add security/observability, compare options and state trade-offs. Validate with load tests and failure exercises.

## 2. Architecture and practical application

For a URL shortener, discuss API, key generation, database access patterns, cache, analytics pipeline, abuse prevention, availability, regional strategy and cost. Avoid selecting cloud products before defining requirements.

## 3. Trade-offs and design decisions

There is rarely one universally correct architecture. Explain why choices fit the stated constraints, what they sacrifice and what evidence would trigger a redesign. Avoid overengineering beyond expected scale.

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

Structure cloud architecture decisions and communicate trade-offs in senior engineering interviews and design reviews. A strong answer should define the concept, explain its mechanism and connect it to a real workload.

### Q2. What trade-offs should an engineer evaluate?

There is rarely one universally correct architecture. Explain why choices fit the stated constraints, what they sacrifice and what evidence would trigger a redesign. Avoid overengineering beyond expected scale. Compare alternatives against workload requirements rather than assuming one pattern is universally best.

### Q3. How would you apply this in production?

Start with requirements and constraints, draw the request/data flow, identify failure domains and trust boundaries, then explain deployment, monitoring, recovery and cost controls.

### Q4. What common mistake should be avoided?

Treating a cloud feature as a substitute for sound application design, clear ownership and operational testing. Explain the specific failure mode and mitigation for this chapter's subject.

## 6. Practical exercises

1. Design a globally available image service. Include requirements, request flow, storage, CDN, processing queue, security, SLOs, DR and cost drivers.
2. Create an architecture diagram and annotate critical dependencies, trust boundaries and failure scenarios.
3. Compare at least two design alternatives in a decision record. Include assumptions, benefits, drawbacks and a condition that would change your decision.

## 7. Key takeaways

- Structure cloud architecture decisions and communicate trade-offs in senior engineering interviews and design reviews.
- Architecture decisions must be grounded in measurable requirements and explicit assumptions.
- Production readiness includes security, observability, recovery, cost and ownership—not just successful deployment.

## Further reading

- Google SRE Workbook; NIST reference architecture; system design fundamentals
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [Google Site Reliability Engineering](https://sre.google/books/)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
