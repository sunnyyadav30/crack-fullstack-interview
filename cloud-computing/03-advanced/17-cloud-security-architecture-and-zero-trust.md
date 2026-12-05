# 17. Cloud Security Architecture, Shared Responsibility and Zero Trust

## Learning objectives

- Apply threat modeling and defense in depth to cloud workloads.
- Understand shared responsibility across IaaS, PaaS and SaaS.
- Design identity-centric access, segmentation, encryption and workload protection.
- Build security detection, incident response and continuous assurance into delivery.

## 1. Cloud security is a system property

Cloud security spans identities, control planes, data planes, networks, workloads, software supply chains, data and operational processes. A secure virtual network does not compensate for public object storage, exposed credentials or vulnerable application code.

Begin with assets, trust boundaries, adversaries, attack paths and business impact. Use a threat-modeling method such as STRIDE to identify spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege.

## 2. Shared responsibility

The provider secures the underlying cloud infrastructure; the customer remains responsible for configuration and workloads according to the service model. The exact boundary varies by service and contract.

| Area | IaaS | PaaS / managed platform | SaaS |
|---|---|---|---|
| Physical facilities and hardware | Provider | Provider | Provider |
| Host infrastructure | Provider | Provider | Provider |
| Guest OS and patching | Usually customer | Usually provider/platform | Provider |
| Application code and logic | Customer | Customer | Provider, with customer configuration |
| Identity and access configuration | Shared | Shared | Shared |
| Data classification and usage | Customer | Customer | Customer |
| Network/security configuration | Shared | Shared | Customer controls exposed settings |

Do not treat the table as a universal contract. Review the responsibility matrix for each service.

## 3. Zero Trust principles

Zero Trust rejects implicit trust based only on network location. Access decisions should consider identity, device/workload posture, resource sensitivity, context and policy.

Core practices:
- Verify explicitly using strong identity and authentication.
- Apply least-privilege, just-in-time access.
- Assume breach and limit lateral movement through segmentation.
- Continuously evaluate risk and monitor access.
- Use workload identity instead of static shared credentials.
- Protect control-plane operations with strong authentication and audit.

Zero Trust is an architecture and operating model, not a single product or a requirement to eliminate all network boundaries.

## 4. Defense in depth

```mermaid
flowchart TB
  EDGE[Edge: DDoS protection, WAF, rate limits]
  ID[Identity: MFA, federation, least privilege]
  NET[Network: segmentation, private endpoints, egress controls]
  WORK[Workload: patching, hardened images, runtime protection]
  DATA[Data: classification, encryption, backup, key control]
  DET[Detection: audit logs, alerts, incident response]
  EDGE --> ID --> NET --> WORK --> DATA --> DET
```

Use multiple independent controls so that failure of one control does not expose the entire system.

## 5. Data protection and cryptography

- Classify data and identify regulated or sensitive fields.
- Encrypt transport with modern TLS and storage using managed or customer-managed keys as required.
- Separate key administration from data access where feasible.
- Rotate keys and certificates with tested procedures.
- Restrict public access and use private service connectivity where appropriate.
- Mask or tokenize sensitive data in non-production environments.
- Define retention, deletion, legal hold and backup controls.

Encryption does not solve authorization: a compromised identity with legitimate decrypt permission may still access data.

## 6. Workload and software supply-chain security

- Use minimal, patched base images and supported runtimes.
- Scan dependencies, containers, infrastructure plans and artifacts.
- Generate and retain software bills of materials where appropriate.
- Sign artifacts and verify provenance at deployment.
- Protect CI/CD identities, runners, secrets and approval boundaries.
- Restrict runtime privileges and capabilities.
- Separate build, deploy and runtime identities.
- Monitor configuration drift and exposed services.

A secure build pipeline is part of the production attack surface.

## 7. Logging, detection and incident response

Centralize control-plane audit logs, identity events, network flow data, workload logs and security findings. Restrict who can modify or delete logs. Use alerts for privilege escalation, public exposure, unusual data access, disabled audit trails and anomalous workload behavior.

Incident response should include:
1. Detect and triage the event.
2. Preserve evidence and establish scope.
3. Contain compromised identities, workloads or network paths.
4. Eradicate persistence and remediate root cause.
5. Recover from trusted artifacts and data.
6. Validate integrity and monitor for recurrence.
7. Document lessons and improve controls.

