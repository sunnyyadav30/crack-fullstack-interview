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

## Architecture diagrams: hybrid connectivity and migration

### Hybrid network connectivity

```mermaid
flowchart LR
  ONPREM[On-premises data center] --> CPE[Customer gateway]
  CPE --> VPN[Site-to-Site VPN]
  CPE --> DX[Direct Connect]
  VPN --> TGW[Transit Gateway / Direct Connect gateway]
  DX --> TGW
  TGW --> VPC1[Workload VPC A]
  TGW --> VPC2[Workload VPC B]
  TGW --> SHARED[Shared services VPC]
  DNS[Hybrid DNS resolver endpoints] <--> SHARED
```

VPN and Direct Connect provide different connectivity characteristics and resiliency models. Plan redundant links, routing, BGP, address management, DNS forwarding and failure behavior; a single circuit is not a resilient hybrid design.

### Multi-Region active-passive architecture

```mermaid
flowchart TB
  USERS[Users] --> ROUTE[Global traffic routing]
  ROUTE --> PRIMARY[Primary Region]
  ROUTE -. failover .-> SECONDARY[Recovery Region]
  PRIMARY --> DB1[(Primary data store)]
  DB1 -. replication / backup .-> DB2[(Recovery data store)]
  PRIMARY --> APP1[Application fleet]
  SECONDARY --> APP2[Warm standby / scaled recovery fleet]
  OBS[Health and replication monitoring] --> ROUTE
```

The diagram hides the most important design questions: write ownership, replication lag, split-brain prevention, recovery capacity and failback. State the consistency and data-loss assumptions explicitly.

### Migration wave and cutover

```mermaid
flowchart TD
  DISC[Discover applications and dependencies] --> ASSESS[Assess 7R strategy and readiness]
  ASSESS --> PILOT[Pilot migration wave]
  PILOT --> VALID[Validate performance, security and data]
  VALID --> CUT[Cut over production traffic]
  CUT --> MON[Hypercare and monitoring]
  MON --> DEC{Acceptance criteria met?}
  DEC -->|Yes| OPT[Optimize and decommission source]
  DEC -->|No| ROLLBACK[Execute rollback / recovery plan]
```

Cutover is a controlled state transition. Define data synchronization, write freeze or dual-write policy, DNS/client caching, validation, rollback authority and the point after which rollback is no longer safe.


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


## Deep dive: Connectivity, data gravity and migration waves

Hybrid and multi-Region architecture adds network, identity, data consistency and operational complexity. The decision to distribute a workload should be driven by latency, residency, resilience, capacity or business continuity requirements—not by geography alone.

### Hybrid connectivity design

Site-to-Site VPN provides encrypted connectivity over the internet. Direct Connect provides dedicated connectivity to AWS but does not automatically encrypt traffic. Transit Gateway can centralize routing among VPCs and supported on-premises connections. Plan address spaces, route propagation, DNS resolution, bandwidth, redundancy and failure behavior before moving workloads.

### Multi-Region data decisions

Compute can often be recreated in another Region, but data is harder. Choose between asynchronous replication, synchronous application-level coordination, global database features or backup-and-restore based on RPO, RTO and consistency needs. Cross-Region replication introduces lag, transfer cost and failure modes. Active/active writes require conflict resolution and clear ownership of each data item.

### Migration discovery and dependency mapping

Before selecting a migration approach, inventory servers, databases, storage, network dependencies, identity integrations, licensing, batch jobs, operational tools and external systems. Identify data gravity: moving a compute tier without its data may increase latency and transfer cost. Classify workloads by business criticality and technical coupling.

### Migration patterns

- **Rehost:** move with minimal application changes; fast but may preserve technical debt.
- **Replatform:** make targeted changes such as moving to managed databases.
- **Refactor/re-architect:** redesign for cloud-native capabilities; greater benefit and risk.
- **Repurchase:** replace with a SaaS or packaged product.
- **Retire:** remove unused workloads.
- **Retain:** keep workloads where migration is not currently justified.

~~~mermaid
flowchart TD
  Discover[Discover assets and dependencies] --> Assess[Assess business value, risk and complexity]
  Assess --> Wave[Group into migration waves]
  Wave --> Foundation[Build landing zone and connectivity]
  Foundation --> Pilot[Run pilot migration]
  Pilot --> Validate[Validate data, performance and operations]
  Validate --> Cutover[Cut over with rollback plan]
  Cutover --> Optimize[Modernize and optimize]
~~~

### Cutover and rollback

Define source-of-truth ownership during migration. For databases, decide how writes are paused, replicated or reconciled. Validate record counts, checksums and application behavior. Lower DNS TTL in advance where appropriate, but do not assume DNS changes instantly reach all clients. Establish a rollback deadline and specify what happens to writes accepted by the new environment after cutover.

## Additional practical exercise

Plan migration of a three-tier on-premises application to AWS. Produce dependency inventory, landing-zone prerequisites, connectivity design, migration wave sequence, database replication approach, cutover validation, rollback boundary and post-migration optimization plan.
