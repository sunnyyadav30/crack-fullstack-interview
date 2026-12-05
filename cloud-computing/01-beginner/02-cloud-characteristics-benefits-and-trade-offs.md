# 02. Cloud Characteristics, Benefits, Limitations and Trade-offs

## Learning objectives

- Explain the five essential cloud characteristics defined by NIST.
- Distinguish scalability, elasticity, availability, reliability, resilience and durability.
- Explain resource pooling, multi-tenancy, measured service and shared responsibility.
- Evaluate cloud economics using workload shape, utilization and total cost of ownership.
- Identify operational, security, compliance and provider-dependency trade-offs.
- Build a reasoned cloud-adoption decision using explicit workload requirements.

## 1. The five essential characteristics

NIST SP 800-145 identifies five essential characteristics. They describe the cloud service-delivery model.

### 1.1 On-demand self-service

Consumers provision capabilities such as compute and storage automatically without requiring a provider employee to perform every request.

**How it works:** A user or automation system authenticates to a management API, submits a resource request, and the control plane validates identity, policy, quota and capacity before creating or changing the resource.

**Example:** A CI pipeline creates a temporary test environment from an approved infrastructure definition and destroys it after tests finish.

**Engineering implication:** Self-service needs identity controls, policy checks, quotas, budgets and lifecycle cleanup. Otherwise, convenience creates unmanaged resource sprawl.

### 1.2 Broad network access

Services are available over a network using standard mechanisms and can be accessed by different clients, such as browsers, mobile apps and backend services.

**Example:** A web app and mobile app call the same HTTPS API.

**Engineering implication:** Network exposure, authentication, TLS, latency, DNS and routing become part of application design. Network accessibility does not mean every service should be public.

### 1.3 Resource pooling

Providers pool physical and virtual resources to serve multiple consumers. Resources are dynamically assigned and reassigned according to demand.

**How it works:** Resource-management systems place workloads on shared physical capacity while enforcing logical isolation and resource limits.

**Example:** Multiple customers use virtual machines backed by a shared fleet of physical hosts.

**Engineering implication:** Isolation, noisy-neighbor effects, contention, placement and tenant boundaries matter. Consumers usually have less visibility into physical placement than in an owned data center.

### 1.4 Rapid elasticity

Capabilities can be provisioned and released rapidly, sometimes automatically, to match demand. Capacity remains subject to quotas and provider constraints.

- **Scalability:** Ability to handle increased load by adding resources or improving efficiency.
- **Elasticity:** Ability to adjust allocated capacity up or down as demand changes.
- **Autoscaling:** Automation that changes capacity based on metrics and policies.

A stateless API tier may scale horizontally. A single-writer database may not scale writes in the same way.

### 1.5 Measured service

Usage is monitored, controlled and reported. Examples include compute time, provisioned capacity, storage, requests, database operations and data transfer.

A bill is not a performance dashboard: billing meters answer what is chargeable, while application telemetry answers whether users receive a healthy service.

## 2. Related properties that must not be confused

| Property | Meaning | Example |
|---|---|---|
| Scalability | Ability to handle more load | Add application instances |
| Elasticity | Adjust capacity as demand changes | Scale out for a spike and scale in later |
| Availability | Proportion of time a service is usable | Successful requests over a time window |
| Reliability | Ability to perform correctly over time | Requests complete without incorrect results |
| Resilience | Ability to withstand and recover from disruption | Degrade gracefully during dependency failure |
| Durability | Likelihood stored data remains intact | Replicated storage with integrity checks |
| Performance | Efficiency of response | p95 latency and throughput |

A service can be highly available but not durable, or scalable but not resilient. Define the user-visible property before choosing infrastructure.

## 3. Control plane, data plane and measured usage

Many cloud services separate management operations from workload operations.

- **Control plane:** Creates, configures, updates and deletes resources; evaluates policies and coordinates desired state.
- **Data plane:** Handles workload operations such as serving packets, reading objects or processing requests.
- **Management interface:** Console, API or CLI used to request control-plane operations.
- **Metering systems:** Aggregate usage according to the service's pricing model.

```mermaid
flowchart TD
  U[Engineer or CI pipeline] --> API[Management API]
  API --> CP[Control plane]
  CP --> P[Policy, quota and provisioning]
  P --> R[Configured resource]
  C[Application traffic] --> DP[Data plane]
  DP --> R
  R --> M[Usage and telemetry]
  M --> B[Metering and billing]
```

