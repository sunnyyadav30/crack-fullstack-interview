# Authentication, Authorization and Session Security

## Learning Objectives
- Distinguish identity, authentication, authorization, and auditing.
- Understand password storage, MFA, passkeys, sessions, and token-based designs.
- Explain cookie security attributes and session lifecycle.
- Compare opaque sessions and JWT access tokens.
- Understand OAuth 2.0 and OpenID Connect.
- Apply resource-level authorization and tenant isolation.

## 1. Identity and Access Management

Identity and access management establishes who or what interacts with a system and what that actor may do.

- **Identification:** The actor claims an identity.
- **Authentication:** The system verifies the claim.
- **Authorization:** The system evaluates permission for an action on a resource.
- **Auditing:** The system records relevant events.

Authentication is not authorization. A valid session proves that a session was established; it does not prove the user owns every object named in a request.

## 2. Password Security

### 2.1 Never Store Plaintext Passwords

Use a password-hashing function designed to resist offline guessing, with a unique salt per password. Fast general-purpose hashes such as SHA-256 are not appropriate password storage functions by themselves.

Use a maintained implementation of Argon2id, scrypt, or bcrypt, with parameters selected for deployment hardware and latency budgets.

~~~ts
// Pseudocode: use a maintained password-hashing library
const passwordHash = await argon2.hash(password, {
  type: argon2.argon2id,
  memoryCost: configuredMemoryCost,
  timeCost: configuredTimeCost,
});
~~~

On login, use the library's verification function. Do not implement a custom comparison scheme.

### 2.2 Salts, Work Factors, and Pepper

- A **salt** is unique per password and prevents identical passwords producing identical hashes; libraries manage salts.
- A **work factor** increases the cost of each guess.
- A **pepper** is an optional secret stored separately from the password database.

Tune costs using production-like hardware. Excessive cost can create denial-of-service risk; insufficient cost makes offline guessing cheaper.

### 2.3 Password Reset

Password reset is an authentication flow, not merely an email feature.

- Return privacy-preserving responses to avoid account enumeration.
- Generate high-entropy, single-use, expiring reset tokens.
- Store token hashes where practical.
- Bind tokens to the intended account and purpose.
- Rate-limit requests and attempts.
- Invalidate or rotate sessions after successful reset according to risk.
- Never log reset tokens.

## 3. MFA and Passkeys

MFA combines distinct factor categories such as knowledge, possession, and inherence. Two passwords are not two independent factors.

Common approaches include authenticator-generated one-time passwords, hardware security keys, passkeys, and recovery codes.

Passkeys use public-key cryptography: the server stores a public key and verifies signed challenges; the private key remains under authenticator control. Correct relying-party and origin checks provide phishing resistance.

Recovery flows can become the weakest link. Protect enrollment, replacement, lost-device recovery, and support-assisted account recovery.

## 4. Authentication Sessions

A session represents authenticated state across multiple requests.

### 4.1 Opaque Server-Side Session

1. User submits credentials.
2. Server verifies them.
3. Server creates session state in a session store.
4. Browser receives an opaque random session identifier in a cookie.
5. Browser sends the cookie on eligible requests.
6. Server resolves the identifier and checks validity.

~~~mermaid
sequenceDiagram
    participant B as Browser
    participant A as Application
    participant S as Session Store
    B->>A: Credentials
    A->>A: Verify credentials
    A->>S: Create session state
    S-->>A: Session identifier
    A-->>B: Set-Cookie
    B->>A: Request with session cookie
    A->>S: Resolve session
    S-->>A: Session state
    A-->>B: Authorized response
~~~

The cookie should contain an unpredictable identifier, not the user's entire authorization profile. Server-side state supports revocation and centralized policy.

### 4.2 Secure Cookie Attributes

~~~http
Set-Cookie: __Host-session=opaque-id; Path=/; Secure; HttpOnly; SameSite=Lax
~~~

- **Secure:** Send only over secure transport.
- **HttpOnly:** Prevent ordinary JavaScript access.
- **SameSite:** Controls cross-site cookie delivery.
- **Path:** Limits request paths where cookie is sent.
- **Domain:** Controls host scope; omitting it creates a host-only cookie.
- **Max-Age / Expires:** Controls persistence.

