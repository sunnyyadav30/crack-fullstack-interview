# Chapter 03 — React Server Components and Client Components

## Learning objectives
React Server Components, client boundaries, serialization, RSC payload, React APIs, and secure component composition.

## Beginner
- Server Components and Client Components
- Server Components as the App Router default
- The use client directive
- Client Components can be prerendered to HTML and later hydrated
- When components need state, effects, event handlers, or browser APIs

## Intermediate
- Server-to-client composition and serializable props
- Passing server-rendered UI as slots/children
- React Hooks and Rules of Hooks
- Context providers in Client Components
- Async Server Components and React use API
- Third-party browser-dependent component wrappers

## Advanced
- RSC Payload / Flight data and module graphs
- Server-only and client-only modules
- Data and JSX crossing component boundaries
- Avoiding secrets and privileged dependencies in client bundles
- Hydration and selective interactivity

## Expert
- Choosing the smallest client boundary
- Server-first architecture and component ownership
- Performance, security, and maintainability trade-offs
- Debugging serialization and hydration errors

## Practical example
~~~tsx
// Server Component
import { Counter } from './counter';

export default async function Page() {
  const product = await getProduct();
  return <Counter initialCount={product.likes} />;
}

// counter.tsx
'use client';
import { useState } from 'react';
export function Counter({ initialCount }: { initialCount: number }) {
  const [count, setCount] = useState(initialCount);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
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
React Server Components, client boundaries, serialization, RSC payload, React APIs, and secure component composition. Apply these concepts to a production application by documenting the request path, data ownership, error handling, security boundary, and performance implications before implementation.

## Practical exercise
Build a product page that fetches data in a Server Component and renders a Client Component for quantity selection. Pass server-rendered content into a client dialog and inspect the browser bundle.

## Interview Questions and Answers
1. What is a Server Component? — A React component rendered in the server environment that can access server-side resources.
2. Are App Router components Server Components by default? — Yes, unless a client boundary is introduced.
3. What does use client do? — Marks a module as a client entry point and its dependency graph as client code.
4. Are Client Components rendered on the server? — Their initial HTML can be prerendered, then hydrated.
5. Can a Server Component use useState? — No, state and effects require a Client Component.
6. Can a Client Component import a Server Component? — Not as an executable server component; use composition and pass rendered UI.
7. What is RSC Payload? — A serialized representation connecting server-rendered output and client component references.
8. Why are props constrained? — Values crossing the boundary must be serializable under the RSC protocol, except supported special mechanisms.
9. Where should database access live? — In server-only modules and protected server entry points.
10. How do you reduce client JavaScript? — Keep client boundaries narrow and move noninteractive/data-heavy UI to Server Components.

## Key takeaways
- Understand the underlying React and web platform concepts, not only framework syntax.
- Make rendering, data, security, and caching decisions explicit.
- Verify version-specific behavior against Next.js 16.5 and React's official documentation.
