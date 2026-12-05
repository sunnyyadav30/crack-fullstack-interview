# Chapter 14: Distributed Security: Identity, Authentication, Authorization and Zero Trust

## Learning objectives
- Explain the problem, guarantees and limitations of the approach.
- Trace the runtime behavior and identify critical state transitions.
- Design for failure, security, observability and safe operations.
- Evaluate alternatives using measurable requirements.

## 1. Concept and motivation

In a microservice system, every network hop crosses a trust boundary. Authenticate workloads and users, authorize each operation at the resource owner, minimize propagated identity and assume network location alone does not establish trust.

A distributed system is only as reliable as the end-to-end behavior users experience. Local success does not guarantee workflow success: downstream dependencies, network partitions, resource exhaustion and version skew must be considered explicitly.

## 2. Internal workings

Separate user identity from workload identity. OAuth 2.0 access tokens convey delegated or service authority; OIDC provides an identity layer. JWTs require signature, issuer, audience, expiry and algorithm validation. mTLS authenticates both endpoints at transport level. Token exchange/delegation can preserve user context without forwarding broad credentials.

### Operational lifecycle

1. Establish identity, contract and resource/deadline budget.
2. Execute bounded work and record relevant state transitions.
3. Classify success, business rejection and infrastructure failure separately.
4. Emit correlated telemetry and preserve enough evidence for diagnosis.
5. Recover, reconcile or degrade according to documented policy.

## 3. Production scenario

A user calls Gateway with an access token. Gateway validates it and calls Orders using a workload credential plus narrowly scoped user/delegation context. Orders checks whether that principal can read this order. Orders calls Payments using its own workload identity and a specific service permission.

### Architecture flow

```mermaid
flowchart TD
 A[Incoming work] --> B[Validate identity and budget]
 B --> C[Execute bounded operation]
 C --> D[Persist result / emit outcome]
 D --> E[Observe and report]
 C -. dependency or resource failure .-> F[Contain, recover or degrade]
 F --> E
```

### Practical example

Security flow: establish workload identity; authenticate peer; validate token claims; authorize action against tenant/resource; enforce least privilege; protect secrets; audit security-relevant decisions. Never trust arbitrary X-User-ID headers from an untrusted client.

```ts
undefined
```

This is a focused illustration. A production implementation also needs configuration validation, typed failure handling, tests, structured telemetry, secrets management and operational ownership.

## 4. Failure modes and edge cases

A valid JWT is not necessarily intended for this service. mTLS proves workload identity, not user authorization. Forwarding a user's bearer token to every dependency expands blast radius. Confused-deputy bugs arise when a service uses its own authority without checking caller intent.

Explicitly test: slow dependency; unavailable dependency; duplicate or concurrent work; process termination at a commit boundary; partial rollout with mixed versions; resource exhaustion; and recovery after the fault is removed. Document which outcomes are safe to retry, which require reconciliation and which must fail closed.

## 5. Design choices and trade-offs

Use a service identity platform or mesh where it reduces operational burden, but retain application-level authorization. Model service-to-service permissions, tenant isolation, revocation, key rotation, emergency credential response and audit evidence.

| Concern | Questions to answer |
|---|---|
| Correctness | What is authoritative? Which invariants must never be violated? |
| Latency | What is the end-to-end budget, including fan-out and queueing? |
| Availability | What can degrade, and what must fail explicitly? |
| Capacity | What resource saturates first, and how is overload rejected? |
| Security | Who is the caller, what may it do, and what data may cross the boundary? |
| Operations | Who is on call? How are rollout, rollback, recovery and audit performed? |

## 6. Best practices
- Define measurable objectives and explicit ownership.
- Bound concurrency, time, memory, payload size and queue growth.
- Separate business errors from transport and infrastructure failures.
- Use least privilege, secret rotation and data minimization.
- Instrument user journeys and dependency behavior with correlated telemetry.
- Exercise recovery procedures before an incident.

## 7. Common mistakes
1. Treating infrastructure automation as a substitute for application-level correctness.
2. Measuring only average latency and missing tail behavior.
3. Creating alerts without a user-impact hypothesis or response runbook.
4. Assuming a healthy process is ready to receive production traffic.
5. Failing to test mixed-version deployments and recovery paths.

## 8. Interview questions and answers

### Q1. What problem does this discipline solve?

**Answer:** In a microservice system, every network hop crosses a trust boundary. Authenticate workloads and users, authorize each operation at the resource owner, minimize propagated identity and assume network location alone does not establish trust. The mechanism is useful only when it supports a measurable user or business requirement; otherwise it adds cost and failure modes.

### Q2. Walk through its internal behavior.

**Answer:** Separate user identity from workload identity. OAuth 2.0 access tokens convey delegated or service authority; OIDC provides an identity layer. JWTs require signature, issuer, audience, expiry and algorithm validation. mTLS authenticates both endpoints at transport level. Token exchange/delegation can preserve user context without forwarding broad credentials. The key is to understand the state transitions and boundaries where work can be delayed, duplicated, rejected or partially completed.

### Q3. What is the most dangerous failure mode?

**Answer:** A valid JWT is not necessarily intended for this service. mTLS proves workload identity, not user authorization. Forwarding a user's bearer token to every dependency expands blast radius. Confused-deputy bugs arise when a service uses its own authority without checking caller intent. The highest-risk case is often ambiguity: a caller cannot tell whether a remote side effect committed. Design explicit idempotency, outcome lookup or reconciliation for that case.

### Q4. How would you make the design observable?

