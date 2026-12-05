# Web Security Fundamentals and Threat Modeling

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain what web application security protects and why it is an engineering requirement.
- Distinguish assets, threats, vulnerabilities, exploits, risks, and controls.
- Apply the confidentiality, integrity, and availability (CIA) model to web applications.
- Identify trust boundaries and map a web application's attack surface.
- Explain authentication, authorization, least privilege, and defense in depth at a foundational level.
- Create a lightweight threat model for a feature before implementation.
- Discuss security design choices using practical product-engineering trade-offs.

## 1. What Is Web Security?

Web security is the practice of designing, implementing, operating, and maintaining web systems so that unauthorized parties cannot read, alter, disrupt, or misuse their data and capabilities.

A web application is not just a collection of pages. It is a distributed system made of browsers, frontend code, APIs, identity providers, databases, caches, object storage, queues, third-party services, and deployment infrastructure. Every boundary between these components can create assumptions about identity, data, and trust.

Consider an e-commerce application:

- A browser displays product and account pages.
- A frontend sends requests to an API.
- The API authenticates users and checks permissions.
- A database stores profiles, orders, and payment references.
- Object storage holds uploaded images and documents.
- A payment provider processes sensitive payment operations.
- Logs and analytics collect operational events.

A security failure in any one component can affect the whole product. For example, hiding an administrator button in the frontend does not prevent a user from calling the administrator API directly. The server must authorize the operation independently.

Security is therefore an end-to-end property. It cannot be added only through a final testing phase or delegated entirely to a security library.

### 1.1 Security as an Engineering Quality Attribute

Security influences other system qualities:

| Quality | Security relationship | Example |
|---|---|---|
| Correctness | The system must enforce intended rules | A user can read only their own private order |
| Availability | Attacks must not make the service unusable | Rate limits reduce credential-stuffing and resource-exhaustion impact |
| Privacy | Personal data must be collected and exposed appropriately | Logs avoid storing passwords and session tokens |
| Reliability | Security controls must fail safely | An authorization-service failure does not grant access |
| Performance | Controls have runtime cost and must be designed well | Password hashing is deliberately expensive but must be capacity-planned |
| Usability | Protective flows must remain understandable | MFA recovery must be secure without locking out legitimate users |

The goal is not to maximize friction or add every possible control. The goal is to reduce meaningful risk while preserving product functionality, usability, and operational reliability.

## 2. Core Security Vocabulary

Security discussions become imprecise when these terms are used interchangeably.

| Term | Meaning | Example |
|---|---|---|
| Asset | Something valuable that needs protection | User data, an account, a signing key, service availability |
| Threat | A potential cause of harm | An attacker attempting to take over accounts |
| Threat actor | A person or system capable of causing harm | An external attacker, malicious insider, compromised dependency |
| Vulnerability | A weakness that can be exploited | An API does not verify record ownership |
| Exploit | A technique or action that uses a vulnerability | Changing an order ID in a request to read another user's order |
| Risk | The potential impact and likelihood of a threat exploiting a weakness | Exposure of private order history |
| Security control | A safeguard that reduces likelihood or impact | Server-side object-level authorization |
| Attack surface | The set of reachable entry points and behaviors an attacker can interact with | Public APIs, login flows, uploads, webhooks, admin endpoints |

A threat is not the same as a vulnerability. A threat describes a possible source of harm; a vulnerability is a weakness that may make that harm possible.

### 2.1 Risk Is Contextual

A vulnerability's severity depends on more than its existence. Relevant factors include:

- **Exploitability:** How difficult is it to reach and exploit?
- **Impact:** What can an attacker read, change, or disrupt?
- **Privileges required:** Does exploitation require an existing account or elevated role?
- **Exposure:** Is the vulnerable component public, internal, or isolated?
- **Blast radius:** How many users, records, or services could be affected?
- **Detectability and recovery:** Can the behavior be detected, contained, and reversed?

