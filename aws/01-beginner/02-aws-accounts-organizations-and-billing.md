# 02. AWS Accounts, Organizations and Billing Fundamentals

## Learning objectives
- Explain account boundaries, root-user protection and account lifecycle.
- Understand AWS Organizations, organizational units and consolidated billing.
- Recognize core billing dimensions, budgets and cost visibility tools.
- Apply safe account and environment separation practices.

## 1. AWS account fundamentals
An AWS account is a resource, identity, quota and billing boundary. Resources are owned by an account; many are also scoped to a Region. An account is identified by a 12-digit account ID. Account boundaries are useful for separating production from non-production, isolating teams and delegating administration.

An account is not a security boundary by itself: trust relationships, cross-account roles, resource policies and organization-level controls can intentionally permit access across accounts. Design these paths explicitly.

### 1.1 Root user
The root user is the identity created with the account. It has broad authority and certain account-level actions require it. Protect it with MFA, secure recovery information, monitored use and tightly controlled access. Do not create root access keys or use root for routine work. Prefer federation and IAM roles for administrators and workloads.

### 1.2 Account lifecycle
A disciplined lifecycle includes account request, ownership assignment, baseline provisioning, identity integration, network/logging setup, policy attachment, budget and tag configuration, workload onboarding and eventual decommissioning. Preserve required logs and data before closing accounts.

## 2. AWS Organizations
AWS Organizations centrally groups and manages multiple AWS accounts. An organization has a management account and member accounts, arranged in organizational units (OUs). OUs allow policies to be applied to groups of accounts.

Common patterns include separate OUs for production, development, sandbox, security and infrastructure. Avoid placing every workload in one account merely to reduce administration; isolation can reduce blast radius and clarify ownership.

### 2.1 Service Control Policies
Service Control Policies (SCPs) define maximum available permissions for principals in member accounts. They do not grant permissions. An IAM identity still needs an applicable allow, and explicit denies continue to apply. SCPs do not apply to the management account and have documented exceptions and semantics; verify current behavior before relying on a control.

Example policy concept: deny use of unapproved Regions while allowing exceptions for globally scoped services. Region restrictions require care because some global service API calls are associated with specific endpoints.

### 2.2 Consolidated billing
Organizations can consolidate member-account charges into a single payer arrangement. This simplifies payment and provides organization-level cost visibility. Consolidated billing does not mean all resources share one account or that teams lose the ability to analyze their own spend.

## 3. Billing concepts
AWS charges vary by service, Region, usage and commercial terms. Common dimensions include instance time, requests, storage capacity, provisioned throughput, data transfer, backups and support plans.

Understand:
- **On-Demand:** pay for eligible usage without a long-term commitment.
- **Savings Plans / Reserved Instances:** commitment-based pricing options with eligibility and term conditions; compare carefully against workload predictability.
- **Spot Instances:** use spare EC2 capacity at discounted prices with interruption risk.
- **Data transfer:** charges may apply for internet egress, cross-Region and some inter-service paths.
- **Free Tier:** eligibility and limits vary by service, account age and offer; it is not a guarantee of zero cost.

## 4. Cost visibility and controls
- **Billing and Cost Management:** billing configuration, invoices and cost tools.
- **Cost Explorer:** historical analysis, grouping, filtering and forecasts.
- **AWS Budgets:** thresholds and notifications for cost, usage or coverage.
- **Cost and Usage Report (CUR):** detailed billing data for granular analysis.
- **Cost allocation tags:** associate spend with teams, products or environments after activating supported tags.
- **Cost categories:** group charges using business rules.

Budgets generally alert; they do not automatically stop all spending. Automated actions require explicit configuration and can disrupt production if designed carelessly.

## 5. Account governance patterns
A practical organization often has dedicated accounts for security tooling, log archive, shared networking, production workloads and non-production workloads. Use identity federation, delegated administration, centralized audit logging, baseline guardrails and account vending automation.

Tag resources consistently, for example `Application`, `Environment`, `Owner`, `CostCenter` and `DataClassification`. Tags are metadata, not authorization controls unless a policy explicitly evaluates them.

## 6. Common mistakes
- Using the management account for application workloads.
- Treating SCPs as permission grants rather than maximum-permission guardrails.
- Assuming consolidated billing merges account resource boundaries.
- Relying on budgets as hard spending caps.
- Forgetting data transfer, support, logs and backup costs.
- Leaving sandbox accounts and resources without owners or expiry.
- Closing an account before retaining required evidence and data.

