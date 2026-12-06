# 12. Application Deployment and CI/CD on AWS

## Learning objectives
- Understand CI/CD stages and AWS deployment services.
- Compare CodePipeline, CodeBuild and CodeDeploy responsibilities.
- Explain deployment strategies and rollback design.
- Understand Elastic Beanstalk and Amplify use cases.
- Secure deployment identities, artifacts and environments.

## 1. CI/CD foundations
Continuous Integration (CI) builds and tests changes frequently. Continuous Delivery/Deployment (CD) automates release preparation or production deployment. A pipeline typically checks out source, installs dependencies, tests, scans, builds an artifact, stores it, deploys and verifies runtime health.

A reliable pipeline promotes the same immutable artifact across environments rather than rebuilding different binaries for each stage.

## 2. AWS developer tools
- **CodePipeline:** orchestrates pipeline stages and integrations.
- **CodeBuild:** runs build and test commands in managed build environments.
- **CodeDeploy:** automates supported deployments to compute targets, including EC2/on-premises and supported Lambda/ECS patterns.
- **Artifact stores:** retain build outputs and deployment packages, commonly using S3 or container registries.
- **ECR:** stores container images for deployment.

Service capabilities and product roadmaps evolve; choose the current supported integration for the target runtime and deployment type.

## 3. Deployment strategies
- **In-place:** deploy onto existing instances; simple but can reduce capacity during deployment.
- **Rolling:** replace instances or tasks gradually.
- **Blue/green:** deploy a separate environment and shift traffic after validation.
- **Canary:** send a small traffic share to the new version and expand if metrics remain healthy.
- **Linear traffic shifting:** increase traffic in measured increments.

Define rollback conditions before deployment: error rate, latency, health checks, business metrics and data compatibility.

## 4. Database and configuration changes
Application rollback does not necessarily roll back database schema changes. Use expand-and-contract migrations: add backward-compatible schema, deploy code that supports both forms, migrate data and remove obsolete structures only after old code is retired.

Externalize configuration, keep secrets in a secret service and scope deployment roles by environment. Protect production approvals and branch controls.

## 5. Elastic Beanstalk and Amplify
Elastic Beanstalk provides a managed application deployment and environment abstraction for supported platforms. It provisions underlying resources but customers still own application health, configuration, scaling and security.

AWS Amplify provides tooling for frontend and full-stack application development and hosting workflows. Evaluate its current capabilities and supported frameworks against requirements; it is not a generic replacement for every backend architecture.

## 6. Pipeline architecture
```mermaid
flowchart LR
  S[Source repository] --> P[CodePipeline]
  P --> B[CodeBuild: test and package]
  B --> A[Artifact store / ECR]
  A --> D[Deploy stage]
  D --> T[Test and health checks]
  T -->|Approved| PROD[Production]
  T -->|Failure| RB[Rollback / stop rollout]
```

## 7. Common mistakes
- Rebuilding artifacts separately in each environment.
- Giving build jobs broad administrator permissions.
- Deploying without health-based verification.
- Assuming code rollback reverses data migrations.
- Storing credentials in buildspec files or logs.
- Failing to pin dependencies and tool versions.
- Treating a green pipeline as proof of production correctness.

## 8. Interview questions and answers

### Q1. What is CI/CD?
**Answer:** CI continuously integrates and validates changes. CD automates release preparation or deployment, improving repeatability and reducing manual release risk.

### Q2. Compare CodePipeline and CodeBuild.
**Answer:** CodePipeline orchestrates stages and actions across a release workflow. CodeBuild runs build and test commands in managed build environments.

### Q3. What is CodeDeploy?
**Answer:** CodeDeploy automates application deployments to supported compute targets and deployment patterns, including in-place and blue/green approaches for supported configurations.

### Q4. Why promote the same artifact across environments?
**Answer:** It ensures the artifact tested in earlier stages is the one deployed later, reducing drift and improving traceability.

### Q5. Compare rolling and blue/green deployments.
**Answer:** Rolling replaces capacity gradually and may use fewer duplicate resources. Blue/green maintains separate environments and shifts traffic, often enabling faster rollback at higher temporary cost.

### Q6. What is a canary deployment?
**Answer:** It exposes a small portion of traffic to a new version, evaluates metrics and gradually increases exposure if the release remains healthy.

### Q7. Why is database rollback difficult?
**Answer:** New code may have written data or schema structures that the old version cannot understand. Backward-compatible expand-and-contract migrations reduce this risk.

### Q8. How should CI/CD authenticate to AWS?
**Answer:** Use short-lived federated credentials or narrowly scoped roles. Avoid long-lived keys and restrict trust conditions to the expected repository and workflow.

### Q9. What should a production deployment gate check?
**Answer:** Artifact provenance, tests, security checks, approvals, configuration, capacity, health checks, SLO-relevant metrics and rollback readiness.

### Q10. What is Elastic Beanstalk?
**Answer:** It is a managed application deployment service that provisions and operates supported application environments while allowing developers to focus on application code and configuration.

### Q11. What is AWS Amplify used for?
**Answer:** Amplify provides frontend and full-stack application development and hosting capabilities. Fit depends on framework, backend and deployment requirements.

### Q12. Why is a successful deployment pipeline not enough?
**Answer:** Pipeline checks cannot cover every production behavior. Monitor user-impacting metrics, dependencies and business outcomes after deployment and be ready to halt or roll back.

