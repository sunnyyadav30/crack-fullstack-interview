# Chapter 08 — SEO, Performance and Optimization

## Learning objectives
Metadata, crawlers, optimized images/fonts/scripts, client bundle reduction, Core Web Vitals, and measurement.

## Beginner
- Metadata API and static metadata
- generateMetadata for data-dependent metadata
- Open Graph, Twitter metadata, canonical URLs
- sitemap.ts, robots.ts, structured data

## Intermediate
- next/image, responsive images, remote image configuration
- next/font and local fonts
- next/script and third-party script strategies
- CSS Modules, global CSS, Tailwind integration
- Image dimensions, alt text, and layout stability

## Advanced
- Server-first UI and small client boundaries
- Code splitting, dynamic imports, lazy loading
- React memo, useMemo, useCallback and profiling
- React Compiler concepts and version-aware guidance
- LCP, INP, CLS and Lighthouse

## Expert
- Critical rendering path and field vs lab measurement
- Bundle analysis, hydration cost, long tasks, server latency
- Prefetching and navigation performance
- Performance budgets, monitoring, and iterative optimization

## Practical example
~~~ts
import type { Metadata } from 'next';
export const metadata: Metadata = {
  title: 'Products | Example',
  description: 'Explore the product catalog.',
};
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
Metadata, crawlers, optimized images/fonts/scripts, client bundle reduction, Core Web Vitals, and measurement. Apply these concepts to a production application by documenting the request path, data ownership, error handling, security boundary, and performance implications before implementation.

## Practical exercise
Build a product page with dynamic metadata, Open Graph tags, sitemap entry, optimized hero image, local font, and deferred reviews widget. Compare Core Web Vitals before and after.

## Interview Questions and Answers
1. What is the Metadata API? — Next.js conventions for static or generated page metadata.
2. When use generateMetadata? — When metadata depends on route parameters or fetched data.
3. What is next/image for? — Responsive image delivery and optimization.
4. Why use next/font? — To optimize font loading and reduce external font dependencies.
5. What does code splitting achieve? — Loads feature/route code in smaller chunks.
6. What is LCP? — Time until the largest visible content element renders.
7. What is INP? — A field metric for interaction responsiveness.
8. What is CLS? — A measure of unexpected layout movement.
9. Do Server Components eliminate all client JavaScript? — No, Client Components and framework runtime code still need it.
10. How should optimization begin? — Measure the bottleneck, change one area, and re-measure.

## Key takeaways
- Understand the underlying React and web platform concepts, not only framework syntax.
- Make rendering, data, security, and caching decisions explicit.
- Verify version-specific behavior against Next.js 16.5 and React's official documentation.
