# Chapter 07: Context, Reducers and Advanced State Management

## Learning Objectives
- Use Context to provide values to distant descendants.
- Model complex state transitions with reducers.
- Combine Context and reducers without creating unnecessary global state.
- Understand external-store subscriptions and state architecture trade-offs.

## 1. Beginner: Context

Context lets a component receive information from a distant parent without forwarding it through every intermediate component.

```jsx
import { createContext, useContext } from "react";

const ThemeContext = createContext("light");

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <button className={theme}>Save</button>;
}

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}
```

In modern React, a context object can also be rendered directly as a provider with `<ThemeContext value="dark">` (React 19). The `.Provider` form remains supported.

## 2. Intermediate: Provider Values and Updates

A context consumer reads the value from the closest matching provider above it. When the provider value changes according to `Object.is`, consumers that read that context are updated.

Avoid creating a new object value on every provider render if it causes unnecessary consumer updates. Split contexts by concern when values have different update patterns, and keep state local when only one feature needs it.

Context is not a replacement for all props. Props make dependencies explicit; composition can avoid passing data through layers; Context is useful for genuinely shared information such as theme, locale, or authenticated identity.

## 3. Advanced: Reducers and Context Together

A reducer centralizes state transitions. Context can distribute the state and dispatch function.

```jsx
import { createContext, useContext, useReducer } from "react";

const CartStateContext = createContext(null);
const CartDispatchContext = createContext(null);

function cartReducer(state, action) {
  switch (action.type) {
    case "added":
      return [...state, action.item];
    case "removed":
      return state.filter(item => item.id !== action.id);
    default:
      throw new Error("Unknown cart action");
  }
}

function CartProvider({ children }) {
  const [cart, dispatch] = useReducer(cartReducer, []);
  return (
    <CartStateContext.Provider value={cart}>
      <CartDispatchContext.Provider value={dispatch}>
        {children}
      </CartDispatchContext.Provider>
    </CartStateContext.Provider>
  );
}

function useCart() {
  const value = useContext(CartStateContext);
  if (value === null) throw new Error("useCart must be used within CartProvider");
  return value;
}
```

Separate state and dispatch contexts when consumers need different parts of the contract. This can reduce updates to dispatch-only consumers, but profile before adding complexity.

## 4. Expert: External Stores and React 19 Actions

### useSyncExternalStore
Use `useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?)` when integrating a store outside React. The store must provide a stable snapshot until its data changes; returning a fresh object on every read can cause repeated updates.

This Hook is primarily for libraries and integrations. If the state can live naturally in React, prefer React state or Context.

### Action-oriented state APIs
React 19 adds Hooks for Actions:
- `useActionState(action, initialState)` manages the state returned by an Action and exposes pending status.
- `useOptimistic(state, updateFn)` displays optimistic state while an Action is pending.
- `useFormStatus` from `react-dom` lets a descendant form control read the nearest parent form's submission status.

These APIs complement, rather than replace, domain state architecture. Chapter 10 covers Actions and form behavior in depth.

## 5. Real-World Applications
- Theme, locale, and authenticated-user context.
- Shopping cart reducer with add/remove/update actions.
- Wizard forms with explicit state transitions.
- Shared application store integration through `useSyncExternalStore`.
- Optimistic reactions or form submissions.

## 6. Trade-offs
- Context avoids prop chains but couples consumers to a provider.
- Reducers make transitions explicit but can be verbose for trivial state.
- Splitting contexts can reduce unnecessary subscriptions but increases provider structure.
- External stores support cross-framework/shared state but add synchronization and snapshot requirements.

## 7. Best Practices
- Keep state local until it needs to be shared.
- Use Context for values needed by distant descendants, not as a default global store.
- Keep reducers pure and make actions describe events.
- Validate provider presence in custom consumer Hooks when a missing provider is invalid.
- Split contexts by domain or update frequency when profiling justifies it.
- Use `useSyncExternalStore` for actual external stores, not ordinary component state.

## 8. Common Mistakes
- Putting every state value in one global Context.
- Passing a new object provider value unnecessarily on every render.
- Mutating reducer state instead of returning a new state.
- Writing reducers with side effects.
- Assuming Context is automatically a full state-management solution.
- Implementing an external store snapshot that changes identity on every read.

## 9. Interview Questions and Answers

**Q1. What problem does Context solve?**  
It lets descendants read a value from a distant provider without forwarding it through intermediate components.

**Q2. Does Context replace props?**  
No. Props are often clearer for direct parent-child dependencies. Context is useful when many distant descendants need the same value.

**Q3. What causes Context consumers to update?**  
When the value supplied by the closest provider changes according to `Object.is`, consumers that read that context are updated.

**Q4. How can you reduce unnecessary Context updates?**  
Keep provider values stable when appropriate, split contexts by concern/update frequency, colocate state, and avoid putting unrelated high-frequency values in one provider.

**Q5. What is useReducer?**  
A Hook that stores state and updates it by dispatching actions to a reducer function. It is useful when transitions are related or complex.

**Q6. What makes a reducer pure?**  
It returns the next state from the previous state and action without side effects or mutation. The same inputs should produce the same output.

**Q7. Why combine Context with useReducer?**  
The reducer centralizes transitions while Context distributes state and dispatch to distant descendants without prop threading.

**Q8. Why might state and dispatch use separate contexts?**  
Components that only dispatch actions need not subscribe to the state context value. It can reduce avoidable updates, though the benefit should be measured.

**Q9. What does useSyncExternalStore do?**  
It subscribes a component to an external store and reads a consistent snapshot, including an optional server snapshot for server rendering.

**Q10. What is the danger of returning a new object from getSnapshot every time?**  
React sees a different snapshot identity even if the underlying store did not change, potentially causing repeated renders or warnings. Cache snapshots until the store changes.

**Q11. When would you choose an external state library?**  
When the application needs capabilities beyond local state and Context, such as complex cross-feature updates, selectors, caching, devtools, persistence, or integration with an existing store.

**Q12. How do React 19 Actions relate to state management?**  
`useActionState` manages an Action's returned state and pending status; `useOptimistic` represents an optimistic view while an Action is pending. They address action/form workflows, not all global application state.

**Q13. What is useFormStatus?**  
A `react-dom` Hook that reads status such as pending for the nearest parent form. It must be called by a component rendered inside that form.

**Q14. How would you model a multi-step checkout?**  
Use a reducer with explicit actions and a discriminated step/status model, keep checkout state at the appropriate feature boundary, and expose only needed state/actions through Context or props.

## 10. Practical Exercises
1. Build a theme Context and consume it in nested components.
2. Implement a cart reducer with add, remove, and quantity update actions.
3. Combine state and dispatch Contexts and create a custom `useCart` Hook.
4. Build a provider that throws a helpful error when a required provider is missing.
5. Subscribe to a tiny external store using `useSyncExternalStore` and cache snapshots correctly.
6. Build a form with `useActionState` and display pending status with `useFormStatus`.

## 11. Key Takeaways
- Context distributes values through a component tree; it does not replace every prop.
- Reducers make related state transitions explicit and testable.
- Context plus reducers can form a feature-level state boundary.
- External stores should integrate through `useSyncExternalStore`.
- React 19 Action Hooks support form and mutation workflows.

## Further Reading
- [Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [Scaling Up with Reducer and Context](https://react.dev/learn/scaling-up-with-reducer-and-context)
- [useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore)
- [useActionState](https://react.dev/reference/react/useActionState)
- [useOptimistic](https://react.dev/reference/react/useOptimistic)
