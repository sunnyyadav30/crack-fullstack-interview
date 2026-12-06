# 31. AWS Backup, Disaster Recovery and Data Protection Services

## Learning objectives
- Distinguish backups, snapshots, replication and disaster recovery.
- Explain AWS Backup plans, vaults, recovery points and policy-based management.
- Design cross-account and cross-Region backup protection.
- Understand vault lock, restore testing and application consistency.
- Define RPO/RTO and validate recovery through practical exercises.

## 1. Backup is a recoverability capability

A backup is a retained recovery point. Replication maintains another copy of data, often to improve availability or reduce recovery time. Replication can also copy accidental deletion, corruption or malicious changes. A resilient data-protection design uses independent recovery points, access controls and tested restoration.

Define:
- **RPO (Recovery Point Objective):** maximum tolerable data loss measured in time.
- **RTO (Recovery Time Objective):** target time to restore service.
- **Retention:** how long recovery points must remain available.
- **Recovery scope:** database, application, configuration, identity, encryption keys and dependencies.

## 2. AWS Backup

AWS Backup centralizes backup policy and management for supported AWS services and resources. Capabilities and supported resource types vary, so verify current service support and Region availability.

Core concepts:
- **Backup plan:** defines schedule, lifecycle and backup rules.
- **Backup selection:** identifies resources by assignment, tags or supported criteria.
- **Backup vault:** stores recovery points and controls access.
- **Recovery point:** a backup artifact that can be used to restore a resource.
- **Lifecycle:** moves eligible recovery points to lower-cost storage or expires them.
- **Copy action:** copies recovery points to another vault or Region where supported.
- **Backup policies:** can be managed centrally through AWS Organizations for supported scenarios.

## 3. Centralized backup architecture

```mermaid
flowchart TB
  ORG[AWS Organization] --> PROD[Production account]
  ORG --> DEV[Development account]
  PROD --> RES1[Database / EBS / EFS / supported resources]
  DEV --> RES2[Workload resources]
  RES1 --> PLAN[AWS Backup plan]
  RES2 --> PLAN
  PLAN --> VAULT[Source backup vault]
  VAULT --> COPY[Cross-account / cross-Region copy]
  COPY --> VAULT2[Central backup account vault]
  VAULT2 --> LOCK[Vault Lock / restricted deletion]
  VAULT2 --> AUDIT[Backup audit and compliance evidence]
```

A separate backup account helps reduce the risk that workload administrators can delete both production data and its recovery points. Protect the backup account's root access, roles, vault policies and encryption keys.

## 4. Vault Lock and immutability

AWS Backup Vault Lock can enforce retention controls for supported backup vaults. Governance mode and compliance mode have different administrative and immutability properties; understand the configured mode and any cooling-off or irreversibility behavior before enabling it.

Immutability is useful against accidental or malicious deletion, but it does not prove a backup is complete, consistent or restorable. Retention policies must also meet legal and privacy deletion requirements.

## 5. Cross-account and cross-Region protection

Copying backups to a separate account and Region can protect against compromise or regional failure. Consider:
- Resource and service support for backup copy.
- KMS key policies and cross-account encryption requirements.
- Backup vault policies and organization guardrails.
- Data residency and regulatory restrictions.
- Copy completion time and cost.
- Retention consistency between source and destination.
- Recovery credentials and permissions in the target account.

A backup that depends on a key or role unavailable during an incident may be unusable. Protect recovery dependencies as carefully as the backup data.

## 6. Application-consistent recovery

A crash-consistent snapshot may capture storage at a point in time without coordinating application buffers or multi-volume writes. For databases and distributed applications, use supported application-aware backup methods or database-native backup capabilities where needed.

Recovery should include:
1. Restore data into an isolated environment.
2. Validate encryption key availability and permissions.
3. Check database consistency and schema compatibility.
4. Restore application configuration and secrets.
5. Reconnect dependencies safely.
6. Validate business invariants and data freshness.
7. Shift traffic only after recovery acceptance.

## 7. Recovery workflow

```mermaid
sequenceDiagram
  participant OPS as Recovery operator
  participant VAULT as Backup vault
  participant KMS as KMS
  participant RESTORE as Recovery environment
  participant APP as Application validation
  OPS->>VAULT: Select approved recovery point
  OPS->>KMS: Verify key access
  KMS-->>OPS: Key authorization confirmed
  OPS->>RESTORE: Restore resources
  RESTORE-->>OPS: Resource restore complete
  OPS->>APP: Start dependencies and run validation
  APP-->>OPS: Data and business checks
  alt Recovery accepted
    OPS->>APP: Approve controlled traffic shift
  else Recovery rejected
    OPS->>VAULT: Select alternate recovery point
  end
```

A restore job completing successfully does not mean the application is recovered. Test the whole service and its dependencies.

## 8. RPO/RTO design matrix

