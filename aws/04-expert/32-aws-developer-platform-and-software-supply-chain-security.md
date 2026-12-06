# 32. AWS Developer Platform: ECR, CodeArtifact and Software Supply Chain Security

## Learning objectives
- Understand the AWS services used to build, store and distribute software artifacts.
- Explain ECR image lifecycle, scanning, replication and access controls.
- Use CodeArtifact for package repositories and dependency governance.
- Secure CI/CD identities, build environments and deployment artifacts.
- Understand provenance, signing, SBOMs and software supply-chain threat models.

## 1. Software supply chain overview

A production workload depends on more than application source code. It depends on source repositories, build runners, dependencies, base images, artifacts, deployment identities and runtime configuration.

A compromise at any stage can introduce malicious code or expose credentials. Supply-chain security aims to establish where an artifact came from, how it was built, what it contains and whether the deployed artifact is the one that passed review.

## 2. Amazon ECR

Amazon Elastic Container Registry (ECR) stores and distributes container images and OCI artifacts for container platforms.

Important capabilities and design concerns:
- Private repositories and repository policies.
- Image tags and immutable tags where configured.
- Image digests as immutable content identifiers.
- Lifecycle policies for cleanup and retention.
- Image scanning capabilities and integrations.
- Cross-Region or cross-account replication where configured.
- Encryption at rest and IAM authorization.
- Pull-through cache rules for supported upstream registries.

Deploy by image digest rather than mutable tags such as `latest`. A tag is a name that may be moved; a digest identifies image content.

### Container artifact lifecycle

```mermaid
flowchart LR
  SRC[Source commit] --> BUILD[Build container image]
  BUILD --> TEST[Tests and vulnerability scan]
  TEST --> SIGN[Sign / attest artifact]
  SIGN --> ECR[Push to ECR by digest]
  ECR --> PROMOTE[Promote approved digest]
  PROMOTE --> ECS[ECS / EKS deployment]
  ECR --> LIFE[Lifecycle and retention policy]
```

Scanning identifies known vulnerabilities; it does not prove that an image is safe. Combine scanning with trusted base images, patch management, provenance and runtime controls.

## 3. AWS CodeArtifact

CodeArtifact is a managed artifact repository service for supported package formats. It can proxy and cache packages from public repositories and host private packages for internal teams.

Use it to:
- Centralize internal package distribution.
- Control upstream repository access.
- Reduce dependency on arbitrary public package downloads during builds.
- Manage package versions and retention.
- Apply domain/repository permissions.
- Improve auditability of package consumption.

A repository strategy should include package ownership, versioning, upstream configuration, retention and incident response for compromised dependencies.

### Dependency retrieval flow

```mermaid
sequenceDiagram
  participant CI as Build pipeline
  participant CA as CodeArtifact
  participant UP as Upstream public repository
  participant BUILD as Build environment
  CI->>CA: Obtain short-lived authorization token
  BUILD->>CA: Request dependency package
  alt Package already available
    CA-->>BUILD: Return cached / hosted package
  else Package not present
    CA->>UP: Resolve upstream package
    UP-->>CA: Package metadata and content
    CA-->>BUILD: Return package
  end
  BUILD->>BUILD: Verify lockfile and run tests
```

Do not assume a package registry eliminates dependency confusion or typosquatting. Pin dependencies, review package ownership and configure trusted upstreams deliberately.

## 4. Secure CI/CD identity

Build systems need AWS permissions to push images, publish packages and deploy workloads. Prefer short-lived federation such as OIDC role assumption over long-lived access keys.

Restrict trust policies to the expected repository, organization, branch, tag or workflow identity where supported by the CI provider's OIDC claims. Separate roles for build, publish and deploy. Do not let untrusted pull-request code assume a production deployment role.

### Pipeline trust boundaries

```mermaid
flowchart TD
  PR[Untrusted pull request] --> TEST[Isolated test workflow]
  MAIN[Protected main branch] --> BUILD[Trusted build workflow]
  BUILD --> OIDC[OIDC federation]
  OIDC --> BUILDROLE[Build role: push artifact]
  BUILDROLE --> ECR[Private ECR repository]
  ECR --> APPROVE[Release approval / policy checks]
  APPROVE --> DEPLOYROLE[Deployment role]
  DEPLOYROLE --> PROD[Production ECS / EKS / Lambda]
  PR -. no production trust .-> DEPLOYROLE
```

The exact claim restrictions depend on the identity provider. Validate the token claims and trust conditions rather than copying a generic policy without review.

## 5. Artifact integrity and provenance

- **Immutable digest:** deploy the exact image content that was tested.
- **Signature:** cryptographically associates an artifact with a signing identity.
- **Provenance attestation:** records how, where and from which source an artifact was built.
- **SBOM:** lists software components and dependency information.
- **Vulnerability scan:** identifies known vulnerabilities in included packages and base layers.
- **Policy gate:** blocks release based on defined risk criteria and exceptions.