## 9. Practical exercises
1. Design a pipeline for a Node.js API that builds a container, scans it, pushes to ECR and deploys to ECS.
2. Compare rolling, blue/green and canary for a critical API.
3. Write an expand-and-contract plan for renaming a database column.
4. Define OIDC trust restrictions and minimal deployment permissions for CI.

## Architecture diagrams: progressive delivery and rollback

### Pipeline promotion with immutable artifacts

```mermaid
flowchart LR
  SRC[Source commit] --> BUILD[Build and tests]
  BUILD --> SCAN[Security and quality checks]
  SCAN --> ART[Immutable image / artifact digest]
  ART --> DEV[Development]
  DEV --> INT[Integration and smoke tests]
  INT --> STAGE[Staging]
  STAGE --> APPROVE[Production approval]
  APPROVE --> PROD[Production]
  PROD --> OBS[Health and business metrics]
  OBS -->|Healthy| DONE[Release complete]
  OBS -->|Unhealthy| STOP[Stop rollout / rollback]
```

Promote the same artifact digest across environments. Environment-specific configuration should be externalized; rebuilding separately for production weakens traceability.

### Blue/green traffic shift

```mermaid
flowchart TD
  CLIENT[Clients] --> ROUTER[ALB listener / routing layer]
  ROUTER --> BLUE[Blue environment: current version]
  ROUTER -. traffic shift after validation .-> GREEN[Green environment: candidate version]
  GREEN --> CHECK[Smoke tests and production-like checks]
  CHECK --> DEC{Healthy?}
  DEC -->|Yes| ROUTER
  DEC -->|No| BLUE
```

Blue/green rollback is fast only while the old environment remains viable and database changes remain backward compatible. Traffic routing alone cannot reverse irreversible data writes.

### Database expand-and-contract sequence

```mermaid
sequenceDiagram
  participant DB as Database
  participant OLD as Old application
  participant NEW as New application
  OLD->>DB: Read/write old schema
  DB->>DB: Add backward-compatible new column
  NEW->>DB: Dual-read / compatible write
  DB->>DB: Backfill and validate
  NEW->>DB: Use new schema only
  DB->>DB: Remove old column after old version retired
```

Plan schema migration, backfill, validation and contract steps independently from the application rollout. A rollback plan must account for data written by the new version.


## 10. Key takeaways
- CodePipeline orchestrates; CodeBuild builds; CodeDeploy deploys supported workloads.
- Promote immutable artifacts and use scoped identities.
- Health-based progressive delivery reduces blast radius.
- Database migrations need compatibility and recovery planning.
- Monitor production behavior after every deployment.

## Further reading
- [AWS CodePipeline](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)
- [AWS CodeBuild](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html)
- [AWS CodeDeploy](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html)
- [Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html)
- [AWS Amplify](https://docs.amplify.aws/)


## Deep dive: Building a safe AWS delivery pipeline

A CI/CD pipeline turns source changes into tested, versioned and deployable artifacts. A robust pipeline is not just a sequence of shell commands; it is a controlled path for source identity, artifact provenance, credentials, environment promotion, rollout and rollback.

### Typical pipeline stages

1. **Source:** detect a commit or release tag and record its immutable revision.
2. **Build:** install locked dependencies and compile/package the application.
3. **Test:** run unit, integration, contract and security checks.
4. **Artifact:** create an immutable container image or deployment bundle and record its digest.
5. **Publish:** push to ECR or an artifact store.
6. **Deploy:** update ECS, EKS, Lambda or EC2 using an explicit release strategy.
7. **Verify:** run health checks, smoke tests and business-level checks.
8. **Promote or roll back:** proceed to the next environment only when evidence is healthy.

### Deployment strategies

- **Rolling deployment** replaces old instances gradually. It is operationally simple but may run mixed versions simultaneously.
- **Blue/green deployment** provisions a separate environment and shifts traffic after validation. It can improve rollback speed but temporarily requires more capacity and careful database compatibility.
- **Canary deployment** sends a small portion of traffic to the new version, observes metrics and increases exposure progressively. It requires reliable metrics and traffic controls.

### Database migrations and backward compatibility

Application rollback is not safe if a schema migration has already removed columns required by the old version. Prefer expand-and-contract migrations: add compatible schema first, deploy code that can use both representations, migrate data, then remove obsolete schema only after old code is gone. Make migrations observable, bounded and restartable.

### Pipeline identity and supply-chain controls

Prefer short-lived federated credentials, such as an OIDC trust from the CI provider into an AWS deployment role, rather than long-lived access keys. Scope the role to the required account, Region and deployment actions. Protect production promotion with approvals where appropriate. Pin dependencies, scan artifacts, retain build metadata and deploy by immutable image digest rather than a mutable tag.

~~~mermaid
flowchart LR
  Commit[Source commit] --> Build[Build and tests]
  Build --> Scan[Security and quality checks]
  Scan --> Artifact[Immutable artifact]
  Artifact --> Dev[Deploy to development]
  Dev --> Verify[Smoke and integration tests]
  Verify --> Approval[Production approval]
  Approval --> Prod[Production rollout]
  Prod --> Observe[Health and business metrics]
  Observe -->|Healthy| Complete[Release complete]
  Observe -->|Unhealthy| Rollback[Rollback / traffic shift back]
~~~

## Additional practical exercise

Design a pipeline for a containerized Node.js service deployed to ECS. Include OIDC federation, image digest promotion, vulnerability scanning, environment-specific configuration, database migration, canary or blue/green rollout, smoke tests and rollback criteria.
