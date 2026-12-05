# Modern Application Security and Supply Chain

## Learning Objectives
- Understand software supply-chain risk and dependency trust.
- Secure package installation, build pipelines, and deployment credentials.
- Manage secrets and cryptographic material safely.
- Recognize insecure deserialization and unsafe configuration.
- Understand third-party scripts and build artifact security.
- Apply dependency, container, and CI/CD controls.

## 1. The Modern Application Supply Chain

A production application includes more than source code written by its team. It depends on package registries, open-source libraries, build tools, CI runners, container base images, deployment workflows, cloud identities, and external services.

A compromise anywhere in this chain can introduce malicious code or expose credentials before the application reaches production.

Ask:
- Which components and identities can influence the artifact?
- How do we know dependencies and build outputs are authentic?
- What privileges does the build system possess?
- Can a compromised package access secrets or alter releases?
- Can the organization identify affected products and respond?

## 2. Dependency Risk

### 2.1 Direct and Transitive Dependencies

A direct dependency is explicitly declared by the application. A transitive dependency is pulled in by another dependency. A vulnerability in a transitive package can affect the application even when the team never imported it directly.

Track package name and version, dependency relationship, source, maintenance status, license, known vulnerabilities, runtime/build-time use, and whether it is actually required.

### 2.2 Lockfiles and Reproducible Installs

Lockfiles record the resolved dependency graph. Use deterministic CI installation commands, such as npm ci for npm projects, and commit the lockfile.

Lockfiles improve reproducibility but do not prove a dependency is safe. Review changes to lockfiles, registries, package sources, and install scripts.

### 2.3 Dependency Update Strategy

- Keep dependencies patched.
- Prioritize reachable and high-impact vulnerabilities.
- Review major-version changes.
- Remove unused packages.
- Monitor advisories and end-of-life packages.
- Verify package provenance where supported.
- Avoid blindly accepting automated update PRs without tests.

## 3. Malicious Packages and Provenance

Package attacks may involve typosquatting, dependency confusion, compromised maintainers, malicious install scripts, or takeover of abandoned package names.

Controls:
- Use trusted registries and explicit registry configuration.
- Scope private packages and prevent public/private name collisions.
- Review new dependencies and maintainer changes.
- Restrict install scripts where feasible.
- Use provenance and integrity metadata when available.
- Apply least privilege to CI and developer environments.
- Monitor unexpected build-time network activity.

Popularity is not proof of safety. Review source, ownership, release history, permissions, and actual need.

## 4. SBOM and Build Provenance

A Software Bill of Materials (SBOM) describes components included in a software artifact. It helps answer which products contain a vulnerable package.

An SBOM is useful only if it is:
- Generated for the artifact actually shipped.
- Maintained across releases.
- Available to security and operations teams.
- Connected to vulnerability and asset-management workflows.

Build provenance records how an artifact was produced, including source revision and build process identity. Signed attestations can help verify expected origin. They do not prove source code or build processes are benign.

## 5. CI/CD Pipeline Security

CI/CD systems often hold powerful credentials and publish production artifacts. Treat pipeline configuration and runners as privileged infrastructure.

Best practices:
- Use short-lived workload-federated credentials where supported.
- Scope tokens to exact repositories, environments, and operations.
- Separate untrusted pull-request workflows from privileged release workflows.
- Do not expose deployment secrets to untrusted fork builds.
- Pin third-party workflow actions to reviewed immutable references where appropriate.
- Protect release branches and require review for workflow changes.
- Restrict runner network access and persistence.
- Sign artifacts and verify provenance where supported.
- Require approval for production deployment.
- Rotate and revoke credentials after suspected exposure.

A pull request from an untrusted contributor should not read production secrets merely because CI runs tests.

## 6. Secrets Management

Secrets include database passwords, API keys, signing keys, OAuth client secrets, webhook secrets, and cloud credentials.

