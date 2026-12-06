# 03. System Design Estimation and Capacity Planning

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Capacity decisions based only on registered-user counts are misleading. Ten million registered accounts may generate modest traffic, while a smaller active user base can create sharp bursts, large media transfers or expensive fan-out.

**Chapter goal:** estimate workload and resource orders of magnitude before choosing components.

## 2. Core concepts and internal workings

### Workload model

Separate registered users, daily active users, concurrent users and request-generating actions. Estimate requests per user per day, read/write mix, burstiness, geographic distribution and background jobs. State whether numbers represent average, peak or a design safety margin.

### Request rate and concurrency

Average requests per second = daily requests divided by 86,400. Peak RPS requires an explicit peak-to-average factor or measured traffic curve. Little’s Law relates concurrency, throughput and time in system: L = λW. Use consistent units and do not confuse active connections with requests executing at once.

### Storage and retention

Estimate records per day × average stored bytes × retention period, then add indexes, replicas, metadata, object versions and growth. Distinguish logical payload size from physical storage footprint. Compression and deduplication are workload-dependent, not guaranteed savings.

### Bandwidth and data transfer

Multiply request rate by average bytes transferred for inbound and outbound estimates. Large responses, images, video and fan-out can dominate API payloads. Calculate egress separately from database I/O and include protocol overhead as a margin.

### Capacity headroom and validation

Estimate normal and peak load, then choose headroom based on burst shape, scaling delay, failure scenarios and cost. Validate assumptions with load tests and production telemetry. Recalculate after major product, data or traffic changes.

## 3. Design model

Keep a small assumptions ledger next to every estimate: input, source, unit, confidence and sensitivity. Calculate a low/base/high range rather than pretending uncertain values are exact. Identify the parameter that dominates the result; measuring that parameter usually has more value than refining insignificant decimals.

~~~mermaid
flowchart TD
  Users[Users and usage frequency] --> Requests[Daily request volume]
  Requests --> RPS[Average and peak RPS]
  RPS --> Concurrency[Concurrency and connection estimate]
  Users --> Data[Data generated per day]
  Data --> Retention[Retention and growth]
  RPS --> Bandwidth[Ingress and egress]
  Concurrency --> Capacity[Capacity and headroom]
  Retention --> Capacity
  Bandwidth --> Capacity
  Capacity --> Test[Load test and revise assumptions]
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

Assume 2 million daily active users each perform 20 API actions per day: 40 million requests/day, or about 463 average RPS. If the measured peak-to-average factor is 6, plan around 2,778 peak RPS before adding explicit failover headroom. If 5% of requests create a 2 KB record, daily logical writes are 2 million × 20 × 5% = 2 million records, roughly 4 GB/day before indexes, replication and storage overhead. These are illustrative assumptions, not a sizing recommendation.

~~~mermaid
sequenceDiagram
  participant U as Usage Model
  participant C as Capacity Calculator
  participant S as Sizing Sheet
  participant T as Load Test
  U->>C: DAU, actions, payload sizes
  C->>S: Average / peak RPS and storage
  S->>T: Proposed capacity and headroom
  T-->>S: Measured saturation and latency
  S-->>C: Update assumptions and estimates
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Headroom vs. cost | More spare capacity absorbs bursts and failures but increases idle spend. |
| Overprovisioning vs. autoscaling | Autoscaling reduces steady-state waste but has reaction delay and may not protect a sudden burst. |
| Average vs. tail workload | Average values hide peaks; use distributions and peak windows for capacity decisions. |
| Exact estimates vs. ranges | Ranges communicate uncertainty honestly and reveal which assumptions need measurement. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Using total registered users as concurrent users.
- Dividing daily traffic by seconds and calling it peak RPS.
- Ignoring response size, egress, retries and background processing.
- Forgetting indexes, replicas, backups and retention when estimating storage.
- Assuming autoscaling reacts instantly.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. What is the difference between throughput and concurrency?

**Answer:** Throughput is completed work per unit time; concurrency is work in progress at a point in time. Little’s Law connects average concurrency L, throughput λ and average time W: L = λW.

### Q2. Why estimate peak RPS rather than only average RPS?

**Answer:** Capacity and queueing behavior are driven by bursts and saturation. A system sized for average load may accumulate queues or violate latency objectives during peaks.

### Q3. How should uncertain estimates be presented?

**Answer:** State assumptions, units and confidence, provide low/base/high scenarios, and identify sensitivity. Replace assumptions with measured data as soon as it is available.

## 8. Practical exercises

1. Estimate API RPS, storage growth and outbound bandwidth for a service with 500,000 daily active users. State all usage and payload assumptions.
2. Use Little’s Law to estimate in-flight requests at 1,200 requests/second and 250 ms average time in system. Explain why this is not the same as total open TCP connections.

For each exercise, include assumptions, a diagram, a brief decision record and at least one failure scenario. A useful answer explains why the design satisfies the requirements and what it deliberately does not optimize.

## 9. Key takeaways

- Start from requirements, workload and invariants rather than choosing technology first.
- Make ownership, contracts and authoritative state explicit.
- Understand the mechanism, not only the component's marketing-level purpose.
- Evaluate normal behavior, tail behavior and failure recovery.
- Prefer the simplest design that satisfies the stated constraints; add distribution or operational complexity only when justified.
- Measure the system and revisit assumptions as real workloads become visible.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
