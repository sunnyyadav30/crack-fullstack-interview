# Chapter 06 — Route Handlers, Proxy and Backend Integration

## Learning objectives
HTTP endpoints, request/response APIs, webhooks, CORS, cookies, Proxy in Next.js 16, and backend integration patterns.

## Beginner
- route.ts convention and HTTP endpoints
- GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS
- Request and Response Web APIs
- JSON, FormData, headers, query parameters, and status codes

## Intermediate
- NextRequest and NextResponse
- Cookies, headers, redirects, and rewrites
- REST API design and error responses
- External API integration and webhooks
- CORS and credentialed requests

## Advanced
- proxy.ts convention in Next.js 16
- Matcher configuration and request interception
- Middleware-to-Proxy migration
- Proxy vs Route Handlers vs Server Actions
- Signature verification, idempotency, retries, and timeouts

## Expert
- Stateless deployment and shared infrastructure
- Request size limits, rate limiting, and abuse prevention
- API versioning and external contracts
- Authorization at the resource/data boundary

## Practical example
~~~ts
// app/api/health/route.ts
import { NextResponse } from 'next/server';
export async function GET() {
  return NextResponse.json({ status: 'ok' });
}

// proxy.ts
import { NextResponse, type NextRequest } from 'next/server';
export function proxy(request: NextRequest) {
  if (request.nextUrl.pathname === '/old') {
    return NextResponse.redirect(new URL('/new', request.url));
  }
  return NextResponse.next();
}
export const config = { matcher: ['/old'] };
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
HTTP endpoints, request/response APIs, webhooks, CORS, cookies, Proxy in Next.js 16, and backend integration patterns. Apply these concepts to a production application by documenting the request path, data ownership, error handling, security boundary, and performance implications before implementation.

## Practical exercise
Create a health Route Handler, a validated POST endpoint, a signature-verified webhook, and a Proxy redirect. Ensure the protected endpoint independently checks authorization.

## Interview Questions and Answers
1. What is a Route Handler? — An App Router convention exposing HTTP methods at a route.
2. Which methods can be exported? — GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS.
3. Can page.tsx and route.ts own the same segment? — No, they conflict at the same route segment.
4. What is Proxy in Next.js 16? — Request interception implemented with proxy.ts, replacing the Middleware convention.
5. Should Proxy perform full authorization? — No; enforce authorization at the protected resource/action boundary.
6. When use Route Handler over Server Action? — For external HTTP consumers and stable API contracts.
7. How secure a webhook? — Verify signatures, validate payloads, deduplicate events, and limit replay risk.
8. What is CORS? — Browser policy controlling cross-origin script access to resources.
9. Why avoid wildcard CORS with credentials? — Credentialed access requires an explicit allowed origin.
10. How make an endpoint retry-safe? — Idempotency keys or deduplication with transactional processing.

## Key takeaways
- Understand the underlying React and web platform concepts, not only framework syntax.
- Make rendering, data, security, and caching decisions explicit.
- Verify version-specific behavior against Next.js 16.5 and React's official documentation.
