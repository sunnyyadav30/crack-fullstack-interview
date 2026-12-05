# Security Architecture, Testing and Production Readiness

## Learning Objectives
- Turn security requirements into architecture and engineering controls.
- Apply secure SDLC practices across design, implementation, release, and operations.
- Select security testing techniques and understand their limitations.
- Design security logging, monitoring, and incident response.
- Prioritize risks and manage exceptions.
- Explain security architecture trade-offs in product engineering interviews.

## 1. Security as a Lifecycle

Security is not a one-time audit or a final penetration test. It spans product requirements, architecture, implementation, testing, build and release, production monitoring, incident response, and continuous improvement.

The earlier a design flaw is found, the cheaper it is generally to fix. Integrate security into existing engineering workflows rather than isolating it as a late-stage gate.

## 2. Secure Software Development Lifecycle

| Phase | Security activities | Example evidence |
|---|---|---|
| Requirements | Identify data classification and security requirements | Testable access-control requirements |
| Design | Threat model, trust boundaries, abuse cases | Reviewed data-flow diagram |
| Development | Secure coding, dependency review, peer review | Reviewed change and static analysis |
| Build | Protected CI, secret scanning, provenance | Build attestations and scan results |
| Test | SAST, DAST, dependency, API, authorization tests | Findings and test reports |
| Release | Approval, artifact verification, configuration checks | Release record |
| Operate | Logging, alerting, patching, incident response | Alerts, runbooks, post-incident actions |

The process should be proportional to risk. A small internal tool and a payment authorization service need different assurance levels.

## 3. Security Architecture Review

A useful review begins with system behavior and data flows, not a checklist of products.

Ask:
- What are the important assets and their sensitivity?
- Which identities can access them?
- Where are the trust boundaries?
- Which components accept untrusted input?
- How is authentication established and propagated?
- Where are authorization decisions enforced?
- How are secrets created, stored, rotated, and revoked?
- Which components can make outbound requests?
- What are failure modes of identity, policy, and key services?
- What evidence can detect abuse?
- How can the system contain and recover from compromise?

### 3.1 Example Architecture

~~~mermaid
flowchart TB
    U[Browser / Mobile Client] --> EDGE[CDN / WAF / Edge Controls]
    EDGE --> API[API Gateway]
    API --> AUTH[Identity and Policy Layer]
    API --> SVC[Application Services]
    SVC --> DB[(Tenant-aware Data Store)]
    SVC --> Q[Message Queue]
    Q --> W[Isolated Workers]
    SVC --> SEC[Security Event Pipeline]
    API --> SEC
    W --> SEC
    SEC --> SIEM[Monitoring and Alerting]
~~~

This is conceptual. A WAF or gateway can provide useful controls but cannot replace authorization in the service that owns the resource.

## 4. Risk Assessment and Prioritization

Prioritize findings using:
- Confidentiality, integrity, and availability impact.
- Exploitability and attack complexity.
- Required privileges and user interaction.
- Internet exposure and reachable attack paths.
- Number of users, tenants, and services affected.
- Data sensitivity and regulatory obligations.
- Existing mitigations and detection capability.
- Patch time and regression risk.

CVSS provides a standardized severity signal but does not fully encode business context, reachability, asset criticality, or compensating controls. Combine technical severity with product-specific risk assessment.

## 5. Security Testing Strategy

No single testing method finds every class of defect.

### 5.1 Static Application Security Testing

SAST analyzes source or intermediate representations without running the application. It can identify unsafe API use, injection-prone construction, and hardcoded secrets.

Limitations include false positives, false negatives, limited runtime configuration awareness, and weak understanding of business authorization rules.

### 5.2 Dynamic Application Security Testing

DAST tests a running application from the outside. It can find common web vulnerabilities and misconfigurations but depends on reachable routes and workflow coverage. It may not identify root causes or understand business rules.

### 5.3 Software Composition Analysis

SCA identifies third-party components and known vulnerabilities. Connect findings to dependency inventory, reachability, ownership, and update workflows.

### 5.4 Secret Scanning

Secret scanning detects credentials accidentally committed to source control. If a real secret is exposed, removing it from the latest commit is not enough: revoke or rotate it, assess access logs, and investigate potential use.

### 5.5 Interactive Testing and Manual Review

IAST observes application behavior while tests exercise the running system. Manual review and penetration testing remain important for business logic, tenant isolation, privilege transitions, account recovery, payment workflows, complex trust boundaries, and chained attack paths.

