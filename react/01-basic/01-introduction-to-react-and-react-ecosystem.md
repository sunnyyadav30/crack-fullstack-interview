# Chapter 01: Introduction to React and the React Ecosystem

## Learning Objectives
- Explain React's purpose and declarative, component-based model.
- Distinguish React from a full application framework.
- Understand React, React DOM, JSX, the root, and the development toolchain.
- Start a modern React project without relying on deprecated setup instructions.

## 1. Beginner: What Is React?

React is a JavaScript library for building user interfaces from reusable components. A component describes what UI should look like for a given input (props, state, and context). React coordinates updates when that input changes.

React is **declarative**: describe the desired UI, and React manages the process of updating the DOM. This differs from imperative code that manually queries and mutates DOM nodes for each state change.

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}</h1>;
}

function App() {
  return <Greeting name="Ada" />;
}
```

### Problems React helps solve
- Coordinating UI changes as application data changes.
- Reusing UI and behavior through components.
- Managing nested UI relationships and state ownership.
- Keeping rendering logic close to the data that determines it.

React does not automatically solve routing, server rendering, data fetching, authentication, or global state architecture. Those needs are addressed through browser APIs, libraries, or frameworks.

### React vs JavaScript and other tools
JavaScript is the language. React is a library written for JavaScript applications. React is not a replacement for HTML, CSS, or the browser DOM.

A framework such as Next.js builds on React and supplies additional application-level conventions and capabilities. Other UI libraries/frameworks make different trade-offs in rendering, reactivity, tooling, and ecosystem.

## 2. Intermediate: React Runtime and Project Setup

### React and React DOM
- `react` provides component APIs, Hooks, and core React behavior.
- `react-dom` integrates React with the browser DOM, including `createRoot` and DOM-specific APIs.
- JSX is syntax transformed by the build tool into React element creation calls; JSX itself is not HTML.

Typical browser entry:
```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

The root is the boundary where React manages a DOM subtree. In modern client applications, use `createRoot`; server-rendered HTML is attached using `hydrateRoot` instead.

### Creating a project
For a learning app, use a maintained build tool such as Vite:
```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

For production applications that need routing, server rendering, data loading, or server components, consider a React framework. Create React App is deprecated for new projects; do not use it as the default setup recommendation.

### Typical structure
```text
src/
  components/
  features/
  App.jsx
  main.jsx
index.html
package.json
vite.config.js
```
This is an example, not a mandatory React structure. Organize around product features as an application grows.

## 3. Advanced: React's Mental Model

### UI as a function of state
Conceptually, rendering can be understood as:
```text
UI = render(props, state, context)
```
A render calculates a description of the UI. It should be pure: same inputs produce the same JSX, without changing external state.

### Component tree
```mermaid
flowchart TD
  A[App] --> B[Header]
  A --> C[Main]
  A --> D[Footer]
  C --> E[Search]
  C --> F[ProductList]
  F --> G[ProductCard]
  F --> H[ProductCard]