Never commit secrets, embed server secrets in frontend bundles, log credentials, reuse secrets across environments, or store long-lived credentials in build logs and artifacts.

Prefer a managed secret store or protected runtime configuration with:
- Workload-identity-based access policies.
- Encryption at rest and in transit.
- Auditing.
- Rotation and revocation.
- Environment separation.
- Narrow secret scope.
- Emergency response procedures.

### 6.1 Secret Rotation

Rotation requires planning how old and new credentials overlap, how consumers reload configuration, and how rollback works. For signing keys, support key identifiers and a controlled transition period so valid tokens can be verified without accepting retired keys indefinitely.

## 7. Cryptographic Failures and Key Management

Use established, maintained cryptographic libraries and protocols. Avoid custom encryption, token formats, random generators, and password schemes.

Key-management principles:
- Generate keys with cryptographically secure randomness.
- Store keys separately from the data they protect.
- Restrict and audit access.
- Rotate and revoke keys through documented procedures.
- Separate keys by environment and purpose.
- Use authenticated encryption when confidentiality and integrity are required.
- Use password hashing for passwords, not reversible encryption.
- Avoid hardcoded keys and weak random sources.

Encryption without sound key management often provides little protection.

## 8. Insecure Deserialization and Data Formats

Deserialization converts data into runtime objects. Risk arises when an application reconstructs executable or privileged object behavior from untrusted serialized input.

Safer practices:
- Prefer simple data formats and explicit schemas.
- Validate types, ranges, nesting depth, and size.
- Avoid deserializing untrusted data into polymorphic or executable object types.
- Do not enable arbitrary class instantiation from client-controlled metadata.
- Use signed data only with well-defined signature verification and issuer trust.
- Treat signed payloads as authentic data, not automatically authorized commands.

JSON parsing alone does not execute arbitrary object constructors in the way some unsafe object deserializers can, but huge or deeply nested JSON can exhaust resources and schema mistakes can create logic vulnerabilities.

## 9. Third-Party Scripts and Client-Side Supply Chain

Third-party scripts run with significant privileges in the page that loads them. Analytics, chat widgets, tag managers, and advertising scripts may read page content and interact with application state.

Controls:
- Minimize third-party scripts.
- Review vendor access and data collection.
- Use CSP to restrict script sources.
- Use Subresource Integrity for supported static cross-origin resources.
- Avoid unrestricted tag managers.
- Keep sensitive pages free of unnecessary third-party code.
- Monitor script changes and vendor incidents.

Subresource Integrity verifies that a fetched resource matches an expected hash. It is less suitable for resources that intentionally change on every release unless the hash is updated through a trusted release process.

## 10. Container and Runtime Hardening

For containerized applications:
- Use trusted, minimal base images.
- Pin images by digest where practical.
- Run as a non-root user.
- Drop unnecessary Linux capabilities.
- Use read-only filesystems where feasible.
- Avoid mounting the host Docker socket into application containers.
- Scan images and rebuild regularly.
- Keep secrets out of image layers.
- Apply CPU and memory limits.
- Separate build and runtime images.

Containerization is not a security boundary by itself. A privileged container or exposed host socket can undermine host isolation.

## 11. Vulnerability Management

A scanner produces findings, not a complete risk decision. Prioritize using:
- Whether the component is present in production.
- Whether vulnerable code is reachable.
- Exploitability and known exploitation.
- Required privileges and exposure.
- Confidentiality, integrity, and availability impact.
- Available mitigations and patch feasibility.

Define ownership, remediation SLAs, exception expiration, and verification. A permanent accepted-risk record without owner or review date becomes unmanaged vulnerability debt.

