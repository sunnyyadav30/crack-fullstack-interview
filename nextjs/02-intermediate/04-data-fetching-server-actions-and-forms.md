# Chapter 04: Data Fetching, Server Actions and Forms

## Learning Objectives

- Choose between server-side and browser-side data fetching.
- Fetch data in Server Components and understand request concurrency.
- Avoid unnecessary request waterfalls.
- Model loading, error, and empty states.
- Explain Server Functions and Server Actions.
- Build forms that work with progressive enhancement.
- Validate and authorize mutations on the server.
- Use React action Hooks for pending state and optimistic UI.
- Design reliable mutations that tolerate retries and duplicate requests.

## 1. Data Fetching: Start With Ownership

Data fetching is not simply a choice between `fetch` and an Effect. First decide:
- Who owns the data?
- Is it public or user-specific?
- Does it need to be fresh for every request?
- Does the browser need to update it interactively?
- Which system is trusted to access it?

In the App Router, a Server Component is often a good place to load data needed for the initial page. It can call an internal service or a database directly without exposing credentials to the browser.

```tsx
// app/products/page.tsx
import { db } from '@/lib/db';

export default async function ProductsPage() {
  const products = await db.product.findMany({
    select: { id: true, name: true },
  });

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

Do not create an HTTP request from a Server Component to your own Route Handler merely to reach a database if direct server-side data access is available. That adds a network hop and can complicate deployment.

## 2. Fetching With the Web Fetch API

When calling an external or internal HTTP service, use the standard `fetch` API:

```tsx
type Post = { id: number; title: string };

async function getPosts(): Promise<Post[]> {
  const response = await fetch('https://jsonplaceholder.typicode.com/posts');

  if (!response.ok) {
    throw new Error(`Could not load posts: ${response.status}`);
  }

  return response.json() as Promise<Post[]>;
}

export default async function PostsPage() {
  const posts = await getPosts();

  return (
    <main>
      <h1>Posts</h1>
      {posts.slice(0, 10).map((post) => (
        <article key={post.id}><h2>{post.title}</h2></article>
      ))}
    </main>
  );
}
```

The example is intentionally small. In production, define response schemas, set appropriate timeouts where supported, handle upstream failures, and avoid trusting remote JSON solely because TypeScript says it has a particular type. TypeScript types are erased at runtime.

Next.js extends server-side `fetch` with framework caching and revalidation behavior. Those defaults have changed across releases and are affected by Cache Components configuration. Do not assume that every server fetch is cached or uncached; choose and document the intended policy using the current Next.js 16.5 documentation.

## 3. Sequential and Parallel Requests

If requests depend on one another, they must be sequential:

```ts
const user = await getUser(userId);
const orders = await getOrdersForUser(user.id);
```

If requests are independent, start them together:

```ts
const [products, categories, promotions] = await Promise.all([
  getProducts(),
  getCategories(),
  getPromotions(),
]);
```

```mermaid
flowchart TD
  A[Page starts] --> B[Start independent requests]
  B --> C[Products]
  B --> D[Categories]
  B --> E[Promotions]
  C --> F[Wait for all results]
  D --> F
  E --> F
  F --> G[Render page]
```

Use `Promise.allSettled` when independent operations should be allowed to fail separately and the page can still render partial results. Use `Promise.all` when failure of any required dependency should fail the whole operation.

Avoid starting expensive work that the route may not need. Concurrency improves latency but can increase load on downstream systems.

## 4. Loading, Error and Streaming States

A route-level `loading.tsx` provides a Suspense fallback for a segment. A local `Suspense` boundary can stream a slower part of the page while the rest is ready:

```tsx
import { Suspense } from 'react';

async function Recommendations() {
  const items = await getRecommendations();
  return <RecommendationList items={items} />;
}

export default async function ProductPage() {
  const product = await getProduct();

  return (
    <main>
      <h1>{product.name}</h1>
      <Suspense fallback={<p>Loading recommendations…</p>}>
        <Recommendations />
      </Suspense>
    </main>
  );
}
```

Use boundaries around meaningful regions. A fallback should communicate what is loading and should not cause large layout shifts. Error boundaries should show a safe message and provide a recovery path when retry is meaningful.

## 5. When to Fetch in the Browser

Client-side fetching is appropriate when data is:
- Driven by browser-only state or interaction.
- Frequently refreshed after the initial render.
- Updated through polling, subscriptions, or a client cache.
- Dependent on an API that must be called from the browser.

Use a data-fetching library when cache coordination, retries, deduplication, invalidation, and synchronization justify it. Handle cancellation and stale responses when a user can change the query while a request is in flight.

Do not add a client Effect for data that could be loaded on the server without a product reason. It can introduce an avoidable loading flash and expose API credentials if the endpoint is not designed for public access.

## 6. Server Functions and Server Actions

A **Server Function** is an asynchronous function that executes on the server and can be invoked through supported React mechanisms. A **Server Action** is a Server Function used in an action/mutation context, such as a form submission or UI action.

A module-level `'use server'` directive marks exported functions in that module as server functions:

```ts
// app/actions.ts
'use server';

