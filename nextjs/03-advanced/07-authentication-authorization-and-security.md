# Chapter 07: Authentication, Authorization and Security

## Learning Objectives

- Distinguish authentication, authorization, and session management.
- Understand cookies, server-side sessions, and token-based approaches.
- Explain JWT, OAuth 2.0, and OpenID Connect at a practical level.
- Protect pages, Server Actions, Route Handlers, and data access.
- Apply role-, attribute-, ownership-, and tenant-based authorization.
- Understand common browser and application threats.
- Use a Data Access Layer to centralize sensitive access decisions.
- Design secure session lifecycle, secret management, and audit practices.

## 1. Authentication vs Authorization

**Authentication** answers: "Who is making this request?"

**Authorization** answers: "Is this identity allowed to perform this operation on this resource?"

A user may be authenticated but not allowed to read another user's invoice. Authentication establishes an identity; authorization evaluates permissions for a particular action and resource.

```mermaid
flowchart TD
  A[Incoming request] --> B[Authenticate identity]
  B -->|Invalid or missing| C[401 / sign in]
  B -->|Valid identity| D[Authorize action and resource]
  D -->|Denied| E[403 or safe not-found]
  D -->|Allowed| F[Execute operation]
```

Do not collapse these checks into a single "logged in" boolean.

## 2. Sessions and Cookies

A common browser authentication design uses an opaque session identifier stored in a cookie. The server looks up the session and determines the associated user and expiration.

### 2.1 Session lifecycle

1. User submits credentials to an authentication provider or application.
2. Credentials are verified securely.
3. A session is created and stored server-side.
4. The browser receives a session cookie.
5. Subsequent requests include the cookie automatically under its scope rules.
6. The server validates the session and resolves the user.
7. Logout or expiry invalidates the session.

Use a cryptographically secure, unpredictable session identifier. Do not store passwords or sensitive authorization decisions directly in a browser-readable cookie.

### 2.2 Cookie attributes

| Attribute | Purpose |
|---|---|
| HttpOnly | Prevents ordinary client JavaScript from reading the cookie |
| Secure | Restricts cookie transmission to secure connections |
| SameSite | Controls when cookies are sent in cross-site contexts |
| Path | Restricts URL path scope |
| Domain | Controls host scope |
| Max-Age / Expires | Controls cookie lifetime |

Example cookie setting (illustrative; use the framework API and deployment settings appropriate to your app):

```ts
import { cookies } from 'next/headers';

export async function setSessionCookie(sessionId: string) {
  const cookieStore = await cookies();

  cookieStore.set('session', sessionId, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    path: '/',
    maxAge: 60 * 60 * 24 * 7,
  });
}
```

The cookie should contain an opaque session identifier, not a plaintext password or privileged data structure. Production session management also requires rotation, expiry, revocation, and secure storage.

## 3. JWT, OAuth 2.0 and OpenID Connect

### 3.1 JSON Web Token

A JWT commonly consists of a header, payload, and signature. A signed JWT protects integrity; it is not encrypted by default. Its claims are generally readable by whoever possesses it.

JWTs are useful when a system needs signed claims, but they create design questions around expiration, revocation, key rotation, audience, issuer, and token theft. Do not put secrets in JWT payloads.

### 3.2 OAuth 2.0

OAuth 2.0 is an authorization framework that allows a client to obtain limited access to a resource on behalf of a resource owner. It is not, by itself, an authentication protocol.

### 3.3 OpenID Connect

OpenID Connect (OIDC) adds an identity layer on top of OAuth 2.0. It defines identity tokens and standardized user identity claims. For browser sign-in, use a maintained identity provider/library and the appropriate authorization code flow with PKCE where applicable.

Do not implement cryptographic protocols or token validation by hand when established libraries and providers are available.

## 4. Integrating Authentication With Next.js

A robust application typically separates:
- Identity provider integration.
- Session creation and validation.
- Authorization policy.
- Data access.
- UI presentation.

A login page is not the security boundary. Protected data and mutations must verify the current identity and permission on the server.

### 4.1 Resolve the current user

```ts
// lib/auth.ts
import 'server-only';

export async function getCurrentUser() {
  const sessionId = (await cookies()).get('session')?.value;
  if (!sessionId) return null;

  const session = await sessionStore.findValid(sessionId);
  if (!session) return null;

  return {
    id: session.userId,
    role: session.role,
    tenantId: session.tenantId,
  };
}

export async function requireUser() {
  const user = await getCurrentUser();
  if (!user) throw new Error('Unauthenticated');
  return user;
}
```

This is architectural pseudocode: `cookies`, `sessionStore`, and imports must be implemented for the chosen provider and framework version. Production code should use typed domain errors and map them to safe responses.

### 4.2 Authorization at the data boundary

