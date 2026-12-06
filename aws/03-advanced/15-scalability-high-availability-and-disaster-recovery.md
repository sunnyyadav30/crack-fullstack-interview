# 15. Scalability, High Availability and Disaster Recovery

## Learning objectives
- Distinguish scalability, elasticity, availability, resilience and fault tolerance.
- Design multi-AZ application and data tiers.
- Explain RTO, RPO, backup, replication and failover.
- Identify single points of failure and test recovery procedures.

## 1. Scalability and elasticity
Scalability is the ability to handle increased workload while meeting objectives. Vertical scaling increases resources on a node; horizontal scaling adds nodes and distributes traffic. Elasticity adjusts capacity as demand changes.

Auto Scaling can adjust EC2, ECS or other supported capacity. Select signals that represent demand, such as request count, queue age or concurrency. Scaling has delay, quotas and dependency limits; it cannot fix every bottleneck.

## 2. High availability
Availability is the proportion of time a service is usable according to a defined measurement. Multi-AZ architecture can reduce the impact of an AZ failure, but all critical dependencies must be considered: compute, database, network, DNS, secrets, identity and deployment systems.

Remove single points of failure, distribute stateless compute, use health checks and design graceful degradation. Redundancy alone is not fault tolerance; failover must be safe and tested.

## 3. Data availability and recovery
RDS Multi-AZ supports database availability patterns; read replicas can offload reads and support selected recovery scenarios. S3 offers high durability and features such as versioning and replication, but accidental deletion and logical corruption require separate recovery design.

AWS Backup can centrally manage supported backup policies and recovery points. Validate resource coverage, retention, vault access, cross-account or cross-Region copies and restore permissions.

## 4. Disaster recovery objectives
- **RTO:** maximum target time to restore service after disruption.
- **RPO:** maximum acceptable data-loss interval measured in time.

Common strategies range from backup and restore, pilot light, warm standby to multi-site active-active. Faster recovery generally increases cost and operational complexity. Choose based on business impact, data consistency and tested capability.

## 5. Failure domains and dependency mapping
Map AZ, Region, account, network, identity and external provider dependencies. A multi-Region application can still depend on a single global identity configuration, certificate process, CI/CD service or external SaaS provider. Include these in recovery plans.

## 6. Recovery testing
Run restore tests, AZ game days and regional recovery exercises. Measure achieved RTO/RPO, validate data integrity and application behavior, and test failback. A backup job succeeding does not prove the application can recover.

## 7. Common mistakes
- Assuming multiple instances guarantee end-to-end availability.
- Replicating corrupted or deleted data without independent backups.
- Setting RTO/RPO without testing.
- Ignoring regional dependencies such as identity, DNS and secrets.
- Scaling faster than databases and downstream systems can handle.
- Failing to rehearse failback.

## 8. Interview questions and answers

### Q1. Compare scalability and elasticity.
**Answer:** Scalability is the ability to handle growth while meeting objectives. Elasticity is the ability to adjust capacity dynamically as demand changes.

### Q2. What is high availability?
**Answer:** It is a design that minimizes service interruption through redundancy, health detection and recovery across failure domains. It must be measured against a defined service objective.

### Q3. What are RTO and RPO?
**Answer:** RTO is the target time to restore service. RPO is the maximum acceptable data-loss interval. Both should be defined by business impact and validated in recovery tests.

### Q4. Compare backup and replication.
**Answer:** Backup preserves recoverable points in time. Replication maintains copies for availability or locality. Replication can copy corruption or deletion, so it does not replace backup.

### Q5. What is a single point of failure?
**Answer:** A component or dependency whose failure causes unacceptable service loss. It may exist outside the application, such as DNS, identity, network egress or a shared database.

### Q6. Compare pilot light and warm standby.
**Answer:** Pilot light keeps core data and minimal infrastructure ready, requiring more activation work during recovery. Warm standby runs a reduced but functional environment that can scale up faster at higher ongoing cost.

### Q7. Why is Multi-AZ not the same as multi-Region?
**Answer:** Multi-AZ addresses isolated failures within a Region. Multi-Region addresses broader regional disruption and geographic requirements, with additional replication and consistency complexity.

### Q8. How can autoscaling cause an outage?
**Answer:** It may create a thundering herd of new connections, overwhelm a database, hit quotas or scale in active work. Use bounded concurrency, gradual ramp-up and graceful termination.

### Q9. Why should recovery tests include failback?
**Answer:** Returning to the primary environment can require reverse replication, data reconciliation, traffic movement and another controlled validation. Failback can be as risky as failover.

### Q10. How do you design for an AZ failure?
**Answer:** Distribute compute and load balancing across AZs, ensure surviving capacity can absorb traffic, use an appropriate database HA pattern, avoid AZ-specific network bottlenecks and test the loss scenario.

### Q11. What does graceful degradation mean?
**Answer:** The application preserves critical functions while disabling or reducing nonessential features during failure or overload, such as serving cached data or queuing optional work.

### Q12. How do you validate a backup strategy?
**Answer:** Restore into an isolated environment, verify data integrity and application behavior, measure elapsed recovery time and compare results with RTO/RPO.

## 9. Practical exercises
1. Design an application across two AZs and identify every dependency that must survive an AZ loss.
2. Select an appropriate DR strategy for workloads with 15-minute RPO and 2-hour RTO.
3. Build a restore-test checklist for RDS and S3 data.
4. Map hidden dependencies that could prevent regional recovery.

