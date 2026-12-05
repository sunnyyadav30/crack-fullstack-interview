# Chapter 03: Props, Events and Component Communication

## Learning Objectives
- Pass data and JSX between components using props.
- Handle user interactions with event handlers.
- Understand one-way data flow and lifting state up.
- Choose composition or Context when prop chains become difficult.

## 1. Beginner: Props

Props are read-only inputs passed from a parent component to a child. A component should not mutate its props.

```jsx
function UserCard({ name, role = "Member" }) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{role}</p>
    </article>
  );
}

function App() {
  return <UserCard name="Ada" role="Engineer" />;
}
```

Props can contain strings, numbers, objects, arrays, functions, and React nodes. Default parameter values are a clear way to provide defaults for missing or undefined props.

### The children prop
Nested JSX is received through `children`:
```jsx
function Panel({ title, children }) {
  return (
    <section>
      <h2>{title}</h2>
      <div>{children}</div>
    </section>
  );
}
```
This enables flexible composition without requiring a component to know the exact structure of its content.

## 2. Intermediate: Events and Callback Communication

### Event handling
```jsx
function SaveButton({ onSave }) {
  function handleClick(event) {
    event.preventDefault();
    onSave();
  }

  return <button onClick={handleClick}>Save</button>;
}
```

Pass a function reference such as `onClick={handleClick}`; do not call it during render with `onClick={handleClick()}`. Event handlers are where user-triggered side effects and state updates usually belong.

React event objects expose normalized event properties. Use `preventDefault()` to prevent a browser default action and `stopPropagation()` to stop bubbling when appropriate. Do not use these methods reflexively; event propagation is often useful.

### Child-to-parent communication
Data generally flows down. A child can notify its parent by calling a callback supplied as a prop.

```jsx
function SearchBox({ onSearch }) {
  const [query, setQuery] = useState("");

  return (
    <form onSubmit={event => {
      event.preventDefault();
      onSearch(query);
    }}>
      <input value={query} onChange={event => setQuery(event.target.value)} />
      <button>Search</button>
    </form>
  );
}
```

The example assumes `useState` is imported from React. The parent owns the search result or shared state; the child reports the user's intent.

## 3. Advanced: One-Way Data Flow and Lifting State Up

When two sibling components need the same state, move that state to their closest common parent and pass values and callbacks down.

```mermaid
flowchart TD
  P[Parent owns selected tab]
  P --> A[TabButtons receive value and onChange]
  P --> B[TabPanel receives selected tab]
  A -->|user event calls callback| P
  P -->|new props| B
```

This creates a single source of truth. The parent coordinates state; children remain focused on presentation and interaction.

### Controlled and uncontrolled components
- **Controlled input:** React state supplies its value and an event handler updates it.
- **Uncontrolled input:** the DOM maintains its current value; a ref or form submission can read it.

Neither is universally superior. Controlled inputs are useful when UI must respond to each value change; uncontrolled inputs can be simpler for certain forms and integrations.

## 4. Expert: Composition Before Global State

Avoid passing unrelated props through many layers just because an intermediate component sits between the owner and consumer. Options include:
- Pass JSX as `children` or another slot prop.
- Move the component that needs data closer to its owner.
- Use Context when many distant descendants genuinely need the same information.

Composition often preserves explicit dependencies better than introducing global state. Context is covered in depth later.

## 5. Real-World Applications
- Reusable buttons that receive action callbacks.
- Search filters that report user selections to a parent.
- Dialog components that accept custom body content.
- Tab groups where the parent coordinates selected content.
- Controlled form fields with validation and live feedback.

## 6. Advantages and Trade-offs
- Props make dependencies explicit, but long prop chains can become noisy.
- Callback props support clear child-to-parent notifications, but callback contracts need careful design.
- Controlled inputs provide immediate synchronization, but require state updates.
- Uncontrolled inputs reduce state wiring, but are less suitable when each keystroke must affect other UI.

## 7. Best Practices
- Treat props as immutable inputs.
- Name callback props with intent, such as `onSave` or `onSelect`.
- Keep event handlers separate from render expressions when logic grows.
- Lift state only to the nearest common owner that needs it.
- Prefer composition before adding Context.
- Use semantic HTML elements and accessible labels for interactive controls.

## 8. Common Mistakes
- Mutating an object or array received through props.
- Calling an event handler while rendering instead of passing it.
- Keeping duplicate copies of shared state in siblings.
- Lifting all state to the application root unnecessarily.
- Using Context to avoid every prop, even when dependencies are local.
- Forgetting to prevent default form submission when handling it manually.

## 9. Interview Questions and Answers

**Q1. What are props in React?**  
Props are read-only inputs passed from a parent to a child component. They let a parent configure a child's output and behavior.

**Q2. Can a child component modify its props?**  
No. A child should treat props as immutable. If data needs to change, the owner should update state and pass the new value down.

**Q3. What is the `children` prop?**  
It contains the React nodes nested between a component's opening and closing JSX tags. It supports flexible composition.

**Q4. How does a child communicate with a parent?**  
The parent passes a callback prop. The child calls it with information about the event or user intent.

**Q5. What is one-way data flow?**  
Data and state values flow from owners to descendants through props or Context. Descendants request changes by calling callbacks or dispatching actions.

**Q6. What is lifting state up?**  
Moving shared state to the closest common ancestor of components that need to read or update it, then passing values and callbacks down.

**Q7. Controlled vs uncontrolled inputs?**  
A controlled input gets its value from React state and updates through an event handler. An uncontrolled input keeps its current value in the DOM and can be read through a ref or form APIs.

**Q8. Why should event handlers be passed as functions?**  
React needs a function to call when the event occurs. Calling it during render executes it immediately and passes its return value instead.

**Q9. What is the difference between `preventDefault` and `stopPropagation`?**  
`preventDefault` cancels the browser's default action. `stopPropagation` prevents the event from continuing through the propagation path.

**Q10. When should you use Context instead of props?**  
When information is needed by many descendants at different depths and passing it through intermediate components becomes cumbersome. Context is not automatically the best place for every state value.

**Q11. How would you design a reusable modal component?**  
Expose explicit props for open state and close behavior, accept content through `children`, manage focus and keyboard behavior accessibly, and keep domain-specific content outside the generic modal shell.

**Q12. Why is duplicate state across sibling components problematic?**  
The copies can diverge and require synchronization. A single owner with props and callbacks provides a clear source of truth.

## 10. Practical Exercises
1. Build a reusable `Button` component with `variant`, `disabled`, and `onClick` props.
2. Create a `Card` component that renders arbitrary children.
3. Build a search box whose child reports submitted queries to its parent.
4. Create sibling components that share selected-tab state through a common parent.
5. Implement both controlled and uncontrolled versions of a simple form and compare them.

## 11. Key Takeaways
- Props are read-only inputs and form the foundation of component composition.
- Callback props let children communicate user intent upward.
- Shared state belongs in the nearest common owner.
- Composition is often clearer than deep prop drilling or premature global state.
- Choose controlled and uncontrolled form patterns based on the interaction requirements.

## Further Reading
- [Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [Passing JSX as Children](https://react.dev/learn/passing-props-to-a-component#passing-jsx-as-children)
- [Responding to Events](https://react.dev/learn/responding-to-events)
- [Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
