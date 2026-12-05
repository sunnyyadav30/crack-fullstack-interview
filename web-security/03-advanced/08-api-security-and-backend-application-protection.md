# API Security and Backend Application Protection

## Learning Objectives
- Identify API attack surfaces and security boundaries.
- Apply authentication, object-level authorization, and tenant isolation.
- Design rate limits and abuse controls.
- Explain SSRF and safe outbound-request design.
- Secure uploads, webhooks, and WebSockets.
- Handle errors, secrets, and resource consumption safely.

## 1. APIs as Security Boundaries

An API caller may be a browser, mobile application, partner, another backend, or attacker. Never assume a request is trustworthy because it came from a first-party frontend or internal network.

A secure API authenticates the caller, authorizes the requested action on the specific resource, validates request shape and business constraints, limits resource consumption, protects secrets, and records security-relevant events.

## 2. Broken Object-Level Authorization

BOLA occurs when an API checks that a caller is authenticated but does not verify access to the specific object in the request.

Risky:

~~~ts
const invoice = await db.invoice.findUnique({
  where: { id: req.params.invoiceId },
});
return res.json(invoice);
~~~

Safer:

~~~ts
const invoice = await db.invoice.findFirst({
  where: {
    id: req.params.invoiceId,
    organizationId: req.auth.organizationId,
  },
});

if (!invoice) return res.sendStatus(404);
return res.json(toPublicInvoiceDto(invoice));
~~~

The policy may involve ownership, tenant membership, delegated access, and state. Enforce it for reads, updates, deletes, exports, and nested resources. Whether to return 403 or 404 depends on information-disclosure policy; the important requirement is no unauthorized data or mutation.

## 3. Function-Level Authorization

Function-level authorization controls whether an identity may invoke an operation intended for a particular role.

~~~ts
function requireRole(...allowed) {
  return (req, res, next) => {
    if (!req.auth || !allowed.includes(req.auth.role)) {
      return res.sendStatus(403);
    }
    next();
  };
}

app.post(
  "/admin/users/:id/disable",
  authenticate,
  requireRole("admin"),
  disableUser
);
~~~

This is a coarse role check. The handler may still need object-level, tenant-level, and contextual authorization. Frontend route guards are not security boundaries.

## 4. Mass Assignment and Excessive Data Exposure

Mass assignment occurs when arbitrary client fields are mapped onto a sensitive model.

Risky:

~~~ts
await db.user.update({
  where: { id: req.auth.userId },
  data: req.body,
});
~~~

Prefer explicit schemas and allow-listed fields:

~~~ts
const input = UpdateProfileSchema.parse(req.body);

await db.user.update({
  where: { id: req.auth.userId },
  data: {
    displayName: input.displayName,
    timezone: input.timezone,
  },
});
~~~

Excessive data exposure occurs when APIs return more data than the caller needs. Use response DTOs rather than serializing database entities. Exclude hashes, tokens, internal flags, private notes, and unrelated tenant data.

## 5. Rate Limiting and Resource Consumption

Rate limiting reduces abuse and protects availability. Apply limits by identity, IP, API key, tenant, route, or combinations according to the abuse model.

Common algorithms:
- Fixed window.
- Sliding window.
- Token bucket.
- Leaky bucket.

A token bucket allows bursts up to bucket capacity while enforcing a long-term average rate.

~~~mermaid
flowchart LR
    R[Incoming Request] --> K[Derive Rate Limit Key]
    K --> L{Quota Available?}
    L -->|Yes| P[Process Request]
    L -->|No| D[Return 429]
    P --> U[Update Usage]
~~~

Return 429 Too Many Requests and, where useful, Retry-After. Distributed deployments need shared or coordinated state; per-process counters are not globally accurate.

Complement rate limits with body-size limits, pagination caps, query complexity limits, timeouts, cancellation, concurrency limits, per-tenant quotas, and abuse monitoring.

## 6. Server-Side Request Forgery

SSRF occurs when an attacker influences a server to make requests to destinations the attacker should not control. The server may reach internal services or cloud metadata endpoints unavailable to the external caller.

Risky features include URL previews, image import, webhook tests, PDF generation that fetches remote assets, and backend proxy endpoints.

### 6.1 Defensive Design

Prefer destination allow-lists when destinations are known. If arbitrary URLs are required:
- Parse URLs with a standard parser.
- Restrict schemes, commonly to HTTPS.
- Resolve and validate addresses.
- Block loopback, private, link-local, and prohibited ranges.
- Revalidate after redirects and DNS changes.
- Limit redirects, response size, time, and connections.
- Use network egress controls.
- Avoid exposing raw fetch errors or internal addresses.

DNS rebinding and redirects make naive hostname checks insufficient. Validate the actual connected IP and use a maintained SSRF-safe networking component where possible.

## 7. File Upload and Download Security

Treat uploaded files as untrusted bytes, regardless of filename or claimed MIME type.

A secure pipeline:
1. Authenticate and authorize upload.
2. Enforce size, count, and quota limits.
3. Generate storage keys server-side.
4. Validate extension, declared MIME, and file signature as appropriate.
5. Scan or transform content in an isolated worker.
6. Store outside executable web paths.
7. Keep objects private by default.
8. Authorize every download.
9. Serve safe Content-Type and Content-Disposition.
10. Record audit events and apply retention policy.

Do not serve arbitrary user content from the same origin with application privileges. Consider a separate content origin with restrictive policies.

## 8. Webhook Security

Webhooks are inbound requests from external systems. Verify their source and payload.

