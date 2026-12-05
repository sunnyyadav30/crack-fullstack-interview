# 02. Cloud Characteristics, Benefits, Limitations and Trade-offs

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the properties that distinguish cloud services and evaluate benefits against operational, financial and organizational costs.
- Explain the core components and how they interact.
- Apply the concepts to a realistic application architecture.
- Identify failure modes, security concerns and operational trade-offs.

## 1. Core concepts

Cloud value comes from abstraction, automation, shared infrastructure and measured consumption—not from location alone.

Evaluate agility, variable capacity, managed capabilities and geographic reach against lock-in, outages, skills, compliance, latency and cost variability.

## 2. Architecture and practical application

A team provisions preview environments per pull request, tags resources by owner and automatically destroys them after merge. The workflow improves lead time, but forgotten environments create waste.

## 3. Design considerations and trade-offs

Use a workload scorecard: demand variability, latency, data locality, regulatory constraints, service maturity, portability, skills and total cost of ownership.

A useful engineering decision should make its assumptions explicit: workload shape, latency target, availability objective, data sensitivity, operating capability and budget. Revisit the decision when those assumptions change.

## 4. Best practices

- Start from workload and business requirements rather than selecting a service by popularity.
- Prefer automation and repeatable configuration over manual console-only changes.
- Apply least privilege and encrypt data in transit and at rest where appropriate.
- Define health signals, ownership, backup/recovery and cost visibility before production.
- Test failure and recovery paths; a documented design is not proof that recovery works.

## 5. Interview questions

1. **Cloud adoption is not an automatic cost reduction; elasticity requires application support; managed services trade operational burden for dependency; shared responsibility never disappears.?** Explain the underlying concept, the decision criteria and one production example.
2. **What are the main trade-offs?** Discuss performance, cost, reliability, security and operational complexity rather than giving a one-sided answer.
3. **How would you design this for production?** State assumptions, identify dependencies and failure domains, then explain monitoring and recovery.

## 6. Practical exercises

1. When is cloud economically attractive? How do elasticity and scalability differ? Name two hidden cloud costs.
2. Draw the architecture and mark trust boundaries, dependencies and likely failure points.
3. Write down two alternatives and explain why your selected design is appropriate for the stated workload.

## 7. Key takeaways

- Explain the properties that distinguish cloud services and evaluate benefits against operational, financial and organizational costs.
- The correct design depends on workload characteristics and explicit service objectives.
- Reliability, security, operations and cost must be considered together.

## Further reading

- Compare cloud and on-premises for a steady workload and a seasonal workload. Build a decision matrix and justify the recommendation.
- [NIST Cloud Computing publications](https://csrc.nist.gov/publications)
- [CNCF Cloud Native Glossary](https://glossary.cncf.io/)
