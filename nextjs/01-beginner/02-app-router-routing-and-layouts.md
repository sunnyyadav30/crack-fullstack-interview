# Chapter 02: App Router, Routing and Layouts

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain how folders and special files define App Router routes.
- Build static, dynamic, catch-all, and grouped routes.
- Distinguish pages, layouts, templates, and route handlers.
- Navigate with `Link` and the App Router navigation hooks.
- Read route parameters and query-string values.
- Add loading, error, and not-found UI.
- Explain parallel and intercepting routes and when they are useful.
- Design route trees that remain understandable as an application grows.

## 1. The App Router Mental Model

The App Router is Next.js's file-system router, implemented under the `app/` directory (or `src/app/` when the source-directory option is used). A route is not created by every folder alone. Special files define the UI and behavior for a segment.

For example:

```text
app/
├── layout.tsx
├── page.tsx
├── about/
│   └── page.tsx
└── products/
    ├── page.tsx
    └── [id]/
        └── page.tsx
```

This creates the routes `/`, `/about`, `/products`, and `/products/:id`.

```mermaid
flowchart TD
  A[app/] --> B[page.tsx → /]
  A --> C[about/]
  C --> D[page.tsx → /about]
  A --> E[products/]
  E --> F[page.tsx → /products]
  E --> G["[id]/"]
  G --> H[page.tsx → /products/:id]
```

The folder hierarchy describes URL segments and component composition. Files such as `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, and `route.ts` provide special behavior.

## 2. Pages, Layouts and Templates

### 2.1 Pages

A `page.tsx` file makes a route segment publicly navigable and exports the UI for that route.

```tsx
// app/about/page.tsx
export default function AboutPage() {
  return <main><h1>About us</h1></main>;
}
```

A page can be a Server Component by default. It can be asynchronous when it needs server-side data.

### 2.2 Layouts

A layout wraps a segment and its descendants. Layouts preserve state and remain interactive across navigations where the layout is shared.

```tsx
// app/products/layout.tsx
import type { ReactNode } from 'react';

export default function ProductsLayout({
  children,
}: Readonly<{ children: ReactNode }>) {
  return (
    <section>
      <nav aria-label="Product navigation">
        <a href="/products">All products</a>
      </nav>
      {children}
    </section>
  );
}
```

The root layout is required. It must define the document's `html` and `body` elements. Nested layouts should generally provide only the shared shell for their route subtree.

### 2.3 Templates

A `template.tsx` is similar to a layout, but a new instance is created for the relevant navigation rather than preserving the same instance in the way a layout does. This means state and effects in a template are recreated. Use a template when a subtree needs remount behavior, not as a default replacement for layouts.

### 2.4 Route composition

```mermaid
flowchart TD
  R[Root layout] --> P[Products layout]
  P --> L[Products page]
  P --> D[Product detail page]
```

A child page or layout is rendered through the parent's `children` slot. This composition makes shared navigation, sidebars, and section-level shells natural.

## 3. Dynamic Segments and Route Parameters

### 3.1 Dynamic segments

Square brackets define a dynamic segment:

```text
app/products/[id]/page.tsx
```

In current App Router conventions, route `params` are asynchronous and should be awaited:

```tsx
// app/products/[id]/page.tsx
type ProductPageProps = {
  params: Promise<{ id: string }>;
};

export default async function ProductPage({ params }: ProductPageProps) {
  const { id } = await params;

  return <main><h1>Product: {id}</h1></main>;
}
```

Treat route parameters as untrusted input. Validate their format before using them in database queries or domain operations.

### 3.2 Catch-all segments

- `[...slug]` captures one or more path segments as an array.
- `[[...slug]]` is an optional catch-all and can also match the parent route.

For example, `app/docs/[...slug]/page.tsx` can receive `{ slug: ['guides', 'routing'] }` for `/docs/guides/routing`.

Use catch-all routes for content hierarchies such as documentation paths. Avoid using them to hide an unclear route design.

### 3.3 Search parameters

Query-string values are distinct from path parameters. A Server Component page receives `searchParams` as a promise in current conventions:

```tsx
type SearchPageProps = {
  searchParams: Promise<{ q?: string; page?: string }>;
};

export default async function SearchPage({ searchParams }: SearchPageProps) {
  const query = await searchParams;
  const term = query.q?.trim() ?? '';
  const page = Math.max(1, Number(query.page ?? '1') || 1);

  return <h1>Search for {term || 'all items'} — page {page}</h1>;
}
```

Validate and normalize query values. Query strings are user-controlled and can be missing, repeated, malformed, or unexpectedly large.

## 4. Route Groups and Private Folders

### 4.1 Route groups

A folder in parentheses organizes routes without adding a URL segment:

```text
app/
├── (marketing)/
│   ├── page.tsx
│   └── pricing/page.tsx
└── (app)/
    ├── dashboard/page.tsx
    └── settings/page.tsx
