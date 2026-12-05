# Chapter 06: Route Handlers, Proxy and Backend Integration

## Learning Objectives

- Create HTTP endpoints with App Router Route Handlers.
- Use the Web Request and Response APIs.
- Parse query strings, JSON, headers, cookies, and FormData safely.
- Design predictable HTTP status codes and error responses.
- Understand the Next.js 16 `proxy.ts` convention.
- Distinguish Proxy, Route Handlers, and Server Actions.
- Integrate external services and accept webhooks securely.
- Apply CORS, timeouts, idempotency, and rate limiting appropriately.
- Design server endpoints for stateless and horizontally scaled deployment.

## 1. Route Handlers

A Route Handler exposes an HTTP endpoint from a `route.ts` file in the App Router. It uses standard Web API request and response objects and is suitable for endpoints consumed by browsers, mobile applications, external services, and webhooks.

Example structure:

```text
app/
└── api/
    └── products/
        └── route.ts
```

This creates an endpoint at `/api/products`.

### 1.1 GET endpoint

```ts
// app/api/products/route.ts
import { NextResponse } from 'next/server';

export async function GET() {
  const products = await listPublicProducts();

  return NextResponse.json(products, {
    status: 200,
    headers: { 'Cache-Control': 'no-store' },
  });
}
```

Use `Response.json()` or `NextResponse.json()` to return JSON. Select caching headers and framework caching behavior intentionally; do not assume all Route Handler responses are cached.

### 1.2 POST endpoint

```ts
// app/api/products/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  const user = await requireUser();
  const input: unknown = await request.json();
  const parsed = ProductSchema.safeParse(input);

  if (!parsed.success) {
    return NextResponse.json(
      { error: 'Invalid product input' },
      { status: 400 },
    );
  }

  const product = await createProduct({
    input: parsed.data,
    actorId: user.id,
  });

  return NextResponse.json(product, { status: 201 });
}
```

The schema and domain functions are illustrative. Runtime validation is required because JSON from a client is untrusted. Authentication alone does not imply permission to create every kind of product; enforce authorization too.

## 2. Request and Response APIs

Route Handlers can inspect:
- `request.url` and URL search parameters.
- `request.headers`.
- `request.json()`, `request.text()`, `request.formData()`.
- HTTP method and body.
- Cookies through the supported request APIs.

Example query parsing:

```ts
export async function GET(request: Request) {
  const url = new URL(request.url);
  const term = (url.searchParams.get('q') ?? '').trim();

  if (term.length > 100) {
    return Response.json({ error: 'Query too long' }, { status: 400 });
  }

  const results = await searchCatalog(term);
  return Response.json({ results });
}
```

Never trust content type, body size, identifiers, or query parameters without validation. Consider body-size limits and upstream timeouts for endpoints that accept arbitrary input.

## 3. HTTP Semantics and Error Design

Common methods:
- GET: retrieve a representation.
- POST: create a resource or initiate an operation.
- PUT: replace a resource representation.
- PATCH: partially modify a resource.
- DELETE: remove a resource.
- HEAD: retrieve headers without a response body.
- OPTIONS: describe supported communication options, often used for CORS preflight.

Common status codes include:
- 200 OK: successful request.
- 201 Created: resource created.
- 204 No Content: success without a response body.
- 400 Bad Request: malformed or invalid input.
- 401 Unauthorized: authentication is missing or invalid.
- 403 Forbidden: caller is authenticated but not permitted.
- 404 Not Found: resource unavailable or intentionally undisclosed.
- 409 Conflict: request conflicts with current resource state.
- 429 Too Many Requests: rate limit exceeded.
- 500 Internal Server Error: unexpected server failure.
- 502/503/504: gateway or upstream availability/timeout failures.

Return a stable error shape for API consumers. Do not expose stack traces, SQL errors, secret values, or internal topology.

## 4. Cookies and Headers

Use cookies for browser session identifiers when appropriate. Security-sensitive cookie attributes commonly include:
- `HttpOnly`: JavaScript cannot read the cookie.
- `Secure`: cookie is sent only over secure transport.
- `SameSite`: controls cross-site sending behavior.
- `Path`, `Domain`, and expiration attributes: define scope and lifetime.