The __Host- prefix has browser-enforced requirements including Secure, Path=/, and no Domain attribute. Verify browser support and deployment topology.

HttpOnly reduces direct token theft through JavaScript but does not make XSS harmless: injected code may still issue authenticated requests.

## 5. Session Lifecycle and Threats

Define:
- Session creation and identifier rotation after authentication or privilege changes.
- Idle and absolute expiration.
- Logout and server-side revocation.
- Concurrent session and device management.
- Password-reset and compromise response.
- Reauthentication for high-risk actions.
- CSRF defenses for cookie-authenticated mutations.

Session fixation occurs when an attacker can cause a victim to use an identifier known to the attacker. Rotate identifiers after login and privilege changes. Do not accept arbitrary client-selected session IDs.

## 6. Token-Based Authentication and JWT

JWT is a token format, not an authentication architecture by itself. A signed JWT commonly contains a header, claims payload, and signature. A typical signed JWT is not encrypted; its payload is readable by anyone possessing it.

Do not place secrets in ordinary JWT claims.

### 6.1 Validate JWTs Correctly

A verifier should:
- Use an explicit algorithm allow-list.
- Verify the signature with trusted keys.
- Validate issuer and audience.
- Validate expiry and not-before claims when present.
- Validate token purpose and expected claim types.
- Handle key rotation and key identifiers safely.
- Reject malformed or unexpected tokens.

Never choose the verification algorithm solely from untrusted token metadata.

### 6.2 Access and Refresh Tokens

Access tokens should generally be short-lived and scoped to required audience and permissions. Refresh tokens are more powerful because they can mint new access tokens.

Refresh-token protections may include secure storage, rotation, reuse detection, revocation, session/device management, and sender constraints where supported.

### 6.3 Opaque Sessions vs JWTs

| Dimension | Opaque session | Self-contained JWT |
|---|---|---|
| Validation | Session lookup or cache | Verify token and claims |
| Revocation | Centralized and straightforward | Requires expiry, deny-list, key strategy, or other mechanism |
| Data exposure | Browser holds opaque ID | Claims readable unless encrypted |
| Operational complexity | Session store and availability | Key management and claim validation |
| Authorization freshness | Server-side changes can apply immediately | Claims may become stale until expiry or revocation |

JWT is not automatically more scalable or secure. Choose based on revocation, trust boundaries, topology, and operational requirements.

## 7. OAuth 2.0 and OpenID Connect

OAuth 2.0 is an authorization framework that lets a client obtain limited access to a resource server. Its roles include resource owner, client, authorization server, and resource server.

OAuth itself is not a user authentication protocol.

OpenID Connect adds an identity layer on top of OAuth 2.0. It defines an ID Token and standardized identity claims.

- **ID Token:** Authentication information for the client.
- **Access Token:** Credential for a protected resource.
- **Refresh Token:** Credential used to obtain new tokens under policy.

### 7.1 Authorization Code Flow with PKCE

For browser-based and native public clients, Authorization Code Flow with PKCE is the standard pattern to understand.

~~~mermaid
sequenceDiagram
    participant C as Client
    participant AS as Authorization Server
    participant API as Resource Server
    C->>C: Create verifier and challenge
    C->>AS: Authorization request + challenge + state + nonce
    AS-->>C: Redirect with authorization code
    C->>AS: Exchange code + verifier
    AS-->>C: Tokens
    C->>API: Access token
    API->>API: Validate token and authorize
    API-->>C: Protected response
~~~

Use PKCE, validate redirect URIs exactly, validate state in the authorization response flow, and validate nonce in OIDC authentication flows. Follow current OAuth security best practice.

## 8. Authorization Models

### 8.1 Role-Based Access Control

RBAC assigns permissions to roles and users to roles. It is useful for stable organizational roles such as viewer, editor, and administrator.

### 8.2 Attribute-Based Access Control

ABAC evaluates subject, resource, action, and environment attributes. For example, a support agent may access a case only when assigned to the right region and support workflow.

### 8.3 Resource-Level Authorization

A common API flaw is checking only whether a user is logged in or has a broad role, without checking access to the specific object.

