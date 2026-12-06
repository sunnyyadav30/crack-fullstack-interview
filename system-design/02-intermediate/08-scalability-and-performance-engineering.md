# 08. Scalability and Performance Engineering

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

A system can be fast at low load and collapse when queues grow, connection pools saturate or a shared dependency becomes the bottleneck. Scaling requires understanding the workload and the limiting resource.

**Chapter goal:** identify bottlenecks and scale system capacity without violating correctness or latency objectives.

## 2. Core concepts and internal workings

### Vertical and horizontal scaling

Vertical scaling increases resources on one node; horizontal scaling adds nodes and distributes work. Vertical scaling is operationally simple within hardware limits. Horizontal scaling improves capacity and resilience only when state, routing and coordination are designed for distribution.

### Statelessness and state placement

Stateless application instances make replacement and horizontal scaling easier. State can live in databases, distributed caches or client tokens. Session affinity can simplify some legacy systems but reduces flexibility and may create uneven load.

### Bottleneck analysis

Profile CPU, memory, disk I/O, network, locks, database queries, thread pools, connection pools and downstream quotas. Amdahl’s Law reminds us that a serial portion limits parallel speedup. Optimize the constrained resource rather than adding capacity indiscriminately.

### Latency, throughput and queueing

Throughput is completed work per time; latency is time in system. As utilization approaches saturation, queueing delay can rise sharply. Track P50/P95/P99 and queue depth, not only average latency. Little’s Law connects in-flight work, throughput and time.

### Load testing and autoscaling

Use realistic traffic shapes, data distributions and dependency behavior. Test ramp, steady state, burst, soak and failure scenarios. Autoscaling signals should reflect demand and saturation, while scale-out delay, warm-up, quotas and downstream capacity must be considered.

## 3. Design model

Establish a baseline, measure the bottleneck, form a hypothesis, change one major variable and repeat the same workload. Separate capacity of each tier. A horizontally scalable API tier can still overload a single database; scaling plans must include admission control and backpressure at shared dependencies.

~~~mermaid
flowchart TD
  Traffic[Workload] --> LB[Distribute requests]
  LB --> A1[Instance 1]
  LB --> A2[Instance 2]
  LB --> AN[Instance N]
  A1 --> Shared[Shared state / dependencies]
  A2 --> Shared
  AN --> Shared
  Shared --> Metrics[Latency, saturation, queue depth]
  Metrics --> Scale[Scale, shed load or optimize]
  Scale --> LB
~~~

The diagram is a reasoning model, not a prescription for a particular vendor. In a real design, annotate component ownership, data durability, trust boundaries, timeout behavior and the location of retries. Every arrow should represent a defined interaction with a contract and failure behavior.

## 4. Worked system design example

A read-heavy catalog API has low CPU but high database latency. Adding application instances increases concurrent database queries and makes the database slower. Query plans reveal an unindexed filter; adding the correct index reduces query time. A cache can then absorb repeated hot reads. The order matters: scale the actual bottleneck and avoid increasing pressure on a constrained dependency.

~~~mermaid
sequenceDiagram
  participant LB as Load Balancer
  participant A as App Fleet
  participant DB as Database
  LB->>A: Distribute requests
  A->>DB: Execute query
  DB-->>A: Rising queue / latency
  A-->>LB: Slow responses
  LB->>A: Continue routing (no capacity gain)
  Note over A,DB: Fix the constrained tier before scaling callers
~~~

For this example, keep the authoritative state distinct from derived state. Identify what the caller is promised at each step, what can be retried, and how an operator can diagnose a stuck or failed operation.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Vertical vs. horizontal | Vertical is simpler until resource ceilings; horizontal needs distribution and state-management design. |
| High utilization vs. headroom | High utilization improves cost efficiency but leaves less room for bursts and failover. |
| Caching vs. source load | Caching reduces repeated reads but introduces staleness and invalidation complexity. |
| Autoscaling vs. admission control | Autoscaling adds capacity; admission control protects the system when capacity cannot grow fast enough. |

A sound decision is conditional: state the workload, consistency and operational assumptions under which the selected option is preferable. Revisit the choice when those assumptions change.

## 6. Failure modes and common mistakes

- Scaling the tier that is not the bottleneck.
- Using average latency and CPU while ignoring tail latency and queue depth.
- Assuming statelessness means the entire system has no state.
- Running load tests with unrealistic data or no downstream dependencies.
- Scaling callers without accounting for database and provider limits.

For production reviews, ask what happens on timeout, duplicate delivery, partial completion, overload, dependency loss, invalid input and recovery. A design that only explains the happy path is incomplete.

## 7. Interview questions and answers

### Q1. Does horizontal scaling always improve throughput?

**Answer:** No. It helps when work can be distributed and shared bottlenecks are not saturated. Coordination, locks, hot partitions and downstream limits can prevent linear scaling.

### Q2. What is the relationship between utilization and latency?

**Answer:** As a resource approaches saturation, queueing delay can grow non-linearly. A system near full utilization has little room for bursts or variability.

### Q3. How do you identify a bottleneck?

**Answer:** Correlate end-to-end latency with per-tier metrics, queue depth, resource saturation, database plans and traces. Change one suspected constraint and validate with a repeatable test.

## 8. Practical exercises

1. Design a load test for an API with a 1,000 RPS target. Define ramp-up, steady-state duration, traffic mix, data shape and success criteria.
2. A service has low CPU, high P99 latency and growing database connection wait. Explain the likely bottleneck and propose a safe investigation sequence.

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
