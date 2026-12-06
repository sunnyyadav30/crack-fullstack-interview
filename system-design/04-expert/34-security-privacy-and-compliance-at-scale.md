# 34. Security, Privacy and Compliance at Scale

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

Security failures often occur between components: excessive trust, unclear data classification, leaked credentials, weak audit trails or backups outside the intended boundary. Compliance is not a document exercise; controls must be implemented and evidenced.

**Chapter goal:** build security controls and data governance into architecture across services, environments and jurisdictions.

## 2. Core concepts and internal workings

### Threat modeling and defense in depth

Identify assets, actors, trust boundaries, entry points and abuse cases. Use structured methods such as STRIDE to reason about spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege. Layer preventive, detective and recovery controls.

### Zero Trust and workload identity

Do not grant trust solely because traffic is inside a private network. Authenticate workloads, authorize each request, use short-lived credentials and restrict service identities to specific audiences and actions. mTLS can authenticate endpoints and protect service traffic.

### Data classification and protection

Classify data by sensitivity, purpose and retention. Apply encryption in transit and at rest, key separation, tokenization or masking, least-privilege access and controlled exports. Encryption does not prevent misuse by an authorized compromised process.

### Privacy lifecycle

Collect only necessary data, define purpose and retention, support access/correction/deletion obligations where applicable, and track data through replicas, logs, analytics and backups. Data lineage helps prove where sensitive fields flow.

### Auditability and evidence

Record who performed which sensitive action, on which resource, when and with what outcome. Protect audit logs from tampering, restrict access and define retention. Compliance frameworks differ; map actual controls to applicable obligations with legal and security owners.

## 3. Architecture and execution model

Build a data-flow inventory and threat model for critical journeys. For each sensitive data class, define collection purpose, access policy, encryption/key ownership, retention, deletion propagation, logging restrictions and residency. Turn controls into automated tests and evidence-producing operational processes.

~~~mermaid
flowchart TD
  Actor[User / Workload identity] --> Auth[Authenticate and authorize]
  Auth --> Policy[Policy decision at resource boundary]
  Policy --> Service[Service processes classified data]
  Service --> Encrypt[Encryption and key management]
  Service --> Audit[Tamper-resistant audit event]
  Service --> Retention[Retention / deletion policy]
  Encrypt --> Store[(Protected storage)]
  Audit --> Monitor[Detection and investigation]
  Retention --> Verify[Deletion and compliance evidence]
~~~

Use the diagram to explain ownership and the control/data path. For a production design, add deployment boundaries, data classification, protocols, timeouts and recovery procedures where they affect the system's guarantees.

## 4. Worked system design example

A healthcare scheduling platform classifies patient identifiers and appointment details as sensitive. Services use workload identity and least-privilege access; database and object storage encryption use managed keys with restricted key policies. Logs contain opaque record IDs rather than raw health details. Retention jobs propagate deletion to search indexes and derived exports, while backup expiry is documented and auditable.

~~~mermaid
flowchart TD
  Data[Sensitive data enters system] --> Classify[Classify purpose and sensitivity]
  Classify --> Access[Authenticate and authorize access]
  Access --> Protect[Encrypt, minimize and mask]
  Protect --> Process[Process within approved boundary]
  Process --> Audit[Record protected audit evidence]
  Process --> Retain[Apply retention and deletion policy]
  Retain --> Verify[Verify derived copies and backups]
~~~

This is an iterative engineering loop. A production architecture should be validated through workload tests, failure exercises, security review and operational evidence—not only design-time reasoning.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Central policy vs. local enforcement | Central policy improves consistency; local enforcement at resource owners reduces bypass risk and supports contextual checks. |
| Encryption vs. usability | Encryption reduces exposure from storage compromise but requires key lifecycle, access control, rotation and recovery. |
| Detailed audit vs. privacy | Audit detail supports investigation but can itself contain sensitive data; minimize and protect it. |
| Data minimization vs. analytics | Collecting less data reduces privacy risk but may limit future analytics; purpose and retention must be explicit. |

A sound decision is conditional. State the workload, business invariants, failure assumptions and operational capabilities under which the selected option is preferable.

## 6. Failure modes and common mistakes

- Treating private network location as proof of trust.
- Logging credentials, tokens or sensitive payloads.
- Encrypting data but leaving keys broadly accessible.
- Forgetting derived datasets, backups and exports in deletion workflows.
- Claiming compliance based only on infrastructure configuration without evidence of operating controls.

Review the design for partial completion, stale derived state, duplicate operations, overload, regional or dependency failure, security boundary bypass and recovery. Assign an owner to each operationally significant risk.

## 7. Interview questions and answers

### Q1. What does Zero Trust mean architecturally?

**Answer:** It means access is not granted solely based on network location. Each request is authenticated and authorized using identity, resource, context and policy, with least privilege and continuous verification.

### Q2. Why is encryption at rest insufficient by itself?

**Answer:** An authorized or compromised application may still read decrypted data, and key access may be overly broad. Security also requires identity, authorization, key separation, monitoring and data minimization.

### Q3. What belongs in an audit event?

**Answer:** A stable actor and resource reference, action, timestamp, outcome, relevant context and correlation ID, while excluding secrets and minimizing sensitive payloads.

## 8. Practical exercises

1. Threat-model a payment processing workflow using STRIDE. Identify trust boundaries, abuse cases and mitigations.
2. Create a data lifecycle map for customer PII across primary database, cache, search index, analytics, logs and backups. Define retention and deletion behavior.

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
