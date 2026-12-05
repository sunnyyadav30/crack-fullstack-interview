# Chapter 06: Effects, Refs and External System Synchronization

## Learning Objectives
- Explain Effects as synchronization with external systems.
- Write Effects with correct dependencies and cleanup.
- Distinguish Effects from event handlers and derived calculations.
- Use refs and Effect timing APIs safely, including React 19.2 `useEffectEvent`.

## 1. Beginner: What Is an Effect?

An Effect synchronizes a component with something outside React: a browser API, subscription, timer, network connection, or third-party widget. It is not a general mechanism for sequencing application logic.

```jsx
import { useEffect } from "react";

function ChatRoom({ roomId }) {
  useEffect(() => {
    const connection = createConnection(roomId);
    connection.connect();

    return () => connection.disconnect();
  }, [roomId]);

  return <h1>Room: {roomId}</h1>;
}
```

The setup runs after commit when dependencies change. Cleanup runs before the Effect is set up again with new dependencies and when the component is removed.

## 2. Intermediate: Dependencies and Cleanup

Every reactive value (props, state, and variables/functions declared in the component body) read by an Effect generally belongs in its dependency list. Dependencies are compared using `Object.is`.

```jsx
useEffect(() => {
  const connection = createConnection(serverUrl, roomId);
  connection.connect();
  return () => connection.disconnect();
}, [serverUrl, roomId]);
```

Do not silence dependency warnings to force an Effect to run once. Restructure the code: move constants outside the component, create objects inside the Effect, or separate non-reactive event logic where appropriate.

### Cleanup
Cleanup should undo the setup: unsubscribe, disconnect, clear a timer, abort a request, or ignore a stale result.

```jsx
useEffect(() => {
  let ignore = false;

  fetchUser(userId).then(data => {
    if (!ignore) setUser(data);
  });

  return () => { ignore = true; };
}, [userId]);
```

For fetch APIs, an `AbortController` is often appropriate. The key principle is that an obsolete request must not overwrite the result for the current identity.

## 3. Advanced: Effects vs Events and Derived Data

Use event handlers for work caused by a specific user interaction. Use Effects to keep an external system synchronized with rendered state.

Avoid:
```jsx
useEffect(() => {
  setFullName(firstName + " " + lastName);
}, [firstName, lastName]);
```
Prefer calculating `fullName` during render. Avoid Effects that merely respond to a button click; call the action from the handler.

### Refs
`useRef` returns a stable object with a mutable `current` property. Changing it does not cause rendering.

```jsx
const inputRef = useRef(null);

function focusInput() {
  inputRef.current?.focus();
}

return <><input ref={inputRef} /><button onClick={focusInput}>Focus</button></>;
```

Use refs for DOM access, timer IDs, or mutable values that do not determine UI. Do not read/write refs during render except for initialization patterns allowed by the docs.

### Effect timing
- `useEffect`: post-commit synchronization; often after paint for non-interaction updates.
- `useLayoutEffect`: runs before paint after DOM mutations; use for measurements or visual correction that must avoid flicker.
- `useInsertionEffect`: specialized for style insertion by CSS-in-JS libraries.

## 4. Expert: React 19.2 useEffectEvent

`useEffectEvent` creates a function for non-reactive logic called from an Effect. It can read the latest props and state without making those values dependencies that re-connect the external system.

```jsx
import { useEffect, useEffectEvent } from "react";

function ChatRoom({ roomId, muted }) {
  const onConnected = useEffectEvent(() => {
    if (!muted) showNotification("Connected");
  });

  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on("connected", onConnected);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]);

  return <p>Connected to {roomId}</p>;
}
```

Important constraints:
- Effect Events are called from Effects or other Effect Events.
- Do not call them from click handlers or pass them to child components.
- Do not use them to hide values that should cause synchronization.
- Do not add the returned Effect Event to the Effect dependency list.

## 5. Real-World Applications
- WebSocket subscriptions keyed by room ID.
- Timers and browser event listeners.
- Measuring an element before paint.
- Synchronizing a map, video player, or chart library.
- Fetching data while preventing stale results from replacing current UI.

## 6. Trade-offs
- Effects integrate external systems but introduce lifecycle and cleanup complexity.
- Refs enable imperative integration but bypass normal reactive rendering.
- Layout Effects avoid flicker but block paint and can hurt responsiveness.
- Effect Events avoid unnecessary reconnection for non-reactive reads, but misuse can conceal real dependencies.