Penetration testing is time-bounded, not a guarantee of security. Define scope, environment, assumptions, and retest expectations.

## 6. Authorization Testing

Authorization defects are business-specific and may evade generic scanners.

Build a test matrix across:
- Anonymous user.
- Authenticated user without a role.
- Basic-role user.
- Resource owner.
- Same-tenant non-owner.
- Different-tenant user.
- Administrator.
- Service identity.

For every sensitive operation, test read, create, update, delete, export, bulk action, nested resource, and asynchronous job.

Assert response behavior **and absence of side effects**. A 403 is insufficient if the unauthorized mutation already happened.

## 7. Security Logging and Monitoring

Security logs support detection, investigation, and accountability. They should be structured, consistent, access-controlled, and designed to avoid collecting secrets.

Useful events:
- Authentication success and failure.
- MFA enrollment and recovery.
- Password and email changes.
- Privilege and role changes.
- Denied access to sensitive resources.
- API key and webhook secret lifecycle events.
- Administrative actions.
- Unusual rate or resource-consumption patterns.
- Security policy and configuration changes.

Do not log passwords, raw session cookies, access tokens, private keys, full payment data, or unnecessary personal information.

### 7.1 Detection Signals

Examples include repeated failed logins across many accounts, one identity accessing unrelated tenant objects, sudden privilege changes, high-volume exports, unexpected outbound worker connections, repeated webhook signature failures, and unusual secret access.

A signal is not proof of compromise. Alerts need context, thresholds, ownership, and response playbooks to limit false positives and fatigue.

## 8. Incident Response

A practical response lifecycle:

1. **Prepare:** Assign roles, maintain contact paths, and test runbooks.
2. **Detect and analyze:** Validate signals, scope systems, preserve evidence.
3. **Contain:** Revoke compromised credentials, isolate components, or disable abused functionality.
4. **Eradicate:** Remove persistence, fix the vulnerability, and close the attack path.
5. **Recover:** Restore service safely, rotate secrets, and verify integrity.
6. **Learn:** Perform a blameless review and track corrective actions.

Containment has trade-offs. Taking a service offline may protect data but affect availability. Base decisions on severity, evidence, and business continuity.

## 9. Production Readiness Checklist

### Identity and access
- Authentication and account recovery are reviewed.
- Sensitive operations enforce server-side authorization.
- Tenant and object isolation have negative tests.
- Privileged identities use least privilege and strong authentication.

### Data and input
- Sensitive data is classified and minimized.
- Database access is parameterized.
- User input is validated and safely rendered.
- Uploads, exports, and webhooks have explicit policies.
- Secrets are not exposed in logs or client bundles.

### Browser and transport
- HTTPS and certificate renewal are operational.
- Cookies have appropriate attributes.
- CORS, CSP, and framing policies are intentional.
- Headers are verified through the public edge.

### Infrastructure and supply chain
- Dependencies and base images are tracked.
- CI permissions and secrets are scoped.
- Production configuration is reviewed.
- Network egress and service identities are constrained.

### Operations
- Security events are logged and monitored.
- Alerts have owners and runbooks.
- Backup and recovery are tested.
- Vulnerability remediation has ownership and deadlines.
- Incident response and credential rotation have been exercised.

A checklist is a memory aid, not evidence. Each item should link to an implementation, test, operational control, or accepted risk.

## 10. Security Metrics and Governance

Useful measures:
- Time to remediate high-risk vulnerabilities.
- Percentage of production services with owners and threat models.
- Coverage of resource-level authorization tests.
- Dependency inventory and patch status.
- Secret-scanning and rotation coverage.
- Time to detect and contain incidents.
- Age and expiration of accepted-risk exceptions.

Avoid vanity metrics such as raw vulnerability counts without severity, reachability, age, and remediation context. Metrics should drive decisions, not incentivize teams to hide findings.

## 11. Architecture Trade-Offs

### 11.1 Centralized vs Distributed Authorization

Centralized policy can improve consistency and auditability but adds service dependency and latency. Distributed checks reduce network calls but risk inconsistent policy and duplicated logic.

A common compromise is shared policy definitions and libraries with enforcement close to the resource-owning service.

### 11.2 Session Store vs Self-Contained Tokens

Server-side sessions simplify revocation and policy updates but require shared state and availability. Self-contained tokens reduce lookup dependency but complicate revocation and claim freshness.

Choose based on topology, threat model, and operational maturity.

### 11.3 WAF vs Application Controls