A control-plane outage does not necessarily stop existing data-plane workloads immediately. The actual behavior depends on the service architecture.

## 4. Practical example: elasticity for a web application

Assume an API normally receives 100 requests per second and briefly peaks at 600 requests per second. A possible architecture uses stateless application instances behind a load balancer and a managed database.

1. Monitoring observes request concurrency, queue depth or CPU.
2. An autoscaling policy evaluates a metric over a configured window.
3. The control plane provisions additional application capacity.
4. Readiness checks verify that new instances can serve traffic.
5. The load balancer sends requests to healthy instances.
6. Capacity scales in after demand falls and a stabilization window passes.

```mermaid
flowchart LR
  T[Traffic increases] --> S[Scaling signal]
  S --> P[Autoscaling policy]
  P --> N[Add application capacity]
  N --> H[Readiness checks]
  H --> L[Load balancer]
  L --> M[Metrics and stabilization]
  M --> P
```

This only works if the application tier is horizontally scalable. If sessions live only in process memory, requests routed to another instance may lose state. If every new instance opens a large database connection pool, scaling the API tier may overload the database.

**Key lesson:** Scaling one tier can move the bottleneck to another tier.

## 5. Economics: cloud is a consumption model, not a cost guarantee

### 5.1 CapEx and OpEx

Traditional infrastructure often requires capital expenditure for hardware and facilities. Cloud commonly shifts more spending toward operating expenditure based on usage or committed capacity. This changes timing and flexibility; it does not prove that one model is cheaper.

### 5.2 Total cost of ownership

A fair comparison includes more than VM prices.

| Cost category | Questions |
|---|---|
| Compute | Average and peak capacity? On-demand or committed? |
| Storage | Capacity, requests, retrieval and replication? |
| Network | Egress, inter-zone and inter-region transfer? |
| Managed services | Convenience premium, request charges and minimum capacity? |
| Operations | Staff, support, monitoring, security and incidents? |
| Migration | Data transfer, refactoring, parallel running and training? |
| Risk | Downtime, lock-in, compliance and exit costs? |

### 5.3 Worked cost calculation

Assume an application needs 4 equivalent compute units continuously for a 30-day month.

- Hours: 30 × 24 = 720
- Usage: 4 × 720 = 2,880 unit-hours
- Illustrative rate: $0.08 per unit-hour
- Estimated compute: 2,880 × $0.08 = **$230.40**

This excludes storage, network, database, backups, monitoring, support and taxes. Real pricing depends on provider, region, service, commitment and usage dimensions.

### 5.4 Workload shape

Cloud may be economically attractive for bursty workloads because capacity can be released when unused. A steady workload may benefit from committed-use discounts or owned infrastructure, depending on utilization, staffing and depreciation.

Measure average and peak utilization, peak duration, idle capacity, growth, data transfer, storage growth and cost per successful business transaction.

## 6. Benefits and limitations

| Potential benefit | Limitation or cost |
|---|---|
| Faster provisioning | Requires governance to avoid resource sprawl |
| Elastic capacity | Scale-up delay, quotas and stateful bottlenecks remain |
| Managed services | Provider-specific behavior and limits |
| Global infrastructure | Data residency, replication and latency complexity |
| Consumption pricing | Bills can be unpredictable without measurement |
| Automation | Faulty changes can propagate quickly |
| Shared infrastructure | Isolation and noisy-neighbor concerns |
| Less hardware operation | Customer still owns application and many security responsibilities |

## 7. Shared responsibility and operational ownership

The provider/customer boundary changes by service model. A provider may manage physical facilities and host infrastructure, while the customer remains responsible for data classification, identity, configuration and application behavior.

For each workload, document who patches the OS/runtime, configures identity and network access, encrypts data and controls keys, monitors health, responds to incidents, configures backups and tests restoration.

## 8. Decision framework: should a workload move to cloud?

Evaluate business value, workload shape, total cost, security and compliance, reliability, team skills, operating model and exit strategy.

A workload may be rehosted, replatformed, refactored, replaced, retained or retired. The right choice depends on business objectives and technical constraints.