~~~ts
async function getInvoice(user, invoiceId) {
  return db.invoice.findFirst({
    where: {
      id: invoiceId,
      organizationId: user.organizationId,
    },
  });
}
~~~

The actual policy may include ownership, organization membership, delegation, and resource state. Enforce it at the server-side resource boundary.

### 8.4 Multi-Tenant Isolation

Never trust a client-supplied tenant ID as proof of membership. Derive tenant context from verified identity and membership, then include it in data access constraints. Test cross-tenant access explicitly.

## 9. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Store plaintext passwords | Database leak exposes credentials | Modern password hash |
| Use SHA-256 directly for passwords | Offline guessing is cheap | Argon2id, scrypt, or bcrypt |
| Treat JWT as encrypted | Signed payload is readable | No secrets in claims |
| Trust token claims without validation | Claims may be forged, expired, or wrong audience | Verify signature and claims |
| Store long-lived tokens in localStorage by default | XSS can read them | Choose storage from threat model |
| Assume HttpOnly prevents XSS impact | Script can still issue requests | Prevent XSS and enforce authorization |
| Check roles only in frontend | API can be called directly | Server-side resource authorization |
| Forget refresh-token rotation | Stolen token may remain useful | Rotate, detect reuse, revoke |

## 10. Interview Questions and Answers

### Q1. Authentication vs authorization?
Authentication verifies identity. Authorization decides whether that identity can perform an action on a resource.

### Q2. Why Argon2id or bcrypt instead of SHA-256?
Password hashes are designed to make each guess expensive and use salts. Fast hashes allow attackers to test guesses at high speed after a database leak.

### Q3. What is session fixation?
An attacker causes a victim to authenticate using an identifier known to the attacker. Rotate session identifiers after login and privilege changes.

### Q4. What do Secure, HttpOnly, and SameSite do?
Secure restricts transport, HttpOnly prevents ordinary JavaScript access, and SameSite controls cross-site cookie sending.

### Q5. Is JWT encrypted?
A typical signed JWT is not encrypted. Its payload is readable; the signature protects integrity and authenticity.

### Q6. How should JWT be validated?
Verify signature with trusted keys and explicit algorithms; validate issuer, audience, expiry, token purpose, and required claims.

### Q7. Compare opaque sessions and JWT.
Opaque sessions simplify revocation but require shared state. JWTs can be verified locally but complicate revocation, key management, and claim freshness.

### Q8. OAuth 2.0 vs OIDC?
OAuth 2.0 is an authorization framework. OIDC adds an identity layer with ID Tokens and standardized authentication claims.

### Q9. What is PKCE?
It binds an authorization code exchange to a verifier created by the client, reducing authorization-code interception risk for public clients.

### Q10. ID Token vs Access Token?
An ID Token communicates authentication information to the OIDC client. An Access Token is presented to a resource server. Their audiences and purposes differ.

### Q11. What is broken object-level authorization?
The API fails to verify that the caller may access the specific object. Changing an object ID must not grant access.

### Q12. How would you design secure account recovery?
Use high-entropy, single-use, expiring tokens, privacy-preserving responses, rate limits, secure delivery, and careful session revocation. Protect support-assisted recovery.

## 11. Practical Exercises

1. Design password storage and verification using a maintained password-hashing library.
2. Define cookie attributes and session rotation rules for production.
3. Create a JWT validation checklist covering algorithm, issuer, audience, expiry, and key rotation.
4. Draw OIDC Authorization Code + PKCE and identify state and nonce validation.
5. Write tests proving users cannot access another user's resource or another tenant's records.

## 12. Key Takeaways

- Authentication proves identity; authorization controls a specific action and resource.
- Passwords require slow, salted password hashing.
- Session lifecycle, cookie attributes, and recovery flows are critical.
- JWT is a token format, not encryption or a complete authentication architecture.
- OAuth 2.0 is for delegated authorization; OIDC adds authentication.
- PKCE protects authorization code flows for public clients.
- Resource and tenant authorization must be enforced server-side.

## 13. Further Reading

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
- [OAuth 2.0 Security BCP — RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)
- [JSON Web Token — RFC 7519](https://www.rfc-editor.org/rfc/rfc7519)

---

**Next:** Chapter 07 — HTTP Security, TLS and Browser Security Headers.