## 7. Best Practices
- Ask whether an external system is actually being synchronized before adding an Effect.
- Include all reactive dependencies and restructure code rather than suppressing lint.
- Make setup/cleanup symmetrical and safe to repeat.
- Abort or ignore stale async work.
- Use refs for non-rendering values and DOM handles.
- Reserve layout/insertion Effects for specialized timing needs.
- Use `useEffectEvent` only for logic called from an Effect.

## 8. Common Mistakes
- Using an Effect to derive values or handle a click.
- Omitting dependencies to force "run once" behavior.
- Creating unstable objects/functions in dependencies unnecessarily.
- Forgetting cleanup for subscriptions and timers.
- Updating state from stale network responses.
- Using `useLayoutEffect` for ordinary data fetching.
- Calling an Effect Event from an event handler.

## 9. Interview Questions and Answers

**Q1. What is the purpose of useEffect?**  
It synchronizes a component with an external system after React commits UI. It is not intended for every calculation or state-to-state transformation.

**Q2. What are Effect dependencies?**  
They are the reactive values read by the Effect. React compares them with `Object.is` and re-runs setup when a dependency changes.

**Q3. When does cleanup run?**  
Before setup runs again with changed dependencies and when the component is removed. In development Strict Mode, React also performs an extra setup/cleanup cycle to expose missing cleanup.

**Q4. What is the difference between an Effect and an event handler?**  
An event handler runs because a specific interaction occurred. An Effect keeps an external system synchronized with the component's current rendered state.

**Q5. Why should derived state usually not be updated in an Effect?**  
It creates an extra render and synchronization path. Calculate the value during render from existing props/state instead.

**Q6. How do you prevent stale fetch results?**  
Abort obsolete requests with `AbortController` where possible or use a cleanup flag to ignore responses that no longer correspond to the current request.

**Q7. What is the difference between useEffect and useLayoutEffect?**  
`useLayoutEffect` runs after DOM mutations but before paint, useful for layout measurement and correction. `useEffect` is the default for synchronization that does not need to block paint.

**Q8. What is useRef used for?**  
It stores a mutable value that persists between renders without triggering a render when changed, often a DOM node or timer identifier.

**Q9. Why does changing ref.current not re-render?**  
A ref is a stable mutable object outside React's state update mechanism. React does not subscribe to its `current` property.

**Q10. What is useInsertionEffect for?**  
It is a specialized timing hook mainly for CSS-in-JS libraries to insert styles before layout Effects. Most application code should not need it.

**Q11. What problem does useEffectEvent solve in React 19.2?**  
It separates non-reactive logic called from an Effect so that it can read the latest props/state without causing the Effect's external connection to restart.

**Q12. Can an Effect Event be passed to a child or called from a click handler?**  
No. Effect Events are intended to be called from Effects or other Effect Events in the same component.

**Q13. Why does Strict Mode run an extra Effect setup/cleanup cycle in development?**  
To reveal Effects whose cleanup does not correctly undo setup. Correct Effects should tolerate repeated setup and cleanup.

**Q14. How would you subscribe to a WebSocket when roomId changes but notification preferences change independently?**  
Make the connection Effect depend on roomId and use an Effect Event for notification logic that needs the latest preference without reconnecting. Keep true connection inputs as dependencies.

## 10. Practical Exercises
1. Subscribe to and clean up a browser online/offline event.
2. Build a chat connection Effect that reconnects when roomId changes.
3. Fetch data for a selected user and prevent stale responses.
4. Measure a tooltip with `useLayoutEffect` and compare visual behavior with `useEffect`.
5. Refactor an Effect that derives full name into a render-time calculation.
6. Add a React 19.2 Effect Event for a notification preference and ensure it is only called from the Effect.

## 11. Key Takeaways
- Effects synchronize React with external systems.
- Dependencies describe reactive inputs; cleanup reverses setup.
- Event handlers handle interactions; render calculates derived UI.
- Refs hold mutable non-rendering values.
- `useEffectEvent` (React 19.2) separates non-reactive Effect logic without hiding real dependencies.

## Further Reading
- [Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [useEffect](https://react.dev/reference/react/useEffect)
- [useRef](https://react.dev/reference/react/useRef)
- [useEffectEvent](https://react.dev/reference/react/useEffectEvent)
