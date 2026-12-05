# Chapter 09: React Performance Optimization

## Learning Objectives
- Measure React performance before optimizing.
- Understand re-render causes and component memoization.
- Use memoization and scheduling Hooks appropriately.
- Apply code splitting, lazy loading, and profiling.
- Understand React Compiler's role in modern React applications.

## 1. Beginner: What Does a Re-render Mean?

A component can render again when its state changes, its parent renders, or a context value it reads changes. A render does not necessarily mean the DOM changes.

First identify the actual bottleneck:
- Expensive JavaScript calculation?
- Large component subtree?
- Too many DOM nodes?
- Network or image loading?
- Layout, paint, or long main-thread tasks?

Optimizing without measuring can make code more complex without improving user experience.

## 2. Intermediate: Memoization

### React.memo
`memo(Component)` can skip rendering a component when its props are unchanged according to the comparison behavior. It is an optimization, not a correctness guarantee.

### useMemo
Caches the result of a calculation between renders when dependencies are unchanged.
```jsx
const visibleItems = useMemo(
  () => filterItems(items, query),
  [items, query]
);
```

### useCallback
Caches a function definition between renders.
```jsx
const handleSelect = useCallback((id) => {
  setSelectedId(id);
}, []);
```

Use these when there is a demonstrated expensive calculation or when stable identity matters to a memoized child or another Hook. They are not required for every value/function.

### React Compiler
React Compiler can automatically memoize supported components, values, and functions. It changes the need for some manual memoization, but it does not remove the need for pure components, correct dependencies, or performance measurement. Compiler availability/configuration depends on the project toolchain.

## 3. Advanced: State, Context and Scheduling

- Keep state close to the components that use it to limit update propagation.
- Split large components so expensive subtrees can be isolated.
- Avoid broad Context values that change on every render.
- Use `useTransition` for non-urgent state updates.
- Use `useDeferredValue` when a slower part of the UI can lag behind an urgent input.
- Use virtualization for very large lists when rendering all rows is expensive.

```jsx
const [query, setQuery] = useState("");
const deferredQuery = useDeferredValue(query);
const results = useMemo(
  () => search(items, deferredQuery),
  [items, deferredQuery]
);
```
The input can update immediately while the result list catches up. Deferred rendering is not the same as debouncing network requests.

## 4. Expert: Code Splitting and Profiling

### Lazy loading
```jsx
import { lazy, Suspense } from "react";

const AdminPanel = lazy(() => import("./AdminPanel.jsx"));

function App() {
  return (
    <Suspense fallback={<p>Loading admin tools…</p>}>
      <AdminPanel />
    </Suspense>
  );
}
```
Dynamic imports can split code so a route or feature is loaded only when needed. Suspense provides a fallback while the lazy component's code is loading.

### Profiling workflow
1. Reproduce a slow interaction.
2. Record with React DevTools Profiler.
3. Identify expensive commits and component updates.
4. Inspect props, state, context, and expensive calculations.
5. Apply the smallest targeted change.
6. Measure again in a representative production-like build.

Use browser Performance tools for scripting, layout, paint, network, and long tasks. React Profiler is not a substitute for browser profiling.

## 5. Real-World Applications
- Large product search results with deferred filtering.
- Admin routes loaded on demand.
- Data-heavy dashboards with measured expensive charts.
- Forms that remain responsive during background result updates.
- Shared component libraries with stable public props.

## 6. Trade-offs
- Memoization reduces repeated work but adds dependency and comparison complexity.
- Code splitting reduces initial bundle size but introduces loading boundaries and extra requests.
- Virtualization improves large lists but complicates focus, accessibility, and dynamic heights.
- React Compiler reduces manual optimization but requires supported tooling and correct code.

## 7. Best Practices
- Measure first and optimize the actual bottleneck.
- Keep components pure and state local.
- Use memoization only when it improves measured work or required identity.
- Prefer code splitting at meaningful route/feature boundaries.
- Provide useful Suspense fallbacks.
- Profile production-like builds and real devices.
- Follow React Compiler guidance when the project adopts it.

