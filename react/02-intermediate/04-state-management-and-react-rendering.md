# Chapter 04: State Management and React Rendering

## Learning Objectives
- Understand state as a component's memory and a render snapshot.
- Update state immutably and correctly queue updates.
- Explain batching, identity, preservation, and reset behavior.
- Choose state structure and ownership that avoid synchronization bugs.

## 1. Beginner: State and useState

Props are inputs from a parent; state is information a component remembers between renders. State is local to a component instance and updates cause React to render again.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);
  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

A setter requests an update; it does not mutate the variable in the currently executing render.

### State as a snapshot
Each render receives a snapshot of state. Event handlers created by that render close over that snapshot.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function incrementThree() {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
  }

  return <button onClick={incrementThree}>{count}</button>;
}
```
The example increments by one, not three, because all three handlers use the same render snapshot.

## 2. Intermediate: Queuing and Batching Updates

Use updater functions when the next value depends on the previous queued value.

```jsx
function incrementThree() {
  setCount(current => current + 1);
  setCount(current => current + 1);
  setCount(current => current + 1);
}
```

React batches updates to avoid unnecessary intermediate commits. Modern React batches updates from more sources than older versions did; exact integration details depend on the React root and runtime. Do not use batching as a reason to rely on reading a just-set value synchronously.

### Objects and arrays in state
Treat state objects and arrays as immutable. Create a new object or array instead of mutating the existing one.

```jsx
setUser(previous => ({ ...previous, name: "Grace" }));
setItems(previous => previous.filter(item => item.id !== removedId));
setItems(previous => [...previous, newItem]);
```

Spread is shallow. For nested data, copy each changed level or choose a state structure that avoids deeply nested updates.

## 3. Advanced: State Structure and Identity

### Avoid redundant state
If a value can be calculated from existing props or state during render, do not usually store a second copy and synchronize it with an Effect.

```jsx
const visibleItems = items.filter(item => item.name.includes(query));
const total = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
```

Store the minimum information needed to represent the UI. Avoid contradictory states such as `isLoading`, `isSuccess`, and `isError` all being true simultaneously; a discriminated status is often clearer.

### Preserving and resetting state
React associates state with component type, position in the tree, and key. A changed key can intentionally reset a subtree:

```jsx
<Chat key={recipient.id} recipient={recipient} />
```

When recipient identity changes, React treats it as a different Chat instance and resets its local state. Use this deliberately rather than resetting state with an Effect after every prop change.

### Lifting and colocation
Keep state close to the components that use it. Lift it to a common ancestor only when multiple components need to coordinate around the same source of truth.

## 4. Expert: Rendering and Commit

A state setter schedules React work. During render React calls components to calculate the next UI; reconciliation determines what changed; commit applies necessary host updates. Concurrent rendering can interrupt or restart render work, so render must be pure.

```mermaid
flowchart TD
  A[Event or external update] --> B[Queue state update]
  B --> C[Render with next state snapshot]
  C --> D[Reconcile element tree]
  D --> E[Commit selected changes]
  E --> F[Browser paints]
```

Do not expect one setter call to correspond to exactly one render or DOM mutation. React can batch, skip, or restart work.

## 5. Real-World Applications
- Shopping carts with item quantity and totals.
- Search/filter UIs with derived visible data.
- Multi-step forms with explicit progress state.
- Chat windows that reset when the selected conversation changes.
- Dashboards where multiple widgets share a selected date range.

## 6. Trade-offs
- Local state is simple but cannot coordinate siblings without an owner.
- Lifting state enables coordination but can increase parent responsibilities.
- Derived values avoid synchronization bugs but may need memoization if expensive.
- Immutable updates improve predictability but require copying changed paths.

## 7. Best Practices
- Treat state as a snapshot, not a mutable variable.
- Use functional updates when next state depends on previous state.
- Replace objects/arrays rather than mutating them.
- Store the minimum state necessary; derive the rest.
- Keep state local until sharing is genuinely needed.
- Use keys to express component identity and intentional resets.

## 8. Common Mistakes
- Expecting state to change immediately after calling a setter.
- Repeating direct updates based on one stale snapshot.
- Mutating arrays or objects in state.
- Storing derived data and synchronizing it with Effects.
- Lifting every state value to the root.
- Using unstable list keys and accidentally moving state between items.

## 9. Interview Questions and Answers

**Q1. What is state in React?**  
State is data a component instance remembers between renders. Updating it schedules a render so the UI can reflect the new value.

**Q2. Props vs state?**  
Props are read-only inputs from a parent. State is owned by a component and updated through React state APIs.

**Q3. Does calling a state setter update the variable immediately?**  
No. The setter queues an update. The currently running handler continues to see the snapshot from its render.

**Q4. Why do three `setCount(count + 1)` calls increment only once?**  
Each call calculates the same next value from the same captured snapshot. Use `setCount(c => c + 1)` to queue sequential transformations.

**Q5. What is state batching?**  
React groups multiple state updates so it can avoid unnecessary intermediate renders/commits. Code should not rely on immediate state visibility between setters.

**Q6. Why should state objects be immutable?**  
React relies on identity comparisons and predictable render inputs. Mutation can hide changes, affect previous snapshots, and cause confusing behavior.

**Q7. How do you update a nested object in state?**  
Create new objects along the changed path using spread or another immutable update approach. Spread only copies one level.

**Q8. What is derived state and why avoid storing it?**  
Derived state can be calculated from existing props/state. Storing a duplicate requires synchronization and can become inconsistent.

**Q9. How does React decide whether state is preserved?**  
State is associated with a component's type, position, and key in the tree. Changing identity can reset it.

**Q10. How can you reset a form when the selected user changes?**  
If the form should represent a different identity, render it with a key based on the user ID. This intentionally creates a new component instance.

**Q11. What is the difference between render and commit?**  
Render calculates the next UI and can be restarted. Commit applies the chosen changes to the DOM or other host environment.

**Q12. When should state be lifted up?**  
When multiple components need coordinated access to the same state. Move it to their nearest common owner and pass values and callbacks down.

## 10. Practical Exercises
1. Implement a counter with a button that increments by three using updater functions.
2. Build a cart and calculate its total from the item state.
3. Update a nested user profile immutably.
4. Create a form that resets when its record ID changes using a key.
5. Refactor redundant loading/success/error booleans into a single status model.

## 11. Key Takeaways
- State is a render snapshot and setters schedule updates.
- Functional updates correctly compose queued changes.
- Immutable updates preserve predictable identity.
- Derive values instead of storing redundant copies.
- Component identity determines state preservation and reset behavior.

## Further Reading
- [State: A Component's Memory](https://react.dev/learn/state-a-components-memory)
- [Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)
- [Updating Objects in State](https://react.dev/learn/updating-objects-in-state)
- [Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
