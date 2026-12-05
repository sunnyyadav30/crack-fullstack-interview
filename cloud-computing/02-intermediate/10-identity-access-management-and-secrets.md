# 10. Identity, Access Management and Secrets

## Learning objectives

- Distinguish identity, authentication, authorization, federation and auditing.
- Understand users, groups, roles, policies, service identities and permission evaluation.
- Apply least privilege and short-lived credentials to humans, CI/CD and workloads.
- Store, retrieve, rotate and audit secrets without embedding them in code or images.

## 1. Identity and access management

Identity and Access Management (IAM) answers three questions:
1. **Who or what is making the request?** Identity.
2. **How is that identity proven?** Authentication.
3. **What may that identity do to which resource under which conditions?** Authorization.

A principal can be a human user, group, service account, workload identity or federated identity. A policy expresses allowed or denied actions against resources, sometimes with conditions such as source network, tags, time or authentication strength.

Authentication is not authorization: successfully logging in does not imply permission to read every resource.

## 2. Policy evaluation and least privilege

Policy evaluation differs by provider, but commonly combines identity policies, resource policies, organization-level guardrails, explicit denies and conditions. Explicit deny often overrides allow. Do not assume a policy snippet behaves identically across platforms.

Least privilege means granting only the actions, resources and conditions required for a task. Prefer:
- Narrow actions over wildcard permissions.
- Specific resources over global resource patterns.
- Separate roles for deploy, runtime, operations and audit.
- Temporary elevation for privileged work.
- Reviewable policy-as-code and access recertification.

A broad administrator role may unblock development quickly but increases blast radius and makes audit findings harder to resolve.

## 3. Human identity and federation

Use a central identity provider where possible. Federation allows users to authenticate with an external identity provider and receive scoped cloud credentials without creating a separate long-lived password/key for every cloud account.

For privileged human access:
- Require phishing-resistant MFA where available.
- Use SSO and role assumption.
- Separate daily-use identities from administrative access.
- Log authentication, role assumption and policy changes.
- Establish joiner, mover and leaver processes.

## 4. Workload identity and CI/CD

Applications and deployment pipelines also need identities. Avoid storing permanent access keys in source code, container images, build logs or developer laptops.

Preferred patterns include workload identity federation, instance or task roles, service accounts and short-lived token exchange. Bind the identity to the exact workload and grant only required operations.

```mermaid
sequenceDiagram
  participant CI as CI/CD pipeline
  participant IDP as Identity provider
  participant IAM as Cloud IAM
  participant API as Cloud API
  CI->>IDP: Present signed workload identity
  IDP->>IAM: Exchange / validate identity
  IAM-->>CI: Short-lived scoped credentials
  CI->>API: Deploy permitted resources
```

The runtime should use a separate identity from the deployment pipeline. A web API that reads one object bucket should not inherit broad deployment permissions.

## 5. Secrets management

A secret is sensitive data such as a database password, API token, private key or signing key. A secrets manager provides controlled storage, access policies, audit trails and often rotation integrations.

A sound pattern:
1. Authenticate the workload with its identity.
2. Authorize access to one named secret.
3. Retrieve it at runtime over TLS.
4. Keep it in memory only as long as necessary.
5. Refresh it safely when rotation occurs.
6. Audit access and alert on unusual patterns.

Do not confuse secrets with configuration. Feature flags and non-sensitive settings may belong in a configuration service; credentials and private keys need stronger controls.

## 6. Rotation and revocation

Rotation changes a credential on a schedule or after suspected exposure. Zero-downtime rotation often requires overlap:
- Create a new credential.
- Update consumers to use it.
- Verify successful authentication.
- Revoke the old credential.
- Monitor failures and retain an emergency rollback procedure where safe.

Not every secret can be rotated automatically. Certificates, database credentials and external API tokens have different lifecycles. Define ownership and test rotation before production.

## 7. Audit and detection

Log identity events, denied access, role assumption, policy changes, secret reads and key lifecycle events. Protect logs from tampering and route high-value events to centralized monitoring.

Alert on unusual geography or source, privilege escalation, access to sensitive data outside normal patterns, disabled audit logging and creation of long-lived credentials.

## 8. Common mistakes

- Committing credentials to Git or embedding them in container images.
- Reusing one administrator identity for humans, CI and applications.
- Granting wildcard actions and resources for convenience.
- Using long-lived access keys where federation or workload identity is available.
- Rotating a credential without validating application refresh behavior.
- Logging secrets in exceptions, traces or debug output.
- Assuming secret storage alone prevents a compromised workload from reading secrets.

## 9. Interview questions and answers

1. **Authentication vs authorization?** Authentication proves identity; authorization evaluates what that identity can do.
2. **Role vs user?** A user is generally a persistent identity; a role is an assumable set of permissions intended for temporary or contextual use. Provider models vary.
3. **Why short-lived credentials?** They reduce the exposure window and avoid manually distributing permanent secrets.
4. **How should CI/CD authenticate to cloud?** Prefer workload identity federation or an equivalent short-lived role exchange scoped to the repository, workflow and environment.
5. **How do you rotate a database password without downtime?** Use a staged overlap or dual-credential process where supported, update clients, verify, then revoke the old credential.
6. **What is a resource policy?** A policy attached to a resource that controls which principals may access it, often evaluated alongside identity and organization policies.

## 10. Practical exercises

1. Review a policy containing wildcard actions and resources. Replace it with minimum required permissions and document how you would test it.
2. Design separate identities for a developer, deployment pipeline, API runtime and audit service.
3. Design a secret-rotation runbook for a database credential, including rollback, monitoring and emergency revocation.
4. Create a threat model for leaked CI credentials and identify prevention, detection and response controls.

## Key takeaways

- IAM is the control plane for who can perform which actions on which resources.
- Separate human, deployment and runtime identities; prefer federation and short-lived credentials.
- Least privilege is an ongoing lifecycle, not a one-time policy exercise.
- Secrets managers help centralize control, but workload compromise and logging leaks still require defense in depth.

## Further reading

- [NIST SP 800-63 — Digital Identity Guidelines](https://csrc.nist.gov/pubs/sp/800/63/4/final)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [NIST SP 800-207 — Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
