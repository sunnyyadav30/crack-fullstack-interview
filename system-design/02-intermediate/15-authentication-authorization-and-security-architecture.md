# 15. Authentication, Authorization and Security Architecture

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the problem this chapter's concepts solve.
- Describe the important mechanisms and their operational consequences.
- Apply the concepts to a realistic system design.
- Compare alternatives and justify trade-offs against explicit requirements.
- Identify failure modes, unsafe assumptions and common implementation mistakes.

## 1. Problem context

A system may authenticate a user correctly yet expose data through a missing authorization check, confused service identity or insecure token handling. Security must be enforced at every boundary where an actor requests a capability.

**Chapter goal:** establish trusted identities and enforce least-privilege access across system boundaries.

## 2. Core concepts and internal workings

### Authentication and authorization

Authentication establishes who or what an actor is; authorization decides whether that identity may perform an action on a resource in a particular context. A valid session does not imply permission to read every object. Enforce authorization close to the resource and business operation.

### Sessions and tokens

Server-side sessions store state and use an opaque, unpredictable cookie as a reference. Bearer tokens carry claims and are validated by recipients. JWTs are signed, not automatically encrypted; claims, issuer, audience, expiry, algorithm and key rotation must be validated.

### OAuth 2.0 and OpenID Connect

OAuth 2.0 delegates authorization to access resources; OpenID Connect adds an identity layer. Authorization Code with PKCE is appropriate for public clients. Access tokens should be audience- and scope-limited; refresh tokens require rotation or reuse detection strategies.

### Authorization models

RBAC assigns permissions to roles; ABAC evaluates attributes such as tenant, ownership, device posture or data classification. Relationship-based access control models graph relationships. Choose a model that represents domain policy without making policy evaluation opaque.

### Service identity and secrets

Service-to-service calls need workload identity, short-lived credentials and explicit audience. Avoid shared static secrets where possible. Store and rotate secrets through a controlled mechanism, audit access and ensure logs never expose tokens or credentials.

## 3. Architecture and execution model

Use a layered security model: authenticate at the edge, propagate verifiable identity or workload credentials, authorize each sensitive operation using resource context, and enforce data-level tenant boundaries. Define token lifetime, revocation strategy, key rotation, audit events and failure behavior before rollout.

~~~mermaid
sequenceDiagram
  participant U as User
  participant C as Client
  participant I as Identity Provider
  participant A as API
  participant P as Policy / Resource Layer
  U->>C: Sign in
  C->>I: Authorization request (PKCE)
  I-->>C: Authorization code
  C->>I: Exchange code + verifier
  I-->>C: Access token
  C->>A: Request + bearer token
  A->>A: Validate issuer, audience, signature, expiry
  A->>P: Authorize action on resource
  P-->>A: Allow or deny
  A-->>C: Result
~~~

Read the diagram from the initiating actor through the state-changing boundary. In a production design, label ownership, protocol, timeout, retry policy, trust boundary and the point at which an operation becomes durable. These details distinguish a useful architecture from a collection of boxes.

## 4. Worked system design example

In a multi-tenant invoice API, a valid access token identifies the subject and tenant, but the API still checks whether the subject has permission to view the requested invoice and whether that invoice belongs to the same tenant. The database query includes tenant scope to prevent an object-ID guess from crossing tenant boundaries. Audit logs record the actor, action, resource and outcome without recording bearer tokens.

~~~mermaid
sequenceDiagram
  participant Caller
  participant Boundary as API / Coordinator
  participant Core as Owning Component
  participant State as Durable State
  participant Dependency as Downstream Dependency
  Caller->>Boundary: Request with identity and operation ID
  Boundary->>Core: Validate and authorize
  Core->>State: Read or persist state transition
  State-->>Core: Durable result
  Core->>Dependency: Bounded downstream operation
  Dependency-->>Core: Result or failure
  Core-->>Caller: Explicit outcome or pending state
~~~

The sequence is intentionally explicit about the durable state boundary. A timeout or lost response after a commit creates an unknown outcome; the design must use an operation ID, idempotency or reconciliation rather than assuming nothing happened.

## 5. Architectural trade-offs

| Decision | Trade-off and guidance |
|---|---|
| Sessions vs. self-contained tokens | Sessions allow central revocation and compact clients; self-contained tokens reduce lookup but complicate revocation and claim freshness. |
| RBAC vs. ABAC | RBAC is understandable for stable job roles; ABAC handles contextual rules but can become difficult to test and explain. |
| Short vs. long token lifetime | Short access tokens reduce exposure but increase refresh and identity-provider dependency. |
| Gateway vs. service authorization | Gateway checks centralize coarse policy; services still need resource-level checks because internal calls and object ownership matter. |

State the workload and correctness assumptions under which a choice is appropriate. Re-evaluate it when traffic shape, data volume, failure tolerance or business invariants change.

## 6. Failure modes and common mistakes

- Treating authentication as authorization.
- Trusting client-supplied user or tenant IDs without binding them to verified identity.
- Accepting JWTs without checking issuer, audience, expiry and allowed algorithms.
- Putting long-lived secrets in source code, images or logs.
- Assuming a gateway check replaces authorization at the resource owner.

A production review should include normal behavior, timeout, duplicate operation, partial completion, overload, dependency loss, recovery and observability. Where a design cannot guarantee an outcome immediately, expose a pending or unknown state rather than returning a misleading success or failure.

## 7. Interview questions and answers

### Q1. What is the difference between OAuth 2.0 and OpenID Connect?

**Answer:** OAuth 2.0 is an authorization framework for delegated access. OpenID Connect builds an identity layer on OAuth 2.0 and defines authentication claims and ID tokens.

### Q2. Why is JWT not automatically secure?

**Answer:** A JWT is a format. A signed JWT protects integrity but its payload is usually readable. Consumers must validate signature, issuer, audience, expiry and acceptable algorithms, and must protect the token in transit and storage.

### Q3. Where should authorization be enforced?

**Answer:** At the component that owns the protected resource or business operation. Gateways can enforce coarse access rules, but resource-level checks must validate ownership, tenant and contextual policy.

## 8. Practical exercises

1. Design identity and authorization for a multi-tenant document service. Show token claims, tenant scoping, resource checks and audit events.
2. A user can access another user's invoice by changing the invoice ID. Explain the missing security control and propose layered prevention.

For each exercise, provide assumptions, an architecture or sequence diagram, a decision record and at least one failure scenario. Explain why the design satisfies the requirements and what it intentionally does not optimize.

## 9. Key takeaways

- Begin with the invariant and workload the system must support.
- Understand the protocol and state transition behind each architectural component.
- Make ownership, consistency, timeout and recovery behavior explicit.
- Evaluate tail behavior and partial failure, not only the successful request path.
- Prefer the simplest design that meets the requirement and can be operated safely.
- Validate assumptions with tests and production evidence.

## 10. Further reading

- [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
- [Designing Data-Intensive Applications](https://dataintensive.net/)
- [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
- [Microsoft Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/)

---

**Design from requirements. Make failure behavior explicit. Validate with evidence.**
