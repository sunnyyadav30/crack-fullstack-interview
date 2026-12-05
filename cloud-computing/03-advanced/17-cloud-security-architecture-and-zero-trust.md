# 17. Cloud Security Architecture, Shared Responsibility and Zero Trust

## Learning objectives

By the end of this chapter, you should be able to:

- Build a threat-aware cloud security model covering identities, networks, workloads, data and control planes.
- Explain the core mechanisms and how they affect application behavior.
- Apply the concepts to a production-oriented architecture.
- Evaluate reliability, security, cost and operational trade-offs.

## 1. Core concepts and internal workings

Security responsibilities are divided between provider and customer according to the service model. Zero Trust removes implicit trust based solely on network location and continuously evaluates identity, device/workload context and policy.

Establish identity boundaries, least privilege, strong authentication, segmentation, encryption, key management, hardened images, patching, logging and incident response. Protect control-plane credentials and CI/CD pipelines as high-value assets.

## 2. Architecture and practical application

Example: a workload receives a short-lived identity, accesses only one data resource, encrypts traffic, emits audit events and is deployed from signed, scanned artifacts.

## 3. Trade-offs and design decisions

Private networking is not a substitute for authorization. Encryption does not prevent misuse by an authorized identity. Security controls need ownership, monitoring and tested incident procedures.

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

Build a threat-aware cloud security model covering identities, networks, workloads, data and control planes. A strong answer should define the concept, explain its mechanism and connect it to a real workload.

### Q2. What trade-offs should an engineer evaluate?

Private networking is not a substitute for authorization. Encryption does not prevent misuse by an authorized identity. Security controls need ownership, monitoring and tested incident procedures. Compare alternatives against workload requirements rather than assuming one pattern is universally best.

### Q3. How would you apply this in production?

Start with requirements and constraints, draw the request/data flow, identify failure domains and trust boundaries, then explain deployment, monitoring, recovery and cost controls.

### Q4. What common mistake should be avoided?

Treating a cloud feature as a substitute for sound application design, clear ownership and operational testing. Explain the specific failure mode and mitigation for this chapter's subject.

## 6. Practical exercises

1. Threat-model a three-tier cloud application. Identify assets, trust boundaries, threats, preventive controls, detection and response.
2. Create an architecture diagram and annotate critical dependencies, trust boundaries and failure scenarios.
3. Compare at least two design alternatives in a decision record. Include assumptions, benefits, drawbacks and a condition that would change your decision.

## 7. Key takeaways

- Build a threat-aware cloud security model covering identities, networks, workloads, data and control planes.
- Architecture decisions must be grounded in measurable requirements and explicit assumptions.
- Production readiness includes security, observability, recovery, cost and ownership—not just successful deployment.

## Further reading

- NIST SP 800-207 Zero Trust Architecture; OWASP Cheat Sheet Series; NIST CSF
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [Google Site Reliability Engineering](https://sre.google/books/)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