**Answer:** Instrument request rate, latency distributions, errors and saturation, plus domain-specific state and dependency signals. Propagate trace context, use bounded-cardinality metric labels and define alerts around SLO impact.

### Q5. How do you test it under failure?

**Answer:** Inject latency, connection loss, process termination, duplicate requests/messages and resource pressure. Assert business invariants and recovery behavior, not just that an exception was thrown.

### Q6. What are the trade-offs?

**Answer:** Use a service identity platform or mesh where it reduces operational burden, but retain application-level authorization. Model service-to-service permissions, tenant isolation, revocation, key rotation, emergency credential response and audit evidence. Choose based on workload, consistency, latency, blast radius, cost and team operational maturity.

### Q7. What security controls are required?

**Answer:** Authenticate user and workload identities, authorize at the resource owner, apply least privilege, validate untrusted input, protect secrets, encrypt traffic and avoid logging sensitive payloads.

### Q8. How would you operate this in production?

**Answer:** Define service ownership, dashboards, SLOs, alerts, runbooks, capacity thresholds, release gates, rollback and recovery tests. Review incidents and remove recurring failure causes.

### Q9. When is a simpler design preferable?

**Answer:** When the additional isolation, scale or deployment flexibility is not needed, a modular monolith or platform-native primitive may provide the required properties with lower operational burden.

### Q10. How would you prove the implementation is safe to release?

**Answer:** Combine automated unit, component, integration and contract tests with security checks, load/fault tests, migration compatibility checks and a progressive rollout monitored against user-facing SLOs.

## 9. Practical exercises
1. Draw the request/resource/state flow and mark trust boundaries, capacity limits and failure points.
2. Implement a small representative service or policy with typed errors and structured telemetry.
3. Create automated tests for success, authorization denial, timeout, dependency outage and process restart.
4. Run a load or fault experiment; record p50/p95/p99, saturation and recovery behavior.
5. Write an operational runbook with detection, mitigation, recovery and validation steps.

**Completion criteria:** the design is testable, failure behavior is explicit, security is enforced at the correct boundary, telemetry supports diagnosis, and trade-offs are documented.

## 10. Key takeaways
- Design for the failure modes inherent in independent processes.
- Measure end-to-end behavior and preserve business invariants.
- Bound resource consumption and make recovery deliberate.
- Operational readiness is part of the architecture.

## References
- https://sre.google/sre-book/table-of-contents/
- https://opentelemetry.io/docs/
- https://microservices.io/patterns/index.html


## Deep dive: identity propagation across service boundaries

### User identity is not workload identity

A user access token represents a user or delegated authority. A workload credential identifies the calling service. Orders calling Payment may need both: Payment must authenticate Orders and, where applicable, know that an operation is performed for a particular customer. Do not forward broad end-user tokens to every dependency without defining audience and scope.

### JWT validation

Validate cryptographic signature against trusted keys and allowed algorithms; issuer (`iss`); audience (`aud`); expiry (`exp`); not-before (`nbf`); required scopes/roles; tenant and user claims; and key rotation behavior. A decoded JWT is not validated merely because its base64 payload is readable. Never accept `alg=none` or choose verification algorithm based only on attacker-controlled metadata.

### mTLS and service identity

Mutual TLS authenticates both peers and protects transport. Certificate issuance, rotation, revocation, trust roots and identity mapping are operational requirements. mTLS does not decide whether Orders may refund a payment; application authorization remains necessary.

### Authorization belongs near the resource

Check principal, action, resource, tenant and relevant state at the resource owner. A gateway route permission is too coarse to prove access to a specific order. Avoid confused-deputy behavior in which a privileged service uses its own authority without validating caller intent.

### Secure identity flow

```mermaid
sequenceDiagram
 participant U as User
 participant G as Gateway
 participant O as Orders
 participant P as Payments
 U->>G: Request + access token
 G->>G: Validate issuer/signature/audience/expiry
 G->>O: Principal over authenticated workload channel
 O->>O: Authorize user for this order
 O->>P: Workload identity + narrow delegation
 P->>P: Authorize Orders for this payment action
 P-->>O: Result
 O-->>U: Domain response
```

Forwarding can use token exchange, signed internal assertion or platform identity context. Requirements are provenance, audience restriction, short lifetime, integrity and least privilege.

### Secrets and sensitive telemetry

Store credentials in a secret manager/workload identity system and rotate them. Never put tokens in URLs, logs, traces, error messages or broker payloads. Redact payment data and PII. Bind tenant context to authenticated claims rather than trusting a raw header.

### Threat scenarios

A client forges `X-User-Id`; a valid token has the wrong audience; Orders holds broad Payment credentials; tenant ID is omitted from a cache key; a long-lived secret leaks from an image; or only gateway checks authorization so an internal caller bypasses resource policy.

### Interview deep dive

**Q11. Is a valid JWT valid for every service?** No. Each service validates issuer, audience, time claims, signature, scopes and resource authorization. A token minted for Gateway may not be intended for Payment.

**Q12. What does mTLS provide and not provide?** It authenticates workload endpoints and encrypts transport. It does not establish user permission to access a domain resource.

**Q13. Why not forward the user's bearer token everywhere?** It expands exposure, can create audience mismatch and gives downstream services authority they do not need. Use narrow delegation/token exchange or protected identity context.

**Q14. How do you isolate tenants?** Bind tenant to authenticated identity and membership, authorize every resource, include tenant in storage/cache/message scopes, enforce quotas and test cross-tenant access.
