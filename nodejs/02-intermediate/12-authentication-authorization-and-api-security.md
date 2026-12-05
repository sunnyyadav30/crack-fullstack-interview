# Authentication, Authorization and API Security

## Learning objectives

Understand identity, access control and secure request handling in Node.js services.

By the end of this chapter, you should be able to explain the underlying mechanism, implement the relevant pattern, identify failure modes and discuss engineering trade-offs in an interview.

## Core concepts

- Authentication establishes who a caller is; authorization determines what that identity may do. Authorization must be checked for each protected resource and action, not inferred from successful login.
- Cookie-backed sessions store session state server-side or in a shared store. Tokens such as JWTs are signed claims, not encrypted secrets by default. Validate issuer, audience, expiry, algorithm and intended use.
- Refresh-token rotation, revocation, secure cookie attributes (`HttpOnly`, `Secure`, `SameSite`), CSRF defenses and short-lived access tokens are design choices with trade-offs.
- Input validation, output encoding, rate limiting, TLS, secure headers, secret management and least privilege are essential. Never log passwords, access tokens or session identifiers.

## Internal working

```text
request -> parse credentials -> authenticate identity
        -> authorize action/resource -> business operation
        -> audit safe metadata -> response
```

## Practical example

```js
function canReadProject(user, project) {
  return user.tenantId === project.tenantId &&
    (project.ownerId === user.id || user.roles.includes('admin'));
}
```

## Production considerations and trade-offs

Prefer mature, maintained authentication libraries and identity providers over custom cryptography. Apply object-level authorization to prevent IDOR/BOLA. Use constant-time comparison for secret-derived values where appropriate.

## Interview questions

1. **Authentication versus authorization?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

2. **Why is a JWT payload not confidential?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

3. **How do you prevent IDOR/BOLA?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

4. **When are cookies preferable to bearer tokens, and what CSRF protections are needed?**

   A strong answer should define the concept precisely, explain the mechanism, identify at least one trade-off or failure mode, and connect it to a practical Node.js scenario.

## Practical exercises

Design session and token-based auth flows; document token expiry, rotation, revocation, CSRF and authorization checks for multi-tenant resources.

## Key takeaways

- Understand the mechanism rather than memorizing API names.
- Consider resource limits, failure behavior and observability when applying the concept.
- Explain alternatives and trade-offs clearly; choose based on workload and constraints.

## Further reading

- OWASP Cheat Sheets: https://cheatsheetseries.owasp.org/
- Node crypto: https://nodejs.org/api/crypto.html