```

The route group names do not appear in the URL. They can help separate layouts and ownership boundaries. Ensure that two groups do not accidentally define conflicting URLs.

### 4.2 Private folders

A folder prefixed with an underscore is excluded from routing:

```text
app/
├── _components/
│   └── header.tsx
└── page.tsx
```

Use private folders to keep route-adjacent implementation files out of the route namespace. This is a convention, not a security boundary.

## 5. Navigation

### 5.1 Link

Use `next/link` for navigation between application routes:

```tsx
import Link from 'next/link';

export function ProductLink({ id }: { id: string }) {
  return <Link href={`/products/${encodeURIComponent(id)}`}>View product</Link>;
}
```

The framework can prefetch eligible route data and support client-side navigation. Prefetching behavior depends on route type, viewport visibility, production/development mode, and configuration. Do not assume every link always downloads the complete destination immediately.

Use a normal anchor for external destinations or when native browser navigation is intended.

### 5.2 Programmatic navigation

The App Router's `useRouter` comes from `next/navigation`, and it must be used in a Client Component:

```tsx
'use client';

import { useRouter } from 'next/navigation';

export function OpenDashboardButton() {
  const router = useRouter();

  return (
    <button onClick={() => router.push('/dashboard')}>
      Open dashboard
    </button>
  );
}
```

Common methods include `push`, `replace`, `refresh`, `back`, `forward`, and `prefetch`. Do not pass untrusted arbitrary URLs to navigation methods. Validate destinations to avoid open-redirect and script-scheme problems.

### 5.3 Reading the current route

Client Components can use:

- `usePathname()` for the current pathname.
- `useSearchParams()` for query-string values.
- `useParams()` for dynamic route parameters.

These hooks are client-side APIs. If a page needs query values on the server, use the page's `searchParams` prop instead. Some uses of `useSearchParams` can require a Suspense boundary for statically rendered routes; follow the current versioned documentation.

## 6. Loading, Errors and Not Found

### 6.1 Loading UI

A `loading.tsx` file provides a route-segment loading state and is integrated with React Suspense:

```tsx
// app/products/loading.tsx
export default function LoadingProducts() {
  return <p role="status">Loading products…</p>;
}
```

Keep loading states meaningful and close to the content that can be delayed.

### 6.2 Error boundaries

An `error.tsx` file defines a segment-level error UI. It is a Client Component because it participates in the React error-boundary and recovery model.

```tsx
// app/products/error.tsx
'use client';

export default function ProductsError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <section role="alert">
      <h2>Products could not be loaded</h2>
      <button onClick={() => reset()}>Try again</button>
    </section>
  );
}
```

Do not display raw stack traces or sensitive server error details to users. Log diagnostic context on the server with an appropriate correlation identifier.

### 6.3 Not-found UI

Use `notFound()` from `next/navigation` when a requested resource does not exist or should not be disclosed:

```tsx
import { notFound } from 'next/navigation';

export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const product = await findProduct(id);

  if (!product) notFound();

  return <h1>{product.name}</h1>;
}
```

A route-level `not-found.tsx` provides the corresponding UI. Avoid returning a successful-looking page with empty content for a genuinely missing resource.

## 7. Parallel Routes and Intercepting Routes

### 7.1 Parallel Routes

Parallel Routes use named slots, conventionally folders beginning with `@`, to render multiple route areas within a shared layout. A dashboard might render a notifications panel and an analytics panel independently.

```text
app/dashboard/
├── layout.tsx
├── page.tsx
├── @analytics/
│   └── page.tsx
└── @notifications/
    └── page.tsx
```

The layout receives slot props in addition to `children`. Parallel slots are useful when parts of a page have independent navigation or loading behavior. They introduce complexity around active states and hard refreshes, so add them only when the UI genuinely needs parallel route state.

### 7.2 Intercepting Routes

Intercepting Routes allow a navigation to display another route within the current layout context. A common use case is a modal preview that has a shareable URL: client navigation opens the modal over a list, while a direct visit to the URL can render the full page.

The route conventions use parenthesized markers such as `(.)`, `(..)`, `(...)`, and `(..)(..)` to describe the interception level. Because these conventions are easy to misread, copy the exact folder structure from the versioned documentation and test both client navigation and direct URL loading.

## 8. Route Design for a Real Application

For a commerce application:

```text
app/
├── (store)/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── products/
│   │   ├── page.tsx
│   │   └── [slug]/page.tsx
│   └── cart/page.tsx
├── (account)/
│   ├── layout.tsx
│   ├── login/page.tsx
│   └── orders/page.tsx
└── api/
    └── webhooks/route.ts
