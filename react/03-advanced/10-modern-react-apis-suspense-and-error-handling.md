# Chapter 10: Modern React APIs, Suspense and Error Handling

## Learning Objectives
- Handle loading and rendering failures with Suspense and Error Boundaries.
- Use React 19 Actions and form-related Hooks.
- Understand optimistic updates and transitions.
- Distinguish React APIs from React DOM APIs and framework-specific features.

## 1. Beginner: Suspense and Error Boundaries

### Suspense
Suspense displays a fallback while a child is waiting for a supported resource during rendering.

```jsx
import { lazy, Suspense } from "react";

const Report = lazy(() => import("./Report.jsx"));

function Page() {
  return (
    <Suspense fallback={<p>Loading report…</p>}>
      <Report />
    </Suspense>
  );
}
```

Suspense boundaries coordinate loading UI for supported sources, including lazy-loaded component code and framework-integrated data resources. Suspense does not automatically detect data fetched inside an ordinary Effect.

### Error Boundaries
An Error Boundary catches errors thrown while rendering its descendant tree and displays fallback UI. The built-in mechanism is class-based; application libraries/frameworks often provide convenient wrappers.

Error Boundaries do not catch every error: event handler errors, arbitrary asynchronous callbacks, server-side errors, and errors thrown by the boundary itself require other handling strategies.

## 2. Intermediate: Transitions and Deferred UI

- `useTransition` marks updates as non-blocking and returns pending status.
- `startTransition` marks updates as transitions outside the Hook form.
- `useDeferredValue` lets slower UI use a deferred value.
- Suspense boundaries determine where fallbacks appear when a render suspends.

Use transitions for navigation, filtering, or other non-urgent updates. Keep direct input updates urgent so typing remains responsive.

## 3. Advanced: React 19 Actions and Forms

React 19 introduces Actions: functions used with form actions and transition-aware mutation flows.

### useActionState
```jsx
import { useActionState } from "react";

async function saveName(previousState, formData) {
  const name = formData.get("name");
  if (!name) return { error: "Name is required" };
  await updateName(name);
  return { error: null };
}

function NameForm() {
  const [state, formAction, pending] = useActionState(saveName, { error: null });

  return (
    <form action={formAction}>
      <input name="name" />
      <button disabled={pending}>Save</button>
      {state.error && <p role="alert">{state.error}</p>}
    </form>
  );
}
```
The Action receives previous state and form data (for a form action). It can be asynchronous; the Hook exposes the latest returned state and pending status.

### useFormStatus (react-dom)
A descendant component can read the nearest parent form's status:
```jsx
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Saving…" : "Save"}</button>;
}
```
The component calling this Hook must be rendered inside the form it observes. Calling it in the same component that renders the form does not read that form's status.

### useOptimistic
```jsx
const [optimisticLikes, addOptimisticLike] = useOptimistic(
  likes,
  (current, amount) => current + amount
);
```
It provides a temporary optimistic view while an Action is pending. The source of truth still needs to be updated when the operation succeeds; failures should be handled so the UI returns to the authoritative state.

### Form Actions
React DOM form `action` and button `formAction` can receive functions. React integrates submission with pending state, form data, and Action behavior. Validate input on the server; client types and UI validation are not security boundaries.

## 4. Expert: use, Activity and Resource Boundaries

### The `use` API
`use(promise)` reads a Promise during render and suspends while pending. Place a Suspense boundary above the component and an Error Boundary to handle rejection. `use(context)` reads a context value. Unlike ordinary Hooks, `use` can be called conditionally and in loops, but not in event handlers or try/catch blocks.

### Activity (React 19.2)
The `<Activity>` component can hide or show UI while preserving its state and controlling its Effects. It is useful for UI that should be hidden while retaining state, but should be used according to its documented semantics and availability in the installed React version.

### Portals
`createPortal` renders children into a DOM node outside the parent DOM hierarchy while retaining React-tree behavior for context and event propagation. Common use cases include dialogs and tooltips.

### Strict Mode
Strict Mode adds development checks for impure rendering, missing Effect cleanup, and deprecated APIs. It is not a production performance feature and should not be disabled merely to hide warnings.

## 5. Real-World Applications
- Lazy route loading with Suspense.
- Error fallback for a dashboard widget.
- Async form submission with pending and validation states.
- Optimistic like/save interactions.
- Dialogs rendered through portals.
- Preserving the state of temporarily hidden navigation panels with Activity where supported.

