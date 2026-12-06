# 20. Multi-Account Architecture and AWS Governance

## Learning objectives
- Design an AWS Organizations account hierarchy.
- Explain Control Tower, landing zones and account vending.
- Apply SCPs, delegated administration and centralized logging.
- Balance governance, autonomy and developer velocity.

## 1. Why multi-account architecture?
Accounts provide isolation for workloads, environments, teams, security functions and billing. A multi-account strategy reduces blast radius and supports independent quotas and delegated ownership. It also introduces cross-account identity, networking, logging and policy design.

A common structure includes management, security tooling, log archive, shared services/networking, production and non-production accounts. Exact OU design should reflect organizational boundaries and regulatory needs.

## 2. AWS Organizations and SCPs
Organizations groups accounts into OUs and applies organization-wide governance. SCPs define maximum available permissions for member accounts; they do not grant permissions. Combine them with IAM roles, permission boundaries, resource policies and operational controls.

Avoid overly broad denies that block security tooling, recovery or global service operations. Test policies in a non-production OU and maintain a documented exception process.

## 3. AWS Control Tower and landing zones
Control Tower helps establish and govern a multi-account landing zone using Organizations and integrated controls. A landing zone typically includes account structure, identity, centralized logging, security baselines, networking patterns and guardrails.

Account Factory and related account-vending workflows can standardize new account creation. Customize only where needed; uncontrolled customization can complicate upgrades and governance.

## 4. Centralized security and logging
Use dedicated security and log archive accounts with tightly restricted access. Centralize CloudTrail, Config and security findings where appropriate. Separate log writers from log readers, protect retention and use cross-account roles for investigation.

## 5. Delegated administration and shared services
Organizations supports delegated administration for selected services. Delegate to purpose-built accounts rather than using the management account for every operational task. Shared networking can use Transit Gateway, centralized egress and DNS patterns, but ensure isolation between trust zones.

## 6. Governance as product
Provide secure defaults, account vending, approved modules, self-service identity and clear exception paths. Measure time to provision, policy exceptions, control coverage, incident trends and developer friction.

## 7. Common mistakes
- Running workloads in the management account.
- Treating SCPs as permission grants.
- Over-centralizing every network path and creating bottlenecks.
- Giving log archive administrators broad write access.
- Creating accounts without owners, budgets or lifecycle.
- Failing to test emergency and recovery roles.

## 8. Interview questions and answers

### Q1. Why is multi-account architecture recommended?
**Answer:** It provides isolation, delegated administration, blast-radius reduction, cost attribution and independent service quotas. Cross-account access still needs secure trust design.

### Q2. What is a landing zone?
**Answer:** A governed baseline for accounts, identity, networking, logging, security and policies that provides a repeatable foundation for workloads.

### Q3. What is AWS Control Tower?
**Answer:** Control Tower helps set up and govern a multi-account AWS environment with landing-zone capabilities, account provisioning and guardrails.

### Q4. What is the difference between an OU and an account?
**Answer:** An OU groups accounts for policy and governance. An account is the resource, access and billing boundary where workloads are deployed.

### Q5. Do SCPs grant permissions?
**Answer:** No. They limit the maximum permissions available to principals in member accounts. IAM or resource policies must still permit actions.

### Q6. Why isolate log archive and security accounts?
**Answer:** It separates evidence retention and security operations from workload administration, reducing the chance that a compromised workload account can alter all audit data.

### Q7. What is account vending?
**Answer:** It is an automated, standardized process to provision new accounts with ownership, baseline policies, logging, identity and network integration.

### Q8. Why avoid using the management account for workloads?
**Answer:** It has organization-level privileges and a larger blast radius. Keeping it focused on organization management reduces exposure and operational risk.

### Q9. What is delegated administration?
**Answer:** It allows selected member accounts to administer supported organization-integrated services, reducing reliance on the management account.

### Q10. How should SCP exceptions be handled?
**Answer:** Document business need, owner, risk, compensating controls, approver and expiry. Test the exception and review it periodically.

### Q11. What makes a landing zone secure?
**Answer:** Strong identity, least privilege, centralized audit logging, network segmentation, preventive and detective guardrails, account lifecycle and tested incident access.

### Q12. How do you measure governance effectiveness?
**Answer:** Measure control coverage, policy drift, exception age, account provisioning time, incident trends and developer experience rather than counting policies alone.

### Q13. How do you prevent a compromised workload account from deleting centralized audit evidence?
**Answer:** Store logs in a dedicated log archive account, restrict write and retention administration separately, use organization trails and protected storage controls, and monitor changes to logging configuration. Workload administrators should not have authority to alter the central archive.

### Q14. What is the difference between preventive and detective guardrails in a landing zone?
**Answer:** Preventive guardrails block disallowed actions before they occur, often through policies. Detective guardrails identify noncompliant state or activity after it appears, using services such as Config and security findings. Both are needed because not every risk can be prevented at provisioning time.

### Q15. How would you design emergency access across multiple AWS accounts?
**Answer:** Establish tightly controlled break-glass roles with strong authentication, narrow trust, monitored use, tested recovery procedures and post-use review. Ensure access remains possible during identity-provider or network disruption without creating permanent broad privileges.