Cookie configuration is not a complete authentication system. Validate the session on the server, rotate session identifiers where appropriate, and implement CSRF defenses based on the application's threat model.

Use response headers for caching, content type, security policy, and correlation identifiers. Avoid reflecting untrusted header values into response headers without validation.

## 5. CORS

Cross-Origin Resource Sharing is a browser-enforced mechanism that controls whether JavaScript on one origin can read a response from another origin. It is not authentication and does not stop arbitrary non-browser clients from calling an endpoint.

For a credentialed cross-origin request:
- Specify an explicit allowed origin; wildcard origin is not valid with credentials.
- Set `Access-Control-Allow-Credentials: true` when required.
- Handle preflight OPTIONS requests.
- Restrict methods and headers to what the client needs.
- Consider `Vary: Origin` when responses vary by origin.

Do not enable permissive CORS as a substitute for access control.

## 6. Webhooks

A webhook is an HTTP request sent by an external provider when an event occurs. A robust webhook handler should:
1. Read the raw request body when signature verification requires exact bytes.
2. Verify the provider's signature using the documented algorithm and secret.
3. Reject invalid or stale signatures.
4. Validate event shape and provider account/tenant context.
5. Persist an idempotency/event identifier.
6. Acknowledge quickly after durable acceptance.
7. Process expensive work asynchronously.
8. Record outcomes and support safe retries.

Never trust a webhook merely because its URL is difficult to guess. Do not parse and reserialize the body before signature verification if the provider signs the raw bytes.

## 7. Proxy in Next.js 16

Next.js 16 uses the `proxy.ts` convention for code that runs before a request completes and can inspect or modify the request/response flow. This is a framework-level request interception mechanism, not a general-purpose backend or a replacement for authorization at the data layer.

A simplified example:

```ts
// proxy.ts
import { NextResponse, type NextRequest } from 'next/server';

export function proxy(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  if (pathname.startsWith('/dashboard')) {
    const session = request.cookies.get('session')?.value;

    if (!session) {
      const loginUrl = new URL('/login', request.url);
      loginUrl.searchParams.set('next', pathname);
      return NextResponse.redirect(loginUrl);
    }
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*'],
};
```

This is a user-experience gate only. The session must still be validated and permissions enforced by the server-side data/action/API operation. A cookie's presence does not prove that the session is valid.

### 7.1 Proxy vs Route Handler vs Server Action

| Mechanism | Main responsibility | Example |
|---|---|---|
| Proxy | Inspect/intercept matching requests before route handling | Redirect unauthenticated navigation |
| Route Handler | Expose an HTTP endpoint | Webhook, REST endpoint |
| Server Action | Execute a server mutation from React UI | Submit a profile form |

Do not put database business logic, long-running workflows, or complex authorization policy in Proxy. Keep Proxy fast and narrowly scoped.

## 8. External Service Integration

When calling an external API:
- Keep API credentials in server-only environment variables.
- Set explicit timeouts and understand retry behavior.
- Validate external response data at runtime.
- Handle rate limits and upstream errors.
- Avoid leaking internal provider errors to clients.
- Add observability for latency, status, and correlation IDs.
- Use bounded retries only for operations safe to retry.

A retry of a non-idempotent POST can create duplicate work. Use provider-supported idempotency keys or your own durable operation record.

## 9. Statelessness and Deployment

A server process may be restarted or scaled to multiple instances. Do not rely on in-memory state for sessions, rate limits, or durable job queues unless the deployment model explicitly guarantees the required behavior.

Use shared infrastructure where needed:
- Database or managed session store.
- Distributed rate-limit store.
- Queue and worker system.
- Object storage for uploaded files.
- Centralized logs and traces.

The deployment platform must support the runtime APIs and duration requirements used by the application.

## 10. Best Practices and Common Mistakes

**Best practices**
1. Design endpoints around resources and HTTP semantics.
2. Validate every input at runtime.
3. Authenticate and authorize every protected request.
4. Use explicit CORS allowlists.
5. Verify webhook signatures against raw request bytes.
6. Make webhook and mutation handling idempotent.
7. Keep Proxy lightweight.
8. Store secrets on the server and rotate them.
9. Add timeouts, observability, and bounded retries.
10. Test endpoints independently from the UI.

