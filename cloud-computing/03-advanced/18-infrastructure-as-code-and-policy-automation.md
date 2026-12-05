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

1. **Declarative vs imperative IaC?** Declarative describes desired state; imperative describes steps. Declarative tools reconcile differences, while imperative scripts require explicit sequencing.
2. **What is state?** A mapping between declared resources and real infrastructure, often including attributes and sensitive values.
3. **What is drift?** A difference between declared and actual infrastructure, whether caused by manual changes or external processes.
4. **Why lock state?** To prevent concurrent operations from corrupting shared state or producing conflicting changes.
5. **How do you secure an IaC pipeline?** Use short-lived identity, least privilege, protected state, policy checks, reviewed plans and controlled apply permissions.
6. **What is policy as code?** Machine-evaluable policy that validates or constrains infrastructure and deployment changes.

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