export async function createTask(formData: FormData) {
  const title = String(formData.get('title') ?? '').trim();

  if (title.length < 2 || title.length > 120) {
    return { ok: false, message: 'Title must contain 2–120 characters.' };
  }

  const user = await requireUser();
  await db.task.create({
    data: { title, ownerId: user.id },
  });

  return { ok: true, message: 'Task created.' };
}
```

The function can be passed to a form action:

```tsx
// app/tasks/task-form.tsx
import { createTaskAction } from '../actions';

export function TaskForm() {
  return (
    <form action={createTask}>
      <label>
        Task title
        <input name="title" required minLength={2} maxLength={120} />
      </label>
      <button type="submit">Create task</button>
    </form>
  );
}
```

Client-side HTML validation improves usability but does not replace server validation. A caller can submit arbitrary FormData directly.

## 7. Pending and Result State With useActionState

React's `useActionState` can expose the last action result and a pending flag:

```tsx
'use client';

import { useActionState } from 'react';
import { createTaskAction } from '../actions';

type State = { ok: boolean; message: string } | null;

export function TaskForm() {
  const [state, formAction, pending] = useActionState(
    createTaskAction,
    null as State,
  );

  return (
    <form action={formAction}>
      <label>
        Task title
        <input name="title" required minLength={2} maxLength={120} />
      </label>
      <button disabled={pending}>
        {pending ? 'Creating…' : 'Create task'}
      </button>
      {state && <p role="status">{state.message}</p>}
    </form>
  );
}
```

The action signature changes when used with `useActionState`: it receives the previous state before the form data. Adapt the server function accordingly:

```ts
// app/actions.ts
'use server';

type State = { ok: boolean; message: string } | null;

export async function createTaskAction(
  _previousState: State,
  formData: FormData,
): Promise<NonNullable<State>> {
  const title = String(formData.get('title') ?? '').trim();

  if (title.length < 2 || title.length > 120) {
    return { ok: false, message: 'Enter a title between 2 and 120 characters.' };
  }

  const user = await requireUser();
  await db.task.create({ data: { title, ownerId: user.id } });

  return { ok: true, message: 'Task created.' };
}
```

The form should import and use `createTaskAction` in this version of the example. Keep the action's state type serializable and avoid returning internal error details.

## 8. useFormStatus and Optimistic UI

`useFormStatus` from `react-dom` reads the pending status of the nearest parent form. It must be called from a component rendered inside that form:

```tsx
'use client';

import { useFormStatus } from 'react-dom';

export function SubmitButton() {
  const { pending } = useFormStatus();

  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Saving…' : 'Save'}
    </button>
  );
}
```

`useOptimistic` lets the UI temporarily show an expected result while an action is pending. The server response remains authoritative. If the mutation fails, the UI should reconcile to the actual server state and communicate the failure.

```tsx
'use client';

import { useOptimistic, useTransition } from 'react';

type Task = { id: string; title: string };

