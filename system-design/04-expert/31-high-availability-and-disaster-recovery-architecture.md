# 31. High Availability and Disaster Recovery Architecture

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

High availability reduces interruption during expected failures; disaster recovery restores service after a severe event. A backup or second region does not prove recoverability until restoration and application correctness have been tested.

**Chapter goal:** design measurable recovery capabilities for component, zone and regional disasters.

## 2. Core concepts and internal workings

### Availability and error budgets

Availability is measured over a defined period and service boundary. Error budgets quantify allowed unreliability under an SLO and can guide release risk. Availability calculations must account for dependencies and whether components fail independently.

### RTO and RPO

Recovery Time Objective is the target time to restore service; Recovery Point Objective is the maximum acceptable data loss measured in time. They are business requirements that drive backup frequency, replication mode, standby capacity and runbook automation.

### Backup and restore

Backups may be full, incremental or continuous/PITR. Protect backup credentials and copies from production compromise. Test restore into an isolated environment, verify integrity and application-level invariants, and include encryption keys and configuration.

### DR strategies

Backup-and-restore has lower standby cost but longer RTO. Pilot light keeps core data and minimal services ready. Warm standby runs scaled-down capacity. Multi-site active-active can reduce recovery time but has highest complexity and consistency demands.

### Testing and business continuity

Test component failover, region loss, credential compromise, data corruption and operator error. Define decision authority, communications, dependencies, recovery order and evidence of success. A tabletop exercise tests decisions; a restore drill tests mechanics.

## 3. Architecture and execution model

Translate business impact into RTO/RPO per workload tier. Map the failure scenarios each strategy covers, then prove the recovery path through regular drills. Include DNS, identity, keys, network, deployment artifacts, secrets, observability and external dependencies—not just database data.

~~~mermaid
flowchart TD
  Incident[Disaster or major failure] --> Declare[Detect and declare incident]
  Declare --> Scope[Identify affected services and data]
  Scope --> Strategy{Recovery strategy}
  Strategy --> Restore[Restore from backup / PITR]
  Strategy --> Promote[Promote replicated standby]
  Strategy --> Route[Activate alternate site]
  Restore --> Validate[Validate integrity and dependencies]
  Promote --> Validate
  Route --> Validate
  Validate --> Serve[Restore critical user journeys]
  Serve --> Reconcile[Reconcile data and resume normal operations]
~~~

Use the diagram to explain ownership and the control/data path. For a production design, add deployment boundaries, data classification, protocols, timeouts and recovery procedures where they affect the system's guarantees.

## 4. Worked system design example

A payment reporting platform has a 4-hour RTO and 15-minute RPO. It maintains encrypted point-in-time backups in a separate account and a warm standby environment. A quarterly drill restores a backup to an isolated environment, verifies transaction counts and checksums, restores keys and configuration, then runs representative queries. The measured recovery time is compared with the objective; gaps create tracked remediation work.

~~~mermaid
sequenceDiagram
  participant Ops as Incident Commander
  participant Monitor
  participant Standby
  participant Data as Replicated / Backup Data
  participant Router
  Monitor-->>Ops: Regional service objective breached
  Ops->>Standby: Activate recovery environment
  Standby->>Data: Promote or restore validated data
  Data-->>Standby: Recovery point verified
  Standby-->>Ops: Critical dependencies healthy
  Ops->>Router: Switch traffic after validation
  Router-->>Ops: Recovery checks pass
~~~

This is an iterative engineering loop. A production architecture should be validated through workload tests, failure exercises, security review and operational evidence—not only design-time reasoning.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Backup-and-restore vs. warm standby | Backup-and-restore is cheaper but slower; warm standby reduces RTO at recurring infrastructure and testing cost. |
| Synchronous vs. asynchronous replication | Synchronous replication reduces data-loss window but can increase write latency and dependency on remote availability. |
| Immutable backups vs. operational convenience | Immutable copies resist destructive compromise but require retention, access and restore processes. |
| Frequent drills vs. disruption risk | Frequent tests improve confidence; production failover tests need controlled scope and clear abort criteria. |

A sound decision is conditional. State the workload, business invariants, failure assumptions and operational capabilities under which the selected option is preferable.

## 6. Failure modes and common mistakes

- Claiming an RTO/RPO without measuring a restore.
- Keeping backups in the same failure and credential domain as production.
- Assuming replication protects against accidental deletion or corruption.
- Forgetting encryption keys, DNS, identity and secrets during recovery.
- Failing to validate business invariants after data restoration.

Review the design for partial completion, stale derived state, duplicate operations, overload, regional or dependency failure, security boundary bypass and recovery. Assign an owner to each operationally significant risk.

## 7. Interview questions and answers

### Q1. What is the difference between RTO and RPO?

**Answer:** RTO is the target duration to restore service after disruption. RPO is the maximum acceptable amount of data loss, expressed as a time interval.

### Q2. Why are backups not sufficient for disaster recovery?

**Answer:** Backups may be corrupt, inaccessible, incomplete or impossible to restore within the target. Recovery also requires infrastructure, keys, configuration, identity, routing and validation.

### Q3. What is a warm standby?

**Answer:** A secondary environment runs a reduced but functional version of the system and can be scaled up during a disaster, balancing recovery speed and cost.

## 8. Practical exercises

1. Create an RTO/RPO matrix for authentication, checkout, analytics and image processing. Recommend a DR strategy for each and justify the cost.
2. Design a restore drill for a relational database including backup isolation, key recovery, PITR, integrity checks and application validation.

For each exercise, produce a concise design brief, architecture diagram, critical data flow, decision record and failure/recovery analysis. State what you would measure after launch to validate the design.

## 9. Key takeaways

- Begin with product outcomes, invariants and workload assumptions.
- Make authoritative state and ownership boundaries explicit.
- Understand the internal mechanism and operational failure modes of each pattern.
- Evaluate architecture through measurable reliability, latency, security and cost outcomes.
- Prefer incremental, reversible decisions when uncertainty is high.
- Treat production validation and operational ownership as part of the design.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)

---

**Design for the workload. Make trade-offs explicit. Lead through evidence.**
