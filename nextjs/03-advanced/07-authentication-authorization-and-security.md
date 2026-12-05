# Chapter 07 — Authentication, Authorization and Security

## Learning objectives
Sessions, cookies, JWT, OAuth/OIDC, authorization models, secure server boundaries, and common web threats.

## Beginner
- Authentication vs authorization
- Session-based, cookie-based, and token-based authentication
- JWT fundamentals and OAuth 2.0 / OpenID Connect
- Use established authentication libraries rather than custom cryptography

## Intermediate
- Login, registration, logout, and session lifecycle
- HttpOnly, Secure, SameSite, Path, Domain, expiration, rotation
- Server-side session validation
- Route protection and server-side authorization
- Protecting Server Actions and Route Handlers

## Advanced
- RBAC, ABAC, ownership checks, and tenant isolation
- Data Access Layer and authorization policies
- XSS, CSRF, injection, and broken access control
- CSP, security headers, rate limiting, and abuse prevention
- Secret management and client bundle exposure

## Expert
- Least privilege and defense in depth
- Authorization consistency across pages, actions, APIs, and data access
- Audit logging, key rotation, monitoring, and incident response
- Threat modeling and multi-tenant security testing

## Practical example
~~~ts
export async function getInvoice(invoiceId: string) {
  const user = await requireUser();
  const invoice = await db.invoice.findUnique({ where: { id: invoiceId } });
  if (!invoice || invoice.tenantId !== user.tenantId) {
    throw new Error('Not found');
  }
  return invoice;
}
~~~

## Advantages, disadvantages, and trade-offs
- **Advantages:** Framework conventions and server/client boundaries provide a consistent way to build and operate full-stack React features.
- **Disadvantages:** Framework abstractions add conventions and version-specific behavior that developers must understand and test.
- **Trade-off:** Choose the simplest mechanism that meets the application's requirements for freshness, interactivity, security, and operational complexity.

## Best practices
- Prefer explicit boundaries and keep responsibilities clear.
- Validate untrusted input and enforce authorization on the server.
- Use official versioned API documentation when signatures or behavior are version-sensitive.
- Measure behavior in production-like conditions rather than relying on assumptions.
- Keep examples and dependencies compatible with Next.js 16.5 and its supported React version.

## Common mistakes
- Copying examples from older Next.js versions without checking changed conventions or defaults.
- Confusing React APIs with Next.js framework APIs.
- Moving server-only logic or secrets into client modules.
- Assuming client-side UI checks are security controls.
- Ignoring loading, error, and failure states.

## Real-world application
Sessions, cookies, JWT, OAuth/OIDC, authorization models, secure server boundaries, and common web threats. Apply these concepts to a production application by documenting the request path, data ownership, error handling, security boundary, and performance implications before implementation.

## Practical exercise
Implement a protected dashboard and tenant-scoped invoice endpoint. Add an admin-only Server Action and tests proving cross-tenant access is denied.

## Interview Questions and Answers
1. Authentication vs authorization? — Identity verification vs permission evaluation.
2. What is a session? — Server-maintained authentication state associated with a client identifier.
3. Is a JWT encrypted? — Not by default; signed payloads are generally readable.
4. What does HttpOnly protect? — It prevents direct JavaScript access to the cookie.
5. What is SameSite? — A cookie attribute controlling cross-site sending behavior.
6. Why is Proxy insufficient for authorization? — Other server entry points can be called; the resource must enforce access.
7. What is RBAC? — Access control based on roles and assigned permissions.
8. How isolate tenants? — Derive tenant identity from the authenticated principal and scope all data access.
9. Does CORS prevent CSRF? — No, they address different browser security concerns.
10. Where store secrets? — Server-side environment or secret management systems, never public client variables.

## Key takeaways
- Understand the underlying React and web platform concepts, not only framework syntax.
- Make rendering, data, security, and caching decisions explicit.
- Verify version-specific behavior against Next.js 16.5 and React's official documentation.