- Verify a cryptographic signature over the exact raw request body using the provider's documented algorithm.
- Use constant-time signature comparison where appropriate.
- Enforce timestamp tolerance to reduce replay.
- Track event IDs and process idempotently.
- Rotate webhook secrets.
- Limit request size and processing time.
- Do not rely on source IP alone.
- Acknowledge quickly and process asynchronously when appropriate.

Do not parse and reserialize JSON before signature verification if the provider signs raw bytes; equivalent JSON can have different byte representations.

## 9. WebSocket Security

WebSockets create a long-lived bidirectional channel. Security checks are required at connection establishment and for messages.

- Authenticate the handshake.
- Validate Origin for browser clients.
- Authorize each sensitive message/action, not only the connection.
- Validate message schema and size.
- Apply per-connection and per-user rate limits.
- Expire or revoke connections when sessions become invalid.
- Avoid logging tokens or sensitive content.
- Use WSS in production.

A successful handshake does not authorize every future message.

## 10. Errors and Secret Management

Return errors that help clients recover without exposing internal details. Avoid production stack traces, SQL statements, secrets, internal hostnames, and unnecessary account-existence signals.

Store secrets in a secret manager or protected runtime configuration. Rotate them, scope access, separate environments, and prevent them from entering source control, logs, build artifacts, or client bundles.

## 11. API Security Testing

Test both permitted and denied paths:
- Anonymous caller.
- Authenticated caller without role.
- User accessing another user's object.
- Tenant A accessing tenant B.
- Unexpected fields in update payload.
- Excessive body size and request rate.
- Malformed and deeply nested JSON.
- Expired or replayed webhook signatures.
- WebSocket messages after session expiry.
- SSRF attempts against prohibited ranges in a controlled environment.

Use contract tests, integration tests, fuzzing, dependency scanning, and targeted security review. Generic scanners cannot fully understand business authorization rules.

## 12. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Authenticate but skip object authorization | IDs can be changed | Enforce object and tenant policy |
| Trust frontend guards | API can be called directly | Server-side function checks |
| Spread request body into ORM update | Client sets protected fields | Explicit DTO allow-list |
| Return database model directly | Exposes internal fields | Response DTO |
| Use per-process rate counters | Limits differ across instances | Shared/coordinated limiter |
| Fetch arbitrary user URLs | Server may reach internal networks | SSRF-safe fetch and egress controls |
| Trust webhook IP alone | IP may change or be shared | Signature and replay controls |
| Authorize only WebSocket handshake | Permissions can change | Per-message authorization |

## 13. Interview Questions and Answers

### Q1. What is BOLA?
The API does not verify that the caller may access the specific object. Enforce ownership, tenant, and delegated permission constraints on every object operation.

### Q2. What is function-level authorization?
It controls whether an identity may invoke an operation such as disabling users or exporting data. It is enforced server-side and may need object-level checks too.

### Q3. What is mass assignment?
Client-controlled fields are mapped directly into a model update. Explicit schemas and allow-listed fields prevent changes to server-owned properties.

### Q4. How should an API limit abuse?
Use identity- and route-aware rate limits, quotas, body-size limits, pagination caps, timeouts, concurrency controls, and monitoring. Distributed systems need coordinated state.

### Q5. What is SSRF?
An attacker causes a server to request destinations the attacker should not access. Defenses include destination restrictions, IP validation, redirect controls, timeouts, and egress filtering.

### Q6. Why is hostname allow-listing alone insufficient for SSRF?
DNS can resolve to prohibited addresses or change, and redirects can lead elsewhere. Validate actual resolved and connected addresses and re-check redirects.

### Q7. How do you secure webhooks?
Verify signatures over the correct raw payload, enforce timestamp tolerance, prevent replay with event IDs, process idempotently, rotate secrets, and limit resources.

### Q8. Why validate Origin on WebSocket handshakes?
Browser WebSocket connections can be initiated by pages from other origins. Origin validation helps prevent unauthorized websites using a victim's browser context, but does not replace authentication or per-message authorization.

### Q9. What is excessive data exposure?
An API returns more data than required, often by serializing internal models. Use explicit response DTOs and test that sensitive fields are absent.

### Q10. Why is per-process rate limiting insufficient in a cluster?
Each instance sees only its own counter, allowing effective quota multiplication across instances. Use shared state or a coordinated gateway.

### Q11. How would you secure a URL preview service?
Constrain schemes, validate host and resolved IP, block private and metadata destinations, revalidate redirects, limit size and duration, isolate fetching, and enforce egress controls.

### Q12. How would you test tenant isolation?
Create users across tenants and attempt reads, updates, deletes, exports, nested-resource access, and bulk operations using another tenant's identifiers. Assert no data or mutation leaks.

## 14. Practical Exercises

1. Fix a BOLA endpoint by enforcing organization membership in the query.
2. Refactor a mass-assignment update into an explicit validated DTO.
3. Design distributed rate limits for login, search, and report generation.
4. Threat-model a URL-preview service for SSRF and define egress policy.
5. Design webhook signature verification, replay prevention, and idempotent processing.
6. Create a WebSocket checklist for handshake, messages, session expiry, and limits.

## 15. Key Takeaways

- APIs are security boundaries even when called by first-party frontends.
- Object-level and function-level authorization are distinct.
- Explicit DTOs prevent mass assignment and excessive exposure.
- Distributed rate limits must account for multiple instances and resource cost.
- SSRF is a server-side network trust-boundary problem.
- Uploads, webhooks, and WebSockets need dedicated controls.
- Test cross-user and cross-tenant negative cases.

## 16. Further Reading

- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [OWASP WebSocket Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html)
- [OWASP Web Service Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Web_Service_Security_Cheat_Sheet.html)

---

**Next:** Chapter 09 — Modern Application Security and Supply Chain.