## 9. Common mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Assuming cloud is always cheaper | Ignores idle resources, egress and operations | Model TCO and unit cost |
| Treating elasticity as automatic | Stateful dependencies may block scale-out | Design and test horizontal scaling |
| Equating availability with durability | A service can be reachable while data is lost | Define separate service and data objectives |
| Treating managed service as no responsibility | Customer configuration and data controls remain | Maintain a responsibility matrix |
| Scaling on CPU alone | CPU may not represent user demand | Use workload-specific signals |
| Ignoring control-plane dependencies | Provisioning and runtime paths fail differently | Document both failure modes |

## 10. Interview questions and answers

### Q1. What are the five essential cloud characteristics?
**Answer:** On-demand self-service, broad network access, resource pooling, rapid elasticity and measured service. Explain each with a workload example rather than only listing terms.

### Q2. What is resource pooling, and why is tenant isolation important?
**Answer:** Providers dynamically assign shared physical and virtual resources to multiple consumers. Isolation controls prevent one tenant from accessing another tenant's data or resources; quotas and scheduling also reduce noisy-neighbor effects.

### Q3. Distinguish scalability, elasticity and availability.
**Answer:** Scalability is the ability to handle growth; elasticity adjusts capacity as demand changes; availability is the proportion of time a service is usable. Autoscaling can support scalability and elasticity but does not itself guarantee availability.

### Q4. What does measured service enable?
**Answer:** Metering makes consumption observable for billing, showback/chargeback, capacity planning and optimization. Useful measurements include compute time, storage, requests, throughput and data transfer.

### Q5. Why does rapid elasticity not mean unlimited capacity?
**Answer:** Services have quotas, regional capacity constraints, scaling delays and application bottlenecks. Teams should request quota increases early, test scale behavior and protect downstream dependencies.

### Q6. Explain the shared-responsibility model.
**Answer:** The provider secures the underlying cloud service and infrastructure according to its service boundary; the customer remains responsible for areas such as identities, data classification, access configuration and workload security. The exact split changes across IaaS, PaaS and SaaS.

### Q7. What are common hidden costs of cloud adoption?
**Answer:** Data egress, inter-region transfer, request charges, idle resources, snapshots, logs, premium support, licensing and managed-service consumption. Tagging, budgets, unit-cost metrics and regular reviews help expose them.

### Q8. How can resource pooling create performance variability?
**Answer:** Shared infrastructure can create contention for CPU, storage I/O or network capacity. Providers use isolation and scheduling, but workload teams should monitor latency percentiles, saturation and service-specific performance guarantees.

### Q9. Give an example where elasticity is useful and one where it is difficult.
**Answer:** A stateless web tier can add instances during a traffic spike. A tightly coupled stateful application with local sessions or a single-writer database may not scale horizontally without redesigning state ownership and consistency.

### Q10. What trade-offs should be evaluated before adopting cloud?
**Answer:** Compare agility, global reach and managed capabilities against cost variability, provider dependency, network reliance, compliance, distributed-system complexity and required skills. Tie the choice to measurable business outcomes.

## 11. Practical exercises

1. **Characteristic mapping:** For a VM, managed database, object store and SaaS email product, identify evidence of each NIST characteristic.
2. **Elasticity design:** Draw a stateless API with a database. Identify scaling signal, scale-out process, health check, cooldown and likely bottleneck.
3. **Cost model:** Calculate monthly compute using an assumed rate. Add separate estimates for storage, transfer and database usage; label illustrative inputs.
4. **TCO comparison:** Compare a steady workload and seasonal workload using at least five cost categories.
5. **Responsibility matrix:** Assign provider/customer responsibilities for a VM, managed database and SaaS application.
6. **Architecture decision record:** Recommend cloud, on-premises or hybrid for a regulated data-processing workload. State assumptions and risks.

## Key takeaways

- NIST's five characteristics describe the cloud service-delivery model.
- Scalability, elasticity, availability, reliability and durability are different properties.
- Control-plane operations and data-plane workload behavior can fail independently.
- Consumption pricing changes cost timing and flexibility; it does not guarantee lower TCO.
- Managed services reduce some operational work but do not remove customer responsibilities.
- Cloud adoption should be justified by workload evidence, business value and explicit trade-offs.

## Further reading

- [NIST SP 800-145 — The NIST Definition of Cloud Computing](https://csrc.nist.gov/pubs/sp/800/145/final)
- [NIST SP 500-292 — Cloud Computing Reference Architecture](https://csrc.nist.gov/pubs/sp/500/292/final)
- [FinOps Framework](https://www.finops.org/framework/)
- [Google SRE — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
