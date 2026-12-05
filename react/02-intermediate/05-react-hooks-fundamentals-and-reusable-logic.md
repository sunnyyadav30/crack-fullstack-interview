# Chapter 05: React Hooks — Fundamentals and the Complete React 19.2 Hook Reference

## Learning Objectives
- Understand why Hooks exist and follow their calling rules.
- Select the right Hook for state, context, refs, Effects, performance, and integration.
- Recognize every stable built-in Hook documented for React 19.2.
- Build custom Hooks that reuse logic without hiding ownership or side effects.

## 1. Beginner: What Are Hooks?

Hooks are functions that let function components and custom Hooks use React features such as state, context, refs, and synchronization with external systems.

```jsx
import { useState } from "react";

function LikeButton() {
  const [liked, setLiked] = useState(false);
  return <button onClick={() => setLiked(value => !value)}>
    {liked ? "Liked" : "Like"}
  </button>;
}
```

Hooks are not lifecycle methods renamed. They are APIs that participate in React's render model.

### Rules of Hooks
- Call ordinary Hooks at the top level of a function component or custom Hook.
- Do not call them inside conditions, loops, nested functions, or event handlers.
- Call Hooks in the same order on every render.
- Custom Hooks must start with `use` and may call other Hooks.

The special React `use` API is an exception to the ordinary top-level restriction: it can be called in conditions and loops, but still only while rendering a component or Hook. It is not a general-purpose event-handler API.

## 2. Intermediate: State and Context Hooks

### `useState`
Stores a state value and returns the current snapshot plus a setter.
```jsx
const [count, setCount] = useState(0);
setCount(c => c + 1);
```
Use it for independent local state. A function initializer can defer expensive initial state calculation.

### `useReducer`
Stores state whose transitions are expressed by a reducer and dispatched actions.
```jsx
function reducer(state, action) {
  switch (action.type) {
    case "increment": return { count: state.count + 1 };
    case "reset": return { count: 0 };
    default: return state;
  }
}
const [state, dispatch] = useReducer(reducer, { count: 0 });
```
Useful when updates are related, action-oriented, or need centralized transition logic.

### `useContext`
Reads and subscribes to the nearest provider's context value. A changed provider value can re-render consumers. Context is covered in depth in Chapter 07.

## 3. Advanced: Refs, Effects, Performance and Other Hooks

### Ref Hooks
- **`useRef(initialValue)`:** holds a mutable `current` value that survives renders without causing a render when changed. Commonly stores DOM nodes, timer IDs, and imperative values.
- **`useImperativeHandle(ref, createHandle, deps)`:** customizes the handle exposed to a parent through a ref. Use sparingly; declarative props are usually preferable.

### Effect Hooks
- **`useEffect(setup, dependencies)`:** synchronizes a component with an external system after commit.
- **`useLayoutEffect(setup, dependencies)`:** runs after DOM mutations but before paint; use for layout measurement/correction when visible flicker matters.
- **`useInsertionEffect(setup, dependencies)`:** intended primarily for CSS-in-JS library authors to insert styles before layout Effects. Not a general app-level Effect.
- **`useEffectEvent(callback)` (React 19.2):** creates an Effect Event that can read latest props/state from an Effect without making those values re-synchronize that Effect. It must be called from Effects/Effect Events, not user event handlers or passed to children. Do not use it to hide legitimate dependencies.

### Performance and scheduling Hooks
- **`useMemo(calculate, dependencies)`:** caches a calculation result between renders as a performance optimization.
- **`useCallback(callback, dependencies)`:** caches a function definition, commonly when function identity matters to a memoized child or another Hook.
- **`useTransition()`:** marks state updates as non-blocking transitions and exposes pending status.
- **`useDeferredValue(value)`:** lets a non-urgent part of the UI lag behind an urgent value.

These are performance/scheduling tools, not correctness requirements. React Compiler can automatically optimize many values and functions in supported setups; measure before adding manual memoization.

### Other built-in Hooks
- **`useId()`:** generates IDs suitable for accessibility relationships such as label/input connections. Do not use it as a list key.
- **`useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)`:** subscribes React to a store outside React, with support for server rendering. Usually a library-level integration API.
- **`useDebugValue(value, format?)`:** adds a label for a custom Hook in React DevTools. Mainly useful to custom Hook/library authors.
- **`useActionState(action, initialState, permalink?)` (React 19):** manages state associated with an Action, including pending status and the action's returned state.
- **`useOptimistic(state, updateFn)` (React 19):** displays an optimistic version of state while an Action is pending.

