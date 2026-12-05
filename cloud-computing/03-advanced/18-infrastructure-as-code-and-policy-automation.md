# 18. Infrastructure as Code, Configuration and Policy Automation

## Learning objectives

- Explain declarative and imperative infrastructure management.
- Understand the plan/apply lifecycle, state, drift and dependency graphs.
- Structure reusable modules and environment configuration safely.
- Integrate validation, policy checks, secrets handling and deployment approvals into CI/CD.

## 1. Infrastructure as Code

Infrastructure as Code (IaC) defines infrastructure through version-controlled files and repeatable automation rather than manual configuration alone.

**Declarative** tools describe the desired end state; the tool determines actions to converge actual resources toward it. **Imperative** automation specifies procedural steps. Many tools combine both approaches.

Benefits include reviewable changes, reproducibility, consistency, auditability and faster environment creation. Risks include state corruption, accidental destructive plans, secret exposure and large-scale mistakes from incorrect reusable modules.

## 2. Desired state and reconciliation

```mermaid
flowchart TD
  CODE[Version-controlled IaC] --> VALID[Format, validate, test]
  VALID --> PLAN[Plan / preview changes]
  PLAN --> REVIEW[Policy and human review]
  REVIEW --> APPLY[Apply approved change]
  APPLY --> CLOUD[Cloud resources]
  CLOUD --> DRIFT[Drift detection]
  DRIFT -->|reconcile or investigate| CODE
```

A declarative workflow compares desired configuration with known/current infrastructure and produces a plan. Review the plan before applying, especially when it replaces resources, changes network exposure or deletes data.

## 3. State, dependencies and drift

Some IaC tools maintain state mapping declared resources to real resource identifiers and attributes. State may contain sensitive values; protect it with encryption, strict access, locking and versioning.

Key concepts:
- **State backend:** shared location for state.
- **Locking:** prevents concurrent operations from corrupting state.
- **Dependency graph:** determines safe resource creation and deletion order.
- **Drift:** actual infrastructure differs from declared configuration.
- **Import/adoption:** bring an existing resource under management.
- **Refresh/plan:** detect changes and calculate intended actions.

Never edit state manually unless the tool's documented recovery procedure requires it. Back up state and test recovery. Avoid concurrent applies to the same state.

## 4. Modules and environment design

Create small, cohesive modules around reusable infrastructure capabilities, such as network foundations, application service or database baseline. Expose meaningful inputs and outputs; avoid giant modules with dozens of unrelated switches.

Separate environment-specific configuration from reusable module logic. Keep production state and credentials isolated from development. Pin provider and module versions deliberately, and upgrade through reviewed changes.

Example Terraform-style pseudocode:

```hcl
module "network" {
  source      = "./modules/network"
  environment = var.environment
  cidr_block  = var.network_cidr
}

module "service" {
  source       = "./modules/service"
  subnet_ids   = module.network.private_subnet_ids
  service_name = "catalog-api"
}
```

This illustrates module composition; provider-specific resources, variables and versions must be added for a working configuration.

## 5. Safe IaC pipeline

A robust pipeline typically performs:
1. Formatting and syntax validation.
2. Static analysis and security scanning.
3. Unit or module tests using mocks/fixtures where possible.
4. Policy-as-code checks for organization constraints.
5. Plan generation and artifact retention.
6. Human approval for protected environments or high-risk changes.
7. Apply using short-lived, least-privilege CI identity.
8. Post-apply health checks and drift detection.

The approved plan should be tied to the exact source revision and environment. Re-plan if relevant state or configuration changes before apply.

## 6. Policy as Code and guardrails

Policy-as-code expresses rules such as:
- Storage must not be public by default.
- Encryption and approved key settings are required.
- Resources must include owner, environment and cost-center tags.
- Production databases require backup and deletion protection.
- Network ingress must be limited to approved sources.
- Regions and resource types must follow organizational policy.

Use preventive controls for high-risk requirements and detective controls for drift or legacy exceptions. Document exceptions with an owner, compensating controls and expiry.

## 7. Secrets and identity in IaC

Avoid hardcoding secrets in configuration, variable files, state, plan artifacts or CI logs. Prefer workload identity federation and a dedicated secrets manager. Restrict state and plan access as if they may contain sensitive values.

Use separate identities for plan and apply where the tool and workflow support it. Apply should have only the permissions needed for the target environment.

## 8. Testing and change safety

