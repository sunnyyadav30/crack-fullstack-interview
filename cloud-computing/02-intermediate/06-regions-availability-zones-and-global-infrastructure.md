# 06. Cloud Regions, Availability Zones and Global Infrastructure

## Learning objectives

After this chapter, you should be able to:

- Distinguish regions, availability zones, data centers, edge locations and points of presence.
- Select deployment locations using latency, resilience, sovereignty, service availability and cost requirements.
- Explain how regional and zonal failure domains affect application architecture.
- Design and test a basic multi-zone deployment and reason about multi-region trade-offs.

## 1. The global infrastructure model

Cloud providers operate physical facilities and connect them through private and public networks. They expose logical geographic and failure-domain abstractions so customers can place workloads without managing individual buildings.

| Concept | Meaning | Engineering implication |
|---|---|---|
| Region | Geographic area containing a provider's cloud services | Choose based on users, legal requirements, service availability and price |
| Availability zone (AZ) | Isolated location or group of facilities within a region | Distribute redundant components across independent zones |
| Data center | Physical facility hosting compute, storage and network equipment | Usually provider-managed; not the same abstraction as an AZ |
| Edge location / point of presence (PoP) | Facility near users for CDN, DNS, caching or network services | Reduce latency for supported edge workloads |
| Local / metro zone | Provider-specific extension closer to a population center | Useful for latency-sensitive workloads, with service limitations |

**Important:** Region and AZ semantics differ by provider. An AZ identifier may map differently between accounts, and not every service is available in every location. Read the provider's service-specific documentation rather than assuming identical behavior.

## 2. Regions, zones and failure domains

A failure domain is a set of resources that can be affected by one event. A rack, power domain, AZ, region, identity control plane or external network can each be a failure domain.

A multi-AZ design places redundant application instances and, where supported, data replicas in separate zones. It can tolerate some zonal failures, but it does not automatically protect against a regional outage, software defect, bad deployment, compromised credentials or shared dependency failure.

```mermaid
flowchart TB
  U[Users] --> G[Global DNS / edge]
  G --> R[Region]
  subgraph R[One cloud region]
    LB[Regional load balancer]
    LB --> A1[Application in AZ A]
    LB --> B1[Application in AZ B]
    A1 --> DB[(Multi-zone database)]
    B1 --> DB
  end
  G -. optional failover .-> R2[Secondary region]
```

Availability is an end-to-end property. Two healthy application zones do not help if both depend on a single-zone database, a single NAT gateway, one identity provider or one external API.

## 3. Choosing a region

Evaluate candidate regions against explicit requirements:

1. **User latency:** measure network round-trip time and application response time from actual user locations.
2. **Data residency and sovereignty:** identify legal, contractual and organizational restrictions on storage, processing, backups and support access.
3. **Service and feature availability:** confirm that required compute, database, networking and security capabilities exist in that region.
4. **Resilience:** understand regional hazards, independent failure domains and recovery options.
5. **Cost:** compare compute, storage, managed-service premiums, inter-zone and inter-region transfer, and support costs.
6. **Operations:** confirm team coverage, incident response, deployment tooling and skills.

Do not select a region solely because it is geographically closest. Compliance, service availability and architecture can outweigh physical distance.

## 4. Multi-zone and multi-region patterns

**Single-zone:** simplest and often cheapest, but a zone outage can make the workload unavailable.

**Multi-zone active-active:** multiple zones serve traffic simultaneously. It improves resilience and can increase capacity, but requires safe load distribution, health checks and data-layer support.

**Multi-zone active-passive:** a standby zone is ready to take traffic. It can reduce steady-state cost, but failover time and standby readiness must be tested.

**Multi-region active-passive:** a primary region serves traffic while a secondary region is prepared for recovery. Data replication lag and promotion procedures determine achievable RPO/RTO.

**Multi-region active-active:** multiple regions serve users concurrently. It can improve latency and availability, but introduces conflict resolution, data consistency, global routing and operational complexity.

## 5. Edge infrastructure and latency

A content delivery network caches eligible content near users. Edge compute can execute selected logic close to the request origin. Neither makes every request local: cache misses, dynamic API calls and origin dependencies may still travel to a distant region.

Use cache-control policy deliberately. Avoid caching personalized or sensitive responses in shared caches unless the cache key and authorization model are correct.

## 6. Practical design: regional web application

For a typical web API:

