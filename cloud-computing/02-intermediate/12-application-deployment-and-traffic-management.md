# 12. Application Deployment, Load Balancing and Traffic Management

## Learning objectives

By the end of this chapter, you should be able to:

- Understand deployment strategies, health checks, traffic distribution and safe release techniques.
- Explain the core components and how they interact.
- Apply the concepts to a realistic application architecture.
- Identify failure modes, security concerns and operational trade-offs.

## 1. Core concepts

A load balancer distributes requests across healthy targets using configured algorithms and health signals. Traffic management includes DNS, edge routing, TLS termination, service discovery and progressive delivery.

Rolling deployment replaces instances incrementally. Blue-green maintains two environments and switches traffic. Canary sends a small portion of traffic to a new version. Readiness checks determine whether an instance should receive traffic; liveness checks detect a process that should restart.

## 2. Architecture and practical application

```mermaid
flowchart LR
  C[Clients] --> LB[Load balancer]
  LB --> V1[Stable v1]
  LB -. canary .-> V2[Candidate v2]
  V1 --> M[Metrics and error rate]
  V2 --> M
```

## 3. Design considerations and trade-offs

Rolling deploys are resource-efficient but can mix versions. Blue-green enables fast switching but needs duplicate capacity and compatible data changes. Canary reduces blast radius but needs representative traffic and automated rollback signals.

A useful engineering decision should make its assumptions explicit: workload shape, latency target, availability objective, data sensitivity, operating capability and budget. Revisit the decision when those assumptions change.

## 4. Best practices

- Start from workload and business requirements rather than selecting a service by popularity.
- Prefer automation and repeatable configuration over manual console-only changes.
- Apply least privilege and encrypt data in transit and at rest where appropriate.
- Define health signals, ownership, backup/recovery and cost visibility before production.
- Test failure and recovery paths; a documented design is not proof that recovery works.

## 5. Interview questions

1. **Liveness vs readiness?** Explain the underlying concept, the decision criteria and one production example.
2. **What are the main trade-offs?** Discuss performance, cost, reliability, security and operational complexity rather than giving a one-sided answer.
3. **How would you design this for production?** State assumptions, identify dependencies and failure domains, then explain monitoring and recovery.

## 6. Practical exercises

1. Plan a zero-downtime API release with backward-compatible schema migration, canary metrics, rollback criteria and health checks.
2. Draw the architecture and mark trust boundaries, dependencies and likely failure points.
3. Write down two alternatives and explain why your selected design is appropriate for the stated workload.

## 7. Key takeaways

- Understand deployment strategies, health checks, traffic distribution and safe release techniques.
- The correct design depends on workload characteristics and explicit service objectives.
- Reliability, security, operations and cost must be considered together.

## Further reading

- Google SRE Workbook; Kubernetes probes and deployment concepts
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
