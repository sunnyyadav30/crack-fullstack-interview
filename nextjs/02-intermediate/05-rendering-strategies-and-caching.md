# Chapter 05: Rendering Strategies and Caching

## Learning Objectives

- Distinguish client rendering, server rendering, prerendering, and streaming.
- Understand why one route can combine multiple rendering behaviors.
- Explain the role of Suspense and loading boundaries.
- Distinguish request memoization from persistent caching.
- Understand the Next.js 16 Cache Components model.
- Use `use cache`, `cacheLife`, and `cacheTag` at a conceptual and practical level.
- Invalidate cached data safely after mutations.
- Prevent cross-user and cross-tenant data leakage.
- Measure freshness and performance rather than relying on assumptions.

## 1. Rendering Is a Product Decision

Rendering strategy answers questions about where UI is produced, when data is read, and how the result reaches the browser. It affects:
- Time to first useful content.
- Search-engine and social crawler visibility.
- Data freshness.
- Server and browser resource usage.
- Cacheability and deployment requirements.
- Interactivity and hydration cost.

There is no universally best rendering mode. A marketing page, live trading dashboard, and private account page have different requirements.

## 2. Common Rendering Approaches

### 2.1 Client-Side Rendering (CSR)

The browser downloads JavaScript and renders the UI on the client. The browser may then request data from an API.

**Strengths:** rich interaction, useful for highly client-driven applications and widgets.

**Costs:** initial UI may depend on JavaScript and API latency; more browser work; API security and caching must be designed separately.

### 2.2 Server-Side Rendering (SSR)

The server renders UI for a request using request-time data. This can provide useful initial HTML and access to server-side resources.

**Strengths:** request-specific content, server access to protected data, earlier content display.

**Costs:** server work and latency on requests; caching personalized output requires care.

### 2.3 Static Prerendering

A route or part of a route can be rendered ahead of time when its output is suitable for reuse. This is useful for content that changes infrequently.

**Strengths:** low-latency delivery and CDN-friendly output.

**Costs:** content can become stale unless regeneration or invalidation is configured.

### 2.4 Incremental regeneration and revalidation

Next.js has supported revalidation approaches that allow cached or prerendered output to be refreshed after a period or after an event. Exact APIs and defaults depend on the selected Next.js version and caching model. In Next.js 16, learn the Cache Components model and use legacy Data Cache / Full Route Cache terminology when reasoning about existing applications.

### 2.5 Streaming

Streaming allows the server to send completed parts of the UI while slower regions are still being prepared. React Suspense boundaries and Next.js loading conventions help define these regions.

```mermaid
flowchart TD
  A[Request route] --> B[Render shell and fast content]
  B --> C[Send initial response]
  B --> D[Resolve slow data region]
  D --> E[Stream completed region]
  C --> F[Browser displays shell]
  E --> G[Browser reveals remaining content]
```

Streaming can improve perceived performance, but it does not make slow data sources faster. Design fallbacks and boundaries so the page remains understandable while parts are pending.

## 3. Suspense and Loading Boundaries

```tsx
import { Suspense } from 'react';

async function RecentOrders() {
  const orders = await getRecentOrders();
  return <OrderList orders={orders} />;
}

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>
      <AccountSummary />
      <Suspense fallback={<p>Loading recent orders…</p>}>
        <RecentOrders />
      </Suspense>
    </main>
  );
}
```

A route-level `loading.tsx` creates a loading boundary for the route segment. A local Suspense boundary gives more control over which section can stream independently.

Avoid a single spinner for the entire page if important content can be rendered independently. Also avoid dozens of tiny boundaries that make the loading experience fragmented.

## 4. Understand the Cache Layers

Caching is not one switch. A typical application may involve:

| Layer | Scope | Typical concern |
|---|---|---|
| React/request memoization | A render/request scope | Avoid duplicate equivalent work |
| Next.js server cache | Framework-defined lifetime | Reuse server data or computation |
| Prerendered route output | Route output lifetime | Reuse rendered UI |
| Client Router Cache | Browser navigation session | Reuse route segments during navigation |
| CDN/reverse proxy | Shared infrastructure | Reuse HTTP responses at the edge |
| Database/application cache | Service-defined | Reduce expensive reads |

These layers have different keys, scopes, and invalidation rules. A response can be fresh at one layer and stale at another.

**Request memoization is not the same as persistent caching.** Memoization deduplicates work within a defined execution scope. Persistent caching reuses a result across requests according to a policy.

## 5. Next.js 16 Cache Components