```

The route tree should make URLs, shared shells, ownership, and failure boundaries easy to understand. Keep business rules and database access outside page components where that improves reuse and testability.

## 9. Trade-offs and Best Practices

**Advantages**
- URL structure and route organization stay close together.
- Layouts enable shared UI and persistent state.
- Loading, error, and not-found conventions make route states explicit.
- Nested route composition supports large applications.

**Trade-offs**
- Deeply nested layouts can make data and UI ownership difficult to follow.
- Parallel and intercepting routes add powerful behavior but increase route-state complexity.
- Client navigation and direct requests can expose different bugs if only one path is tested.

**Best practices**
1. Design URLs around user-facing resources and tasks.
2. Keep route entry points thin; delegate domain logic to focused modules.
3. Validate path and query parameters at the boundary.
4. Use `Link` for ordinary internal navigation.
5. Provide loading, error, and not-found states for meaningful route boundaries.
6. Test direct deep links, refreshes, browser back/forward, and client navigation.
7. Do not treat hidden folders or UI-level route guards as authorization.

## 10. Common Mistakes

| Mistake | Why it fails | Better approach |
|---|---|---|
| Assuming every folder is a route | App Router relies on special files | Add `page.tsx` or the appropriate special file |
| Using Pages Router hooks in App Router | The APIs and router models differ | Import navigation hooks from `next/navigation` |
| Forgetting async params | Current conventions expose params as a Promise | Await `params` and `searchParams` |
| Using `useRouter` in a Server Component | It is a client hook | Move the interaction into a Client Component |
| Treating route groups as URL segments | Parenthesized groups are organizational | Verify the actual URL path |
| Relying on Proxy for authorization | Other server entry points can be invoked directly | Authorize in the data/action/API layer |
| Testing only client navigation | Direct requests and refreshes may behave differently | Test both navigation modes |

## 11. Interview Questions and Answers

### 1. How does App Router file-system routing work?
Folders represent route segments, while special files define behavior. A `page.tsx` exposes the segment as a page; `layout.tsx` wraps descendants; `route.ts` defines an HTTP handler. This convention keeps URL hierarchy and UI composition aligned.

### 2. What is the difference between a page and a layout?
A page is the route-specific UI for a URL. A layout wraps child pages and nested layouts and can preserve state across navigation within its segment. A root layout is required and defines the document structure.

### 3. Layout vs template?
Both wrap descendants, but layouts preserve their mounted state across relevant navigations. Templates create a new instance and reset state/effects when the segment is navigated. Use templates when remount semantics are needed.

### 4. What is a dynamic route?
A route segment named with square brackets, such as `[id]`, captures a path value. It is commonly used for resource details such as `/products/42`. Validate the captured value before using it.

### 5. What is the difference between a dynamic segment and a catch-all segment?
A dynamic segment captures one path segment. A catch-all segment captures multiple segments into an array. An optional catch-all can also match the parent route without a value.

### 6. What is a route group?
A parenthesized folder that organizes routes and can provide a layout without adding a segment to the URL. It helps organize sections such as marketing and authenticated application routes.

### 7. Why use `Link` instead of a plain anchor?
`Link` integrates with Next.js client navigation and route prefetching. A normal anchor performs browser navigation. Use anchors for external links or when a full document navigation is intended.

### 8. How do you read query parameters?
A Server Component page receives a `searchParams` prop; current App Router conventions expose it asynchronously. Client Components can use `useSearchParams`. Validate values because query strings are untrusted input.

### 9. Why is `error.tsx` a Client Component?
It participates in React error-boundary behavior and exposes a reset callback for recovery. It should show a safe user-facing message and avoid leaking server diagnostics.

### 10. What are Parallel Routes?
They are named route slots rendered by a shared layout. They are useful for dashboards or interfaces where independent regions need their own route state, loading UI, or navigation behavior.

### 11. What are Intercepting Routes used for?
They allow a route to be rendered within the current layout context during client navigation, often for modal patterns. The URL remains shareable, and a direct visit can render the full route.

### 12. How should protected routes be secured?
Use navigation-level checks for user experience, but enforce authentication and authorization at every protected server entry point and data-access boundary. A user can call an action or endpoint without following the intended UI path.

## 12. Practical Exercises

1. **Route catalogue:** Create `/products`, `/products/[slug]`, and `/categories/[...path]`. Validate parameters and handle unknown products.
2. **Shared layouts:** Add a store layout and an account layout using route groups. Confirm that route-group names do not appear in URLs.
3. **Search:** Build a search page using `searchParams`; support a query and page number, and normalize invalid values.
4. **Navigation:** Add links and a client-side button using `useRouter`. Test browser back and forward.
5. **Failure states:** Add `loading.tsx`, `error.tsx`, and `not-found.tsx`. Simulate each state intentionally.
6. **Modal route:** Implement an intercepting modal route and verify client navigation, refresh, and direct URL access.

## Key Takeaways

- App Router routes are defined by folders plus special files.
- Pages provide route content; layouts provide persistent shared UI.
- Dynamic parameters and query strings are untrusted input and must be validated.
- Use `Link` for normal internal navigation and client hooks only in Client Components.
- Loading, error, and not-found states are first-class parts of route design.
- Parallel and intercepting routes solve specialized composition problems and should be used deliberately.
- Authorization belongs on the server, not only in route navigation or UI.

## Further Reading

- [App Router](https://nextjs.org/docs/app)
- [Project Structure](https://nextjs.org/docs/app/getting-started/project-structure)
- [Dynamic Route Segments](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)
- [Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [Link Component](https://nextjs.org/docs/app/api-reference/components/link)
- [useRouter](https://nextjs.org/docs/app/api-reference/functions/use-router)
- [Loading UI and Streaming](https://nextjs.org/docs/app/getting-started/fetching-data)
