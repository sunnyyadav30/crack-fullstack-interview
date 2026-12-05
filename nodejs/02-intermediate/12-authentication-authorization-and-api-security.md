# Authentication, Authorization and API Security

## Learning objectives

Security in a Node.js API is a system of controls around identity, permissions, input handling, secrets, transport and operational abuse. A successful login does not imply that every subsequent resource access is permitted.

After this chapter, you should be able to:
- Distinguish authentication from authorization.
- Compare cookie-backed sessions and bearer-token designs.
- Validate JWTs correctly and understand what they do not provide.
- Prevent object-level authorization failures such as IDOR/BOLA.
- Design CSRF defenses, token rotation, rate limits and safe logging.

## 1. Authentication versus authorization

**Authentication** establishes the identity of a caller: who is making the request? **Authorization** determines whether that identity may perform a particular action on a particular resource.

A common failure is checking that a user is logged in but not checking whether the user owns the requested invoice, project or document. Every endpoint that accepts a resource identifier must enforce access to that specific resource.

A useful authorization decision includes:
- Subject: user or service identity.
- Action: read, update, delete, approve, export.
- Resource: exact object being accessed.
- Context: tenant, ownership, role, relationship, state and environment.

## 2. Session-based authentication

In a session design, the browser holds an opaque session identifier, commonly in a cookie. The server maps that identifier to session state in a store.

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as Node API
  participant S as Session store
  B->>A: POST /login (credentials)
  A->>A: Verify password / identity provider
  A->>S: Create session record
  S-->>A: Session ID
  A-->>B: Set-Cookie (opaque ID)
  B->>A: Request + session cookie
  A->>S: Load and validate session
  S-->>A: User/session context
  A->>A: Authorize requested resource
  A-->>B: Response
```

For browser sessions, use cookie attributes deliberately:
- `HttpOnly`: JavaScript cannot read the cookie.
- `Secure`: cookie is sent only over HTTPS.
- `SameSite`: controls cross-site cookie sending behavior.
- Narrow `Path` and `Domain` scope where practical.
- Rotate session identifiers after login and privilege changes to prevent session fixation.

A shared session store is needed when requests can reach multiple application instances. In-memory sessions are generally unsuitable for horizontally scaled production services because they disappear on restart and are not shared between instances.

## 3. Cookie sessions and CSRF

Cookies are automatically attached by browsers to matching requests. This convenience creates cross-site request forgery risk: a malicious site may cause a victim's browser to send an authenticated request to another site.

Defenses depend on the application:
- Set an appropriate SameSite policy.
- Use CSRF tokens for state-changing requests where required.
- Validate Origin/Referer as a defense-in-depth signal.
- Never use GET for state-changing actions.
- Require re-authentication or step-up verification for high-risk actions.

SameSite is not a universal replacement for CSRF analysis, especially for cross-site workflows, embedded applications or older clients. Understand the browser and deployment context.

## 4. Bearer tokens and JWT

A bearer token grants access to whoever possesses it. A JWT is a token format containing claims and a cryptographic signature or MAC. Its payload is typically Base64URL-encoded, not encrypted; anyone holding the token can usually decode its claims.

When validating a JWT, verify:
- Signature using a trusted key and allowed algorithm.
- Issuer (`iss`) and audience (`aud`).
- Expiration (`exp`) and not-before (`nbf`) where used.
- Intended token type and application-specific claims.
- Key rotation and trusted key source.
- Authorization based on current resource state, not only token claims.

Do not accept an algorithm selected freely by the untrusted token header. Use a maintained library and explicit verification configuration. Do not store secrets or sensitive personal data in a readable token payload.

JWTs can reduce per-request session lookups, but revocation is harder if the server is fully stateless. Short-lived access tokens, refresh-token rotation, deny lists for high-risk revocation, or a session/version check are possible trade-offs.

## 5. Refresh-token rotation and revocation

A common architecture uses short-lived access tokens and longer-lived refresh tokens. On refresh:
1. Authenticate the refresh token and its session/device context.
2. Verify that it has not expired or been revoked.
3. Issue a new access token and a new refresh token.
4. Atomically mark the previous refresh token as consumed.
5. Detect reuse of an already-consumed token and revoke the token family/session according to policy.

Rotation limits the usefulness of a stolen refresh token and can detect replay. The token store must handle concurrent refresh attempts safely. Store refresh-token digests where practical, not raw tokens, and define logout, device revocation and account-compromise behavior.

## 6. Object-level authorization and multi-tenancy

Broken Object Level Authorization (BOLA), often called IDOR in common discussions, occurs when an attacker changes an object ID and accesses another user's data.

Unsafe pattern:

```js
const invoice = await invoices.findById(req.params.id);
res.json(invoice);
```

Safer pattern scopes the lookup to the authenticated principal's authorized tenant or ownership boundary:

```js
const invoice = await invoices.findOne({
  id: req.params.id,
  tenantId: req.auth.tenantId
});

