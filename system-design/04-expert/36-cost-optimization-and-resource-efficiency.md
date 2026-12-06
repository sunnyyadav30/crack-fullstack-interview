# 36. Cost Optimization and Resource Efficiency

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Infrastructure cost grows through compute, storage, data transfer, managed services, observability and operational overhead. Optimizing only the monthly bill can reduce reliability; ignoring unit economics can make a technically elegant system unsustainable.

**Chapter goal:** make architecture cost visible and optimize unit economics without violating reliability or performance goals.

## 2. Core concepts and internal workings

### Cost model and allocation

Identify fixed and variable costs by service, environment, tenant and workload. Allocate shared costs using measurable drivers such as requests, storage, compute time or active users. Tagging alone is not enough when shared infrastructure needs a fair allocation model.

### Unit economics

Track cost per request, transaction, active tenant, GB stored, video minute or completed workflow. Unit cost reveals whether growth improves efficiency or simply increases spend. Normalize for traffic mix and service quality.

### Compute and capacity efficiency

Right-size CPU and memory, use autoscaling with safe headroom, schedule non-production environments and evaluate reserved/committed capacity or interruptible compute for fault-tolerant jobs. Consider warm-up, scaling delay and failure-domain capacity.

### Storage, network and data lifecycle

Use lifecycle tiers for infrequently accessed data, compression and retention controls. Cross-region and internet egress can dominate costs. Cache and data locality may reduce transfer but introduce freshness and operational costs.

### FinOps and governance

Create budgets, anomaly detection, ownership and review cadences. Treat cost as an architectural quality attribute. Evaluate build-vs-buy and managed services using total cost of ownership, including staff time, on-call and compliance.

## 3. Architecture and execution model

Establish a baseline bill and allocate it to workloads. Track both absolute spend and unit cost alongside latency, availability and error budget. Prioritize large cost drivers, test changes against representative workloads and use guardrails to prevent a saving in one tier from creating larger costs elsewhere.

~~~mermaid
flowchart TD
  Usage[Workload usage and resource telemetry] --> Allocation[Allocate cost by service / tenant]
  Allocation --> Unit[Calculate unit economics]
  Unit --> Drivers[Identify dominant cost drivers]
  Drivers --> Options[Right-size / optimize / redesign]
  Options --> Test[Validate performance and reliability]
  Test --> Rollout[Roll out with budget guardrails]
  Rollout --> Review[Track savings and service quality]
~~~

Use the diagram to explain ownership and the control/data path. For a production design, add deployment boundaries, data classification, protocols, timeouts and recovery procedures where they affect the system's guarantees.

## 4. Worked system design example

A media platform sees storage and egress dominate spend. It separates hot originals, frequently accessed renditions and archival content into lifecycle tiers. It adds CDN caching for public immutable media and compresses selected formats. It measures cost per playback minute, cache hit ratio, origin egress and startup latency to ensure savings do not degrade user experience.

~~~mermaid
flowchart TD
  Usage[Resource and workload usage] --> Allocation[Allocate cost to service / tenant]
  Allocation --> Unit[Calculate cost per useful outcome]
  Unit --> Driver[Find dominant cost driver]
  Driver --> Change[Right-size, cache, tier or redesign]
  Change --> Quality[Validate latency and reliability]
  Quality -->|No regression| Adopt[Adopt and monitor savings]
  Quality -->|Regression| Revert[Rollback or revise]
~~~

This is an iterative engineering loop. A production architecture should be validated through workload tests, failure exercises, security review and operational evidence—not only design-time reasoning.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Reserved capacity vs. on-demand | Commitments reduce unit price for predictable baseline usage but can waste spend if demand or architecture changes. |
| Managed service vs. self-hosting | Managed services reduce operational labor but may have higher direct unit cost or lock-in. |
| Caching vs. infrastructure cost | Caching can reduce origin and egress costs but adds cache capacity and invalidation operations. |
| Data retention vs. storage savings | Shorter retention lowers cost but may conflict with legal, product, audit or recovery needs. |

A sound decision is conditional. State the workload, business invariants, failure assumptions and operational capabilities under which the selected option is preferable.

## 6. Failure modes and common mistakes

- Optimizing spend without measuring user-visible quality.
- Ignoring egress, logs, backups and idle non-production resources.
- Using average cost per request when workload mix varies widely.
- Buying commitments before understanding baseline utilization.
- Reducing redundancy without evaluating recovery objectives.

Review the design for partial completion, stale derived state, duplicate operations, overload, regional or dependency failure, security boundary bypass and recovery. Assign an owner to each operationally significant risk.

## 7. Interview questions and answers

### Q1. What is unit economics in system design?

**Answer:** It measures cost per meaningful unit of product output, such as request, transaction, tenant or playback minute. It helps compare architecture efficiency as workload grows.

### Q2. Why is the cheapest architecture not always the best?

**Answer:** A lower infrastructure bill may increase outages, latency, security risk or engineering toil. Cost must be evaluated alongside reliability, performance and total ownership.

### Q3. What is FinOps?

**Answer:** A collaborative operating model that brings engineering, finance and business teams together to understand cloud spend, assign ownership and make data-driven trade-offs.

## 8. Practical exercises

1. Create a cost model for an API product with compute, database, cache, object storage, egress and observability. Calculate cost per 1,000 successful requests.
2. A proposed change halves compute spend but increases database load and P99 latency. Define the evidence needed to accept or reject it.

For each exercise, produce a concise design brief, architecture diagram, critical data flow, decision record and failure/recovery analysis. State what you would measure after launch to validate the design.

## 9. Key takeaways

- Begin with product outcomes, invariants and workload assumptions.
- Make authoritative state and ownership boundaries explicit.
- Understand the internal mechanism and operational failure modes of each pattern.
- Evaluate architecture through measurable reliability, latency, security and cost outcomes.
- Prefer incremental, reversible decisions when uncertainty is high.
- Treat production validation and operational ownership as part of the design.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design for the workload. Make trade-offs explicit. Lead through evidence.**