Signatures prove integrity and signer identity only when the signing key and trust policy are secure. Provenance must be verified and tied to the source revision and build environment.

## 6. Build isolation and secrets

Build jobs execute code and should be treated as potentially hostile, especially when processing external pull requests.

Best practices:
- Use ephemeral or isolated build environments.
- Do not expose production secrets to untrusted builds.
- Use narrowly scoped role sessions.
- Mask secrets and prevent accidental log output.
- Pin action versions and dependencies.
- Restrict network egress where practical.
- Separate build and deployment permissions.
- Protect artifact stores from overwrite and unauthorized deletion.
- Record build logs and provenance evidence with suitable retention.

## 7. Vulnerability response workflow

```mermaid
flowchart TD
  FIND[New vulnerability or compromised dependency] --> SCOPE[Identify affected packages and image digests]
  SCOPE --> IMPACT[Map deployed workloads and exposure]
  IMPACT --> PRIOR[Prioritize exploitability and business risk]
  PRIOR --> FIX[Patch dependency or rebuild base image]
  FIX --> TEST[Rebuild, scan, test and attest]
  TEST --> DEPLOY[Deploy approved digest]
  DEPLOY --> VERIFY[Verify running versions and close findings]
```

A patched image in ECR does not update already running tasks or pods. Track deployment state and verify that vulnerable digests are no longer running.

## 8. Governance and platform design

A platform team can provide:
- Approved base images and templates.
- Standard CI workflows and reusable pipeline components.
- Central package repositories and artifact policies.
- Image scanning and provenance checks.
- Golden-path deployment roles.
- Artifact retention and lifecycle policies.
- Service ownership, audit and vulnerability reporting.

Avoid central bottlenecks: offer self-service workflows with automated guardrails and clear exception processes.

## 9. Common mistakes
- Deploying mutable image tags.
- Allowing all branches or pull requests to assume production roles.
- Using long-lived AWS keys in CI variables.
- Treating image scanning as a complete security solution.
- Failing to track which digest is running in production.
- Allowing arbitrary package upstreams.
- Exposing secrets to untrusted build code.
- Rebuilding different artifacts for each environment.
- Failing to patch and redeploy images after vulnerability findings.

## 10. Interview questions and answers

### Q1. What is ECR?
**Answer:** ECR is a managed registry for storing and distributing container images and supported OCI artifacts, with IAM integration and repository controls.

### Q2. Why deploy by image digest?
**Answer:** A digest identifies immutable image content. A tag can be moved, so digest-based deployment ensures the artifact tested is the artifact deployed.

### Q3. What is CodeArtifact?
**Answer:** A managed artifact repository service for supported package formats, enabling private package hosting and controlled upstream dependency access.

### Q4. Why use OIDC federation in CI/CD?
**Answer:** It allows a workflow to obtain short-lived AWS role credentials without storing long-lived access keys. Trust conditions must restrict which workflow identities can assume the role.

### Q5. What does an SBOM provide?
**Answer:** A structured inventory of software components and dependencies in an artifact, helping identify exposure when vulnerabilities are disclosed.

### Q6. Does image signing prove an image is secure?
**Answer:** No. It helps verify integrity and signer identity. Security also depends on build provenance, source review, dependencies, vulnerability management and runtime controls.

### Q7. How should pull-request builds be secured?
**Answer:** Run them in isolated environments with no production secrets or deployment permissions. Use separate trusted workflows for protected branches and releases.

### Q8. How do you ensure a vulnerable image is removed from production?
**Answer:** Identify affected digests, rebuild and scan patched images, deploy the approved digest, then inspect runtime inventory to verify old versions are no longer running.

## 11. Practical exercises
1. Build a container image, push it to a private ECR repository and deploy by digest.
2. Configure a lifecycle policy and document which image tags must be retained.
3. Publish and consume an internal package through CodeArtifact.
4. Design OIDC trust conditions for a protected branch and prove an untrusted PR cannot assume the deploy role.
5. Generate an SBOM, scan an image and define a release gate.
6. Simulate a vulnerable base image and trace the fix from dependency update to running workload verification.

## 12. Key takeaways
- ECR stores container artifacts; CodeArtifact manages package dependencies.
- Use immutable digests, artifact provenance and controlled promotion.
- OIDC federation reduces long-lived credential exposure.
- Build workflows are security boundaries, especially for untrusted pull requests.
- A vulnerability fix is complete only after the fixed artifact is deployed and verified.

## Further reading
- [Amazon ECR User Guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [Amazon CodeArtifact User Guide](https://docs.aws.amazon.com/codeartifact/latest/ug/welcome.html)
- [IAM OIDC federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
- [ECR image scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html)
- [AWS Supply Chain Security](https://docs.aws.amazon.com/prescriptive-guidance/latest/secure-supply-chain/introduction.html)
- [SLSA framework](https://slsa.dev/)
