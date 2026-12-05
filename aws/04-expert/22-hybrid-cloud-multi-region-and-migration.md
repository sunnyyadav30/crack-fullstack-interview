# 22. Hybrid Cloud, Multi-Region and Migration Architecture

## Learning objectives
- Design hybrid connectivity using VPN, Direct Connect and Transit Gateway.
- Understand multi-Region traffic, data replication and recovery.
- Select migration strategies and tools.
- Plan cutover, validation, rollback and data residency.

## 1. Hybrid cloud connectivity
Hybrid architecture connects AWS to on-premises or other cloud environments. Common connectivity options:
- **Site-to-Site VPN:** encrypted tunnels over the internet; fast to establish but characteristics depend on internet paths.
- **Direct Connect:** dedicated network connectivity to AWS; it is not inherently encryption, so evaluate additional protection.
- **Transit Gateway:** hub for connecting multiple VPCs and supported external networks.
- **PrivateLink:** exposes supported services privately without broad network connectivity.

Plan CIDRs, routing, DNS, identity federation, encryption, redundancy and segmentation. Avoid overlapping address ranges and accidental transitive trust.

## 2. Multi-Region architecture
Use multiple Regions when recovery, latency, data locality or business requirements justify it. Patterns include active-passive and active-active. Data replication may be synchronous or asynchronous depending on service and architecture; asynchronous replication introduces lag and possible data loss within the RPO.

Prevent split-brain with clear writer ownership, fencing and promotion procedures. Global traffic routing is not a substitute for data consistency.

## 3. Migration strategies
Common 7R strategies:
- Rehost: move with minimal changes.
- Relocate: move a platform or workload largely as-is.
- Replatform: make targeted platform changes.
- Refactor/re-architect: redesign for cloud capabilities.
- Repurchase: replace with a product or SaaS.
- Retain: keep in place for now.
- Retire: decommission.

Assess business value, dependencies, data classification, licensing, performance, RTO/RPO, cost and team readiness before selecting a path.

## 4. Migration services
- **AWS Application Migration Service:** supports lift-and-shift server migration patterns.
- **AWS Database Migration Service (DMS):** migrates databases and supports change data capture for ongoing changes in supported scenarios.
- **AWS DataSync:** moves data between supported storage locations.
- **AWS Transfer Family:** managed file transfer protocols for supported workflows.
- **Snow Family:** physical devices for specific edge and large-scale data transfer scenarios, subject to current availability.

Tool choice depends on source/target compatibility, data volume, downtime, network and consistency needs.

## 5. Cutover and rollback
A database migration commonly seeds target data, applies ongoing changes, monitors replication lag, rehearses cutover, pauses or coordinates writes, validates consistency and switches application traffic. Define rollback before cutover.

Rollback becomes harder after new writes occur on the target. Reverse replication, reconciliation or a controlled read-only window may be required.

## 6. Common mistakes
- Migrating before discovering dependencies.
- Assuming Direct Connect automatically encrypts traffic.
- Ignoring CIDR and DNS conflicts.
- Using DNS as the only multi-Region consistency mechanism.
- Failing to rehearse cutover with realistic data.
- Not planning reverse data flow after target writes begin.
- Treating migration completion as modernization success.

## 7. Interview questions and answers

### Q1. Compare Site-to-Site VPN and Direct Connect.
**Answer:** VPN uses encrypted tunnels over internet connectivity and can be deployed quickly. Direct Connect provides dedicated connectivity with different performance characteristics but requires separate encryption decisions and resilient design.

### Q2. What is Transit Gateway?
**Answer:** It is a managed hub that connects multiple VPCs and supported external networks with centralized routing and segmentation.

### Q3. What is the difference between active-active and active-passive?
**Answer:** Active-active serves traffic from multiple Regions and requires conflict/consistency design. Active-passive uses a standby Region that is activated during failure, often with simpler normal write ownership but longer recovery.

### Q4. What is split-brain?
**Answer:** Multiple systems believe they are authoritative writers at the same time. Prevent it with fencing, quorum or explicit single-writer ownership and controlled promotion.

### Q5. Explain the 7R migration strategies.
**Answer:** Rehost, relocate, replatform, refactor, repurchase, retain and retire. They represent different levels of change and should be selected per workload.

### Q6. What is AWS DMS?
**Answer:** Database Migration Service migrates supported databases and can replicate ongoing changes using change data capture in supported scenarios.

### Q7. What is AWS DataSync?
**Answer:** DataSync automates data movement between supported on-premises and AWS storage locations and between supported AWS storage services.

### Q8. How do you migrate a database with minimal downtime?
**Answer:** Seed target data, replicate changes, monitor lag, rehearse cutover, coordinate writes, validate data and switch traffic. Define rollback and reverse-sync before migration.

### Q9. Why is multi-Region more complex than multi-AZ?
**Answer:** Regions have greater latency and independent failure domains. Replication, identity, routing, data residency, conflict handling and operational procedures become more complex.

### Q10. What should a migration assessment include?
**Answer:** Business owner, dependencies, data volume/classification, performance, licensing, support, availability, recovery, cost and team readiness.

### Q11. Why is rollback difficult after target writes?
**Answer:** The target may contain new state absent from the source. Switching back without reverse replication or reconciliation can lose or split writes.

### Q12. How do you validate a hybrid network?
**Answer:** Test routing in both directions, DNS resolution, throughput, latency, encryption, failover, security controls and application behavior under link loss.

### Q13. How do you prevent split-brain during regional failover?
**Answer:** Establish a single authoritative writer, fence the former primary, verify replication state and require an explicit promotion decision. DNS or global traffic routing changes alone do not prevent two Regions from accepting conflicting writes.

### Q14. What is the role of DNS in hybrid architecture?
**Answer:** DNS provides name resolution across on-premises and cloud environments. Design conditional forwarding, private hosted zones, resolver endpoints, split-horizon behavior and failure handling so each environment resolves service names consistently.

### Q15. How do you decide between migrating a workload and retaining it?
**Answer:** Compare business value, dependency constraints, latency, data residency, licensing, modernization effort, risk and total cost. Retain can be a deliberate strategy with an owner and reassessment date, not simply a postponed decision.

## 8. Practical exercises
1. Design hybrid connectivity for two VPCs and an on-premises network with redundant paths.
2. Choose active-active or active-passive for a regional recovery requirement and explain consistency trade-offs.
3. Build a database migration cutover checklist with lag, validation and rollback.
4. Classify five sample workloads using the 7R strategies.

## 9. Key takeaways
- Hybrid connectivity requires routing, DNS, identity and security design.
- Multi-Region adds consistency and operational complexity.
- Migration strategy should be chosen per workload.
- DMS, DataSync and Application Migration Service address different migration needs.
- Cutover and rollback must be rehearsed before production migration.

## Further reading
- [AWS Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html)
- [AWS Site-to-Site VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)
- [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
- [AWS DMS](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
- [AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html)
- [AWS Application Migration Service](https://docs.aws.amazon.com/mgn/latest/ug/what-is-application-migration-service.html)
