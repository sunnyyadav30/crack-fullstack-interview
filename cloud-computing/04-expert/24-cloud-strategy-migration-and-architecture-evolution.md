# 24. Cloud Strategy, Migration and Architecture Evolution

## Learning objectives
- Build a cloud strategy tied to measurable business outcomes and organizational capabilities.
- Assess workloads and select an appropriate migration or modernization path.
- Plan migration waves, data movement, cutover, rollback and decommissioning.
- Manage financial, security, organizational and technical risks throughout transformation.

## 1. Cloud strategy is a business strategy

A cloud strategy explains why an organization adopts cloud, which workloads belong where, how teams operate, how risk is governed and how value is measured. “Move everything to cloud” is not a strategy.

Start with outcomes such as:
- Improve release frequency and time to market.
- Increase resilience or geographic reach.
- Reduce data-center dependency or refresh costs.
- Improve developer productivity and standardization.
- Enable analytics, AI or managed capabilities.
- Meet data residency or contractual requirements.

Translate outcomes into indicators: deployment lead time, recovery test success, cost per transaction, provisioning time, SLO compliance and reduction in unsupported infrastructure.

## 2. Discovery and workload assessment

Create an application and infrastructure inventory before selecting migration waves. Capture:
- Business criticality, owner, users and lifecycle status.
- Runtime, OS, database, integrations and dependencies.
- Data volume, growth, sensitivity, residency and retention.
- Performance profile, peak traffic and latency requirements.
- Availability, RTO/RPO and backup/restore capability.
- Licensing, contracts, support status and technical debt.
- Current total cost and expected cloud operating cost.
- Skills, change constraints and migration complexity.

Map hidden dependencies: batch jobs, file transfers, identity integrations, DNS, certificates, network allowlists and operational processes. A technically successful server migration can still break a business workflow if a dependency is missed.

## 3. Migration and modernization strategies

The common “R” taxonomy is a useful starting point; labels vary between frameworks.

| Strategy | Meaning | When it may fit | Main trade-off |
|---|---|---|---|
| Retire | Remove unused capability | No meaningful business use remains | Requires owner confirmation and dependency checks |
| Retain | Keep in current environment | Constraint, low value or future decision | Continues existing operating cost |
| Rehost | Move with minimal application changes | Speed or data-center exit pressure | Preserves much technical debt |
| Relocate | Move a platform/workload largely as-is | Supported virtualization move | Limited modernization benefit |
| Repurchase | Replace with SaaS or another product | Commodity capability | Data migration and process change |
| Replatform | Make targeted changes, such as managed database | Improve operations without full rewrite | Compatibility and migration work |
| Refactor / re-architect | Redesign application | Strong business value or scaling constraints | Highest cost, scope and delivery risk |

Do not refactor every workload simply because it is moving. Choose the least disruptive strategy that achieves the required outcome, then create a modernization roadmap where value is proven.

## 4. Migration operating model and waves

A migration program needs business owners, cloud/platform, application, data, security, network and operations leads; repeatable migration patterns; clear decision and exception processes; training; support transition; and benefits tracking.

Group workloads into waves based on dependency, complexity, criticality and readiness. Start with low-risk pilots that validate landing zone, connectivity, identity, deployment pipeline, monitoring, cutover and rollback. Avoid moving tightly coupled systems in arbitrary independent batches.

~~~~mermaid
flowchart TD
  A[Business outcomes] --> B[Discover and inventory]
  B --> C[Assess dependencies risk and TCO]
  C --> D[Choose migration strategy]
  D --> E[Build landing zone and tooling]
  E --> F[Pilot wave]
  F --> G{Acceptance criteria met?}
  G -- No --> H[Fix gaps or rollback]
  H --> F
  G -- Yes --> I[Execute migration waves]
  I --> J[Optimize and modernize]
  J --> K[Measure outcomes and retire legacy]
~~~~

## 5. Migration execution lifecycle

1. **Plan:** define owner, scope, dependencies, strategy, target architecture, schedule and acceptance criteria.
2. **Prepare:** establish landing-zone controls, network paths, identity, DNS, certificates, backups, monitoring and runbooks.
3. **Replicate or transfer:** select data transfer method, encryption, bandwidth, consistency and validation.
4. **Test:** verify functional behavior, performance, security, observability, restore and operational support.
5. **Cut over:** freeze or synchronize writes as needed, switch traffic/DNS, validate transactions and monitor.
6. **Stabilize:** keep heightened monitoring and staffed support; reconcile data and resolve defects.
7. **Decommission:** retire old resources only after business sign-off, retention checks and rollback window expiry.

A rollback plan must be technically feasible. After writes occur in the new environment, reverting may require reverse replication or reconciliation; simply switching DNS back can cause split-brain or data loss.

## 6. Data migration and cutover patterns

