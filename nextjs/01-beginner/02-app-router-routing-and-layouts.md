# Chapter 02 — App Router, Routing and Layouts

## Learning objectives
File-system routing, route segments, special files, navigation, loading/error boundaries, and advanced route composition.

## Beginner
- App Router and file-system routing
- page.tsx, layout.tsx, template.tsx
- Root and nested layouts
- Static and dynamic route segments
- Catch-all and optional catch-all segments

## Intermediate
- Route groups and private folders
- Link and programmatic navigation with useRouter
- usePathname, useParams, useSearchParams
- Asynchronous params and searchParams conventions
- loading.tsx, error.tsx, not-found.tsx, default.tsx
- redirect, permanentRedirect, and notFound

## Advanced
- Parallel Routes and named slots
- Intercepting Routes and modal URL patterns
- Layout persistence and navigation state
- Prefetching and client-side navigation behavior

## Expert
- Route tree design for large applications
- Hard refresh vs client navigation behavior
- Trade-offs of nested layouts and parallel slots
- Testing deep links, error boundaries, and route recovery

## Practical example
~~~tsx
// app/products/[id]/page.tsx
type Props = { params: Promise<{ id: string }> };

export default async function ProductPage({ params }: Props) {
  const { id } = await params;
  return <h1>Product {id}</h1>;
}
~~~

~~~tsx
import Link from 'next/link';
export function ProductLink() {
  return <Link href='/products/42'>View product</Link>;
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
File-system routing, route segments, special files, navigation, loading/error boundaries, and advanced route composition. Apply these concepts to a production application by documenting the request path, data ownership, error handling, security boundary, and performance implications before implementation.

## Practical exercise
Build a catalog with /products, /products/[id], a shared layout, query-based search, loading and not-found states. Add a modal preview with Intercepting Routes and verify its URL is shareable.

## Interview Questions and Answers
1. How do folders map to URLs? — Folders create segments; special files expose route UI and behavior.
2. Page vs layout? — A page is route content; a layout wraps descendant segments and can persist.
3. Layout vs template? — Layouts persist; templates create a fresh instance on navigation.
4. What is a route group? — A parenthesized folder that does not affect the URL.
5. What is a catch-all route? — A dynamic segment capturing multiple path segments.
6. Why use Link? — It enables client navigation and framework prefetch behavior.
7. Where can useSearchParams run? — In Client Components; server pages receive searchParams.
8. Why is error.tsx a Client Component? — It uses client error-boundary behavior and recovery interactions.
9. What are Parallel Routes? — Named slots rendered together by a shared layout.
10. What are Intercepting Routes useful for? — Showing a route in the current UI context, commonly a modal with a shareable URL.

## Key takeaways
- Understand the underlying React and web platform concepts, not only framework syntax.
- Make rendering, data, security, and caching decisions explicit.
- Verify version-specific behavior against Next.js 16.5 and React's official documentation.