## 12. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Assume lockfile means safe dependencies | Records versions, not trustworthiness | Scan, review, monitor |
| Expose production secrets to every CI job | Untrusted code can exfiltrate them | Separate workflows and scope credentials |
| Use long-lived cloud keys in CI | Theft has durable impact | Workload identity and short-lived credentials |
| Trust package popularity | Maintainers and packages can be compromised | Review provenance, ownership, need |
| Put secrets in frontend environment variables | Build tools may bundle them publicly | Keep secrets server-side |
| Treat SBOM as proof of security | It lists components but does not establish safety | Connect inventory to response |
| Run containers as root | Increases compromise impact | Non-root and least privilege |
| Ignore install scripts | Packages may execute code during installation | Review scripts and restrict build permissions |

## 13. Interview Questions and Answers

### Q1. What is software supply-chain security?
It protects components, identities, tools, workflows, and artifacts used to build and deliver software, preventing malicious or vulnerable dependencies and compromised build systems from reaching production.

### Q2. Direct vs transitive dependencies?
Direct dependencies are declared by the project. Transitive dependencies are introduced by those packages. Both are part of shipped software and must be tracked.

### Q3. Does a lockfile guarantee dependency security?
No. It improves reproducibility but a locked package may still be vulnerable or malicious.

### Q4. What is dependency confusion?
An attacker tricks package resolution into selecting an unintended public package instead of an internal private package, often due to registry or naming configuration.

### Q5. What is an SBOM?
A component inventory for a software artifact. It helps identify affected products when a dependency vulnerability is disclosed.

### Q6. What is build provenance?
Evidence describing how an artifact was produced, such as source revision, builder identity, and build process. It helps verify origin but does not prove source is safe.

### Q7. How should CI/CD secrets be protected?
Use short-lived workload credentials, scope permissions, separate untrusted workflows, protect release environments, avoid secrets in fork builds, audit access, and rotate after exposure.

### Q8. Why are third-party browser scripts high risk?
They execute with page privileges and may access page content or issue requests. Minimize them, restrict sources, review vendors, and use integrity controls where practical.

### Q9. What is Subresource Integrity?
SRI lets a browser verify that a fetched resource matches a declared cryptographic hash. It helps protect static cross-origin scripts and stylesheets.

### Q10. What makes deserialization dangerous?
Some libraries instantiate complex or executable objects based on untrusted data. Prefer simple schemas, restrict types and size, and avoid polymorphic reconstruction.

### Q11. How would you prioritize dependency vulnerabilities?
Consider production presence, reachability, exploitability, exposure, impact, known exploitation, and mitigations. Prioritize risk rather than treating all scanner findings equally.

### Q12. How would you secure CI for pull requests from forks?
Run untrusted code without production secrets or write permissions, isolate runners, use read-only tokens, separate release workflows, protect environments, and review workflow changes.

## 14. Practical Exercises

1. Generate a dependency inventory for a Node.js project and identify direct and transitive packages.
2. Review a CI workflow and mark credentials, permissions, and untrusted code execution points.
3. Design secret rotation for a database credential and a JWT signing key.
4. Create an SBOM and explain how it helps during a critical dependency disclosure.
5. Harden a container by removing root execution, unnecessary capabilities, and embedded secrets.
6. Threat-model a page loading analytics and chat scripts from external vendors.

## 15. Key Takeaways

- Modern application risk includes dependencies, build systems, deployment identities, and third-party scripts.
- Lockfiles improve reproducibility but do not prove package safety.
- SBOMs and provenance improve visibility and artifact traceability.
- CI/CD is privileged infrastructure.
- Secrets require narrow access, auditing, rotation, and environment separation.
- Use established cryptographic libraries and sound key management.
- Third-party scripts and containers need explicit trust and privilege controls.

## 16. Further Reading

- [OWASP Software Supply Chain Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html)
- [SLSA Framework](https://slsa.dev/)
- [OpenSSF Scorecard](https://scorecard.dev/)
- [GitHub — Secure use reference](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
- [Node.js — Security Best Practices](https://nodejs.org/en/learn/getting-started/security-best-practices)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)

---

**Next:** Chapter 10 — Security Architecture, Testing and Production Readiness.
