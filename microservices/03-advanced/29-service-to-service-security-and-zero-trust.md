# 29. Service-to-Service Security and Zero Trust

## Learning objectives
- Explain zero-trust principles for service communication.
- Understand mTLS and workload identity.
- Compare RBAC, ABAC and policy-based authorization.
- Design secrets management and rotation.
- Apply defense in depth and supply-chain controls.

## 1. Zero trust

Zero trust means network location alone does not imply trust. Every workload should authenticate, requests should be authorized, privileges should be minimal, and access should be continuously observable.

A private subnet is not an identity system. Compromised workloads can still move laterally unless access is constrained.

## 2. Mutual TLS

TLS authenticates a server to a client and protects transport. Mutual TLS (mTLS) also authenticates the client using a certificate.

~~~mermaid
sequenceDiagram
  participant A as Service A
  participant B as Service B
  A->>B: TLS ClientHello
  B-->>A: Server certificate
  A->>B: Client certificate
  B->>B: Validate client identity
  A->>B: Encrypted authenticated request
~~~

mTLS provides workload-level transport identity, but it does not by itself authorize a business operation. Certificate issuance, trust roots, rotation, revocation and identity mapping must be managed.

## 3. Workload identity

A workload identity should be tied to a verifiable workload, environment and service account—not a manually copied string. Platforms may issue short-lived certificates or tokens based on workload attestation.

Avoid baking private keys into container images or storing the same static secret across every replica.

## 4. Authorization models

| Model | Decision basis | Example |
|---|---|---|
| RBAC | Role membership | OrderReader may read orders |
| ABAC | Attributes of subject/resource/action/context | Tenant and region match |
| ReBAC | Relationship graph | User belongs to account owning order |
| Policy engine | Centralized policy evaluation | Permit only approved transfer |

Use a model that matches business complexity. Enforce critical decisions at the resource owner, even if an API gateway applies coarse access policies.

## 5. Secrets management

Secrets include passwords, API keys, certificates and signing keys. Requirements:
- Centralized secret storage with access policies.
- Short-lived credentials where possible.
- Rotation and revocation procedures.
- No secrets in source control, logs or images.
- Audit access and alert on anomalous retrieval.
- Separate development, test and production credentials.
- Least-privilege service accounts.

## 6. Defense in depth

~~~mermaid
flowchart TD
  Edge[Edge protection] --> Identity[Workload authentication]
  Identity --> Authz[Authorization and policy]
  Authz --> Service[Service validation]
  Service --> Data[Database least privilege]
  Data --> Audit[Audit and telemetry]
~~~

Also protect build and deployment pipelines, dependencies, container images, artifacts and configuration. Sign artifacts, scan dependencies, generate SBOMs and restrict deployment identities.

## 7. Tenant isolation

For multi-tenant systems, tenant identity must be derived from trusted authentication context and validated at every data access boundary. Never trust a tenantId supplied solely by the request body. Use row/schema/database isolation appropriate to risk and verify cross-tenant access with automated tests.

## 8. Common mistakes
- Trusting private network membership.
- Treating mTLS as complete authorization.
- Sharing one certificate or secret across all workloads.
- No certificate/secret rotation plan.
- Trusting tenant IDs from untrusted clients.
- Overly broad service roles.
- Central policy service with no availability plan.
- Ignoring software supply-chain compromise.

## 9. Interview questions and answers

**Q1. What is zero trust?**  
A security model that does not trust network location by default and continuously verifies identity, authorization and context.

**Q2. What does mTLS provide?**  
Encrypted transport and mutual certificate-based authentication of client and server workloads. It does not define business permissions.

**Q3. RBAC vs ABAC?**  
RBAC grants permissions through roles. ABAC evaluates attributes of the subject, resource, action and context for more granular decisions.

**Q4. How should services manage secrets?**  
Use centralized secret management, least privilege, short-lived credentials, rotation, audit and no hard-coded secrets.

**Q5. How do you prevent tenant data leakage?**  
Derive tenant identity from trusted claims, enforce tenant filters at the data boundary, use least privilege and test cross-tenant isolation.

**Q6. Why is private networking insufficient?**  
A compromised workload inside the network may still access other services. Workload identity and authorization constrain lateral movement.

## 10. Practical exercises
1. Design mTLS identity for Order-to-Payment calls.
2. Define RBAC and ABAC policies for viewing and cancelling orders.
3. Threat-model a compromised service account.
4. Create secret and certificate rotation procedures.
5. Design tenant isolation tests for repository/data access.

**Validation:** Include identity issuance, trust roots, authorization, secret lifecycle, audit and failure behavior.

## Key takeaways
- Network location is not sufficient proof of trust.
- mTLS authenticates workloads; authorization still decides permitted actions.
- Workload identity and short-lived secrets reduce credential risk.
- Tenant boundaries must be enforced at data access.
- Security includes build pipelines and software supply chain.

## Further reading
- [NIST SP 800-207 — Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [SPIFFE](https://spiffe.io/docs/latest/spiffe-about/overview/)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