Do not destroy forensic evidence during containment unless immediate safety requires it.

## 8. Governance and continuous assurance

Use organization-level guardrails, policy-as-code, approved templates, asset inventory and configuration monitoring. Security exceptions should have an owner, rationale, compensating controls and expiry date.

Measure control coverage and remediation time rather than counting policies alone. A policy that exists but is not enforced or monitored provides little assurance.

## 9. Common mistakes

- Assuming the provider secures customer IAM, data and application configuration.
- Treating a private subnet as sufficient security.
- Granting permanent administrator access.
- Leaving public access enabled for storage or management interfaces.
- Storing secrets in source control, build logs or images.
- Enabling encryption without controlling key access.
- Ignoring CI/CD and third-party integrations in threat models.
- Collecting logs without alert ownership or incident runbooks.

## 10. Interview questions and answers

### Q1. What is the shared-responsibility model?
**Answer:** The provider secures the underlying services and infrastructure within its service boundary; the customer secures identities, data, configurations and workloads assigned to them. The boundary changes across IaaS, PaaS and SaaS and must be checked per service.

### Q2. Explain zero trust.
**Answer:** Zero trust removes implicit trust based solely on network location. Each access request is evaluated using identity, device/workload posture, context and policy, with least privilege and continuous verification.

### Q3. What is defense in depth?
**Answer:** It layers preventive, detective and responsive controls across identity, network, compute, application and data. If one control fails, other controls reduce the likelihood or impact of compromise.

### Q4. How should cloud workloads authenticate to other services?
**Answer:** Prefer workload identity and short-lived credentials with scoped permissions. Avoid static secrets embedded in images, source code or configuration; audit identity issuance and use.

### Q5. Compare encryption at rest and in transit.
**Answer:** Encryption at rest protects stored data and media; encryption in transit protects data moving across networks. Both require key lifecycle, access control, protocol validation and monitoring.

### Q6. What is a KMS and why does key policy matter?
**Answer:** A key-management service creates, stores or controls cryptographic keys and operations. Key policies determine who can administer or use keys; a misconfigured key policy can expose encrypted data or prevent recovery.

### Q7. How do security groups and network segmentation support zero trust?
**Answer:** They reduce reachable paths and constrain lateral movement, but network location alone does not establish identity or authorization. Combine segmentation with strong service identity, application authorization and telemetry.

### Q8. What is a threat model?
**Answer:** A structured analysis of assets, trust boundaries, actors, attack paths and mitigations. It should be updated as architecture and threats change, and should produce actionable security requirements.

### Q9. What controls reduce the risk of exposed object storage?
**Answer:** Block public access by default, use least-privilege identity and resource policies, classify data, enable encryption and audit logs, detect policy drift and review access paths including signed URLs.

### Q10. How should secrets be managed?
**Answer:** Store them in a managed secret service, grant scoped runtime access, rotate automatically where possible, audit retrieval and prevent exposure in logs or build artifacts. Prefer identity federation when a secret can be avoided.

### Q11. What is the purpose of a cloud security posture management process?
**Answer:** It continuously identifies risky configuration, policy drift and exposure across accounts and services. Findings need ownership, severity, remediation deadlines and validation rather than being treated as a dashboard-only activity.

### Q12. How would you respond to a suspected cloud credential compromise?
**Answer:** Contain by disabling or restricting the identity, revoke sessions and rotate affected secrets, preserve audit evidence, identify actions and affected resources, eradicate persistence, restore safely and improve detection and privilege controls.

## 11. Practical exercises

1. Threat-model a public API that stores customer files. Include identity, upload flow, storage policy, malware scanning and data retention.
2. Create a responsibility matrix for one VM service, one managed database and one SaaS application.
3. Design Zero Trust access for engineers, CI/CD and runtime services. Specify authentication, authorization and audit signals.
4. Write an incident runbook for accidentally public object storage, including containment, evidence preservation, scope analysis and notification decisions.

## Key takeaways

- Cloud security depends on identity, configuration, data, workloads and operations together.
- Shared responsibility varies by service; validate the actual provider boundary.
- Zero Trust emphasizes explicit verification, least privilege and continuous evaluation.
- Secure the software supply chain and make detection and incident response part of architecture.

## Further reading

- [NIST SP 800-207 — Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [CISA Cloud Security Technical Reference Architecture](https://www.cisa.gov/resources-tools/resources/cloud-security-technical-reference-architecture)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