Next.js 16 provides Cache Components as an explicit model for caching and prerendering. The model uses configuration and directives such as `cacheComponents`, `'use cache'`, `cacheLife`, and `cacheTag`. Check the versioned docs for current availability, constraints, and behavior.

Enable the feature in configuration when the project intends to use it:

```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  cacheComponents: true,
};

export default nextConfig;
```

A cached function can declare its cache policy:

```tsx
import { cacheLife, cacheTag } from 'next/cache';
import { db } from '@/lib/db';

export async function getPublicCatalog() {
  'use cache';

  cacheLife('hours');
  cacheTag('public-catalog');

  return db.product.findMany({
    where: { published: true },
    select: { id: true, name: true, price: true },
  });
}
```

The cache lifetime profile determines freshness and stale behavior. A cache tag groups entries for invalidation. Do not assume a tag itself defines a time-to-live; lifetime and invalidation are separate policy concerns.

### 5.1 Dynamic data and uncached regions

Some data is inherently request-specific, such as the currently authenticated user's account details. Keep this work outside shared cached computations unless the cache key and isolation model explicitly account for identity. A cache bug can become a data disclosure vulnerability.

### 5.2 Invalidation

After a mutation, invalidate or update the relevant cached data using the supported APIs. Next.js provides APIs including `revalidateTag`, `updateTag`, and `revalidatePath`, with distinct semantics and intended use cases. Verify the exact behavior in the versioned docs.

Conceptually:

```ts
'use server';

import { revalidateTag } from 'next/cache';

export async function updateProduct(formData: FormData) {
  const user = await requireAdmin();
  const productId = String(formData.get('id') ?? '');
  const name = String(formData.get('name') ?? '').trim();

  if (!productId || !name) {
    throw new Error('Invalid product input');
  }

  await updateProductRecord({ productId, name, actorId: user.id });
  revalidateTag('public-catalog', 'max');
}
```

The example illustrates the relationship between mutation and invalidation. Production code should return a safe validation result, use schema validation, enforce authorization, and follow the current invalidation API contract.

## 6. Cache Keys, Identity and Multi-Tenancy

A cache key must represent every input that changes the result. If data varies by locale, tenant, role, or user, the cache design must account for those dimensions or avoid shared caching.

Questions to ask:
- Is this data public?
- Does it depend on the authenticated user?
- Does it depend on a tenant or organization?
- Does it vary by locale or feature flag?
- Could a shared cache return one user's data to another?

Never rely on hiding data in the UI after it has already been returned in a shared cached response. Authorization must happen before protected data is exposed.

## 7. Choosing a Rendering and Cache Strategy

| Page/region | Typical strategy |
|---|---|
| Public documentation page | Prerender/cache when content is stable |
| Public product catalogue | Cache with deliberate revalidation |
| Product stock indicator | Short-lived or dynamic data depending on business requirements |
| Private account summary | Request-specific authorized data |
| Interactive chart | Server-provided initial data plus client interaction |
| Live operational dashboard | Client subscription/polling or streaming architecture, with explicit freshness |
| Search results | Dynamic query-dependent rendering with bounded caching where appropriate |

These are starting points, not automatic defaults. Choose based on freshness requirements, cost, traffic, and risk.

## 8. Performance and Freshness Trade-offs

Caching can reduce database load and latency, but it introduces:
- Stale reads.
- Invalidation complexity.
- Cache stampedes and cold starts.
- Memory/storage costs.
- Identity and tenant isolation risks.
- Difficult debugging when multiple cache layers disagree.

A shorter lifetime can improve freshness but increase origin load. A longer lifetime can improve hit rate but make invalidation more important. Measure cache hit rates and end-to-end latency in a production-like environment.

## 9. Common Mistakes

| Mistake | Why it is dangerous | Better approach |
|---|---|---|
| Assuming all fetch calls have one universal default | Behavior depends on version and configuration | Set and document the intended policy |
| Confusing memoization with persistent cache | They have different lifetimes | Identify each cache layer |
| Caching user-specific data globally | Can leak data across users | Avoid shared caching or include safe identity dimensions |
| Using cache tags as authorization | Tags only affect invalidation | Enforce access control before returning data |
| Forgetting invalidation after mutation | UI can show stale values | Define mutation-to-cache invalidation paths |
| Caching everything for performance | Freshness and isolation may break | Cache only measured, reusable work |
| Assuming streaming makes data faster | It changes delivery, not backend execution time | Optimize the slow dependency separately |

## 10. Best Practices