## 9. Practical exercises
1. Design an OU/account hierarchy for a company with production, development, security and shared networking.
2. Define SCP guardrails and explain their interaction with IAM.
3. Draw centralized logging and security finding flows across workload accounts.
4. Design an account vending checklist with owner, budget, baseline and decommissioning.

## Architecture diagrams: landing zones and organization guardrails

### Landing zone account architecture

```mermaid
flowchart TB
  ORG[AWS Organization] --> ROOT[Organization root]
  ROOT --> SEC[Security OU]
  ROOT --> INFRA[Infrastructure OU]
  ROOT --> PROD[Production OU]
  ROOT --> SDLC[SDLC OU]
  SEC --> LOG[Log archive account]
  SEC --> AUDIT[Security tooling account]
  INFRA --> NET[Network / shared services account]
  PROD --> APP1[Production workload account]
  PROD --> APP2[Production workload account]
  SDLC --> DEV[Development account]
  SDLC --> TEST[Test account]
  CT[AWS Control Tower landing zone] -. establishes baseline and guardrails .-> ORG
```

A landing zone establishes a governed multi-account environment. Separate security and log archive accounts reduce the risk that a compromised workload account can alter centralized audit evidence.

### Preventive, detective and responsive guardrails

```mermaid
flowchart LR
  CHANGE[Account or resource change] --> PRE[Preventive: SCP / policy guardrails]
  PRE --> DET[Detective: Config / Security Hub findings]
  DET --> RESP[Responsive: automation / incident workflow]
  RESP --> FIX[Remediate and record evidence]
  FIX --> CHANGE
```

Preventive controls constrain actions, detective controls identify deviations and responsive controls coordinate remediation. No single control replaces the others.

### Account vending lifecycle

```mermaid
sequenceDiagram
  participant TEAM as Workload team
  participant PORTAL as Account vending workflow
  participant ORG as Organizations / Control Tower
  participant BASE as Baseline automation
  TEAM->>PORTAL: Request account with owner and purpose
  PORTAL->>ORG: Create or enroll account
  ORG-->>PORTAL: Account and OU placement
  PORTAL->>BASE: Apply identity, logging, network and budget baseline
  BASE-->>PORTAL: Baseline validation
  PORTAL-->>TEAM: Account ready with ownership and guardrails
```

Account vending should be repeatable, auditable and idempotent. Include lifecycle, exception and decommission workflows, not just account creation.


## 10. Key takeaways
- Multi-account architecture improves isolation and governance when boundaries are intentional.
- Control Tower and landing zones standardize account foundations.
- SCPs constrain permissions; they do not grant them.
- Centralized logging needs separate administrative protection.
- Governance should enable safe self-service, not only add approvals.

## Further reading
- [AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- [AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html)
- [Landing zone concepts](https://docs.aws.amazon.com/prescriptive-guidance/latest/designing-control-tower-landing-zone/welcome.html)
- [AWS multi-account strategy](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/welcome.html)


## Deep dive: Landing zones, guardrails and delegated ownership

A landing zone is a governed multi-account foundation that provides repeatable account provisioning, identity integration, logging, security controls and network patterns. AWS Control Tower can help establish and govern a landing zone, while AWS Organizations provides the account hierarchy and policy attachment model. Neither removes the need for an operating model that assigns owners to exceptions, security findings and account lifecycle.

### Preventive, detective and responsive guardrails

- **Preventive controls** stop disallowed actions before they occur, for example SCP restrictions or permission boundaries.
- **Detective controls** identify configuration or activity that violates expectations, for example AWS Config rules and security findings.
- **Responsive controls** automate or guide remediation, for example incident workflows that quarantine a resource or revoke credentials.

Avoid making every control preventive: an overly restrictive guardrail can block legitimate recovery or deployment. Define an exception process with owner, reason, expiry and compensating control.

### Delegated administration and account vending

Central security teams should own organization-wide standards while workload teams retain responsibility for their applications. Delegated administrator capabilities allow supported services to be managed from designated member accounts instead of the management account. Account vending should apply baseline OUs, logging, identity, network connectivity, budgets and required tags consistently.

### Governance operating model

~~~mermaid
flowchart TD
  Mgmt[Management account] --> Org[AWS Organizations / OUs]
  Org --> Sec[Security delegated admin]
  Org --> Log[Central log archive]
  Org --> Net[Network services]
  Org --> Workload[Workload accounts]
  Sec --> Findings[Central findings and response]
  Log --> Audit[Immutable / protected audit data]
  Net --> Connectivity[Shared network and DNS]
  Workload --> Teams[Application team ownership]
~~~

### Governance metrics

Measure account provisioning lead time, percentage of accounts with required baselines, unresolved critical findings, age of policy exceptions, logging coverage, untagged spend and budget ownership. These metrics reveal whether governance is both effective and usable.

## Additional practical exercise

Design a landing zone for a regulated organization with separate production, sandbox, security, log archive and networking accounts. Define OU hierarchy, SCPs, delegated administration, account vending workflow, exception expiry and evidence needed for an audit.
