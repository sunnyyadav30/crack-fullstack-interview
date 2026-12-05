# Chapter 02: Components, JSX and Rendering UI

## Learning Objectives
- Build reusable function components and compose them.
- Read and write JSX correctly.
- Render conditional content and collections with stable keys.
- Understand component purity and the render/commit distinction.

## 1. Beginner: Components and JSX

A function component is a JavaScript function whose name starts with a capital letter and which returns React nodes.

```jsx
function Welcome() {
  return <h1>Welcome to React</h1>;
}

function App() {
  return (
    <main>
      <Welcome />
      <p>Build interfaces with components.</p>
    </main>
  );
}
```

Components are composed by using one component inside another. Keep each component focused on a meaningful UI responsibility.

### JSX fundamentals
- Use `className` instead of HTML's `class`.
- Use camelCase for most DOM props, such as `onClick`.
- Embed JavaScript expressions inside braces.
- Return one parent node, or use a Fragment.
- Close tags and use explicit values for boolean attributes where appropriate.

```jsx
const user = { name: "Ada", online: true };

function Profile() {
  return (
    <>
      <h2>{user.name}</h2>
      <span>{user.online ? "Online" : "Offline"}</span>
    </>
  );
}
```

JSX expressions can contain values and expressions, but statements such as `if` cannot be placed directly inside braces. Use normal JavaScript around the JSX or conditional expressions.

## 2. Intermediate: Conditional and List Rendering

### Conditional rendering
```jsx
function Status({ isLoading, error, user }) {
  if (isLoading) return <p>Loading…</p>;
  if (error) return <p role="alert">{error}</p>;
  if (!user) return <p>No user found.</p>;
  return <h1>Hello, {user.name}</h1>;
}
```

Use `if`, ternary expressions, or logical AND depending on clarity. Be careful with `count && <Badge />`: when count is zero, React can render the number `0`. Use `count > 0 && ...` when a boolean condition is intended.

### Rendering lists and keys
```jsx
const products = [
  { id: "p1", name: "Keyboard" },
  { id: "p2", name: "Mouse" }
];

function ProductList() {
  return (
    <ul>
      {products.map(product => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

A key lets React match siblings across renders. Prefer stable IDs from the data. Array indexes are risky when items can be inserted, removed, or reordered. Keys are not passed as ordinary props; pass an ID separately if the component needs it.

### Fragments
Use `<>...</>` or `<Fragment>` to group children without an extra DOM element. The explicit Fragment form supports a key when rendering a list of grouped nodes.

## 3. Advanced: Render Purity and Component Identity

React may render a component more than once, pause or abandon render work, or render again with updated inputs. Rendering must therefore be pure: calculate JSX from inputs without mutating external values, starting timers, or performing network requests.

Bad:
```jsx
let visits = 0;
function Page() {
  visits++; // impure: changes external state during render
  return <p>{visits}</p>;
}
```

Better: represent information that affects UI as props or state and update it through event handlers or appropriate React APIs.

### Component identity
React associates state with a component's position and identity in the rendered tree. Changing a component's key or type can reset its state. Defining a component function inside another component can create a new component identity on each render; define component types at module scope unless there is a deliberate reason not to.

## 4. Expert: Rendering Model

```mermaid
flowchart TD
  A[Props or state update] --> B[Render phase]
  B --> C[Calculate next element tree]
  C --> D[Reconciliation]
  D --> E[Commit phase]
  E --> F[DOM mutations and layout effects]
  F --> G[Browser paint]
```

This is a conceptual model. Concurrent rendering means render work may be restarted or abandoned before commit. Do not put side effects in render because React cannot guarantee a render attempt will commit.

### Keys and state
Keys are not merely warning suppressors. They participate in identity. A stable key preserves the identity of a list item across reorderings; a changed key intentionally resets that subtree's state.

## 5. Real-World Applications
- Product grids with stable product IDs.
- Navigation menus with conditional active states.
- Loading, error, empty, and success UI.
- Reusable cards and layout components.
- Accessible alerts and status messages.

## 6. Advantages and Trade-offs
- JSX keeps markup and rendering logic close, but complex nested expressions can reduce readability.
- Composition encourages reuse, but over-fragmenting components adds indirection.
- Stable keys preserve identity, but require reliable identifiers in data.
- Conditional rendering is flexible, but nested ternaries can become difficult to maintain.

## 7. Best Practices
- Keep components pure and define component types at module scope.
- Use stable data IDs for list keys.
- Prefer clear early returns for multiple UI states.
- Extract repeated UI into components when it improves meaning and reuse.
- Use Fragments instead of unnecessary wrapper elements.
- Keep JSX expressions readable; move complex logic into named variables or functions.

## 8. Common Mistakes
- Starting component names with lowercase letters.
- Using array indexes as keys for mutable lists.
- Expecting `key` to appear in component props.
- Performing side effects during render.
- Defining nested component functions that reset child state.
- Rendering an unintended `0` through logical AND.
- Treating JSX as an HTML string.

## 9. Interview Questions and Answers

**Q1. What is a React component?**  
A reusable unit of UI, usually a function that receives props and returns React nodes.

**Q2. What is JSX?**  
A syntax extension for describing UI in JavaScript. Tooling transforms it into JavaScript; it is not parsed as HTML by the browser.

**Q3. Why must component names start with a capital letter?**  
JSX uses capitalization to distinguish user-defined components from built-in HTML tags. Lowercase names are treated as host elements.

**Q4. Why does a component return one parent element?**  
A component returns one React node value. A Fragment can group multiple sibling elements without adding a DOM wrapper.

**Q5. Why are keys important in lists?**  
Keys help React identify which sibling corresponds to which item between renders, preserving correct identity and state during insertions, removals, and reordering.

**Q6. Why should array indexes generally not be used as keys?**  
When order or membership changes, an index can point to a different logical item. React may then associate state or DOM with the wrong item.

**Q7. Does the key prop get passed to the child component?**  
No. Key is a special React hint. Pass the identifier through a separate prop if the child needs it.

**Q8. What is the difference between `&&` and a ternary for conditional rendering?**  
Logical AND renders the right expression when the condition is truthy; ternary explicitly chooses between two branches. A numeric zero on the left of `&&` can render as text.

**Q9. What does it mean for rendering to be pure?**  
Rendering should only calculate UI from current inputs and should not mutate external state or perform side effects. React may invoke rendering more than once.

**Q10. What is the difference between render and commit?**  
Render calculates the next UI description and can be restarted. Commit applies the selected changes to the host environment and runs relevant commit-phase work.

**Q11. Why should a component not be defined inside another component?**  
A new function identity is created on each parent render, so React may treat it as a different component type and reset its subtree state.

**Q12. How do keys affect component state?**  
A stable key preserves the identity of a matching item. Changing the key tells React it is a different component instance, resetting state for that subtree.

## 10. Practical Exercises
1. Build a profile card component using props and JSX.
2. Render a list of products with stable IDs and support sorting.
3. Add loading, error, empty, and success states to a list.
4. Reproduce and fix the `0 && <Badge />` rendering issue.
5. Use a changing key to intentionally reset a form and explain why it happens.

## 11. Key Takeaways
- Components are reusable functions that describe UI.
- JSX is JavaScript syntax transformed by tooling.
- Keys preserve identity across list updates.
- Render must be pure because React can render more than once or abandon work.
- Component type, position, and key influence state preservation.

## Further Reading
- [Your First Component](https://react.dev/learn/your-first-component)
- [Writing Markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
- [Conditional Rendering](https://react.dev/learn/conditional-rendering)
- [Rendering Lists](https://react.dev/learn/rendering-lists)
- [Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
