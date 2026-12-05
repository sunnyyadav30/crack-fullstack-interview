# 06. Cloud Regions, Availability Zones and Global Infrastructure

## Learning objectives

By the end of this chapter, you should be able to:

- Design resource placement with an understanding of regions, zones, edge locations and geographic failure domains.
- Explain the core components and how they interact.
- Apply the concepts to a realistic application architecture.
- Identify failure modes, security concerns and operational trade-offs.

## 1. Core concepts

A region is a geographic area containing provider infrastructure. Availability zones are isolated locations within a region, designed to reduce correlated failures. Edge locations place selected services closer to users. Exact semantics and service availability vary by provider.

A multi-zone application distributes independent instances and dependencies across zones. A multi-region design adds geographic resilience but requires decisions about replication, consistency, routing, failover and data residency.

## 2. Architecture and practical application

```mermaid
flowchart TB
  G[Global users] --> E[Global edge / DNS]
  E --> R1[Region A]
  E --> R2[Region B]
  subgraph R1
    Z1[Zone A1] --- Z2[Zone A2]
  end
  subgraph R2
    Z3[Zone B1] --- Z4[Zone B2]
  end
```

## 3. Design considerations and trade-offs

More zones can improve fault isolation but do not protect against regional failures. Multi-region improves geographic recovery but increases data replication, consistency, cost and operational complexity. Verify service-specific zone and region behavior.

A useful engineering decision should make its assumptions explicit: workload shape, latency target, availability objective, data sensitivity, operating capability and budget. Revisit the decision when those assumptions change.

## 4. Best practices

- Start from workload and business requirements rather than selecting a service by popularity.
- Prefer automation and repeatable configuration over manual console-only changes.
- Apply least privilege and encrypt data in transit and at rest where appropriate.
- Define health signals, ownership, backup/recovery and cost visibility before production.
- Test failure and recovery paths; a documented design is not proof that recovery works.

## 5. Interview questions

1. **What is an availability zone?** Explain the underlying concept, the decision criteria and one production example.
2. **What are the main trade-offs?** Discuss performance, cost, reliability, security and operational complexity rather than giving a one-sided answer.
3. **How would you design this for production?** State assumptions, identify dependencies and failure domains, then explain monitoring and recovery.

## 6. Practical exercises

1. Design a three-tier service across two zones. Then identify what changes to tolerate a full regional outage, including database recovery and DNS/traffic failover.
2. Draw the architecture and mark trust boundaries, dependencies and likely failure points.
3. Write down two alternatives and explain why your selected design is appropriate for the stated workload.

## 7. Key takeaways

- Design resource placement with an understanding of regions, zones, edge locations and geographic failure domains.
- The correct design depends on workload characteristics and explicit service objectives.
- Reliability, security, operations and cost must be considered together.

## Further reading

- Provider global infrastructure documentation; NIST SP 500-292
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
