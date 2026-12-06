# 16. AWS Performance Engineering and Cost Optimization

## Learning objectives
- Measure workload performance using latency, throughput and saturation.
- Identify compute, database, network and storage bottlenecks.
- Use AWS cost tools and pricing models to improve unit economics.
- Balance cost optimization with reliability, security and performance.

## 1. Performance engineering
Performance work starts with user-facing objectives, not instance selection. Define latency percentiles, throughput, error rate and saturation. Segment measurements by endpoint, dependency, Region and workload class.

Use CloudWatch metrics, application metrics, logs and traces to locate bottlenecks. Load tests should use realistic data, request mix, concurrency and dependency behavior.

## 2. Compute optimization
Choose EC2 families and sizes based on measured CPU, memory, network and I/O needs. Rightsizing should include peak behavior and failure headroom, not just average utilization. Graviton-based instances can improve price/performance for compatible workloads; validate dependencies and benchmark.

For container workloads, right-size task/pod CPU and memory and tune autoscaling. For Lambda, memory affects CPU allocation and execution duration, so benchmark total invocation cost and latency.

## 3. Storage and database optimization
Choose S3 storage classes based on access frequency and retrieval needs. Use lifecycle policies to transition or expire data. For EBS, select volume type and provisioned performance from measured IOPS and throughput. For RDS, inspect query plans, connection counts, I/O and replica lag. For DynamoDB, examine throttling, key distribution and capacity mode.

Caching can reduce repeated work, but cache invalidation, staleness and failure behavior must be explicit.

## 4. Network and data transfer
Model internet egress, cross-AZ and cross-Region traffic, NAT processing, endpoint usage and CDN cache hit ratio. Keep compute close to data where possible. Private endpoints may improve control and reduce certain network paths, but have their own hourly and data-processing costs.

## 5. Cost management process
1. Establish account, team and product ownership.
2. Analyze spend by service, Region, usage type and tag.
3. Identify idle, oversized or low-value resources.
4. Evaluate commitments for stable usage.
5. Optimize architecture and data lifecycle.
6. Measure unit cost and reliability after changes.
7. Repeat continuously.

Cost Explorer, AWS Budgets, CUR and Compute Optimizer provide different views. No single tool replaces workload context.

## 6. Pricing commitments
Savings Plans and Reserved Instances can reduce eligible usage costs in exchange for commitments. Spot uses spare capacity and can be interrupted. Select commitments only after understanding baseline usage, flexibility, term and coverage. Avoid optimizing discounts while leaving wasteful architecture untouched.

## 7. Common mistakes
- Optimizing monthly bill without measuring cost per transaction or customer.
- Rightsizing from average utilization only.
- Ignoring NAT, egress, logs and backup charges.
- Buying commitments for unstable workloads.
- Disabling telemetry to reduce cost without assessing incident impact.
- Increasing cache TTL without considering data correctness.
- Treating Cost Explorer forecasts as guaranteed future spend.

## 8. Interview questions and answers

### Q1. What is FinOps?
**Answer:** FinOps is a collaborative operating practice that helps engineering, finance and business teams maximize technology value through visibility, accountability, forecasting and optimization.

### Q2. What metrics are useful for performance engineering?
**Answer:** Latency percentiles, throughput, error rate and saturation are core signals. Add dependency latency, queue age, resource utilization and business-level success metrics.

### Q3. Why is p95 latency more useful than average latency for many APIs?
**Answer:** Averages can hide slow requests affecting a meaningful subset of users. Percentiles show tail behavior, though they should be interpreted with request volume and distribution.

### Q4. What is rightsizing?
**Answer:** Matching provisioned resources to measured workload needs while retaining capacity for peaks, failures and growth. It should be validated with load tests and production telemetry.

### Q5. How can NAT Gateway costs grow unexpectedly?
**Answer:** Hourly charges and data processing can accumulate, especially when many workloads send large amounts of traffic through NAT. Use VPC endpoints where appropriate and inspect traffic paths.

### Q6. Compare Savings Plans and Spot Instances.
**Answer:** Savings Plans offer discounted eligible compute usage in exchange for a usage commitment. Spot uses spare capacity at lower prices but may be interrupted. They solve different workload and risk profiles.

### Q7. What is unit economics in cloud cost management?
**Answer:** It measures cost per meaningful business unit, such as cost per order, API request or active customer. It links infrastructure spending to product value and efficiency.

### Q8. How can CloudFront reduce cost?
**Answer:** Caching eligible content at edge locations can reduce origin requests and data transfer from the origin, while improving latency. Cache behavior must preserve correctness and privacy.

### Q9. Why should cost optimization include reliability?
**Answer:** Removing redundancy or capacity may lower spend but increase outage risk. Evaluate changes against SLOs, recovery requirements and failure headroom.

### Q10. How do you find an expensive AWS workload?
**Answer:** Use Cost Explorer and CUR to identify services, usage types, accounts and tags; correlate cost with utilization and business activity; then inspect architecture and billing dimensions.

### Q11. What is Compute Optimizer?
**Answer:** It analyzes supported resource metrics and configuration to provide rightsizing recommendations. Recommendations require workload context and should be tested before applying.

### Q12. How would you optimize an underused EC2 fleet?
**Answer:** Confirm workload patterns and peak demand, identify idle or oversized instances, test smaller or different families, use schedules or autoscaling where appropriate, and compare cost and SLOs after change.

