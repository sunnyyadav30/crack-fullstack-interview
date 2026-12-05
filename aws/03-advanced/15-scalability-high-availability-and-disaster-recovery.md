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