A debug endpoint exposing non-sensitive build metadata may have a different risk from an endpoint exposing access tokens, even if both are technically information disclosures.

Use a repeatable risk-assessment method rather than assigning severity based on a vulnerability's name alone.

## 3. The CIA Triad

The CIA triad is a foundational model for describing three security objectives.

### 3.1 Confidentiality

Confidentiality means information is accessible only to identities that are permitted to access it.

Examples:

- A user cannot read another user's private profile.
- API responses do not include internal secrets.
- Passwords are stored using an appropriate password-hashing algorithm rather than plaintext.
- Private files are not exposed through predictable public URLs.

Typical controls include authentication, authorization, encryption, data minimization, and careful logging.

### 3.2 Integrity

Integrity means data and system behavior cannot be altered without authorization, and unauthorized changes can be detected.

Examples:

- A customer cannot change the price of an order by modifying a browser request.
- A user cannot assign themselves an administrator role.
- A webhook signature is verified before accepting an event.
- Database changes occur through validated and authorized operations.

Typical controls include server-side validation, authorization, parameterized database access, cryptographic integrity checks, and audit trails.

### 3.3 Availability

Availability means authorized users can access a service when needed.

Examples:

- A login endpoint is protected against automated abuse.
- Resource-intensive requests have sensible limits.
- The service degrades gracefully when a dependency is unavailable.
- Backups and recovery procedures are tested.

Typical controls include rate limiting, capacity planning, redundancy, timeouts, quotas, monitoring, and incident response.

### 3.4 Applying CIA to a Feature

Suppose a user can download an invoice.

- **Confidentiality:** Only an authorized user can download the invoice.
- **Integrity:** The downloaded invoice reflects a valid order and cannot be altered by changing client-supplied amounts.
- **Availability:** One user cannot exhaust resources by requesting unlimited invoice generation.

A good threat model asks about all three objectives instead of focusing only on data leaks.

## 4. Identity, Authentication and Authorization

These concepts are foundational and will be explored deeply in Chapter 06.

### 4.1 Identity

An identity represents an actor in the system: a human user, service account, background worker, or external system.

The system may associate an identity with attributes such as a user ID, organization, role, tenant, or authentication method.

### 4.2 Authentication

Authentication establishes or verifies who an actor is.

Examples:

- Password plus a second factor.
- Passkey-based authentication.
- A service identity authenticated using a workload credential.
- A validated session established after successful sign-in.

A successful authentication does not imply permission to perform every action.

### 4.3 Authorization

Authorization determines whether an authenticated identity may perform a specific action on a specific resource under the current conditions.

For example, a user may be authenticated but may not be allowed to:

- Read another customer's invoice.
- Update an order owned by a different account.
- Invite members into an organization they do not administer.
- Change their own role to administrator.

A secure system checks authorization at the server-side boundary where the protected operation is performed.

### 4.4 Least Privilege

Least privilege means granting only the permissions needed for a task, for only as long as they are needed.

Examples:

- A reporting service receives read access to the required tables, not full database administration.
- An upload service can write to a dedicated object-storage prefix, not every bucket.
- A support user can view only the customer data required by their job.
- A background worker uses a scoped service identity instead of a developer's personal credentials.

Least privilege reduces the blast radius when an account, process, or secret is compromised.

## 5. Trust Boundaries and Data Flow

A trust boundary is a point where data or control moves between components with different levels of trust or different security responsibilities.

Common boundaries include:

- Browser to application server.
- Public API to internal service.
- Application server to database.
- Application to third-party identity or payment provider.
- User-uploaded content to application processing.
- Tenant A's data to tenant B's data.
- Build pipeline to production deployment.

Treat data received across a boundary as untrusted until it has been validated for the operation being performed. Validation alone is not authorization: a syntactically valid user ID does not prove the caller may access that user's data.

### 5.1 A Basic Web Application Trust-Boundary Diagram