```ts
// lib/data/invoices.ts
import 'server-only';

export async function getInvoiceForCurrentUser(invoiceId: string) {
  const user = await requireUser();

  const invoice = await db.invoice.findFirst({
    where: {
      id: invoiceId,
      tenantId: user.tenantId,
    },
  });

  if (!invoice) return null;
  return invoice;
}
```

Deriving the tenant from the authenticated user is safer than trusting a tenant ID sent by the browser. Apply the same rule to reads, writes, exports, background jobs, and administrative operations.

## 5. Protect Every Server Entry Point

Protected operations may be reached through:
- Server Component data access.
- Server Actions.
- Route Handlers.
- Background jobs.
- Webhooks and integration callbacks.

Each entry point must enforce its own authentication and authorization requirements. A Proxy redirect can improve navigation experience, but it cannot replace these checks.

```ts
'use server';

export async function deleteProject(projectId: string) {
  const user = await requireUser();
  const project = await db.project.findFirst({
    where: { id: projectId, tenantId: user.tenantId },
  });

  if (!project || !canDeleteProject(user, project)) {
    return { ok: false, message: 'Project not available.' };
  }

  await db.project.delete({ where: { id: project.id } });
  return { ok: true };
}
```

Avoid revealing whether another tenant's resource exists. Returning a safe not-found response can reduce resource enumeration.

## 6. Authorization Models

### 6.1 Role-Based Access Control (RBAC)

Permissions are assigned to roles such as `admin`, `editor`, or `viewer`. Users receive roles, and operations check role permissions.

**Advantage:** simple to understand and administer.

**Limitation:** roles can proliferate when access depends on resource ownership, organization, or context.

### 6.2 Attribute-Based Access Control (ABAC)

Decisions use attributes of the user, resource, action, and environment. For example, an employee may approve an expense only if it belongs to their department and is below a policy threshold.

**Advantage:** expressive contextual policies.

**Limitation:** policies can become difficult to test and explain without centralized policy design.

### 6.3 Ownership and tenant isolation

A resource can be accessible only to its owner or tenant. Enforce the scope in the query itself where possible, not only after loading an unrestricted record.

For multi-tenant systems:
- Derive tenant identity from a trusted authenticated context.
- Scope every query and mutation.
- Enforce database constraints where possible.
- Test cross-tenant access explicitly.
- Ensure caches, search indexes, exports, and background jobs preserve tenant scope.

## 7. Common Web Threats

### 7.1 Cross-Site Scripting (XSS)

XSS occurs when attacker-controlled content executes as script in a victim's browser. Use framework escaping, avoid unsafe HTML injection, sanitize intentionally supported rich text, and deploy a suitable Content Security Policy.

### 7.2 Cross-Site Request Forgery (CSRF)

CSRF tricks a browser into sending an authenticated request to a site where the browser automatically attaches credentials. Mitigations include appropriate SameSite cookie policy, anti-CSRF tokens or origin checks where appropriate, and careful mutation design. SameSite is helpful but should not be treated as the only control in every threat model.

### 7.3 Injection

Injection occurs when untrusted input changes the meaning of a query or command. Use parameterized database queries and safe APIs; validate input and avoid string-concatenated SQL or shell commands.

### 7.4 Broken access control / IDOR

An insecure direct object reference occurs when an attacker changes an identifier and accesses another user's object because the server fails to verify ownership or permission. Enforce resource-level authorization on every request.

### 7.5 Credential and session theft

Use TLS, secure cookies, short-lived credentials where appropriate, session rotation, revocation, anomaly detection, and a recovery process. Avoid storing long-lived sensitive tokens in browser-accessible storage without a clear threat analysis.

## 8. Security Headers, CSP and Rate Limiting

A Content Security Policy can restrict the sources from which scripts, styles, images, and other resources may load. Start with a report-only policy, inventory required sources, and move toward enforcement. Avoid unsafe broad allowances where possible.

Other headers can help control framing, MIME sniffing, referrer information, and transport security. Configure them based on the deployment and application needs.

Rate limiting reduces abuse and protects expensive endpoints. In a multi-instance deployment, use a shared rate-limit store or platform-level control. Apply limits based on identity, IP, operation cost, and abuse patterns; do not assume one IP address maps to one user.

## 9. Secrets and Sensitive Data

- Keep secrets in server-only environment variables or a managed secret store.
- Never use `NEXT_PUBLIC_` for a secret.
- Rotate credentials and restrict their privileges.
- Do not commit `.env.local` or production credentials.
- Avoid logging access tokens, passwords, session IDs, or sensitive personal data.
- Return only the fields a user is allowed to see.
- Redact sensitive values in error monitoring and analytics.

## 10. Security Testing and Threat Modeling