```

React builds and updates a tree of elements/components. It reconciles the new description with the previous one and commits necessary host changes. Do not assume every render causes every DOM node to be recreated.

### React is not the Virtual DOM alone
The Virtual DOM is a simplified popular description of React's element descriptions and reconciliation. Modern React also includes scheduling, Fiber, Suspense, transitions, server rendering, and other behavior. Learning only "Virtual DOM is faster than DOM" is an incomplete and often misleading explanation.

## 4. Expert: Choosing the Right React Runtime

- **Client rendering:** React mounts into a browser DOM root.
- **Hydration:** React attaches behavior to server-generated HTML; the initial client output must match the server output.
- **Server rendering:** React can generate HTML on the server. Frameworks coordinate routing, data, streaming, and caching.
- **Server Components:** a component model for rendering some components on the server; support depends on the framework/build environment.
- **React DOM:** browser-specific integration, not the same package as the core React API.

Choose an application framework when the application needs integrated routing, server rendering, data loading, or deployment conventions. A client-only setup can be appropriate for embedded widgets, prototypes, or apps with an existing platform.

## 5. Real-World Applications
- Dashboards with reusable cards, filters, and data tables.
- E-commerce product catalogs and checkout flows.
- Internal tools with complex forms and role-aware UI.
- Interactive portions of otherwise server-rendered websites.
- Design systems that share accessible components across products.

## 6. Advantages and Trade-offs

| Strength | Trade-off |
|---|---|
| Component reuse and composition | Requires deliberate component boundaries |
| Declarative UI | Requires learning render/state mental models |
| Large ecosystem | Choice overload and dependency maintenance |
| Flexible library | Routing and application architecture need other tools |
| Incremental adoption | Mixing imperative DOM ownership with React can be difficult |

## 7. Best Practices
- Learn the modern React mental model from the official Learn section.
- Prefer function components and Hooks for new code.
- Use a maintained build tool or a framework suited to the application.
- Keep render logic pure and avoid manual DOM mutation inside React-managed subtrees.
- Use Strict Mode during development to reveal unsafe patterns.
- Treat framework-specific behavior as framework behavior, not a universal React feature.

## 8. Common Mistakes
- Calling React a complete framework.
- Assuming JSX is HTML parsed directly by the browser.
- Assuming React automatically fetches data or manages routes.
- Starting new projects with deprecated Create React App instructions.
- Believing Virtual DOM automatically makes every UI faster.
- Mixing direct DOM mutation with React ownership of the same nodes.

## 9. Interview Questions and Answers

**Q1. What is React?**  
React is a JavaScript library for building user interfaces using reusable components. Components describe UI based on props, state, and context.

**Q2. Is React a framework or a library?**  
React is primarily a UI library. Routing, data loading, server rendering, and application conventions are commonly supplied by frameworks or additional libraries.

**Q3. What does declarative UI mean?**  
You describe the desired UI for current data; React determines the updates needed. Imperative code instead describes each DOM operation explicitly.

**Q4. What is the difference between React and React DOM?**  
The `react` package provides core component and Hook APIs. `react-dom` provides browser DOM integration, including mounting and hydration.

**Q5. What is JSX?**  
JSX is a syntax extension that lets developers describe UI using XML-like expressions in JavaScript. A build tool transforms it into JavaScript calls; browsers do not execute JSX directly.

**Q6. What is a React component?**  
A reusable unit of UI, commonly a function that receives props and returns React nodes.

**Q7. What is a root in React?**  
A root is the entry point where React takes ownership of a DOM subtree. Client-rendered apps use `createRoot`; server-rendered markup uses `hydrateRoot`.

**Q8. Does React require a single-page application?**  
No. React can power an SPA, an embedded widget, or parts of a multi-page/server-rendered application.

**Q9. Is the Virtual DOM the reason React is fast?**  
That is an oversimplification. React uses element descriptions, reconciliation, scheduling, and selective commits. Performance depends on component design, data flow, browser work, and application behavior.

**Q10. What is Strict Mode?**  
A development-only tool that enables additional checks, such as extra renders and Effect setup/cleanup cycles, to expose impure rendering and missing cleanup. It does not change production behavior in the same way.

**Q11. When should you choose a React framework instead of a client-only setup?**  
When integrated routing, server rendering, data loading, server components, streaming, or deployment conventions are important. A client-only setup can remain appropriate for smaller or embedded experiences.

**Q12. Is React responsible for managing application data from an API?**  
React provides UI and state primitives. Fetching, caching, invalidation, and synchronization may be implemented with browser APIs, framework features, or dedicated data libraries.

## 10. Practical Exercises
1. Create a React app using Vite and identify its entry point, root element, and component tree.
2. Render a reusable `Greeting` component with different props.
3. Add Strict Mode and observe development behavior.
4. Explain the difference between `createRoot` and `hydrateRoot`.
5. Draw a component tree for a simple shopping cart.

## 11. Key Takeaways
- React builds UIs from components and describes them declaratively.
- React is a library; frameworks add application-level capabilities.
- JSX is transformed by tooling and is not browser-native HTML.
- Rendering, reconciliation, and DOM commit are distinct ideas.
- Modern React learning should start with function components and Hooks.

## Further Reading
- [Quick Start](https://react.dev/learn)
- [Creating a React App](https://react.dev/learn/creating-a-react-app)
- [React DOM Client](https://react.dev/reference/react-dom/client)
- [React Versions](https://react.dev/versions)