1. Document freshness requirements for every important data set.
2. Separate public, tenant-scoped, and user-specific data.
3. Choose cache lifetimes based on product semantics, not convenience.
4. Keep cache keys complete and stable.
5. Define invalidation alongside each mutation.
6. Test cache behavior across users, tenants, locales, and roles.
7. Measure hit rates, origin load, and user-visible latency.
8. Test cold-cache and warm-cache behavior.
9. Use Suspense boundaries to improve perceived responsiveness, not to conceal unreliable dependencies.
10. Check Next.js 16.5 documentation when migrating from legacy caching conventions.

## 11. Interview Questions and Answers

### 1. What is the difference between CSR and SSR?
CSR relies on browser JavaScript to render the UI, often after fetching data. SSR renders UI on the server for a request and sends a response that can be displayed earlier. They differ in where work occurs, not in whether the page can later be interactive.

### 2. What is static prerendering?
The framework produces route output ahead of a user request when the route can be generated without request-specific information. The output can be delivered efficiently through a CDN, but freshness must be managed.

### 3. What is streaming?
Streaming sends completed portions of a response without waiting for every region to finish. Suspense boundaries allow slower parts of a React tree to be revealed later. It improves perceived latency, not the speed of the underlying dependency.

### 4. What is the difference between memoization and caching?
Memoization deduplicates equivalent work within a defined execution scope. Persistent caching stores a result for reuse across requests or executions. Their lifetimes and invalidation behavior differ.

### 5. What are Cache Components?
A Next.js 16 caching/prerendering model that makes cached computations and lifetimes explicit through features such as `'use cache'`, `cacheLife`, and `cacheTag`. Its behavior should be understood using the versioned documentation.

### 6. What is a cache tag?
A label associated with cached data so related entries can be invalidated together. It is not an authorization mechanism and does not, by itself, specify a cache lifetime.

### 7. What is cache invalidation?
The process of marking or updating cached results when source data changes. It is difficult because several layers can hold different copies and because invalidation must match the data dependencies.

### 8. How can caching cause a security vulnerability?
If a shared cache key does not account for user or tenant identity, one user's response can be served to another. Personalized data must be isolated or excluded from shared caching.

### 9. When should a route be dynamic?
When its output genuinely depends on request-specific data, current identity, or freshness requirements that cannot be met by a suitable cache policy. Dynamic rendering should be intentional because it can increase server work.

### 10. How would you investigate stale UI after a mutation?
Trace the write path and every cache layer that can serve the affected data. Verify tags/paths and invalidation timing, inspect client router state, and add an integration test that reads after writing.

### 11. Does static rendering mean the entire page is noninteractive?
No. A page can contain prerendered server output and interactive Client Components. Rendering strategy and client interactivity are related but distinct dimensions.

### 12. How do you choose a cache lifetime?
Start from the product's freshness requirement and cost of stale data. Measure update frequency, origin load, and latency, then choose a lifetime and invalidation mechanism that satisfy those constraints.

## 12. Practical Exercises

1. Build a public catalogue and document which data can be cached and why.
2. Add a slow recommendations section behind Suspense and observe streaming behavior.
3. Enable Cache Components in a test project and cache a public catalog function.
4. Add a mutation that updates a catalog item and invalidates the corresponding tag.
5. Create a tenant-specific data function and prove that cache behavior cannot cross tenant boundaries.
6. Compare cold-cache and warm-cache latency and record the observed behavior.
7. Write a cache policy table for a dashboard containing public, tenant-scoped, and user-specific data.

## Key Takeaways

- Rendering strategy is a decision about where and when UI is produced.
- A route can combine server-rendered content and client interactivity.
- Streaming reveals completed regions early but does not make slow dependencies faster.
- Request memoization and persistent caching are different.
- Next.js 16 Cache Components make caching intent explicit through directives and APIs.
- Cache keys, lifetimes, and invalidation must be designed together.
- Never let shared caching cross user or tenant security boundaries.
- Measure freshness, latency, and cache behavior.

## Further Reading

- [Next.js Cache Components](https://nextjs.org/docs/app/getting-started/cache-components)
- [Next.js use cache](https://nextjs.org/docs/app/api-reference/directives/use-cache)
- [Next.js cacheLife](https://nextjs.org/docs/app/api-reference/functions/cacheLife)
- [Next.js cacheTag](https://nextjs.org/docs/app/api-reference/functions/cacheTag)
- [Next.js revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag)
- [React Suspense](https://react.dev/reference/react/Suspense)
