# 22. Cloud Governance, Compliance, Risk and Operating Models

## Learning objectives
- Design governance balancing delivery speed, security, compliance and cost.
- Distinguish governance, risk management, compliance and assurance.
- Understand landing zones, policy-as-code, control ownership and audit evidence.
- Select an operating model and measure whether controls work.

## 1. Governance, risk and compliance

**Governance** defines decision rights, principles, accountability and guardrails. **Risk management** identifies threats and uncertainty, evaluates likelihood and impact, and chooses treatment. **Compliance** demonstrates adherence to applicable legal, regulatory, contractual and internal requirements. **Assurance** provides evidence that controls are suitably designed and operating.

Compliance is not synonymous with security. A workload can pass an audit and still be vulnerable; security engineering must continuously address threats beyond a checklist.

A practical governance model answers:
1. Who owns the platform, workloads, data and controls?
2. Which decisions are centralized and which delegated?
3. What is mandatory, recommended or prohibited?
4. How are exceptions approved, time-bounded and reviewed?
5. What evidence proves controls operate continuously?

## 2. Landing zones and account structure

A landing zone is a governed foundation for deploying workloads. It commonly includes:
- Organization, account, subscription or project hierarchy.
- Federated identity, role design and privileged access workflows.
- Network topology, shared services and controlled egress.
- Central audit logging and security monitoring.
- Encryption and key-management standards.
- Policy baselines, resource inventory and tagging.
- Budgeting, cost allocation and quota management.

~~~~mermaid
flowchart TB
  Org[Cloud organization] --> Guard[Organization guardrails]
  Org --> Shared[Shared services account]
  Shared --> IdP[Identity and access]
  Shared --> Log[Audit and security logs]
  Shared --> Net[Network connectivity]
  Org --> A[Workload account A]
  Org --> B[Workload account B]
  Guard --> A
  Guard --> B
~~~~

Separate environments and trust boundaries according to blast radius, data sensitivity, ownership and regulatory requirements. Avoid one giant shared account where permissions and failures are difficult to isolate.

## 3. Policy as code and control types

Policy as code expresses rules in machine-evaluable form and integrates them into provisioning or deployment. Examples: deny public storage by default, require approved regions, enforce encryption, restrict privileged containers and require owner/cost metadata.

- **Preventive:** block or constrain an unsafe action before it occurs.
- **Detective:** identify a violation after it occurs.
- **Corrective:** remediate a detected violation automatically or through an owner workflow.
- **Compensating:** reduce risk when the preferred control cannot be implemented.

A pipeline check alone is insufficient if users can create resources through a console or another API. Combine organization policies, identity restrictions, CI checks, runtime detection and periodic review.

Version and test policies. Start in audit mode where appropriate, measure impact, provide actionable failure messages and define an exception workflow with expiry.

## 4. Control mapping and evidence

Map each obligation to an implemented control, owner, evidence source, review frequency and remediation path.

| Requirement | Control example | Evidence |
|---|---|---|
| Least privilege | Federated roles and access reviews | IAM export, review record |
| Data protection | Encryption and managed keys | Configuration, rotation evidence |
| Auditability | Central immutable audit logs | Delivery health, retention config |
| Resilience | Tested backups and recovery | Restore results, RTO/RPO report |
| Vulnerability management | Image and dependency scanning | Scan reports, remediation SLAs |
| Cost accountability | Owner and cost-center metadata | Allocation coverage, budget alerts |

Do not collect evidence only before an audit. Automate evidence collection and preserve integrity, timestamps, access controls and retention.

## 5. Data governance and regulatory considerations

Classify data by sensitivity and define rules for collection, access, processing, storage, transfer, retention and deletion. Consider:
- Data residency and cross-border transfer restrictions.
- Data minimization and purpose limitation.
- Encryption in transit and at rest, plus key custody.
- Backup location and retention.
- Access logging and privileged access review.
- Deletion propagation to replicas, caches, exports and backups.
- Third-party processors and contractual obligations.

Requirements depend on geography, sector, data type and contracts. Partner with legal, privacy, security and compliance specialists rather than interpreting regulations from a cloud feature checklist.