## 9. Practical exercises
1. Create a cost breakdown for a web application including compute, database, storage, transfer, NAT and observability.
2. Define unit-cost metrics for an e-commerce workload.
3. Compare On-Demand, Savings Plans and Spot for stable APIs and batch workers.
4. Build a rightsizing proposal that includes reliability headroom and a rollback plan.

## Architecture diagrams: performance and FinOps feedback loops

### Decompose end-to-end request latency

```mermaid
flowchart LR
  CLIENT[Client / network] --> EDGE[DNS / CDN / TLS]
  EDGE --> LB[Load balancer / API gateway]
  LB --> APP[Application queue and execution]
  APP --> CACHE[Cache lookup]
  CACHE --> DB[Database / downstream call]
  DB --> APP
  APP --> RESP[Serialization and response]
  RESP --> CLIENT
```

Measure each segment and correlate traces before optimizing. Average latency can hide tail behavior; examine p50, p95 and p99 with throughput, errors and saturation.

### Capacity and queueing feedback

```mermaid
flowchart TD
  LOAD[Incoming request rate] --> QUEUE[Queue / in-flight work]
  QUEUE --> SERVICE[Service capacity]
  SERVICE --> DOWN[Downstream capacity]
  DOWN --> LAT[Latency and saturation]
  LAT --> SCALE[Autoscaling / admission control]
  SCALE --> SERVICE
  SCALE -->|If downstream is saturated| LIMIT[Backpressure / load shedding]
  LIMIT --> LOAD
```

Scaling the front end without considering database or downstream capacity can move the bottleneck and amplify failure. Use concurrency limits, queue depth, connection pools and backpressure as coordinated controls.

### FinOps optimization loop

```mermaid
flowchart TD
  MEASURE[Measure spend and business usage] --> ALLOC[Allocate by product, team and environment]
  ALLOC --> UNIT[Calculate unit cost]
  UNIT --> DRIVER[Identify cost and performance drivers]
  DRIVER --> OPT[Prioritize optimization]
  OPT --> TEST[Validate reliability and performance]
  TEST --> MEASURE
```

A useful metric is cost per business unit, such as cost per order, active user or processed GB. Cost reduction should not silently violate latency, durability, security or recovery objectives.


## 10. Key takeaways
- Measure performance before optimizing.
- Use unit economics, not only total monthly spend.
- Data transfer, NAT, logging and backups are material cost dimensions.
- Commitments fit predictable usage; Spot fits interruption-tolerant work.
- Cost optimization must preserve security and SLOs.

## Further reading
- [AWS Cost Management](https://aws.amazon.com/aws-cost-management/)
- [Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html)
- [AWS Pricing Calculator](https://calculator.aws/)
- [Cost and Usage Reports](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html)


## Deep dive: Measure before tuning and optimize total cost

Performance engineering is a measurement discipline. Define user-facing service-level indicators (SLIs), such as latency percentiles, successful request rate and queue age. Establish service-level objectives (SLOs) and error budgets where appropriate. Optimize the bottleneck that limits the user journey rather than tuning whichever metric is easiest to observe.

### Latency decomposition

A request's end-to-end latency includes network time, load-balancer processing, application execution, downstream calls, database work and serialization. Use distributed tracing and correlation IDs to identify where time is spent. Average latency can hide tail behavior; p95 and p99 often reveal queueing, lock contention, cold starts or noisy dependencies.

### Capacity and queueing

As utilization approaches saturation, queueing delay can rise sharply. Adding concurrency to an already saturated database can make performance worse by increasing lock contention and context switching. Apply backpressure, bounded queues, timeouts, bulkheads and load shedding. Cache only when invalidation and correctness semantics are understood.

### AWS-specific optimization levers

- Right-size EC2, RDS and container CPU/memory from measured utilization and saturation.
- Use Auto Scaling for variable demand, with warm-up and downstream capacity limits.
- Select EBS volume type and provisioned performance based on IOPS and throughput measurements.
- Tune CloudFront cache keys and TTLs to reduce origin load safely.
- Use S3 lifecycle policies for data with known retention and access patterns.
- Reduce unnecessary NAT processing and cross-AZ or cross-Region data transfer where architecture permits.
- Control log volume and retention without losing required audit evidence.
- Evaluate Savings Plans or Reserved Instances only after stable usage is understood.

### Cost per business unit

Total spend is more actionable when expressed as cost per order, cost per active user, cost per GB processed or cost per successful API request. This reveals whether growth is becoming more efficient. Track both fixed baseline costs and variable costs, and make cost ownership visible through tags, accounts and service-level dashboards.

### Optimization loop

~~~mermaid
flowchart LR
  Measure[Measure user outcomes and resource signals] --> Diagnose[Find bottleneck or waste]
  Diagnose --> Hypothesis[Form a measurable hypothesis]
  Hypothesis --> Change[Change one design or configuration]
  Change --> Validate[Load test and compare outcomes]
  Validate -->|Improved| Standardize[Document and automate]
  Validate -->|Regressed| Revert[Rollback and investigate]
  Standardize --> Measure
  Revert --> Measure
~~~

## Additional practical exercise

Given a service with rising p99 latency and increasing monthly cost, define the metrics and traces you would inspect first. Propose a controlled experiment for caching, compute right-sizing or database connection pooling. Quantify success as both user-facing improvement and cost per request.
