# 17. Infrastructure as Code: CloudFormation and AWS CDK

## Learning objectives
- Explain declarative infrastructure and repeatable provisioning.
- Understand CloudFormation templates, stacks, change sets and drift.
- Explain CDK constructs, synthesis and deployment.
- Secure state, deployment roles and CI workflows.
- Design reusable and reviewable infrastructure modules.

## 1. Infrastructure as Code
Infrastructure as Code (IaC) defines infrastructure through version-controlled declarations or code. It improves repeatability, reviewability and environment consistency. It does not eliminate risk: incorrect templates can create public resources, delete data or grant excessive permissions.

Use code review, automated validation, policy checks, scoped deployment roles and staged rollout.

## 2. AWS CloudFormation
CloudFormation provisions supported AWS resources from templates. Templates describe resources, parameters, mappings, conditions, outputs and references. A stack is a deployed collection of resources managed from a template.

### 2.1 Lifecycle
1. Write and validate a template.
2. Create or update a change set.
3. Review proposed creates, modifications and deletions.
4. Execute the change set.
5. Monitor stack events and resource health.
6. Detect and reconcile drift where supported.

Change sets show intended changes but do not guarantee every runtime effect or dependency behavior. Review replacements and deletion policies carefully.

### 2.2 Drift and protection
Drift occurs when deployed resources differ from template expectations, often due to manual changes. Detect drift and decide whether to update code or reconcile resources. Use deletion policies, stack policies and backups for stateful resources; understand that these controls have different purposes.

## 3. AWS CDK
AWS Cloud Development Kit (CDK) lets developers define cloud infrastructure using supported programming languages. CDK code uses constructs and synthesizes to CloudFormation templates. The generated template is the artifact CloudFormation deploys.

Common abstraction levels:
- L1 constructs map closely to CloudFormation resources.
- L2 constructs provide higher-level defaults and APIs.
- L3 patterns compose multiple resources for common architectures.

Review synthesized output, generated IAM permissions, asset packaging and logical IDs. Higher-level abstractions improve productivity but can hide important defaults.

## 4. IaC pipeline
A safe pipeline includes formatting, unit tests, synthesis/template validation, static security checks, policy evaluation, change-set review, approval and controlled deployment. Pin tool and provider versions and separate environments and credentials.

## 5. Security and state
Restrict who can update templates and execute deployments. Protect artifacts and parameter values. Avoid plaintext secrets in source or outputs; secrets may still appear in state or deployment metadata depending on service and pattern. Use dynamic references and secret services where supported.

## 6. Common mistakes
- Applying changes without reviewing resource replacements.
- Treating drift as harmless.
- Committing secret values.
- Assuming CDK code is the deployed artifact without inspecting synthesis.
- Giving CI broad administrator access.
- Deleting a stack without understanding stateful resource retention.
- Reusing one state/environment boundary for unrelated workloads.

## 7. Interview questions and answers

### Q1. What is Infrastructure as Code?
**Answer:** It defines infrastructure in version-controlled, repeatable files or code and applies changes through automation. It improves consistency and traceability but requires testing and governance.

### Q2. What is a CloudFormation stack?
**Answer:** A stack is a managed collection of AWS resources created and updated from a CloudFormation template.

### Q3. What is a change set?
**Answer:** A change set previews proposed stack changes before execution, helping reviewers identify replacements, deletions and modifications.

### Q4. What is drift detection?
**Answer:** It compares supported deployed resource properties with the expected template state and reports differences. It does not automatically reconcile all drift.

### Q5. What is AWS CDK?
**Answer:** CDK is an infrastructure development framework that lets developers define cloud resources in code and synthesize CloudFormation templates for deployment.

### Q6. What is the difference between L1, L2 and L3 constructs?
**Answer:** L1 constructs map closely to CloudFormation resources; L2 constructs provide higher-level APIs and defaults; L3 constructs compose resources into reusable patterns.

### Q7. Why inspect synthesized CDK templates?
**Answer:** The synthesized template is what CloudFormation deploys. Reviewing it reveals generated resources, IAM policies, defaults and changes hidden behind abstractions.

### Q8. How should IaC secrets be handled?
**Answer:** Avoid committing plaintext values. Use secret services and dynamic references where supported, restrict access to deployment artifacts and understand whether values can be persisted in templates or metadata.

### Q9. How do you manage destructive changes?
**Answer:** Review change sets, understand dependencies, protect stateful resources, verify backups and require explicit approval. Test in lower environments before production.

### Q10. What is the risk of manual console changes?
**Answer:** They create drift from declared infrastructure and reduce reproducibility. Emergency changes should be recorded and reconciled back into IaC.

### Q11. How do you secure an IaC pipeline?
**Answer:** Use short-lived scoped credentials, protected source branches, code review, static analysis, policy checks, artifact integrity and approvals for privileged production changes.

### Q12. Does IaC guarantee identical environments?
**Answer:** It improves consistency but differences in Region, quotas, service versions, external dependencies and parameters can still cause variation. Validate deployments in each target environment.

## 8. Practical exercises
1. Write a minimal CloudFormation template for an S3 bucket with public access blocked and encryption configured.
2. Sketch a CDK construct for a Lambda function with a least-privilege role.
3. Define a pipeline with synthesis, security checks, change-set review and deployment approval.
4. Explain how to handle a production resource that was changed manually.

