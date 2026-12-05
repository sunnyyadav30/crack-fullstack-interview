# Chapter 08: React Internals — Fiber, Reconciliation and Rendering

## Learning Objectives
- Distinguish React elements, components, and DOM nodes.
- Explain reconciliation and why stable keys matter.
- Understand Fiber at a conceptual level.
- Separate render, commit, Effects, and browser paint.
- Describe scheduling and concurrent rendering without relying on outdated simplifications.

## 1. Beginner: Elements, Components and the UI Tree

A component is a function or class that describes UI. A React element is an immutable description of what should appear. A DOM element is an actual browser object.

```jsx
const element = <button>Save</button>;
```
The JSX expression creates a React element description; it does not immediately create a DOM button. React later reconciles the description and commits host changes.

### Component tree
Components compose into a tree. The tree describes ownership and relationships, but it is not a one-to-one map to DOM nodes: Fragments, portals, and components that return null affect the relationship.

## 2. Intermediate: Reconciliation and Keys

When props or state change, React renders a new element tree and compares it with the previous tree. Reconciliation determines which parts can be reused and which need replacement or update.

React uses heuristics rather than a general-purpose optimal tree-diff algorithm. Important identity signals include:
- Element/component type.
- Position among siblings.
- Key for sibling identity.

A stable key lets React match a logical item after insertion, deletion, or reorder. A changed key indicates a different identity and resets state for that subtree.

## 3. Advanced: Fiber Architecture

Fiber is React's internal representation of work in the component tree. A Fiber node stores information needed to process a component, track relationships, pending work, and effects. The architecture allows React to organize rendering work into units and prioritize it.

```mermaid
flowchart TD
  A[Update scheduled] --> B[Select work and priority]
  B --> C[Render/reconciliation work]
  C --> D{Can work continue?}
  D -->|Yield or higher priority work| B
  D -->|Completed tree| E[Commit]
  E --> F[Host mutations and layout work]
  F --> G[Passive Effects later]
```

This diagram is conceptual, not a stable description of every internal data structure. Fiber fields, scheduling algorithms, and implementation details can change between React releases.

### Render phase
React calls components and calculates a candidate next tree. In concurrent-capable rendering, this work can be interrupted, restarted, or discarded. Rendering must be pure.

### Commit phase
React applies the selected host mutations. Layout Effects and ref work are associated with commit timing; passive Effects are scheduled separately. The browser then paints according to its own rendering pipeline.

## 4. Expert: Concurrent Rendering and Scheduling

Concurrent rendering is not the same as running component code in parallel on multiple JavaScript threads. It means React can schedule and interrupt render work, allowing urgent updates to take precedence over non-urgent work.

Transitions mark updates as non-urgent. React can keep urgent interactions responsive while transition work is prepared. Suspense boundaries let the UI express loading states when rendering depends on a resource that is not ready.

Do not build application correctness around undocumented Fiber fields or exact scheduling timings. Use public APIs and documented semantics.

## 5. Real-World Applications
- Understanding why list keys preserve row-local state.
- Diagnosing a component that renders but does not commit expected DOM.
- Explaining why render functions must not mutate external state.
- Keeping typing responsive while a large result view updates in a transition.
- Debugging Strict Mode's repeated development renders.

## 6. Trade-offs
- Reconciliation enables declarative updates but adds an abstraction layer.
- Interruptible rendering improves responsiveness but requires pure render logic.
- Stable keys preserve identity but depend on reliable item identifiers.
- Internal knowledge helps debugging but implementation details are not stable public contracts.

## 7. Best Practices
- Treat render as a pure calculation.
- Use stable keys for collections.
- Use public scheduling APIs such as transitions rather than relying on internals.
- Profile actual commits and browser work, not render counts alone.
- Treat Fiber implementation details as explanatory, not application APIs.

## 8. Common Mistakes
- Saying React always compares the entire Virtual DOM tree.
- Assuming concurrent rendering means parallel JavaScript execution.
- Performing side effects in render because "it only runs once."
- Using array indexes as keys for reorderable collections.
- Depending on private Fiber fields or exact scheduler timing.
- Assuming every render produces a DOM mutation.

## 9. Interview Questions and Answers

**Q1. What is a React element?**  
An immutable description of what React should render. It is not the actual DOM node.

**Q2. Component vs element vs DOM node?**  
A component is a reusable UI definition. An element is a description created from JSX or APIs. A DOM node is an actual browser object created/updated during commit.

**Q3. What is reconciliation?**  
The process React uses to compare a newly rendered element tree with the previous one and determine which parts can be reused or need updating.

**Q4. Why does React need keys?**  
Keys identify siblings across renders so React can preserve the correct component identity and state when collection order or membership changes.

**Q5. What is Fiber?**  
Fiber is React's internal architecture and unit-of-work representation that supports organizing, prioritizing, and interrupting rendering work.

**Q6. What are the render and commit phases?**  
Render calculates a candidate UI tree and may be restarted. Commit applies the selected changes to the host environment and performs commit-related work.

**Q7. Does every render update the DOM?**  
No. React can render components and determine that no host changes are needed. Render work and DOM mutations are distinct.

**Q8. What is concurrent rendering?**  
React's ability to schedule and interrupt render work so urgent updates can take priority. It does not mean components execute simultaneously on multiple JavaScript threads.

**Q9. Why must rendering be pure?**  
React may call render more than once or discard a render attempt. Side effects in render could run for work that never commits or run unpredictably.

**Q10. How do transitions relate to scheduling?**  
They mark updates as non-urgent, allowing React to keep urgent interactions responsive while preparing the transition UI.

**Q11. How does changing a key reset state?**  
The key participates in component identity. A different key means React treats the subtree as a different instance and initializes its state again.

**Q12. Should application code inspect Fiber nodes?**  
No. Fiber is an implementation detail. Use public APIs, DevTools, Profiler, and documented behavior.

## 10. Practical Exercises
1. Render a list with index keys, reorder it, and observe how local row state can move incorrectly.
2. Replace index keys with stable IDs and compare.
3. Add a render-time mutation bug and observe Strict Mode diagnostics.
4. Use a transition for a large filtered list and compare interaction responsiveness.
5. Use React DevTools Profiler to inspect render and commit behavior.

## 11. Key Takeaways
- Elements describe UI; DOM nodes are the host objects.
- Reconciliation uses type, position, and keys to determine identity.
- Fiber organizes React's internal work and scheduling.
- Render can be restarted; commit applies the selected result.
- Concurrent rendering is interruptible scheduling, not multi-threaded component execution.

## Further Reading
- [Render and Commit](https://react.dev/learn/render-and-commit)
- [Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
- [useTransition](https://react.dev/reference/react/useTransition)