## 7. Interview questions and answers

### Q1. What is an AWS account?
**Answer:** It is a primary boundary for resource ownership, access, quotas and billing. It can contain resources across multiple enabled Regions and can participate in an AWS Organization.

### Q2. Why use multiple AWS accounts?
**Answer:** To isolate workloads, environments, teams and security responsibilities; reduce blast radius; delegate administration; and improve cost attribution. Cross-account access must still be designed securely.

### Q3. What is the AWS Organizations management account?
**Answer:** It owns the organization and manages organization-level capabilities such as account membership and consolidated billing. It is highly privileged and should not host ordinary workloads.

### Q4. What is an OU?
**Answer:** An Organizational Unit is a logical grouping of accounts. Policies can be attached at the organization, OU or account level to apply guardrails consistently.

### Q5. Do SCPs grant permissions?
**Answer:** No. SCPs define the maximum permissions available to principals in member accounts. IAM policies and other applicable authorization controls must still allow the requested action.

### Q6. What is consolidated billing?
**Answer:** It combines billing for accounts in an organization into a payer arrangement and can enable organization-level cost views and eligible pricing benefits. Resources remain in their respective accounts.

### Q7. What is the difference between Cost Explorer and AWS Budgets?
**Answer:** Cost Explorer is primarily for analyzing historical and forecasted spend. Budgets define thresholds and notifications for cost, usage or commitment coverage.

### Q8. Are AWS Budgets a hard spending limit?
**Answer:** No. A budget commonly sends alerts when thresholds are crossed. Stopping resources requires separately designed actions and may be delayed or incomplete.

### Q9. Why are cost allocation tags useful?
**Answer:** They connect resource costs to applications, teams, environments or cost centers. Tags must be consistent and activated for cost allocation; not every charge maps cleanly to a resource tag.

### Q10. How should the root user be protected?
**Answer:** Enable MFA, secure recovery channels, avoid routine use, do not create root access keys, monitor root activity and restrict who can access recovery procedures.

## 8. Practical exercises
1. Draw an organization with management, security, logging, production and sandbox accounts. Explain the trust boundaries.
2. Create a tagging standard for a sample application and identify which costs may remain shared or unallocated.
3. Build a monthly cost-control plan using Cost Explorer, Budgets and an owner notification process.
4. Explain why an SCP deny cannot be overridden by an IAM allow in a member account.

## Architecture diagrams: account governance and cost mechanics

### Organization and account policy inheritance

An AWS Organization establishes account groupings and organization-level guardrails. Policies attached higher in the hierarchy can affect accounts below them. SCPs constrain the maximum permissions available to principals in member accounts; they do not grant permissions.

```mermaid
flowchart TD
  ORG[AWS Organization] --> ROOT[Organization root]
  ROOT --> PROD[Production OU]
  ROOT --> NONPROD[Non-production OU]
  PROD --> P1[Production account A]
  PROD --> P2[Production account B]
  NONPROD --> DEV[Development account]
  NONPROD --> SANDBOX[Sandbox account]
  SCP1[SCP guardrails] -. attached at root / OU / account .-> ROOT
  SCP2[Production-specific SCP] -.-> PROD
  SCP3[Sandbox restrictions] -.-> SANDBOX
```

An SCP is a permission ceiling, not an allow-list by itself. Effective access also depends on IAM policies, resource policies, session controls and service-specific authorization.

### Consolidated billing and cost allocation

```mermaid
flowchart LR
  A1[Production account usage] --> BILL[Organizations consolidated billing]
  A2[Development account usage] --> BILL
  A3[Shared services account usage] --> BILL
  BILL --> CUR[Cost and Usage data]
  CUR --> TAG[Tags and cost categories]
  TAG --> VIEW[Team / product cost views]
  VIEW --> EXP[Cost Explorer and reports]
  VIEW --> BUD[AWS Budgets and alerts]
```

Consolidated billing combines eligible charges for payment and analysis; it does not merge account resource boundaries. Shared charges and untagged usage may need explicit allocation rules.

### Cost investigation as a feedback loop

```mermaid
flowchart TD
  ALERT[Budget or anomaly alert] --> SCOPE[Identify account, service and time window]
  SCOPE --> DIM[Break down by Region, usage type and resource]
  DIM --> DRIVER[Find technical driver]
  DRIVER --> CHANGE[Rightsize, optimize or remove waste]
  CHANGE --> VERIFY[Verify health and subsequent spend]
  VERIFY --> SCOPE
```

