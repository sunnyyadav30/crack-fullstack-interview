# Chapter 05 — Rendering Strategies and Caching

## Learning objectives
CSR, SSR, prerendering, ISR, streaming, Suspense, Next.js 16 Cache Components, cache lifetimes, and invalidation.

## Beginner
- Client-side rendering, server-side rendering, static prerendering
- Incremental Static Regeneration and revalidation
- Streaming and route loading boundaries
- A route can combine static, dynamic, and interactive regions

## Intermediate
- Suspense boundaries and loading.tsx
- Request memoization vs persistent caching
- Legacy Data Cache, Full Route Cache, and Router Cache concepts
- Cache layers: function/data, route output, browser/router, CDN, external store

## Advanced
- Cache Components and cacheComponents configuration
- use cache directive
- cacheLife and cacheTag
- revalidateTag, updateTag, and revalidatePath
- Dynamic request-time work and streamed regions
- Cache keys, scopes, and lifetimes

## Expert
- Cache isolation for user/tenant-specific data
- Read-your-own-writes and invalidation consistency
- Failure modes, stale data, and cache observability
- Migration from older caching defaults to Cache Components

## Practical example
~~~ts
// next.config.ts
import type { NextConfig } from 'next';
const nextConfig: NextConfig = { cacheComponents: true };
export default nextConfig;
~~~

~~~tsx
import { cacheLife, cacheTag } from 'next/cache';
async function getCatalog() {
  'use cache';
  cacheLife('hours');
  cacheTag('catalog');
  return db.product.findMany();
}
~~~

## Advantages, disadvantages, and trade-offs
- **Advantages:** Rendering and caching can reduce latency, improve perceived performance, and keep stable content reusable.
- **Disadvantages:** Caching introduces invalidation, freshness, and data-isolation complexity.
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
CSR, SSR, prerendering, ISR, streaming, Suspense, Next.js 16 Cache Components, cache lifetimes, and invalidation. Apply these concepts to a production application by documenting the request path, data ownership, error handling, security boundary, and performance implications before implementation.

## Practical exercise
Enable Cache Components, cache catalog data with a tag/lifetime, update it through a Server Action, invalidate the tag, and stream an uncached user-specific region behind Suspense.

## Interview Questions and Answers
1. What is prerendering? — Producing route output ahead of requests when its inputs allow it.
2. What is ISR? — Refreshing generated output according to a revalidation policy without rebuilding everything.
3. What does Suspense provide? — A fallback boundary for suspended rendering work.
4. What are Cache Components? — The Next.js 16 explicit caching/prerendering model for cached work and dynamic regions.
5. How do you enable Cache Components? — Set cacheComponents: true in Next.js configuration.
6. What does use cache do? — Marks supported function/component work for caching.
7. What is cacheTag for? — Associates cached work with a tag for targeted invalidation.
8. How do revalidateTag and revalidatePath differ? — One targets tagged data; the other targets cache associated with a route path.
9. Why is user-specific caching risky? — Incorrect scope or keys can expose data across users.
10. How choose static vs dynamic work? — Cache stable shared data; keep request-specific data dynamic unless safely scoped.

## Key takeaways
- Understand the underlying React and web platform concepts, not only framework syntax.
- Make rendering, data, security, and caching decisions explicit.
- Verify version-specific behavior against Next.js 16.5 and React's official documentation.