## Architecture diagrams: IaC synthesis and deployment lifecycle

### CDK synthesis to CloudFormation deployment

```mermaid
flowchart LR
  CODE[CDK application] --> SYNTH[CDK synthesis]
  SYNTH --> TEMPLATE[CloudFormation template]
  TEMPLATE --> REVIEW[Diff / change set review]
  REVIEW --> DEPLOY[CloudFormation deployment]
  DEPLOY --> RES[Provisioned AWS resources]
  RES --> DRIFT[Drift detection]
  DRIFT --> CODE
```

CDK is an abstraction and authoring layer. CloudFormation templates are the synthesized deployment representation. Review synthesized output and changes for destructive replacements, IAM broadening and unexpected resources.

### CloudFormation stack update lifecycle

```mermaid
stateDiagram-v2
  [*] --> Prepared
  Prepared --> ChangeSetCreated
  ChangeSetCreated --> Reviewed
  Reviewed --> Execute
  Execute --> Complete
  Execute --> Failed
  Failed --> RollbackInProgress
  RollbackInProgress --> RollbackComplete
  Complete --> DriftCheck
  RollbackComplete --> [*]
  DriftCheck --> [*]
```

A failed update may trigger rollback, but rollback can itself fail or leave resources requiring operator action. Protect stateful resources and inspect replacement behavior before deployment.

### Safe infrastructure change workflow

```mermaid
sequenceDiagram
  participant DEV as Engineer
  participant CI as CI pipeline
  participant CFN as CloudFormation
  participant AWS as AWS resources
  DEV->>CI: Commit IaC change
  CI->>CI: Lint, test and synthesize
  CI->>CFN: Create change set
  CFN-->>CI: Proposed resource changes
  CI-->>DEV: Review diff and policy checks
  DEV->>CI: Approve deployment
  CI->>CFN: Execute change set
  CFN->>AWS: Create / update resources
  AWS-->>CFN: Resource status
  CFN-->>CI: Deployment result
```

Use separate roles for plan and deploy where practical, enforce approvals for production, and retain deployment evidence.


## 9. Key takeaways
- CloudFormation is the deployment engine for CDK-generated templates.
- Change sets and drift detection support safer operations.
- CDK abstractions should be reviewed through synthesized output.
- Protect deployment roles, artifacts and secrets.
- Stateful resource deletion requires deliberate recovery planning.

## Further reading
- [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [CloudFormation change sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)
- [AWS CDK Developer Guide](https://docs.aws.amazon.com/cdk/v2/guide/home.html)
- [CDK constructs](https://docs.aws.amazon.com/cdk/v2/guide/constructs.html)


## Deep dive: IaC lifecycle, state and safe change management

Infrastructure as Code (IaC) makes infrastructure changes reviewable and repeatable. A template is not merely a deployment script: it is an executable description of desired resources, dependencies, configuration and lifecycle behavior. Teams should version it, review diffs, test changes and understand how updates or replacements affect production data.

### CloudFormation lifecycle

CloudFormation receives a template, validates supported syntax and resource properties, builds a dependency graph and provisions or updates resources through service APIs. A stack records the resources it manages. Change sets show the proposed changes before execution, including replacements where CloudFormation can determine them. A resource replacement can cause downtime or data loss if the resource is stateful and the migration plan is incomplete.

### CDK synthesis model

AWS CDK lets developers define infrastructure using familiar programming languages. Constructs compose into a construct tree; synthesis converts that tree into a CloudFormation template. The generated template is the deployable artifact, so inspect synthesized output and understand the resources and IAM policies it creates. Abstraction reduces repetition but does not remove the need to understand the underlying AWS resource.

### State, drift and ownership

CloudFormation tracks stack-managed resources, but manual console changes can create drift between declared and deployed configuration. Drift detection is useful for supported resource properties, yet it is not a universal detector for every external dependency or application-level configuration. Define ownership boundaries so two IaC systems do not manage the same resource independently.

### Safe delivery workflow

1. Format, lint and validate templates.
2. Run unit tests for reusable constructs and policy checks.
3. Synthesize and inspect the resulting template.
4. Create a change set and review replacements, permissions and network exposure.
5. Deploy to a non-production account and run integration tests.
6. Promote the same versioned artifact to production.
7. Monitor stack events and workload health.
8. Preserve rollback and data migration procedures.

~~~mermaid
flowchart TD
  Code[Version-controlled IaC] --> Test[Lint, tests and policy checks]
  Test --> Synth[Synthesize / validate template]
  Synth --> Change[CloudFormation change set]
  Change --> Review[Human or automated review]
  Review --> Deploy[Deploy stack]
  Deploy --> Verify[Verify resources and workload]
  Verify --> Drift[Drift detection and ongoing review]
~~~

### Avoiding dangerous changes

Use retention and deletion policies thoughtfully for stateful resources. Separate application deployment from foundational network and security stacks when ownership and change cadence differ. Avoid hardcoding account IDs, secrets and environment-specific values. Use parameters, mappings, outputs and cross-stack references carefully; excessive cross-stack coupling makes changes difficult to sequence.

## Additional practical exercise

Create a reusable CDK construct for a private S3 bucket with encryption, versioning, blocked public access, lifecycle rules and least-privilege access. Synthesize the template, inspect the generated policy and describe how you would safely change retention settings in production.