**Read the diagrams together:** the organization hierarchy defines ownership and guardrails; billing aggregates usage; cost investigation converts the bill into an engineering action. A budget notification is a signal, not a universal hard spending limit.


## 9. Key takeaways
- Accounts provide important isolation and billing boundaries.
- Organizations and OUs help scale governance across accounts.
- SCPs limit maximum permissions; they do not grant access.
- Cost visibility needs ownership, tags and analysis, not alerts alone.
- Budgets are not universal hard spending caps.

## Further reading
- [AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- [Service Control Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [AWS Billing and Cost Management](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html)
- [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)


## Deep dive: Account boundaries, governance and cost mechanics

An AWS account is more than a container for resources. It is a boundary for resource ownership, IAM administration, service quotas and billing attribution. A deliberate account structure limits the impact of mistakes and makes ownership visible. Separating production from development, for example, reduces the chance that an experiment changes a production database or consumes production capacity.

### Why multiple accounts are useful

Use separate accounts when workloads have different owners, environments, risk profiles, data classifications or billing requirements. A common organization includes a management account, security tooling account, log archive account, shared networking account and workload accounts grouped by environment or business unit. Avoid placing ordinary workloads in the Organizations management account.

~~~mermaid
flowchart TD
  Org[AWS Organization] --> Mgmt[Management account]
  Org --> Sec[Security tooling account]
  Org --> Log[Log archive account]
  Org --> Shared[Shared services / network account]
  Org --> OU1[Production OU]
  Org --> OU2[Non-production OU]
  OU1 --> ProdA[Production workload A]
  OU1 --> ProdB[Production workload B]
  OU2 --> Dev[Development account]
  OU2 --> Test[Test account]
~~~

Organizational Units group accounts so governance policies can be applied consistently. Service Control Policies (SCPs) define the maximum available permissions for principals in member accounts; they do not grant permissions. A user still needs an applicable allow. SCPs do not constrain principals in the management account in the same way as member accounts, so protect that account carefully.

### Billing is a measurement and allocation problem

Charges can be driven by provisioned capacity, requests, data volume, duration, storage, licensing and data transfer. A workload that transfers large volumes across AZs or Regions can incur material network charges even when compute looks inexpensive.

- **Cost allocation tags** classify resources by application, team, environment and owner. Activate user-defined cost allocation tags before expecting them in reports.
- **Cost Categories** group charges using business rules such as account, tag or service.
- **AWS Budgets** notify owners when actual or forecast spend crosses thresholds; budgets are not hard spending caps.
- **Cost Explorer** helps investigate historical spend and usage patterns.
- **Cost and Usage Reports** provide detailed billing data for deeper analysis.
- **Savings Plans and Reserved Instances** can reduce eligible usage costs in exchange for commitment; model utilization and flexibility first.

### A practical cost investigation workflow

1. Identify the unexpected change and when it began.
2. Break spend down by service, linked account, Region and usage type.
3. Compare the period with deployment or traffic changes.
4. Inspect resource tags and usage metrics.
5. Separate fixed or committed charges from variable consumption.
6. Identify the technical driver: idle capacity, excess requests, storage growth, cross-AZ transfer, NAT processing, logs or retrieval.
7. Apply a change and verify service health and subsequent billing data.

### Why a cheap instance may not mean a cheap architecture

A small EC2 instance has a low hourly rate, but the complete application may also require an ALB, NAT Gateway, EBS volumes, snapshots, log ingestion, public IPv4 addresses and data transfer. Compare complete architecture scenarios, not isolated service prices. Use the AWS Pricing Calculator for estimates and actual billing data for validation.

### Governance controls versus operational controls

| Control | Question it answers |
|---|---|
| Organizations / OUs | Which accounts belong together? |
| SCP | What is the maximum permission boundary for member accounts? |
| IAM policies and roles | Which principal can perform which action? |
| AWS Config | Does resource configuration comply with desired rules? |
| CloudTrail | Which API activity occurred, by whom and when? |
| Budgets / Cost Anomaly Detection | Is spend approaching or deviating from expectations? |

These controls complement one another. An SCP does not detect an exposed bucket configuration; Config can evaluate configuration, IAM and bucket policies govern access, and CloudTrail records relevant API activity.

## Additional practical exercise

Design an organization for a company with production, staging, development, centralized security and centralized logging. Define OUs, account owners, SCP guardrails, required tags and budget notifications. Explain why each control belongs at organization, account, resource or billing layer.
