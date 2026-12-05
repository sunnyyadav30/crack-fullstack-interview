# Chapter 03: React Server Components and Client Components

## Learning Objectives

- Explain the Server Component and Client Component models in the App Router.
- Understand the role of the `'use client'` directive and module dependency graph.
- Choose the correct location for data access, state, effects, and event handlers.
- Explain how props and rendered UI cross the server/client boundary.
- Understand the purpose of the React Server Component (RSC) payload.
- Prevent secrets and server-only dependencies from entering client bundles.
- Compose server-rendered UI with interactive client islands.
- Diagnose common hydration and serialization problems.

## 1. Why Two Component Environments?

Modern applications need both server capabilities and browser interactivity. A browser component may need state, event handlers, focus management, or access to browser APIs. A server-rendered component can access protected data sources, avoid shipping its implementation to the browser, and produce UI without requiring that code to execute in the client.

React Server Components provide a component model that can execute in a server environment. The Next.js App Router uses this model and treats components as Server Components by default unless a client boundary is introduced.

This is not simply "server HTML versus browser HTML." Server Components and Client Components are component types with different capabilities and module-graph behavior.

## 2. Server Components

A Server Component is rendered in the server environment. In the App Router, a component without a client boundary is a Server Component.

Typical uses:
- Read data from a database or internal service.
- Access server-only credentials.
- Render mostly static or data-driven UI.
- Keep implementation code out of the browser JavaScript bundle.
- Compose route content using asynchronous data access.

Example:

```tsx
// app/products/page.tsx
import { db } from '@/lib/db';

export default async function ProductsPage() {
  const products = await db.product.findMany({
    select: { id: true, name: true, price: true },
  });

  return (
    <main>
      <h1>Products</h1>
      <ul>
        {products.map((product) => (
          <li key={product.id}>
            {product.name}: {product.price}
          </li>
        ))}
      </ul>
    </main>
  );
}
```

The database access executes on the server. The browser receives the rendered result and the RSC representation needed to compose the UI. The database client and its credentials should not be imported into client-side modules.

Server Components cannot use client-only Hooks such as `useState` or `useEffect`, and they cannot attach browser event handlers.

## 3. Client Components

A Client Component is defined by a module marked with `'use client'`. It can use state, event handlers, Effects, and browser APIs.

```tsx
// app/components/favorite-button.tsx
'use client';

import { useState } from 'react';

export function FavoriteButton() {
  const [favorite, setFavorite] = useState(false);

  return (
    <button
      type="button"
      aria-pressed={favorite}
      onClick={() => setFavorite((value) => !value)}
    >
      {favorite ? 'Saved' : 'Save'}
    </button>
  );
}
```

The directive must appear before imports and statements in the module. It marks a client entry point. Modules imported into that client module become part of the client dependency graph, subject to the bundler's rules.

**Important:** A Client Component can still be pre-rendered to HTML on the server during an initial page load. The boundary determines where its code can execute and what capabilities it may use; it does not mean "this component only ever renders in the browser."

## 4. The Module Graph and Boundary

```mermaid
flowchart TD
  P[Server page] --> D[Server data module]
  P --> C[Client boundary]
  C --> H[Client hook module]
  C --> U[Interactive widget]
  D --> DB[(Database)]
  H --> B[Browser bundle]
  U --> B
```

A client boundary is not a visual wrapper. It changes the environment and dependency graph for the marked module and its imports. Avoid importing a large application-wide barrel from a Client Component if it pulls unrelated modules into the client graph.

Use `server-only` in modules that must never be imported into a client module:

```ts
// lib/private-data.ts
import 'server-only';

export async function getPrivateReport() {
  // Read credentials and protected data here.
}
```

This helps catch accidental imports at build time. It is a guardrail, not a substitute for sound security design.

## 5. Passing Data Across the Boundary

Server-to-client props must be supported by the React serialization mechanism. Plain JSON-like values such as strings, numbers, booleans, arrays, and plain objects are common safe choices. React supports additional specific values and mechanisms; check the current React and Next.js documentation rather than assuming every JavaScript value is transferable.

Example:

```tsx
// Server Component
import { QuantityPicker } from './quantity-picker';

export default async function ProductPage() {
  const product = await getProduct();

  return (
    <main>
      <h1>{product.name}</h1>
      <QuantityPicker initialQuantity={1} />
    </main>
  );
}
```