if (!invoice) {
  return res.status(404).json({ error: { code: 'NOT_FOUND' } });
}
```

The exact policy may involve role, project membership or delegated access rather than a simple tenant equality check. Centralize policy where appropriate and test every read and write path. Hiding a button in the frontend is not authorization.

## 7. Passwords and credential handling

Never store plaintext passwords or reversible encrypted passwords for ordinary login systems. Use a password-hashing algorithm designed to resist offline guessing, such as Argon2id or scrypt, with a unique salt and parameters calibrated for the deployment environment. Use maintained libraries rather than inventing a password hashing scheme.

Protect login endpoints with rate limits, abuse detection and generic failure messages that do not reveal whether an account exists. Support secure password reset flows with cryptographically random, short-lived, single-use tokens. Avoid logging passwords, tokens, cookies or authorization headers.

## 8. Defense in depth

- Enforce TLS and secure proxy configuration.
- Validate all untrusted inputs and bound payload size.
- Apply rate limits by identity and network signals, with care around shared NATs.
- Use least-privilege database and service credentials.
- Keep secrets in managed secret stores and rotate them.
- Set security headers and a deliberate CORS policy.
- Prevent SSRF by validating outbound destinations and blocking internal address ranges where appropriate.
- Keep dependencies patched and monitor known vulnerabilities.
- Log security-relevant events without logging secrets or unnecessary personal data.

CORS is a browser access-control mechanism, not authentication. Allowing an origin does not prove that the caller is authorized. CORS does not protect a public API from non-browser clients.

## 9. Interview questions and answers

### 1. Authentication versus authorization?

Authentication verifies identity; authorization checks whether that identity may perform a specific action on a resource. Authorization must be enforced for each protected operation. A valid session does not prove that the caller owns an invoice or belongs to the resource's tenant.

### 2. Why is a JWT payload not confidential?

The common JWT format encodes its header and payload with Base64URL. Encoding is reversible and provides no confidentiality. The signature protects integrity/authenticity when verified correctly, but it does not hide claims. Do not put secrets in a signed-only token.

### 3. How do you prevent IDOR/BOLA?

Authorize the exact resource and action using the authenticated subject and policy context. Scope database queries by tenant/ownership or check a policy service before returning or mutating the object. Test with users from different tenants and never rely on opaque IDs or frontend checks as security controls.

### 4. When are cookies preferable to bearer tokens?

For browser applications, HttpOnly secure cookies can reduce exposure of credentials to client-side JavaScript and integrate naturally with browser session handling. Because browsers attach cookies automatically, CSRF defenses are required. Bearer tokens are explicit in the Authorization header and useful for APIs and service clients, but storing them in browser-accessible storage introduces XSS theft risk.

### 5. How do you revoke a JWT?

A fully stateless access token is difficult to revoke before expiry. Options include short access-token lifetimes, a server-side session/version lookup, a deny list keyed by token identifier, or rotating/revoking refresh-token families. Each adds state or operational complexity. Choose based on risk and revocation requirements.

### 6. What does SameSite protect against?

SameSite controls whether browsers attach cookies on cross-site requests, reducing some CSRF scenarios. It is one layer, not a complete security design. Cross-site integrations, browser behavior and state-changing endpoints may still require CSRF tokens and Origin validation.

### 7. Why should password hashing be deliberately slow?

Attackers who obtain a password database can make offline guesses. A memory-hard or computationally expensive password-hashing function raises the cost of each guess. Parameters must be calibrated so legitimate authentication remains acceptable while bulk guessing is expensive.

## 10. Practical exercises

1. Design a browser session flow with secure cookie attributes, rotation, CSRF protection and shared session storage.
2. Implement object-level authorization for a multi-tenant project API and write cross-tenant negative tests.
3. Verify JWT issuer, audience, expiry and allowed algorithm using a maintained library; include key rotation in the design.
4. Design refresh-token rotation with atomic reuse detection and concurrent refresh tests.
5. Threat-model a login and password-reset workflow; list abuse cases, rate limits, audit events and secret-handling rules.

## Key takeaways

Authentication establishes identity; authorization protects resources and actions. Secure Node APIs combine careful session/token design, object-level policy checks, CSRF/XSS defenses, rate limits, secret hygiene and operational monitoring. No token format replaces authorization.

## Further reading

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Node.js Crypto](https://nodejs.org/api/crypto.html)