```mermaid
flowchart LR
    U[User / Browser] -->|Untrusted HTTP request| FE[Frontend]
    FE -->|API request| API[Application API]
    API -->|Authorized query| DB[(Database)]
    API -->|Scoped request| PAY[Payment Provider]
    API -->|Write / read policy| OBJ[Object Storage]

    classDef untrusted fill:#fff3cd,stroke:#b8860b,color:#222
    classDef trusted fill:#dff3e4,stroke:#27834a,color:#222
    class U,FE untrusted
    class API,DB,PAY,OBJ trusted
```

The diagram is conceptual, not a claim that every component is automatically trusted. A database can be misconfigured, an internal service can be compromised, and third-party providers remain external dependencies. Trust is conditional and should be enforced through explicit controls.

### 5.2 Questions to Ask at Each Boundary

1. Who is sending the data?
2. How is the sender authenticated?
3. Is the sender authorized for this operation and resource?
4. Which fields are controlled by the sender?
5. What validation and normalization are required?
6. Could the data contain executable content or trigger expensive work?
7. What happens when the downstream component is unavailable?
8. What should be logged, and what must never be logged?

## 6. Attack Surface

The attack surface is the set of entry points and behaviors that an attacker can reach or influence.

For a typical web product, it may include:

- Sign-up, login, password-reset, and account-recovery flows.
- Public and authenticated API endpoints.
- Search, filtering, sorting, and query parameters.
- File uploads and file downloads.
- Rich text, comments, profile fields, and other user-generated content.
- Webhooks and integrations.
- Administrative interfaces.
- Third-party scripts and dependencies.
- Deployment configuration, CI/CD systems, and exposed secrets.

An endpoint is not safe merely because it is undocumented or difficult to discover. Security should not depend on obscurity.

### 6.1 Reduce Unnecessary Attack Surface

Good engineering practices include:

- Remove unused routes, debug endpoints, and default credentials.
- Keep administrative functionality behind explicit authorization.
- Validate request size, content type, and expected schema.
- Restrict accepted file types and process uploads in a controlled environment.
- Minimize third-party scripts and dependency privileges.
- Keep infrastructure and management interfaces off the public network where practical.
- Disable unnecessary methods and services.
- Document externally reachable endpoints and integration points.

Reducing attack surface does not replace secure implementation. It reduces the number of places that must be defended.

## 7. Defense in Depth

Defense in depth uses multiple independent or partially independent controls so that one failure does not automatically compromise the system.

Consider an API that changes a user's email address:

1. The request is sent over HTTPS.
2. The session is authenticated.
3. The API validates the request schema and allowed fields.
4. The server checks that the caller may update the target account.
5. Sensitive changes may require recent authentication or step-up verification.
6. The database operation uses safe parameterized access.
7. An audit event records the security-relevant change without logging secrets.
8. Monitoring detects unusual change patterns.

No single control is sufficient for every threat. HTTPS protects data in transit, but it does not authorize a user to update another account. Input validation checks shape and constraints, but it does not prove ownership. A secure design assigns each control a specific responsibility.

### 7.1 Security Control Layers

```mermaid
flowchart TB
    A[Secure Product Design] --> B[Browser and Transport Controls]
    B --> C[Authentication]
    C --> D[Server-side Authorization]
    D --> E[Input and Business-rule Validation]
    E --> F[Safe Data Access]
    F --> G[Logging, Detection and Response]
```

These layers are illustrative rather than a mandatory request-processing sequence. Some controls operate at the edge, some at service boundaries, and others during deployment or operations.

## 8. Threat Modeling: A Practical Method

Threat modeling is a structured way to identify what can go wrong in a design and decide which risks deserve mitigation.

It should be lightweight enough to use during feature design and detailed enough to uncover meaningful security assumptions.

### 8.1 A Repeatable Workflow