### The `use` API — not an ordinary Hook
`use(resource)` can read a Promise or Context during render. Unlike ordinary Hooks, it may be called conditionally or in loops. When reading a Promise that is pending, rendering suspends; rejected Promises can be handled by an Error Boundary. It must not be called inside event handlers or try/catch blocks.

## 4. Expert: React 19.2 Hook Inventory and Selection Guide

The following inventory is the stable built-in React Hook set documented for React 19.2, grouped by purpose.

| Purpose | Hook | Main job |
|---|---|---|
| State | `useState` | Local state |
| State | `useReducer` | Reducer-driven state transitions |
| Context | `useContext` | Read context |
| Refs | `useRef` | Mutable value/DOM reference |
| Refs | `useImperativeHandle` | Customize exposed ref handle |
| Effects | `useEffect` | External synchronization |
| Effects | `useLayoutEffect` | Pre-paint layout work |
| Effects | `useInsertionEffect` | Style insertion for library authors |
| Effects | `useEffectEvent` | Non-reactive event logic inside Effects (19.2) |
| Performance | `useMemo` | Cache calculation |
| Performance | `useCallback` | Cache function identity |
| Scheduling | `useTransition` | Non-blocking updates |
| Scheduling | `useDeferredValue` | Defer non-urgent UI |
| Other | `useId` | Accessibility IDs |
| Other | `useSyncExternalStore` | External store subscription |
| Other | `useDebugValue` | Custom Hook DevTools label |
| Actions | `useActionState` | State and pending status for Actions (19) |
| Actions | `useOptimistic` | Optimistic UI while Action is pending (19) |

Related React APIs that must also be understood:
- **`use`:** a React API for reading a Promise or Context; it is not classified as an ordinary Hook.
- **`useFormStatus` from `react-dom`:** reads the status of the nearest parent form submission; it is not exported from `react`.
- **Custom Hooks:** application-defined functions such as `useOnlineStatus` or `useChatRoom`.

Do not confuse these with experimental APIs or framework-specific hooks. Check the versioned release notes and package exports before using an API in a project.

## 5. Custom Hooks: Reusing Stateful Logic

A custom Hook shares logic, not a single state instance. Each component calling it gets its own Hook state unless it subscribes to a shared external source or Context.

```jsx
import { useEffect, useState } from "react";

function useOnlineStatus() {
  const [online, setOnline] = useState(navigator.onLine);

  useEffect(() => {
    function update() { setOnline(navigator.onLine); }
    window.addEventListener("online", update);
    window.addEventListener("offline", update);
    return () => {
      window.removeEventListener("online", update);
      window.removeEventListener("offline", update);
    };
  }, []);

  return online;
}
```

Custom Hooks should express a coherent behavior, not merely wrap one built-in Hook without adding meaning.

## 6. Real-World Applications
- `useState` for a dialog's open state.
- `useReducer` for a multi-step form.
- `useContext` for theme or authenticated-user context.
- `useRef` for a DOM input or interval handle.
- `useEffectEvent` for reading latest notification preferences from a subscription callback without reconnecting the external system.
- `useSyncExternalStore` for integrating a state library.
- `useActionState` and `useOptimistic` for action-driven forms and optimistic mutations.

## 7. Best Practices
- Follow the Rules of Hooks and enable the official Hooks ESLint plugin.
- Use state for values that affect rendering; refs for mutable values that do not.
- Use Effects to synchronize external systems, not to derive values or orchestrate ordinary data flow.
- Keep custom Hooks cohesive and name them with the `use` prefix.
- Use memoization only when it solves a measured or known identity problem.
- Understand the package: `useFormStatus` is from `react-dom`; most listed Hooks are from `react`.

## 8. Common Mistakes
- Calling a Hook inside a condition or event handler.
- Thinking a custom Hook shares one state instance among callers.
- Using refs for values that should trigger rendering.
- Using Effects for calculations that belong in render.
- Using `useId` as a list key.
- Using `useEffectEvent` to evade dependency rules or calling it from click handlers.
- Treating `use` as an ordinary Hook or calling it in an event handler.
- Assuming `useMemo` and `useCallback` guarantee permanent caching.