```tsx
// quantity-picker.tsx
'use client';

import { useState } from 'react';

export function QuantityPicker({
  initialQuantity,
}: {
  initialQuantity: number;
}) {
  const [quantity, setQuantity] = useState(initialQuantity);

  return (
    <div>
      <button onClick={() => setQuantity((n) => Math.max(1, n - 1))}>−</button>
      <output aria-live="polite">{quantity}</output>
      <button onClick={() => setQuantity((n) => n + 1)}>+</button>
    </div>
  );
}
```

Do not pass database connections, class instances with unsupported serialization, secrets, or arbitrary server objects to a Client Component.

## 6. Composition: Keep the Client Boundary Small

A common mistake is to put `'use client'` at the top of a large page just because one small control needs interaction. Instead, keep data loading and noninteractive layout on the server and isolate the interactive region.

A Server Component can also pass already-rendered UI as `children` or another slot to a Client Component:

```tsx
// Server Component
import { DialogShell } from './dialog-shell';
import { AccountSummary } from './account-summary';

export default async function AccountPage() {
  return (
    <DialogShell>
      <AccountSummary />
    </DialogShell>
  );
}
```

```tsx
// dialog-shell.tsx
'use client';

import { useState, type ReactNode } from 'react';

export function DialogShell({ children }: { children: ReactNode }) {
  const [open, setOpen] = useState(false);

  return (
    <>
      <button onClick={() => setOpen(true)}>Open account details</button>
      {open && (
        <div role="dialog" aria-modal="true">
          {children}
          <button onClick={() => setOpen(false)}>Close</button>
        </div>
      )}
    </>
  );
}
```

The client wrapper controls interaction, while the child UI can remain server-rendered. In a production dialog, also implement focus management, Escape handling, and accessible labeling.

## 7. Context and Third-Party Components

React Context is a client-side mechanism. If a provider uses state or context APIs, mark the provider module as a Client Component and render it as low in the tree as practical.

Third-party UI libraries may assume browser APIs or use Hooks. If such a library is not compatible with Server Components, wrap it in a small Client Component rather than converting an entire route to client code.

## 8. Initial Render, Hydration and RSC Payload

On an initial request, Next.js can produce HTML for the route so the browser can display content before all client JavaScript has loaded. The RSC payload represents the Server Component result and references to Client Components. The browser uses the response and client JavaScript to reconcile the UI and hydrate interactive Client Components.

```mermaid
sequenceDiagram
  participant B as Browser
  participant N as Next.js server
  participant S as Server Components
  participant C as Client bundle

  B->>N: Request route
  N->>S: Render component tree and read data
  S-->>N: Server-rendered result and RSC representation
  N-->>B: HTML plus RSC-related response
  B->>B: Display initial HTML
  B->>C: Load required client modules
  C-->>B: Hydrate interactive boundaries
  B->>B: Handle user interaction
```

This is a conceptual overview. Streaming, prefetching, navigation, and caching can change the exact sequence. Hydration requires the initial client render to match the server-rendered HTML. Nondeterministic values such as random numbers, locale-dependent formatting, or browser-only state can cause mismatches.

## 9. Security Boundaries

- Keep credentials and privileged data access in server-only modules.
- Authenticate and authorize each protected action or data access; hiding a button is not authorization.
- Return only the fields the client needs. Avoid serializing internal records wholesale.
- Validate all data received from the browser.
- Do not assume Server Components make all rendered content private. Anything included in HTML or an RSC response can be observed by the user receiving it.
- Avoid logging secrets or personal data in server diagnostics.

## 10. Trade-offs and Best Practices

**Server Components**
- Benefits: server-side data access, smaller client JavaScript for noninteractive UI, and clear separation for protected logic.
- Costs: server rendering and serialization constraints; not suitable for browser-only interaction.

**Client Components**
- Benefits: state, event handlers, Effects, and browser APIs.
- Costs: client JavaScript, hydration work, and larger client dependency graphs.

**Best practices**
1. Default to Server Components in the App Router.
2. Add client boundaries only where interaction requires them.
3. Keep the boundary near the interactive component.
4. Use `server-only` for sensitive modules.
5. Pass small, intentional props across the boundary.
6. Keep authorization in server-side operations and data-access layers.
7. Test hydration in production builds and inspect browser console warnings.
8. Profile client bundle size instead of guessing which components are expensive.

## 11. Common Mistakes