1. **Define scope:** Identify the feature, components, users, and sensitive assets.
2. **Draw the data flow:** Show entry points, services, data stores, and trust boundaries.
3. **Identify assets:** Decide what needs protection and why.
4. **Identify threats:** Consider how data, identity, or service behavior could be abused.
5. **Assess risk:** Estimate exploitability, impact, exposure, and blast radius.
6. **Select controls:** Choose preventive, detective, and recovery controls.
7. **Verify assumptions:** Add tests, reviews, monitoring, and ownership.
8. **Revisit:** Update the model when architecture or threat conditions change.

One common mnemonic is STRIDE:

| STRIDE category | Security concern | Example in a web product |
|---|---|---|
| Spoofing | Pretending to be another identity | Reusing a stolen session |
| Tampering | Unauthorized modification | Changing a request's account or price field |
| Repudiation | Denying an action without adequate evidence | No audit trail for a privileged change |
| Information disclosure | Exposing data to an unauthorized party | Reading another tenant's record |
| Denial of service | Making a system unavailable | Expensive search requests exhaust workers |
| Elevation of privilege | Gaining permissions beyond those granted | A normal user modifies their role to admin |

STRIDE is a way to prompt threat discovery. It does not calculate risk, prove security, or replace domain-specific analysis.

### 8.2 Worked Example: Organization Invitation Feature

Suppose an organization administrator can invite a new member by email.

**Assets**

- Organization membership records.
- Invitation tokens.
- User email addresses.
- Organization roles and permissions.

**Trust boundaries**

- Browser to invitation API.
- Invitation API to identity/email provider.
- Invitation token to invitation-acceptance endpoint.
- Organization membership service to database.

**Potential threats and controls**

| Threat | Example | Defensive design |
|---|---|---|
| Spoofing | Attacker uses a stolen administrator session | Strong authentication, session protection, step-up checks for sensitive actions |
| Tampering | Client changes the requested role to owner | Server derives allowed roles from caller permissions; never trust client role fields |
| Repudiation | No record of who invited whom | Audit actor, organization, target, timestamp, and result |
| Information disclosure | Invitation endpoint reveals whether an email belongs to an account | Return privacy-preserving responses and avoid unnecessary account enumeration |
| Denial of service | Attacker sends large volumes of invitations | Per-user and per-organization quotas, abuse detection, and bounded email work |
| Elevation of privilege | Invitee accepts an invitation with a stronger role than intended | Bind role and organization to a protected, expiring invitation record |

**Important design choices**

- Generate invitation tokens using a cryptographically secure random generator.
- Store a hash of the token where feasible, rather than the bearer token itself.
- Give invitations a short, documented expiration period.
- Bind the invitation to the organization, intended email, and permitted role.
- Make token use single-use or otherwise define replay behavior.
- Re-check authorization when the invitation is created and validate the invitation state when it is accepted.
- Do not let query parameters or client-side state choose privileged roles.
- Rate-limit invitation creation and acceptance attempts.
- Avoid logging raw invitation tokens.

The main lesson is that a secure flow is built around explicit server-side state and authorization, not assumptions made by the user interface.

## 9. Security Requirements and Secure Defaults

Security requirements should be testable. Statements such as "the API must be secure" are too vague to verify.

Examples of testable requirements:

- A user can retrieve only records belonging to their authorized tenant.
- Every privileged operation performs a server-side permission check.
- Authentication secrets are never returned in API responses or written to application logs.
- Public endpoints have documented request-size and rate limits.
- User-provided content is rendered using context-appropriate safe handling.
- Production errors do not expose stack traces, credentials, or internal configuration.
- Security-sensitive state changes create an auditable event.
- A failed authorization check does not mutate data.

Secure defaults mean the system begins in the safer state:

- Deny access unless explicitly granted.
- Expose only required fields.
- Keep debug functionality disabled in production.
- Use secure cookie and transport settings.
- Require explicit configuration for privileged capabilities.
- Avoid wildcard permissions where a narrow scope is practical.