## 6. Trade-offs
- Suspense creates clear loading boundaries but requires a supported suspending data/code source.
- Error Boundaries isolate render failures but do not catch every error category.
- Actions simplify form/mutation pending state but still require validation and server error design.
- Optimistic UI improves perceived speed but needs rollback/error handling.
- Portals solve DOM placement but require attention to focus management and accessibility.

## 7. Best Practices
- Place Suspense boundaries around meaningful loading regions.
- Pair critical boundaries with Error Boundaries.
- Keep urgent input updates outside transitions.
- Validate and authorize mutations on the server.
- Use `useFormStatus` from a child component inside the relevant form.
- Treat optimistic state as temporary, not authoritative.
- Use portals with accessible focus and keyboard behavior.

## 8. Common Mistakes
- Expecting Suspense to detect fetch calls inside ordinary Effects.
- Assuming Error Boundaries catch errors from every event or async callback.
- Calling `useFormStatus` in the component that renders the form and expecting it to observe that form.
- Trusting client validation for security.
- Forgetting failure handling for optimistic updates.
- Calling `use` inside event handlers or try/catch.
- Treating Activity as a generic CSS visibility wrapper.

## 9. Interview Questions and Answers

**Q1. What is Suspense?**  
A component that displays a fallback while children are suspended by a supported source, such as lazy-loaded code or framework-integrated data.

**Q2. Does Suspense automatically handle data fetched in useEffect?**  
No. Fetching in an ordinary Effect does not automatically suspend rendering. Suspense requires a supported resource integration.

**Q3. What is an Error Boundary?**  
A component boundary that catches errors during rendering of descendants and displays fallback UI. The built-in implementation uses class lifecycle methods.

**Q4. What errors do Error Boundaries not catch?**  
They do not generally catch event handler errors, arbitrary asynchronous callback errors, server rendering errors, or errors thrown by the boundary itself.

**Q5. What are React Actions?**  
Functions integrated with React's form and transition behavior to handle mutations and expose pending/result state through APIs such as `useActionState`.

**Q6. What does useActionState return?**  
A tuple containing the current Action state, a function to dispatch the Action, and a pending boolean.

**Q7. What is useFormStatus?**  
A `react-dom` Hook that reads status for the nearest parent form, including whether it is pending. The consumer must be a descendant rendered inside that form.

**Q8. What is useOptimistic?**  
A Hook that provides an optimistic version of state while an Action is pending, allowing the UI to respond before the authoritative operation completes.

**Q9. How should optimistic UI handle a failed request?**  
The authoritative state should remain correct, and the optimistic view should be allowed to revert or be reconciled with the failure. Show useful error feedback and avoid treating the optimistic value as persisted data.

**Q10. What does the use API do?**  
It reads a Promise or Context during render. A pending Promise suspends; a rejected Promise can be handled by an Error Boundary. It has special rules and is not an ordinary Hook.

**Q11. How is use different from useContext?**  
Both can read Context, but `use` can also read Promises and may be called conditionally or in loops. `useContext` follows ordinary Hook call rules.

**Q12. What is a React Portal?**  
A way to render children into a different DOM node while keeping them in the same React tree for context and event propagation.

**Q13. What is Activity in React 19.2?**  
A component for hiding/showing UI while preserving state and managing Effects according to Activity semantics. Check the installed version and official reference before relying on it.

**Q14. How would you build a robust async form?**  
Use a form Action or event handler, validate input on the server, expose pending state with `useActionState` or `useFormStatus`, model validation errors explicitly, and use optimistic updates only when rollback is well-defined.

## 10. Practical Exercises
1. Lazy-load a report component behind a Suspense boundary.
2. Add an Error Boundary around a dashboard widget.
3. Build a form using `useActionState` with pending and validation states.
4. Add a child submit button using `useFormStatus`.
5. Implement an optimistic like action with failure handling.
6. Render a dialog with a portal and implement focus management.
7. Experiment with `use(promise)` under Suspense and an Error Boundary.

## 11. Key Takeaways
- Suspense handles supported render-time suspension; it is not a universal fetch wrapper.
- Error Boundaries isolate render failures but not every async/event error.
- React 19 Actions integrate mutation and form workflows with state and pending status.
- `useFormStatus` is a React DOM Hook; `use` is a distinct React API.
- Optimistic UI must reconcile with authoritative server results.

## Further Reading
- [Suspense](https://react.dev/reference/react/Suspense)
- [Error Boundaries](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)
- [useActionState](https://react.dev/reference/react/useActionState)
- [useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)
- [useOptimistic](https://react.dev/reference/react/useOptimistic)
- [use](https://react.dev/reference/react/use)
- [React 19.2 Release](https://react.dev/blog/2025/10/01/react-19-2)