## 8. Common Mistakes
- Wrapping every function in `useCallback`.
- Memoizing cheap calculations without evidence.
- Assuming `React.memo` blocks updates from the component's own state or consumed Context.
- Using `useDeferredValue` as a network debounce.
- Optimizing render count while ignoring layout/paint or network costs.
- Splitting code into too many tiny chunks with poor loading behavior.

## 9. Interview Questions and Answers

**Q1. What causes a React component to re-render?**  
Its state changes, its parent renders and renders it again, or a context it consumes changes. Other external-store subscriptions can also trigger updates through their integration APIs.

**Q2. Does a re-render always update the DOM?**  
No. React may calculate the same output and commit no host changes.

**Q3. What does React.memo do?**  
It can skip rendering a component when props compare equal. It is an optimization, not a guarantee, and the component can still update from its own state or consumed context.

**Q4. Difference between useMemo and useCallback?**  
`useMemo` caches a calculated value; `useCallback` caches a function definition. Both depend on dependency comparison.

**Q5. When should you use memoization?**  
When profiling shows an expensive calculation or avoidable child render caused by changing identity, or when a stable value is required by another Hook. Avoid blanket memoization.

**Q6. What is useDeferredValue?**  
It lets a non-urgent part of the UI use a deferred version of a value so urgent interactions can update first.

**Q7. Difference between useDeferredValue and debouncing?**  
Deferred value schedules rendering priority within React. Debouncing delays invoking work until input activity pauses, often for network requests. They solve different problems.

**Q8. What is useTransition?**  
It marks updates as non-urgent and exposes whether transition work is pending, allowing React to keep urgent interactions responsive.

**Q9. What is code splitting?**  
Splitting application code into chunks loaded when needed, commonly through dynamic imports and `lazy`, to reduce the initial JavaScript payload.

**Q10. What is Suspense used for in lazy loading?**  
It displays a fallback while a lazy component's code is being loaded. Suspense can also coordinate other supported sources that suspend during rendering.

**Q11. How do you profile a slow React app?**  
Use React DevTools Profiler to identify component work and commits, then browser Performance tools to inspect JavaScript, layout, paint, network, and long tasks. Optimize and measure again.

**Q12. What is React Compiler?**  
A compiler that can automatically optimize React code by memoizing supported values, functions, and components. It reduces some manual memoization but does not replace correct React patterns or profiling.

**Q13. Why can Context cause performance issues?**  
Consumers update when the provider value changes. A large provider with frequently changing data can cause many consumers to update; split or colocate state where appropriate.

**Q14. What is list virtualization?**  
Rendering only the visible portion of a large list instead of every row. It reduces DOM/render work but adds complexity for accessibility, scrolling, and dynamic row sizes.

## 10. Practical Exercises
1. Profile a list with expensive row rendering before and after memoization.
2. Use `useDeferredValue` for a large local search result.
3. Split a rarely visited route using `lazy` and Suspense.
4. Compare a broad Context provider with split contexts.
5. Use React DevTools Profiler and browser Performance panel to diagnose one real bottleneck.

## 11. Key Takeaways
- Measure before optimizing.
- Render count and DOM changes are different.
- Memoization is an optimization, not a correctness mechanism.
- Transitions and deferred values prioritize UI work; they are not debouncing.
- Code splitting and profiling improve user experience when applied to measured bottlenecks.

## Further Reading
- [memo](https://react.dev/reference/react/memo)
- [useMemo](https://react.dev/reference/react/useMemo)
- [useCallback](https://react.dev/reference/react/useCallback)
- [useDeferredValue](https://react.dev/reference/react/useDeferredValue)
- [useTransition](https://react.dev/reference/react/useTransition)
- [React Compiler](https://react.dev/learn/react-compiler)