A WAF can block known patterns and provide edge visibility, but cannot reliably understand every business rule or object-level permission. Keep critical validation and authorization in the application.

### 11.4 Security vs Usability

MFA, step-up verification, short sessions, and strict upload policies can increase friction. Apply controls proportionally to action sensitivity and risk. Provide secure recovery and accessible flows.

## 12. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Treat scanner report as assessment | Tools miss business logic | Combine automation, review, and threat modeling |
| Test only successful authorization | Broken access appears in negative cases | Test cross-user and cross-tenant access |
| Log complete requests | Secrets and personal data leak | Structured, redacted security events |
| Close findings without verification | Defect may remain or regress | Retest and add regression coverage |
| Use CVSS as sole priority | Business context and reachability differ | Combine severity with asset context |
| Rely on WAF for authorization | Edge rules lack resource ownership context | Enforce policy in services |
| Accept risk indefinitely | Exceptions become permanent debt | Owner, rationale, controls, expiry |
| Never exercise incident plan | Teams fail under pressure | Tabletop and technical recovery exercises |

## 13. Interview Questions and Answers

### Q1. What is a secure SDLC?
It integrates security requirements, threat modeling, secure implementation, automated and manual testing, protected builds, release controls, and production monitoring throughout development.

### Q2. Compare SAST and DAST.
SAST analyzes code without running the application and finds risky patterns early. DAST tests a running application from outside and observes behavior. They are complementary.

### Q3. What is SCA?
Software composition analysis inventories third-party components and maps them to known vulnerabilities and license information. Effective programs connect findings to reachability, ownership, and patching.

### Q4. Why are authorization tests difficult?
Permission depends on business context such as ownership, tenant membership, role, workflow state, and delegation. Tests need representative identities and negative cases.

### Q5. What should be logged?
Security-relevant events such as authentication outcomes, privilege changes, sensitive access, and administrative actions. Include investigation context while excluding passwords and raw tokens.

### Q6. How would you respond to a leaked API key?
Identify scope and owner, revoke or rotate it, assess logs and downstream access, contain affected systems, issue a replacement securely, and preserve evidence. Removing it from the repository is insufficient.

### Q7. What is the limitation of a WAF?
It filters known request patterns but cannot enforce every business authorization rule or understand object ownership. Services must enforce their own invariants.

### Q8. How would you prioritize a scanner finding?
Assess production presence, reachability, exploitability, exposure, impact, known exploitation, asset criticality, and mitigations. Assign an owner and deadline.

### Q9. How do you design multi-tenant security testing?
Create users and roles across tenants; test reads, updates, deletes, exports, and bulk operations with same-tenant and cross-tenant IDs. Verify denied requests cause no side effects.

### Q10. What should an incident response plan contain?
Roles, escalation, evidence preservation, severity, containment, credential revocation, communications, recovery, and post-incident learning. Exercise it.

### Q11. How do you balance security and usability?
Use risk-based controls. Apply stronger verification to high-impact actions, minimize unnecessary prompts, and design recovery paths that preserve the security model.

### Q12. Explain security architecture for multi-tenant SaaS.
Cover identity, tenant context, resource authorization, data isolation, secrets, network boundaries, secure APIs, audit events, monitoring, and incident response. Explain failure modes and tests that prove tenant separation.

## 14. Practical Exercises

1. Threat-model a multi-tenant SaaS feature and draw its data flow.
2. Build an authorization test matrix for read, update, delete, export, and bulk operations across roles and tenants.
3. Design a secure SDLC pipeline with SAST, SCA, secret scanning, protected builds, and release approvals.
4. Draft an incident runbook for a leaked service credential.
5. Review a security dashboard and propose useful remediation metrics.
6. Compare centralized policy and service-local authorization; document latency, availability, consistency, and operational trade-offs.

## 15. Key Takeaways

- Security belongs throughout the software lifecycle.
- Architecture reviews focus on assets, data flows, trust boundaries, and enforceable controls.
- SAST, DAST, SCA, secret scanning, and penetration testing are complementary.
- Authorization needs negative tests across users, roles, objects, and tenants.
- Logging supports detection without collecting secrets.
- Incident response requires preparation, containment, recovery, and learning.
- Security trade-offs should be explicit, risk-based, and measurable.

## 16. Further Reading

- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Software Assurance Maturity Model](https://owaspsamm.org/)
- [NIST Secure Software Development Framework](https://csrc.nist.gov/Projects/ssdf)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Google SRE — Incident Management](https://sre.google/workbook/incident-response/)

---

**Web Security learning track complete.**