- Place the public entry point behind a regional load balancer.
- Run at least two application instances in separate AZs.
- Keep the database private and use a managed multi-zone configuration where suitable.
- Store uploads in object storage and keep durable state outside ephemeral instances.
- Define health checks, backups, monitoring and an explicit recovery runbook.
- Add a second region only when business RTO/RPO, latency or regulatory needs justify its cost and complexity.

A multi-zone topology is not proven resilient until you exercise zone loss, database failover and dependency degradation in a controlled environment.

## 7. Trade-offs and common mistakes

| Choice | Benefit | Cost / risk |
|---|---|---|
| More AZs | Better zonal fault isolation | More deployment and data-transfer complexity |
| More regions | Geographic recovery and lower user latency | Replication, consistency, routing and cost complexity |
| Edge caching | Lower latency and origin load | Cache invalidation, stale data and privacy risks |
| Single region | Simpler operations and lower cost | Regional outage may exceed recovery objective |

Common mistakes:
- Treating AZs as a guarantee against every infrastructure failure.
- Assuming multi-AZ database failover is instantaneous or application-transparent.
- Ignoring inter-zone and inter-region data-transfer charges.
- Failing to test DNS, certificate, secrets and identity dependencies during regional recovery.
- Claiming disaster recovery without measuring actual RTO and RPO.

## 8. Interview questions and answers

### Q1. What is a cloud region?
**Answer:** A region is a distinct geographic area containing cloud infrastructure and services. Region selection affects latency, data residency, service availability, pricing and disaster-recovery options.

### Q2. What is an availability zone?
**Answer:** An availability zone is an isolated location or failure domain within a region, designed to reduce correlated failures. The exact physical composition and connectivity guarantees are provider-specific.

### Q3. Does deploying two application instances in one zone provide zone-level resilience?
**Answer:** No. Both instances may share power, networking or other zonal dependencies. Zone-level resilience requires distributing the relevant application and data dependencies across independent zones and validating failover.

### Q4. Does multi-AZ deployment equal disaster recovery?
**Answer:** Not necessarily. Multi-AZ generally addresses selected zonal failures within a region. Regional disaster recovery requires a separate plan for data replication, dependencies, traffic routing, identity, operations and recovery objectives.

### Q5. How do you choose a primary region?
**Answer:** Consider user latency, data residency, regulatory obligations, service availability, quota, cost, connectivity, operational support and recovery strategy. Proximity alone is insufficient.

### Q6. What is an edge location?
**Answer:** An edge location provides supported network, caching or compute capabilities closer to users. Static content may be served at the edge while dynamic requests still reach a regional origin.

### Q7. Explain RTO and RPO.
**Answer:** Recovery Time Objective is the target duration to restore service. Recovery Point Objective is the maximum acceptable data-loss window, expressed as time. Both should be derived from business impact and tested.

### Q8. What is the difference between active-active and active-passive regional design?
**Answer:** Active-active serves traffic from multiple regions concurrently, increasing complexity around consistency, routing and conflict handling. Active-passive keeps a secondary region ready for failover, often simplifying normal operations but potentially increasing recovery time.

### Q9. What should a multi-zone failure test validate?
**Answer:** It should verify traffic rerouting, application capacity, database behavior, quorum or replication, dependent services, alerting and operator procedures. Measure actual recovery against SLO, RTO and RPO targets.

### Q10. Why might a second region not improve resilience as expected?
**Answer:** Shared identity, DNS, CI/CD, control-plane dependencies, data corruption or human error can affect both regions. Independence must be evaluated across the full dependency graph, not just compute placement.

## 9. Practical exercises

1. Choose a primary region for a service with users in three continents. Write down latency, compliance, cost and service-availability assumptions.
2. Draw a two-AZ architecture and mark every single point of failure, including database, egress, DNS, identity and deployment pipeline.
3. Propose an active-passive regional recovery design. Define RTO, RPO, replication mode, failover trigger, promotion steps and failback process.
4. Estimate the operational and data-transfer costs introduced by a second region. State which assumptions need provider pricing verification.

## Key takeaways

- Regions, AZs and edge locations solve different placement and resilience problems.
- Availability is determined by the full dependency graph, not the number of application instances.
- Multi-region is a business and engineering decision involving measurable RTO/RPO, data semantics and cost.
- Test failure and recovery procedures; architecture diagrams alone do not establish resilience.

## Further reading

- [NIST SP 500-292 — Cloud Computing Reference Architecture](https://csrc.nist.gov/pubs/sp/500/292/final)
- [Google Cloud global locations](https://cloud.google.com/about/locations)
- [AWS global infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [Azure geographies and regions](https://azure.microsoft.com/explore/global-infrastructure/geographies/)