Test modules with representative inputs, validate outputs and use ephemeral environments where practical. Test destructive changes with disposable data. Use lifecycle protections cautiously: they can prevent accidental deletion but can also block legitimate replacement.

For data stores, design migration and backup procedures separately from resource provisioning. IaC cannot guarantee application-level data correctness.

## 9. Common mistakes

- Sharing state between unrelated environments.
- Running concurrent applies without locking.
- Committing credentials or exposing state and plan files.
- Applying plans without reviewing destructive changes.
- Building overly generic modules that hide behavior.
- Ignoring drift created by manual console changes.
- Assuming IaC automatically migrates or backs up application data.
- Giving CI a permanent organization-wide administrator key.

## 10. Interview questions and answers

### Q1. What is Infrastructure as Code (IaC)?
**Answer:** IaC describes infrastructure in version-controlled, reviewable files and applies changes through repeatable automation. It improves consistency and traceability but still requires testing, access control and operational governance.

### Q2. Compare declarative and imperative provisioning.
**Answer:** Declarative tools describe the desired end state and reconcile actual state toward it. Imperative scripts specify actions to execute. Declarative models improve repeatability for managed resources, while imperative logic remains useful for procedural tasks.

### Q3. What is state in an IaC tool?
**Answer:** State maps declared resources to real infrastructure and records attributes needed to plan changes. Protect it with access controls, encryption, locking and backups; concurrent or manually altered state can cause destructive plans.

### Q4. Why is a plan or preview step important?
**Answer:** It shows intended creates, updates and deletes before applying changes. Review plans for replacements, data destruction, public exposure and privilege changes; plans can become stale if infrastructure changes concurrently.

### Q5. How should secrets be handled in IaC?
**Answer:** Do not commit plaintext secrets or expose them in plan output and state. Use secret references, short-lived credentials and encrypted remote state with restricted access; understand that some tools may persist sensitive values even when marked sensitive.

### Q6. What is configuration drift?
**Answer:** Drift occurs when actual infrastructure differs from the declared desired state, often due to manual changes or out-of-band automation. Detect it through periodic plans or policy checks and reconcile through reviewed changes.

### Q7. How do you structure IaC modules?
**Answer:** Create reusable modules around stable domain or platform capabilities with explicit inputs, outputs and versioning. Avoid over-generalization; modules should expose safe defaults and allow controlled extension.

### Q8. What is policy as code?
**Answer:** Policy as code expresses governance rules in machine-evaluable form and applies them in CI, deployment or runtime checks. Examples include restricting public storage, enforcing approved regions and requiring encryption.

### Q9. Compare preventive and detective policy controls.
**Answer:** Preventive controls block noncompliant changes before deployment; detective controls identify violations after or during operation. Use both because preventive systems may have exceptions or gaps and drift can occur.

### Q10. How do you safely manage IaC changes across environments?
**Answer:** Promote reviewed artifacts through isolated environments, use separate state and scoped credentials, validate plans, require approvals for production and keep rollback/recovery procedures. Avoid unreviewed environment-specific manual edits.

### Q11. What should an IaC CI pipeline validate?
**Answer:** Formatting, static checks, module tests, security scanning, policy evaluation, plan review, change approval and controlled apply. Also validate provider versions, state access and dependency ordering.

### Q12. How should destructive infrastructure changes be handled?
**Answer:** Identify dependent workloads and data, require explicit review, verify backups and recovery, schedule change windows if needed, and apply in small steps. A successful IaC apply does not prove the business service remains healthy.

## 11. Practical exercises

1. Write a small declarative module for a private application network. Include variables, outputs, validation and tagging.
2. Design a remote state backend with encryption, access control, locking, versioning and recovery.
3. Create policy checks for public storage, unencrypted databases and missing ownership tags.
4. Design a CI pipeline that validates, plans, reviews and applies changes with separate dev and production permissions.

## Key takeaways

- IaC makes infrastructure changes reviewable and repeatable, but unsafe automation can amplify mistakes.
- State is critical data and must be protected, locked and recoverable.
- Plans, policy checks and approvals reduce destructive change risk.
- Treat secrets, CI identity, drift and data migration as first-class concerns.

## Further reading

- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [Open Policy Agent](https://www.openpolicyagent.org/docs/latest/)
- [AWS CloudFormation documentation](https://docs.aws.amazon.com/cloudformation/)
- [Azure Bicep documentation](https://learn.microsoft.com/azure/azure-resource-manager/bicep/)