For every sensitive feature, identify:
- Assets: accounts, personal data, payment information, tenant records.
- Actors: anonymous users, authenticated users, administrators, external providers.
- Entry points: pages, actions, APIs, uploads, webhooks, background jobs.
- Trust boundaries: browser/server, service/database, tenant boundaries.
- Abuse cases: enumeration, privilege escalation, replay, injection, CSRF, XSS.

Test both allowed and denied paths. A test that proves an administrator can delete a record is incomplete without tests proving a viewer and another tenant cannot.

## 11. Best Practices and Common Mistakes

**Best practices**
1. Prefer established authentication providers and maintained libraries.
2. Use secure, HttpOnly, appropriately scoped cookies for browser sessions.
3. Validate sessions on the server and implement expiry/revocation.
4. Centralize authorization policies and enforce them in the data-access layer.
5. Scope every tenant query using trusted identity.
6. Validate untrusted input at runtime.
7. Use parameterized queries and safe output encoding.
8. Apply CSRF and CSP defenses based on the threat model.
9. Rate-limit expensive and abuse-prone operations.
10. Test negative authorization cases and log security-relevant events safely.

**Common mistakes**
- Confusing authentication with authorization.
- Assuming JWT payloads are encrypted.
- Trusting a role or tenant ID supplied by the browser.
- Protecting only the page while leaving actions or APIs open.
- Treating Proxy or hidden UI controls as the security boundary.
- Assuming CORS prevents CSRF or unauthorized API calls.
- Logging tokens or session identifiers.
- Caching personalized data across users or tenants.

## 12. Interview Questions and Answers

### 1. Authentication vs authorization?
Authentication verifies identity; authorization determines whether that identity can perform an action on a resource. A valid login does not imply access to every record or operation.

### 2. What is a session?
A session is server-recognized state associated with a client identifier, commonly stored in a secure cookie. The server validates the identifier and resolves the user and session lifetime.

### 3. Is a JWT encrypted?
Not by default. A signed JWT provides integrity and authenticity, but its payload is usually Base64URL-encoded and readable. Use encryption only when the protocol and threat model require it.

### 4. What is the difference between OAuth 2.0 and OIDC?
OAuth 2.0 is an authorization framework for delegated access. OpenID Connect adds an identity layer, including standardized authentication and identity claims.

### 5. What does HttpOnly protect?
It prevents ordinary browser JavaScript from reading the cookie directly. It does not prevent the browser from sending the cookie with requests, so XSS and CSRF still require broader defenses.

### 6. What does SameSite do?
It controls whether a cookie is sent in cross-site contexts. It can reduce CSRF exposure, but the correct setting depends on login flows and application requirements.

### 7. Why is Proxy insufficient for authorization?
Actions, APIs, and data operations can be invoked through paths that do not rely on the same navigation flow. The resource operation must enforce its own permission checks.

### 8. What is IDOR?
A broken access-control vulnerability where changing an object identifier allows access to another user's resource. Prevent it with server-side ownership and permission checks scoped to the authenticated identity.

### 9. How do you isolate tenants?
Derive tenant identity from a trusted authenticated context and scope every data access and mutation. Add database constraints and negative tests to prevent cross-tenant access.

### 10. Does CORS prevent CSRF?
No. CORS controls browser access to cross-origin responses. CSRF concerns unwanted authenticated requests. Use appropriate cookie settings and CSRF defenses.

### 11. How should secrets be managed?
Store them in server-only environment configuration or a secret manager, limit privileges, rotate them, and prevent them from entering browser bundles, logs, or source control.

### 12. How do you test authorization?
Test permitted and denied cases across every entry point: pages, Server Actions, Route Handlers, and data access. Include cross-user and cross-tenant attempts, not just happy paths.

## 13. Practical Exercises

1. Design a session lifecycle with login, rotation, expiry, and logout.
2. Protect a dashboard and enforce authorization again in the data-access layer.
3. Implement an ownership check for invoices and write tests for another user's invoice ID.
4. Add tenant scoping to a CRUD feature and test cross-tenant denial.
5. Threat-model a file upload feature, including type validation, storage, access control, and malware scanning.
6. Create a security checklist for Server Actions and Route Handlers.
7. Add audit events for administrative actions without logging secrets.

## Key Takeaways

- Authentication establishes identity; authorization grants or denies an operation.
- Browser sessions require secure cookies and server-side session validation.
- JWTs are generally signed, not encrypted.
- OAuth 2.0 and OIDC solve different but related problems.
- Enforce access control at every server entry point and data boundary.
- Tenant isolation must be applied consistently to reads, writes, caches, and background jobs.
- CORS, Proxy, and UI checks are not substitutes for authorization.
- Security is a system property that requires testing, observability, and ongoing review.

## Further Reading

- [Next.js Authentication Guide](https://nextjs.org/docs/app/guides/authentication)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [MDN HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)