export function TaskList({
  tasks,
  addTask,
}: {
  tasks: Task[];
  addTask: (title: string) => Promise<void>;
}) {
  const [optimisticTasks, addOptimisticTask] = useOptimistic(
    tasks,
    (current, title: string) => [
      ...current,
      { id: `optimistic-${title}`, title },
    ],
  );
  const [pending, startTransition] = useTransition();

  function submit(title: string) {
    startTransition(async () => {
      addOptimisticTask(title);
      await addTask(title);
    });
  }

  return (
    <div>
      <button disabled={pending} onClick={() => submit('Read chapter')}>
        Add sample task
      </button>
      <ul>{optimisticTasks.map((task) => <li key={task.id}>{task.title}</li>)}</ul>
    </div>
  );
}
```

In a real application, the server mutation must update or revalidate the authoritative data. Optimistic UI is a presentation technique, not a persistence mechanism.

## 9. Validation, Authentication and Authorization

Every mutation must:
1. Parse and validate input on the server.
2. Authenticate the caller.
3. Authorize the specific operation and resource.
4. Enforce domain invariants.
5. Persist changes transactionally where needed.
6. Return a safe result.
7. Revalidate affected UI data or cache entries when appropriate.

Never trust a user ID, tenant ID, role, price, or permission sent by the browser. Derive identity and permissions from the authenticated server context.

For complex forms, use a runtime schema library such as Zod or Valibot. A TypeScript interface alone cannot validate untrusted FormData or JSON at runtime.

## 10. Reliability: Duplicate Requests and External Effects

Users double-click. Browsers retry. Networks time out after a server has completed a mutation. A robust mutation must consider duplicate delivery.

For high-value operations such as payments or order creation:
- Use an idempotency key stored and enforced on the server.
- Enforce uniqueness constraints in the database.
- Use database transactions for related state changes.
- Do not assume a client pending flag prevents duplicate requests.
- Send email, analytics, and other external effects through a reliable outbox or background job when atomicity matters.

Server Actions are not a replacement for a durable job queue. Long-running or retryable workflows often belong in a dedicated worker system.

## 11. Server Actions vs Route Handlers

| Requirement | Prefer |
|---|---|
| Mutation initiated by a React form in the application | Server Action |
| Public or stable HTTP API contract | Route Handler |
| Webhook from an external provider | Route Handler |
| Endpoint consumed by mobile or third-party clients | Route Handler |
| Server-side page data | Direct server data access where appropriate |
| Long-running background processing | Queue/worker system |

Both Server Actions and Route Handlers are server entry points. Both require validation, authentication, authorization, and careful error handling.

## 12. Trade-offs and Common Mistakes

**Benefits:** server-side data access protects credentials, Server Actions simplify form mutations, and Suspense supports streaming UI.

**Costs:** server actions add framework-specific semantics; caching and invalidation must be deliberate; client-side optimistic state can diverge from server truth.

Common mistakes:
- Fetching independent data sequentially.
- Treating TypeScript types as runtime validation.
- Trusting client-side validation or hidden controls.
- Returning database records or internal error messages to the client.
- Assuming Server Actions are automatically authorized.
- Using optimistic UI without failure reconciliation.
- Using Server Actions as a general background-job system.
- Forgetting to invalidate or refresh affected data after a mutation.

## 13. Interview Questions and Answers

### 1. Where should initial page data be fetched?
Usually in a Server Component when the data can be accessed securely on the server. This avoids an unnecessary browser round trip and keeps credentials out of the client. Browser fetching is appropriate when the data is inherently interactive or continuously refreshed.

### 2. How do you prevent request waterfalls?
Identify independent requests and start them concurrently with `Promise.all` or another suitable coordination strategy. Use Suspense to stream slower independent regions where partial rendering improves user experience.

### 3. What is a Server Function?
An asynchronous function that executes on the server and can be invoked through React's supported server-function mechanisms. Its invocation is a network boundary, so inputs must be treated as untrusted.

### 4. What is a Server Action?
A Server Function used in an action context, commonly for a form submission or UI mutation. It integrates with React form/action APIs and can support progressive enhancement.

### 5. Are Server Actions automatically secure?
No. Authenticate, authorize, validate, and enforce business rules inside the server operation. A caller can invoke a server action without using the intended UI.

### 6. What does useActionState provide?
It connects an action to state representing its result and exposes whether the action is pending. The action receives previous state and the submitted payload.

### 7. What does useFormStatus do?
It exposes status information for the nearest parent form, including whether submission is pending. It must be called from a component rendered inside that form.

### 8. What is optimistic UI?
A temporary UI update that assumes a mutation will succeed, improving perceived responsiveness. The server remains authoritative; failures must be reconciled and communicated.

### 9. Why is server validation required if the form has required fields?
Browser validation can be bypassed by direct HTTP/action invocation or modified clients. The server must validate every input and enforce domain invariants.

### 10. When should you use a Route Handler instead of a Server Action?
Use Route Handlers for explicit HTTP endpoints, webhooks, and APIs consumed outside the React application. Use Server Actions for mutations initiated by application UI when their semantics fit.

### 11. How should a payment mutation handle retries?
Use provider signature verification where applicable, idempotency keys, durable transaction records, database uniqueness constraints, and reliable asynchronous processing. Do not rely on a disabled submit button to prevent duplicate charges.

### 12. What is the difference between request memoization and persistent caching?
Request memoization deduplicates equivalent work within a defined render/request scope. Persistent caching stores results across requests according to a cache policy. They have different lifetimes and invalidation requirements.

## 14. Practical Exercises

1. Fetch a product list in a Server Component and validate the external response at runtime.
2. Start three independent data requests concurrently and compare latency with a sequential implementation.
3. Add a Suspense boundary around a deliberately slow recommendations component.
4. Create a Server Action for a task form with server-side schema validation and authenticated ownership.
5. Use `useActionState` and `useFormStatus` to display pending and validation states.
6. Add optimistic UI and simulate a failed mutation to verify reconciliation.
7. Design an idempotent order-creation operation and document its database constraints.

## Key Takeaways

- Choose data-fetching location based on data ownership, trust, and interaction needs.
- Server Components are a strong default for initial server-owned data.
- Parallelize independent requests and stream slow regions where useful.
- Server Actions are server entry points, not automatic security boundaries.
- Validate and authorize every mutation on the server.
- React action Hooks improve pending and optimistic UX but do not provide persistence.
- Reliable high-value mutations require idempotency, transactions, and durable side-effect handling.

## Further Reading

- [Next.js Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Next.js Updating Data](https://nextjs.org/docs/app/getting-started/updating-data)
- [Next.js Forms](https://nextjs.org/docs/app/guides/forms)
- [React useActionState](https://react.dev/reference/react/useActionState)
- [React useOptimistic](https://react.dev/reference/react/useOptimistic)
- [React DOM useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)