| Mistake | Why it is wrong | Better approach |
|---|---|---|
| Calling `useState` in a Server Component | Server Components do not support client Hooks | Isolate state in a Client Component |
| Adding `'use client'` everywhere | Expands the client dependency graph | Use the smallest interactive boundary |
| Assuming Client Components only render in browser | Initial HTML can be server-prerendered | Keep render output deterministic |
| Importing a database module into client code | Can expose implementation or cause build errors | Keep data access server-only |
| Passing arbitrary objects to client props | Serialization may fail or leak excess data | Pass supported, minimal values |
| Treating server-rendered output as secret | Response content is visible to the recipient | Never render data the user is not allowed to see |
| Using Effects for initial server data | Causes avoidable client fetching and loading states | Fetch on the server when appropriate |

## 12. Interview Questions and Answers

### 1. What is a React Server Component?
A component that renders in a server environment and is not shipped as an ordinary client component implementation. It can access server-side resources and compose UI. In the Next.js App Router, components are Server Components by default.

### 2. What does `'use client'` do?
It marks a module as a Client Component entry point. The module and its client-side dependencies can use state, Effects, event handlers, and browser APIs. It defines a module-graph boundary, not merely a label on one JSX element.

### 3. Are Client Components rendered on the server?
They can be pre-rendered to HTML on an initial request and later hydrated in the browser. The client boundary is about the code's capabilities and dependency graph, not a guarantee that its first render happens only in the browser.

### 4. Can a Server Component use `useState`?
No. State and browser interaction require a Client Component. A server page can render a Client Component and pass it initial serializable data.

### 5. Can a Client Component import a Server Component?
It cannot import and execute a Server Component as a server module. Instead, a Server Component can compose the Client Component and pass server-rendered UI through a slot such as `children`.

### 6. What is the RSC payload?
It is the serialized representation used to communicate Server Component results and references to Client Components. It allows the client to reconcile server-rendered UI without sending the implementation of Server Components as browser JavaScript.

### 7. Why keep client boundaries small?
A client boundary pulls its dependency graph into the client build, increasing JavaScript download, parse, and execution costs. Narrow boundaries also make browser/server responsibilities easier to reason about.

### 8. How do you protect a database module?
Keep it in a server-only module, use the `server-only` marker where appropriate, and never import it from a Client Component. Still enforce authorization and validate inputs at the server entry point.

### 9. What causes hydration mismatch?
The HTML generated on the server differs from the initial render in the browser. Common causes include random values, current timestamps, locale/time-zone differences, invalid HTML nesting, or rendering based on browser-only state before hydration.

### 10. Does using Server Components automatically secure an application?
No. Server execution can protect credentials and data access from the browser bundle, but authorization must still be checked for every operation and rendered data must be appropriate for the current user.

### 11. Should every provider be placed in the root layout?
Not necessarily. Place providers as deep as practical so unrelated routes do not inherit unnecessary client boundaries or context dependencies. A provider may wrap a broad subtree when the state is genuinely global.

### 12. How would you decide whether a component is server or client?
Ask whether it needs browser interaction, local state, Effects, or browser APIs. If not, keep it server-side by default. If interaction is needed, isolate the interactive part and pass it the minimum data required.

## 13. Practical Exercises

1. Build a product listing as a Server Component and fetch product data on the server.
2. Add a Client Component for quantity selection; pass only the product identifier and initial quantity.
3. Create a client dialog that receives server-rendered content through `children`.
4. Mark a database helper with `server-only` and verify that importing it from a Client Component fails.
5. Inspect the browser bundle and compare it before and after moving a large noninteractive component back to the server.
6. Create a deliberate hydration mismatch in a throwaway component, inspect the warning, and fix the nondeterministic render.

## Key Takeaways

- App Router components are Server Components by default.
- `'use client'` defines a client module boundary and enables browser interactivity.
- Client Components can still be pre-rendered to HTML on an initial request.
- Server Components are suitable for server data access and noninteractive UI.
- Keep client boundaries narrow and props intentional.
- The RSC payload connects server-rendered output with client component references.
- Server rendering does not replace authorization or data minimization.

## Further Reading

- [Next.js Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [React Server Components](https://react.dev/reference/rsc/server-components)
- [React 'use client' Directive](https://react.dev/reference/rsc/use-client)
- [React Server APIs](https://react.dev/reference/rsc/server-apis)
- [Next.js server-only and client-only modules](https://nextjs.org/docs/app/getting-started/server-and-client-components)