| Pattern | Typical recovery characteristics | Trade-off |
|---|---|---|
| Backup and restore | Usually longer RTO; RPO based on backup frequency | Lower standby cost, slower recovery |
| Cross-Region backup copies | Recovery after regional loss, restore required | Copy delay and restore time |
| Pilot light | Core data/services prepared; scale on disaster | Moderate cost and automation |
| Warm standby | Reduced-capacity running environment | Higher cost, faster activation |
| Active-active | Traffic served from multiple Regions | Highest complexity, consistency and cost |

Do not promise a numerical RTO/RPO from a pattern name. Measure backup frequency, copy lag, restore duration, dependency startup, DNS/client caching and validation time.

## 9. Backup governance and monitoring

Monitor backup job success/failure, recovery point age, copy status, vault access, restore tests and policy compliance. Use AWS Backup audit capabilities and organization-level controls where supported.

Define:
- Resource coverage and exclusions.
- Backup owner and retention policy.
- Encryption and key lifecycle.
- Cross-account copy and separation of duties.
- Restore test schedule and evidence.
- Incident access and break-glass process.
- Legal hold and deletion workflows.

## 10. Common mistakes
- Assuming replication is a backup.
- Storing backups in the same account with the same administrative blast radius.
- Forgetting KMS keys and restore permissions.
- Never testing restore.
- Confusing backup completion with application recovery.
- Setting retention without legal and cost review.
- Assuming every AWS resource is supported by AWS Backup.
- Failing to monitor backup job and copy failures.
- Using a backup frequency that cannot meet the RPO.

## 11. Interview questions and answers

### Q1. Compare backup and replication.
**Answer:** Backup creates retained recovery points for restoration. Replication maintains copies for availability or distribution but can replicate corruption and deletion. Many systems need both.

### Q2. What are RPO and RTO?
**Answer:** RPO is the maximum tolerable data-loss window. RTO is the target time to restore service.

### Q3. Why use a separate backup account?
**Answer:** It reduces the chance that compromised workload credentials can delete both production resources and their recovery points.

### Q4. What does AWS Backup centralize?
**Answer:** Backup plans, selections, vaults, recovery points, lifecycle and supported copy/restore workflows across supported AWS resources.

### Q5. What is Vault Lock?
**Answer:** It enforces retention and deletion controls for supported backup vault recovery points. The selected mode has important administrative and immutability implications.

### Q6. Why are KMS keys part of recovery planning?
**Answer:** Encrypted backups may be unreadable if required keys are disabled, deleted or inaccessible to recovery roles.

### Q7. Does a successful restore job prove the application is recovered?
**Answer:** No. Validate data consistency, configuration, dependencies, identity, network paths and business operations.

### Q8. How do you prove an RTO target?
**Answer:** Run timed recovery exercises that include detection, decision, restore, dependency activation, validation and traffic shift.

## 12. Practical exercises
1. Create a backup policy matrix for S3, EBS, RDS and EFS, checking current AWS Backup support.
2. Design a cross-account, cross-Region backup architecture with KMS key access.
3. Define RPO/RTO for a customer-facing database and calculate the required backup frequency.
4. Restore a backup into an isolated environment and record the full recovery time.
5. Write a runbook for a regional outage, including failover, write fencing and failback.

## Additional diagrams: immutability and recovery objectives

### Backup protection layers

```mermaid
flowchart TD
  PROD[Production workload account] --> PLAN[Central backup plan]
  PLAN --> VAULT[Recovery points in backup vault]
  VAULT --> COPY[Cross-account copy]
  COPY --> LOCK[Vault Lock / deletion protection]
  LOCK --> KEY[KMS key and recovery role protection]
  KEY --> TEST[Scheduled restore tests]
  TEST --> EVIDENCE[Recovery evidence and compliance]
```

The vault, KMS key, backup role and restore environment are all part of the recovery system. Protecting only the backup objects leaves other critical deletion or access paths exposed.

### Map workload requirements to recovery strategy

```mermaid
flowchart TD
  REQ[Define RPO and RTO] --> DATA{How much data loss is acceptable?}
  DATA -->|Hours or more| BACKUP[Frequent backup and restore]
  DATA -->|Minutes| COPY[Frequent snapshots / cross-Region copies]
  DATA -->|Near-zero target| REPL[Replication with consistency controls]
  BACKUP --> TIME[Measure restore and validation time]
  COPY --> TIME
  REPL --> TIME
  TIME --> TEST[Run recovery exercise]
  TEST -->|Miss target| DESIGN[Improve frequency, capacity or automation]
  DESIGN --> REQ
```

A near-zero RPO target usually requires replication or another continuously synchronized design, but replication alone is not a backup. Preserve independent recovery points for logical corruption and destructive events.


## 13. Key takeaways
- Backups, replication and DR solve different problems.
- Separate backup administration from workload administration.
- Protect encryption keys, identities and recovery dependencies.
- Recovery point existence is not proof of recoverability.
- Measure RTO/RPO with full application restore exercises.

## Further reading
- [AWS Backup Developer Guide](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [AWS Backup Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html)
- [AWS Backup policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_backup.html)
- [AWS Well-Architected Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Disaster Recovery of Workloads on AWS](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html)
