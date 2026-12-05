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
