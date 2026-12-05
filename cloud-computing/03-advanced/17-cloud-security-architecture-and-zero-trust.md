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

1. **What is shared responsibility?** Provider and customer divide security duties; the boundary changes by service model and must be checked per service.
2. **What is Zero Trust?** A model that continuously evaluates access based on identity, context and policy rather than trusting network location.
3. **Does encryption guarantee data security?** No. Access control, key management, application security, monitoring and lifecycle controls are also required.
4. **How do you secure a workload identity?** Use a scoped identity, short-lived credentials, minimal permissions, protected metadata paths and audit.
5. **What belongs in a cloud threat model?** Assets, trust boundaries, actors, entry points, data flows, attack paths, mitigations and residual risk.
6. **How do you secure CI/CD?** Protect runners and tokens, federate identity, pin and scan dependencies, sign artifacts, restrict deployment permissions and audit releases.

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