- **Offline/bulk migration:** copy data during planned outage. Simple, but downtime depends on data size and transfer speed.
- **Online replication:** seed data, replicate ongoing changes, then perform a short cutover. Requires lag monitoring and consistency validation.
- **Dual-write:** write to old and new systems during transition. Risky unless idempotency, ordering, reconciliation and failure semantics are rigorously designed.
- **Strangler migration:** route selected functionality to the new system incrementally while legacy remains. Useful for gradual modernization, but creates temporary integration complexity.

Validate record counts, checksums, referential integrity, critical business totals and application-level invariants. Rehearse rollback and recovery before cutover.

## 7. Total cost and business case

Compare more than compute prices:
- Compute, storage, database and network egress.
- Inter-region transfer, backup, logging and security services.
- Licenses, support plans and third-party products.
- Migration tooling, parallel-run costs and data-center exit costs.
- Engineering effort, training, on-call and platform operations.
- Commitments, discounts, idle capacity and growth.
- Cost of downtime, risk reduction and business agility.

Migration may increase infrastructure spend while reducing time to market or operational risk. State financial and non-financial benefits; do not present theoretical savings as realized savings.

Track unit economics such as cost per transaction, active customer or workload. Use showback/chargeback where useful and assign accountable owners.

## 8. Risk management and common failure modes

| Risk | Mitigation |
|---|---|
| Incomplete dependency map | Discovery, traffic analysis, interviews and pilot validation |
| Data loss or corruption | Backups, checksums, replication monitoring and restore tests |
| Cutover exceeds window | Rehearsals, incremental sync and explicit rollback criteria |
| Security controls omitted | Landing-zone baseline, threat modeling and pre-cutover review |
| Costs exceed forecast | FinOps ownership, tagging, budgets and optimization |
| Skills gap | Training, paired operations and knowledge transfer |
| Lift-and-shift debt persists | Prioritized modernization backlog with business cases |
| Legacy retired too early | Retention checks, sign-off and rollback window |

## 9. Architecture evolution after migration

Migration is not the end state. Establish an improvement loop:
1. Measure reliability, latency, deployment performance, cost and developer experience.
2. Identify the highest-value constraint or risk.
3. Form a hypothesis and define a measurable success criterion.
4. Make a reversible change where possible.
5. Validate with telemetry and controlled rollout.
6. Update runbooks, architecture records and ownership.

Avoid premature microservices decomposition. A modular monolith, managed database and good deployment pipeline may provide substantial value before distributed architecture is justified. Evolve when team boundaries, scaling, release independence or reliability needs make benefits measurable.

## 10. Interview questions and answers

**Q1. What should a cloud strategy contain?**  
Business outcomes, workload placement principles, operating model, security and governance, skills, financial model, migration roadmap and measurable success criteria.

**Q2. How do you choose between rehost and refactor?**  
Compare urgency, business value, technical debt, risk, dependencies, cost and team readiness. Rehost can reduce immediate migration risk; refactor is justified when long-term value outweighs delivery and operational risk.

**Q3. How do you prioritize migration waves?**  
Use business criticality, dependency relationships, technical complexity, readiness, risk and value. Pilot repeatable patterns before high-impact workloads.

**Q4. How do you migrate a database with minimal downtime?**  
Seed the target, replicate changes, monitor lag and consistency, rehearse cutover, coordinate or pause writes, validate data and application behavior, then switch traffic. Define rollback and reverse-sync behavior first.

**Q5. Why is lift-and-shift not always successful?**  
It may move technical debt, inefficient architecture and poor operating practices without improving outcomes. It can still be rational when speed or data-center exit is the primary objective.

**Q6. When can the legacy environment be decommissioned?**  
After business and technical acceptance, integrity validation, retention checks, dependency verification, security review and expiry of the rollback window.

## 11. Practical exercises

1. Build a workload assessment matrix for a legacy monolith, stateless API and analytics pipeline. Choose a strategy and justify it.
2. Create a dependency map and sequence three migration waves. Identify shared services and blockers.
3. Write a cutover runbook for an online database migration, including validation, rollback and communication.
4. Prepare a total-cost model including transfer, logging, support, parallel run, engineering and operations.
5. Create a 12-month modernization roadmap with measurable outcomes, owners, risks and review checkpoints.

## 12. Key takeaways

- Cloud adoption should be driven by business outcomes and an explicit operating model.
- Inventory and dependency discovery are prerequisites for safe migration.
- Migration strategy is workload-specific; rehost, replatform and refactor solve different problems.
- Data validation, rehearsed cutover and realistic rollback determine migration safety.
- After migration, optimize architecture against measured reliability, delivery and unit-cost outcomes.

## Further reading
- [AWS Cloud Adoption Framework](https://docs.aws.amazon.com/whitepapers/latest/aws-caf-introduction/aws-caf-introduction.html)
- [Microsoft Cloud Adoption Framework](https://learn.microsoft.com/azure/cloud-adoption-framework/)
- [Google Cloud Adoption Framework](https://cloud.google.com/adoption-framework)
- [FinOps Framework](https://www.finops.org/framework/)
- [Google SRE books](https://sre.google/books/)