**Common mistakes**
- Treating CORS as authentication.
- Trusting a cookie's existence without validating its session.
- Performing expensive database work in Proxy.
- Returning internal exceptions to callers.
- Retrying non-idempotent operations blindly.
- Acknowledging webhooks before durable acceptance.
- Using in-memory rate limits in a multi-instance deployment.
- Assuming a route is protected because navigation redirects.

## 11. Interview Questions and Answers

### 1. What is a Route Handler?
A `route.ts` file that exports HTTP method functions such as GET or POST. It exposes an endpoint using Web Request/Response APIs and can serve browser clients, external consumers, or webhooks.

### 2. What is the difference between a Route Handler and a Server Action?
A Route Handler defines an explicit HTTP endpoint and is suitable for external clients and webhooks. A Server Action is a server function integrated with React action/form workflows. Both are server entry points and require validation and authorization.

### 3. What is Proxy in Next.js 16?
A request interception convention implemented in `proxy.ts`. It can inspect matching requests and continue, redirect, or rewrite. It should remain lightweight and must not be treated as the final authorization boundary.

### 4. Does CORS protect an API from unauthorized callers?
No. CORS controls whether browser JavaScript from another origin can read a response. Non-browser clients can call the endpoint, so authentication and authorization must be enforced by the server.

### 5. What is a CORS preflight request?
A browser-generated OPTIONS request that checks whether a cross-origin request with certain methods or headers is permitted. The server responds with the appropriate CORS policy headers.

### 6. Why verify webhook signatures using the raw body?
The provider's signature is usually computed over the exact bytes sent. Parsing and reserializing JSON can change whitespace or representation and invalidate verification. Use the provider's official verification procedure.

### 7. Why are idempotency keys important?
They let the server recognize repeated attempts for the same logical operation. This prevents network retries or duplicate webhook deliveries from creating duplicate payments, orders, or side effects.

### 8. Which status code should represent invalid input?
Typically 400 Bad Request for malformed or invalid request data. A 422 may be used by an API's documented convention for syntactically valid but semantically invalid content. Consistency and clear error contracts matter.

### 9. Why should Proxy not perform all authorization?
Not every protected operation necessarily passes through the same navigation path, and actions or APIs can be invoked directly. Authorization must be checked at the resource or operation boundary where data is accessed or changed.

### 10. How do you handle an unreliable external API?
Use timeouts, bounded retries for safe operations, circuit-breaking or bulkheading where appropriate, response validation, observability, and a graceful failure strategy. Do not retry non-idempotent operations without an idempotency design.

### 11. Why is in-memory session state problematic when scaling horizontally?
Requests can reach different instances, and process memory is not shared or durable. Use a shared session store or a carefully designed stateless token approach with revocation considerations.

### 12. How should a webhook handler respond to duplicate events?
Persist a provider event ID or idempotency key under a uniqueness constraint. If already processed or durably accepted, return the documented success response without repeating side effects.

## 12. Practical Exercises

1. Create GET and POST Route Handlers for a product resource with runtime validation.
2. Add query parsing, error response conventions, and tests for invalid input.
3. Configure CORS for one known development origin and reject an unapproved origin.
4. Implement a Proxy redirect for a protected route, then demonstrate why the data layer still needs authorization.
5. Build a webhook handler with signature verification using a provider test fixture and idempotent event persistence.
6. Add timeout and bounded retry behavior to an external service integration.
7. Run the application with multiple instances and verify that sessions and rate limits use shared state.

## Key Takeaways

- Route Handlers are explicit HTTP endpoints built on Web APIs.
- Proxy intercepts requests but is not a complete authorization layer.
- Server Actions are useful for UI mutations; Route Handlers are useful for HTTP contracts.
- CORS is a browser policy, not authentication.
- Webhooks require signature verification, idempotency, and durable processing.
- External service calls need timeouts, validation, observability, and safe retry rules.
- Multi-instance deployments require shared durable state for cross-process concerns.

## Further Reading

- [Next.js Route Handlers](https://nextjs.org/docs/app/api-reference/file-conventions/route)
- [Next.js Proxy](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)
- [Next.js NextRequest](https://nextjs.org/docs/app/api-reference/functions/next-request)
- [Next.js NextResponse](https://nextjs.org/docs/app/api-reference/functions/next-response)
- [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