## 10. Common Security Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Hiding a button instead of enforcing authorization | Requests can be sent without the UI | Enforce permissions on the server |
| Trusting client-supplied user IDs or roles | Clients can modify request data | Derive identity from verified credentials and authorize the target resource |
| Treating CORS as API authorization | CORS is a browser-enforced cross-origin access mechanism, not a permission system for arbitrary clients | Authenticate and authorize every protected API operation |
| Assuming internal services are always trusted | Internal systems can be misconfigured or compromised | Authenticate service identities and enforce scoped permissions |
| Logging complete requests indiscriminately | Logs may contain credentials, tokens, or personal data | Define structured, redacted security logging |
| Relying on one security control | A control may not address every attack path | Apply layered controls with distinct responsibilities |
| Adding security only before release | Design decisions may already have created unsafe boundaries | Include threat review in design and development |
| Treating a passing scanner as proof of security | Automated tools cannot understand every business rule or threat | Combine automation with code review, tests, and threat analysis |

## 11. Best Practices

- Make assets, trust boundaries, and security assumptions explicit during design.
- Treat browser input, uploaded files, headers, query parameters, and third-party responses as untrusted.
- Separate authentication from authorization and check permissions at the resource boundary.
- Enforce tenant and object ownership in server-side data access.
- Apply least privilege to users, services, database accounts, and deployment identities.
- Prefer secure defaults and explicit allow-lists for sensitive operations.
- Use established, maintained cryptographic and identity libraries rather than inventing protocols.
- Record security-relevant events while redacting secrets and unnecessary personal data.
- Test both allowed and denied behavior, including cross-user and cross-tenant cases.
- Revisit threat models after architecture, dependency, or business-flow changes.

## 12. Interview Questions and Answers

### Q1. What is web application security?

Web application security is the set of design, implementation, deployment, and operational practices that protect a web system's data and capabilities from unauthorized access, modification, and disruption. It covers the browser, APIs, identity, data stores, dependencies, and infrastructure.

A strong engineering answer emphasizes that security is an end-to-end property, not just a frontend or network concern.

### Q2. Explain the CIA triad with web application examples.

- **Confidentiality:** A customer cannot read another customer's invoice.
- **Integrity:** A client cannot change the server-side order total by editing request data.
- **Availability:** Automated traffic cannot easily exhaust a critical service.

A single feature can have requirements in all three categories.

### Q3. What is the difference between a threat, vulnerability, exploit, and risk?

A threat is a potential source of harm. A vulnerability is a weakness. An exploit is a method of using that weakness. Risk combines the likelihood and impact of the resulting harm in a particular context.

For example, an attacker may be a threat actor; a missing ownership check is a vulnerability; changing an object ID to access another user's record is an exploit; exposure of private customer data is the resulting risk.

### Q4. What is an attack surface?

The attack surface is the set of entry points and behaviors an attacker can reach or influence. It includes public routes, authenticated APIs, login and recovery flows, file uploads, webhooks, third-party scripts, administrative interfaces, and deployment systems.

Reducing unnecessary endpoints and privileges decreases the number of paths that need protection, but every remaining path must still be secured.

### Q5. Why is frontend validation not a security boundary?

Users control their browsers and can modify requests, scripts, local state, and form values. Frontend validation improves usability and catches mistakes early, but an attacker can bypass it by calling an API directly.

The server must validate data and independently authenticate and authorize every sensitive operation.

### Q6. What is the difference between authentication and authorization?

Authentication verifies an actor's identity. Authorization decides whether that actor may perform an action on a resource.

A logged-in user is authenticated, but may still be unauthorized to view another user's order or change an organization-wide setting.

### Q7. What is least privilege, and why does it matter?

Least privilege grants an identity only the permissions needed for its task. If a service account is compromised, narrowly scoped permissions limit the actions and data available to the attacker.

Apply it to human roles, service identities, database grants, cloud roles, and CI/CD credentials.

### Q8. What is a trust boundary?