## Architecture diagrams: availability and disaster recovery

### Multi-AZ application availability

```mermaid
flowchart TB
  USER[Users] --> DNS[Route 53]
  DNS --> ALB[Regional load balancer]
  ALB --> A1[Application targets AZ A]
  ALB --> A2[Application targets AZ B]
  A1 --> DB[(Multi-AZ database)]
  A2 --> DB
  A1 --> CACHE[Shared / replicated cache as designed]
  A2 --> CACHE
  A1 --> OBJ[(S3 regional object storage)]
  A2 --> OBJ
```

High availability requires the application, data, network and dependencies to tolerate the intended failure. A Multi-AZ database alone does not make a single-AZ application highly available.

### Disaster recovery strategy spectrum

```mermaid
flowchart LR
  B[Backup and restore] --> P[Pilot light]
  P --> W[Warm standby]
  W --> A[Multi-site active / active]
  B -. lower standby cost, slower recovery .-> RTO1[Longer RTO]
  A -. higher complexity and cost .-> RTO2[Shorter potential RTO]
```

This is a conceptual spectrum, not a guarantee of recovery times. Actual RTO/RPO depend on data replication, automation, capacity, DNS/client behavior, dependencies and tested runbooks.

### Regional failover as an operational workflow

```mermaid
sequenceDiagram
  participant MON as Monitoring
  participant OPS as Incident commander
  participant DR as Recovery Region
  participant DNS as Traffic routing
  participant USERS as Clients
  MON->>OPS: Detect regional impact
  OPS->>OPS: Assess failover criteria and data state
  OPS->>DR: Promote / activate recovery services
  DR-->>OPS: Validate application and dependencies
  OPS->>DNS: Shift traffic when approved
  DNS-->>USERS: New DNS routing answer
  USERS->>DR: Reconnect and resume workload
  Note over OPS,DR: Reconcile writes and plan failback
```

Failover is not just changing DNS. It includes data consistency decisions, write fencing, capacity validation, dependency activation, communication and a controlled failback plan.


## 10. Key takeaways
- Availability requires end-to-end dependency design.
- RTO and RPO are business objectives that need technical validation.
- Backups and replication solve different problems.
- Recovery strategies trade cost for recovery speed.
- Regular recovery exercises reveal operational gaps.

## Further reading
- [AWS Disaster Recovery](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/welcome.html)
- [AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)


## Deep dive: Availability, failure domains and recovery objectives

High availability is achieved by reducing single points of failure and ensuring the application can continue or recover when a dependency fails. Disaster recovery addresses larger disruptions such as Region failure, widespread data corruption or loss of a critical operating environment. These are related but different engineering problems.

### Failure domains and dependency mapping

List dependencies across the complete request path: DNS, edge, load balancer, compute, database, queues, object storage, secrets, identity, deployment pipeline and third-party APIs. Identify whether each dependency is zonal, regional or global, and what happens when it becomes unavailable. A multi-AZ compute fleet can still be unavailable if it depends on one AZ-scoped NAT Gateway or an unreplicated data store.

### RTO and RPO

- **Recovery Time Objective (RTO):** maximum acceptable time to restore service.
- **Recovery Point Objective (RPO):** maximum acceptable amount of data loss measured in time.

These are business requirements that drive architecture and cost. A near-zero RPO generally requires more continuous replication and careful consistency design. A low RTO requires automation, tested runbooks and ready capacity, not simply a backup.

### Disaster recovery patterns

| Pattern | Recovery characteristics | Cost / complexity |
|---|---|---|
| Backup and restore | Restore infrastructure and data after incident | Lowest standby cost; longer RTO |
| Pilot light | Core data and minimal services already running | Moderate; scale and validate during recovery |
| Warm standby | Reduced-capacity environment continuously available | Higher cost; faster recovery |
| Multi-site active/active | Multiple sites serve traffic concurrently | Highest complexity; data consistency and conflict handling are difficult |

### Failover is a workflow

~~~mermaid
flowchart TD
  Detect[Detect regional or service failure] --> Assess[Assess scope and data integrity]
  Assess --> Decision{Fail over?}
  Decision -->|No| Mitigate[Mitigate in current Region]
  Decision -->|Yes| Promote[Promote or select recovery data]
  Promote --> Start[Scale / start recovery services]
  Start --> Validate[Validate dependencies and application health]
  Validate --> Route[Shift traffic]
  Route --> Monitor[Monitor errors, latency and data consistency]
  Monitor --> Reconcile[Reconcile data and plan failback]
~~~

Traffic routing alone is not disaster recovery. Confirm that secrets, IAM roles, certificates, quotas, container images, DNS, network connectivity and operational access are available in the recovery Region. Decide how writes are handled during failover and how split-brain is prevented.

### Resilience testing

Test dependency timeouts, AZ loss, database failover, queue backlogs, expired credentials, throttling and restore procedures. Game days should have a hypothesis, safety boundaries, observability, abort criteria and documented learning. A test that only proves a dashboard turns red is not enough; verify user-visible behavior and recovery.

## Additional practical exercise

Design a recovery strategy for a transactional application with an RTO of one hour and RPO of five minutes. Identify replication choices, recovery automation, DNS behavior, data validation, capacity reservations or quotas, operator access and failback steps. Explain which requirements drive cost.