## 6. Operating models and decision rights

- **Centralized:** a central team provisions and operates most resources. Consistency is high, but queues and bottlenecks can form.
- **Decentralized/federated:** product teams own workloads within organization-wide guardrails. It enables autonomy but requires standards and skills.
- **Cloud Center of Excellence (CCoE):** cross-functional group establishes patterns, education, governance and adoption. It should enable teams, not become an approval gate for every change.
- **Platform-led:** platform team provides self-service paved roads; workload teams retain application and data ownership.

| Capability | Platform / central | Workload team |
|---|---|---|
| Organization guardrails | Define and operate | Follow and provide feedback |
| Shared network and identity | Operate | Request approved integrations |
| Application code and data | Provide standards/tools | Own and operate |
| Workload SLO and on-call | Consult/support | Accountable |
| Central security telemetry | Operate pipeline | Respond to findings |
| Cost allocation | Define model/reporting | Own usage and optimization |

## 7. Financial governance and FinOps

- Establish account/project ownership and cost-center metadata.
- Allocate shared costs with a transparent method.
- Set budgets and anomaly detection.
- Review commitment discounts against utilization and flexibility.
- Track unit economics such as cost per request, customer or transaction.
- Include data transfer, support, licenses and operational labor in total cost.

A budget alert is not a cost strategy. Teams need usage context, accountable owners and actions such as rightsizing, scheduling or architectural changes.

## 8. Governance lifecycle and metrics

1. Define principles and control objectives.
2. Translate objectives into policies and platform defaults.
3. Test policies and deploy progressively.
4. Monitor coverage, violations and exceptions.
5. Assign remediation and verify closure.
6. Review controls after incidents, audits and architecture changes.

Useful measures include percentage of resources with owners, policy compliance by severity, age of exceptions, privileged access review completion, audit-log coverage, vulnerability remediation time, restore-test success and unallocated spend.

Avoid optimizing only for policy count or blocked deployments. A control that blocks legitimate work without reducing risk is a poor control.

## 9. Interview questions and answers

**Q1. Governance vs compliance?**  
Governance establishes decision rights, accountability and guardrails. Compliance demonstrates adherence to specific obligations. Governance should produce controls and evidence, but compliance does not guarantee security.

**Q2. What belongs in a landing zone?**  
Governed account structure, identity, network, logging, security baseline, policy enforcement, resource inventory and financial ownership.

**Q3. Preventive vs detective controls?**  
Preventive controls stop unsafe actions before execution; detective controls discover violations afterward. Both are needed because prevention can be bypassed or incomplete.

**Q4. How should exceptions work?**  
Require a named owner, business justification, risk assessment, compensating controls, approver, expiry date and periodic review.

**Q5. How do you balance autonomy and control?**  
Centralize non-negotiable risk boundaries and shared foundations, then provide self-service within them. Automate policy feedback and make the supported path easier than bypassing it.

**Q6. What proves a control is effective?**  
Evidence that it is correctly designed, covers relevant assets, operates consistently and leads to timely remediation. A policy document alone is not evidence of operation.

## 10. Practical exercises

1. Design a landing zone for development, staging and production. Include account boundaries, identity, network, logging, policy and cost ownership.
2. Write policy rules for encryption, approved regions, mandatory tags and public exposure. Define tests and an exception workflow.
3. Build a control-evidence matrix for backup recovery, privileged access and vulnerability management.
4. Propose an operating model for 12 product teams and a small central platform/security group.
5. Create a governance scorecard with leading indicators and explain how each metric could be gamed.

## 11. Key takeaways

- Governance is ownership, decision rights, controls and feedback—not a document repository.
- Compliance needs continuous, trustworthy evidence; it does not replace threat modeling.
- Landing zones and policy-as-code establish safe defaults and reduce drift.
- Autonomy works when teams have clear ownership, paved roads and enforceable risk boundaries.

## Further reading
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST SP 800-53 Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [CIS Critical Security Controls](https://www.cisecurity.org/controls)
- [FinOps Framework](https://www.finops.org/framework/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