A trust boundary is a transition between components or actors with different trust assumptions. Examples include browser-to-server, public API-to-internal service, application-to-database, and one tenant's data boundary to another.

Data crossing a boundary must be treated according to its source and purpose. Validation, authentication, authorization, and safe handling may all be required.

### Q9. What is defense in depth?

Defense in depth uses multiple controls with different responsibilities so that failure of one does not automatically lead to compromise. For an account update, controls may include HTTPS, authentication, authorization, input validation, safe database access, audit logging, and anomaly detection.

The controls should be selected based on threats; simply adding more controls does not guarantee better security.

### Q10. What is threat modeling, and when should it happen?

Threat modeling is a structured process for identifying assets, trust boundaries, threat scenarios, risks, and mitigations. It should begin during design, before implementation choices become expensive to change, and be revisited when the feature or architecture changes.

A practical lightweight model can use a data-flow diagram and STRIDE prompts, followed by risk prioritization and testable security requirements.

### Q11. Does using HTTPS make an application secure?

No. HTTPS protects data in transit between endpoints and helps authenticate the server, but it does not prevent broken authorization, XSS, SQL injection, insecure session handling, or business-logic abuse.

Transport security is necessary, but application-level controls are still required.

### Q12. How would you threat-model a file-upload feature?

Identify uploaded files as untrusted assets and map the browser, upload API, storage, processing workers, and download path. Consider oversized files, parser vulnerabilities, malicious content, path manipulation, unauthorized access, storage exhaustion, and public exposure.

Controls may include authentication and authorization, size and type limits, generated storage names, content inspection, isolated processing, private storage, safe download headers, quotas, and monitoring. The appropriate controls depend on which formats are accepted and how files are used.

## 13. Practical Exercises

### Exercise 1: Classify Security Concepts

For each scenario, identify the asset, threat, vulnerability, exploit path, and potential impact:

1. A user changes an invoice ID in an API request and receives another customer's invoice.
2. An application logs complete authorization headers.
3. An upload endpoint accepts files without size limits.
4. A background worker has permission to delete every object in the production storage account.

### Exercise 2: Draw a Data-Flow Diagram

Choose a feature such as password reset, organization invitation, or profile-photo upload. Draw the browser, API, dependent services, and data stores. Mark each trust boundary and list the data crossing it.

### Exercise 3: Create a STRIDE Threat Model

Use the organization-invitation example or select a feature of your own. Identify at least one plausible threat in each STRIDE category. Rank the risks and propose a mitigation for each high-priority item.

### Exercise 4: Write Testable Security Requirements

Write five requirements for a multi-tenant application. Include at least one requirement each for confidentiality, integrity, availability, authorization, and auditability. Describe how an automated test or operational check would verify each requirement.

### Exercise 5: Review a Design

Review a hypothetical API where the browser sends `userId`, `organizationId`, and `role` in the request body. Explain which values are untrusted, what the server must derive or verify, and how you would test attempts to access another tenant or assign a privileged role.

## 14. Key Takeaways

- Web security protects application data, identity, behavior, and availability across the full system.
- Assets, threats, vulnerabilities, exploits, risks, and controls are related but distinct concepts.
- Confidentiality, integrity, and availability provide a useful model for security requirements.
- Authentication establishes identity; authorization enforces permissions.
- Trust boundaries and attack surfaces help locate where controls are required.
- Defense in depth reduces dependence on any single control.
- Threat modeling turns security assumptions into concrete scenarios, mitigations, and tests.
- Secure product engineering treats security as part of design, implementation, testing, and operations.

## 15. Further Reading

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Threat Modeling](https://owasp.org/www-community/Threat_Modeling)
- [Microsoft Threat Modeling](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool)
- [NIST Secure Software Development Framework (SSDF)](https://csrc.nist.gov/Projects/ssdf)
- [MDN — Web Security](https://developer.mozilla.org/en-US/docs/Web/Security)

---

**Next:** Chapter 02 — Browser Security Model and Same-Origin Policy.
