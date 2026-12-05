# Chapter 04 — Data Fetching, Server Actions and Forms

## Learning objectives
Server/client data fetching, request waterfalls, React Server Functions, Server Actions, form state, validation, and mutations.

## Beginner
- Fetching in async Server Components
- Native fetch and direct server-side database access
- Client-side fetching for browser-dependent or live data
- Loading, error, cancellation, and stale response states

## Intermediate
- Sequential vs parallel fetching and Promise.all
- Request memoization and React cache scope
- Streaming slow sections with Suspense
- Server Functions and Server Actions
- use server directive and form action
- useActionState, useFormStatus, useOptimistic, useTransition

## Advanced
- Schema validation with Zod
- Server-side validation and authorization
- Progressive enhancement
- File uploads and FormData
- Optimistic updates, rollback, and mutation errors
- Idempotency, transactions, and duplicate submissions

## Expert
- Mutation lifecycle and domain invariants
- Safe serializable action results
- Choosing Server Actions vs Route Handlers
- Reliable external side effects and background work

## Practical example
~~~tsx
// app/actions.ts
'use server';

export async function createTodo(formData: FormData) {
  const title = String(formData.get('title') ?? '').trim();
  if (!title) return { ok: false, message: 'Title is required' };
  const user = await requireUser(); // authenticate and authorize
  await insertTodo({ title, userId: user.id });
  return { ok: true };
}

// Component
import { createTodo } from './actions';
export function TodoForm() {
  return <form action={createTodo}>
    <input name='title' required />
    <button type='submit'>Add</button>
  </form>;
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
Server/client data fetching, request waterfalls, React Server Functions, Server Actions, form state, validation, and mutations. Apply these concepts to a production application by documenting the request path, data ownership, error handling, security boundary, and performance implications before implementation.

## Practical exercise
Build a task form using a Server Action, Zod validation, useActionState, useFormStatus, and useOptimistic. Enforce authentication and authorization on the server.

## Interview Questions and Answers
1. Where should initial page data usually be fetched? — In a Server Component when it can be fetched securely on the server.
2. How do you prevent waterfalls? — Run independent requests concurrently and stream slower UI with Suspense.
3. What is a Server Function? — An async function that executes on the server and is callable through supported React mechanisms.
4. What is a Server Action? — A Server Function used in an action/mutation context, often submitted by a form.
5. Are Server Actions automatically secure? — No; authenticate, authorize, validate, and enforce business rules.
6. What does useActionState provide? — Action result/state and pending information.
7. What does useFormStatus do? — Exposes the nearest parent form submission status.
8. What is optimistic UI? — Temporarily showing the expected result while the action is pending.
9. Why validate on the server? — Requests can bypass or modify the client UI.
10. When use a Route Handler instead? — For public HTTP endpoints, webhooks, and non-React consumers.

## Key takeaways
- Understand the underlying React and web platform concepts, not only framework syntax.
- Make rendering, data, security, and caching decisions explicit.
- Verify version-specific behavior against Next.js 16.5 and React's official documentation.