## 9. Interview Questions and Answers

**Q1. What are React Hooks?**  
Hooks are APIs that let function components and custom Hooks use React features such as state, context, refs, and Effects.

**Q2. What are the Rules of Hooks?**  
Call ordinary Hooks at the top level of function components or custom Hooks, in the same order on every render. Do not call them in conditions, loops, or nested callbacks. The special `use` API has different conditional/loop rules.

**Q3. What is the difference between `useState` and `useReducer`?**  
`useState` is direct state storage with a setter. `useReducer` centralizes transitions in a reducer and dispatches semantic actions, which can be useful for related or complex updates.

**Q4. What is the difference between `useRef` and `useState`?**  
Updating state schedules a render. Updating `ref.current` does not. Use state for information displayed by UI and refs for mutable values that should not drive rendering.

**Q5. What is the difference between `useMemo` and `useCallback`?**  
`useMemo` caches a calculated value. `useCallback` caches a function definition. Both are performance optimizations.

**Q6. What is the difference between `useEffect` and `useLayoutEffect`?**  
`useEffect` generally runs after the browser has had an opportunity to paint. `useLayoutEffect` runs after DOM mutations but before paint, useful for measuring and synchronously correcting layout.

**Q7. What is `useInsertionEffect` used for?**  
It is primarily for CSS-in-JS library authors to insert styles before layout Effects. Application code should generally use other APIs.

**Q8. What is new about `useEffectEvent` in React 19.2?**  
It separates non-reactive event logic called from an Effect. It can read the latest props/state without making those values dependencies that re-run the Effect. It must only be called from Effects or Effect Events.

**Q9. What does `useSyncExternalStore` solve?**  
It provides a supported way for React components to subscribe to a store managed outside React, including consistent snapshots and a server snapshot option.

**Q10. What is `useDebugValue`?**  
It lets custom Hook authors display a formatted label for Hook state in React DevTools. It is usually unnecessary in ordinary components.

**Q11. What does `useId` do? Can it be used as a list key?**  
It generates IDs for accessibility relationships. It should not be used for list keys; list keys should come from stable data identity.

**Q12. What are `useActionState` and `useOptimistic`?**  
`useActionState` manages state returned by an Action and exposes pending status. `useOptimistic` displays an optimistic state while an Action is in progress.

**Q13. What is `useFormStatus` and where is it imported from?**  
It reads pending and other status information from the nearest parent form. It is imported from `react-dom`, and the component calling it must be rendered inside that form.

**Q14. Is `use` a Hook?**  
It is a React API that reads a Promise or Context during render. It follows special rules: it can be used conditionally or in loops, unlike ordinary Hooks, but not in event handlers.

**Q15. Does a custom Hook share state between components?**  
No. Each call has independent Hook state. Shared state requires a common owner, Context, or an external store.

**Q16. Should every function be wrapped in `useCallback`?**  
No. Use it when function identity matters to a memoized child or dependency, or when profiling shows a benefit. React Compiler can reduce the need for manual memoization in supported projects.

## 10. Practical Exercises
1. Implement a counter with `useState` and refactor it to `useReducer`.
2. Build a custom `useOnlineStatus` Hook with proper cleanup.
3. Use `useRef` to focus an input without storing the DOM node in state.
4. Create a context consumer and inspect how provider value changes affect it.
5. Build a small form using `useActionState`, then add an optimistic UI with `useOptimistic`.
6. Implement a subscription with `useEffectEvent` and verify that it is called only from an Effect.
7. Read a Promise with `use` under a Suspense boundary and handle rejection with an Error Boundary.

## 11. Key Takeaways
- Hooks connect function components to React features.
- Ordinary Hooks must follow stable top-level call order.
- React 19.2 includes `useEffectEvent`; React 19 also includes Action and optimistic UI Hooks.
- `useFormStatus` belongs to `react-dom`; `use` is a distinct React API.
- Choose Hooks based on the job they perform rather than using them all by default.

## Further Reading
- [Built-in React Hooks](https://react.dev/reference/react/hooks)
- [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [useEffectEvent](https://react.dev/reference/react/useEffectEvent)
- [React 19.2 Release](https://react.dev/blog/2025/10/01/react-19-2)
