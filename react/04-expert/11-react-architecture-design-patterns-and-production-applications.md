# Chapter 11: React Architecture, Design Patterns and Production Applications

## Learning Objectives
- Structure a React application around features and responsibilities.
- Design component APIs through composition and custom Hooks.
- Integrate APIs, forms, validation, and error states safely.
- Test behavior at unit, integration, and end-to-end levels.
- Apply accessibility and production delivery practices.

## 1. Beginner: Application Structure

A small app can start with a few components. As it grows, organize related code by feature and responsibility rather than creating a folder for every possible abstraction.

```text
src/
  app/
    App.jsx
    routes.jsx
  features/
    users/
      components/
      hooks/
      api/
      userSchemas.js
    orders/
      components/
      api/
  shared/
    components/
    hooks/
    lib/
  main.jsx
```

This is one possible structure, not a React convention. Choose boundaries that reflect ownership, reuse, and team workflow.

### Component responsibilities
- Page/route components coordinate feature-level composition.
- Feature components implement product-specific UI.
- Shared components provide stable, reusable UI primitives.
- Custom Hooks encapsulate reusable stateful behavior.
- API modules isolate network details from rendering.

## 2. Intermediate: Component Design Patterns

### Composition
Prefer composing smaller components and passing children/slots over inheritance or giant configuration objects.

### Compound components
A group of components can share a common parent/context to create an expressive API such as `<Tabs><Tabs.List>...</Tabs.List><Tabs.Panel>...</Tabs.Panel></Tabs>`. Keep ownership and accessibility behavior clear.

### Controlled and uncontrolled APIs
A reusable component may support controlled mode (parent supplies value and change callback) or uncontrolled mode (component manages internal state). Document the contract and avoid maintaining conflicting internal and external values.

### Custom Hooks
Use custom Hooks to share behavior such as subscriptions, URL state, or form interactions. A custom Hook shares logic; each call has its own Hook state unless it subscribes to a shared source.

## 3. Advanced: API, Forms and Runtime Validation

### API boundaries
Treat network responses as untrusted data. Parse JSON as unknown and validate it with runtime checks or a schema library before relying on its shape.

```jsx
async function loadUser(id, signal) {
  const response = await fetch(`/api/users/${id}`, { signal });
  if (!response.ok) throw new Error("Could not load user");
  const data = await response.json();
  return UserSchema.parse(data);
}
```

React does not dictate one data-fetching library. Framework loaders, query/cache libraries, server components, or direct fetch integrations may be appropriate. Choose based on caching, invalidation, server rendering, and mutation requirements.

### Form architecture
- Use semantic form controls and labels.
- Choose controlled/uncontrolled inputs based on interaction needs.
- Validate client-side for usability and server-side for correctness/security.
- Model pending, success, and error states explicitly.
- Consider React 19 Actions and form APIs where supported.

## 4. Expert: Testing, Accessibility and Delivery

### Testing strategy
- **Unit:** pure reducers, utilities, and domain functions.
- **Component/integration:** render components and interact as a user would.
- **End-to-end:** verify critical workflows in a browser.
- Prefer observable behavior over implementation details such as internal state or Hook call counts.

React Testing Library encourages tests that resemble user interactions. Use `act` (often wrapped by testing utilities) to ensure updates are processed before assertions.

### Accessibility
- Use semantic HTML first.
- Associate labels with controls.
- Ensure keyboard access and visible focus.
- Manage dialog focus and restore it on close.
- Announce meaningful status/error updates.
- Test with keyboard and assistive technology, not only snapshots.

### Production readiness
- Run lint, type checks, unit/integration tests, and production builds in CI.
- Validate environment configuration and API payloads.
- Monitor errors, performance, and Core Web Vitals.
- Keep dependencies and React versions supported.
- Avoid shipping secrets in client bundles.
- Use framework capabilities for server rendering and routing when required.

## 5. Real-World Applications
- Feature-oriented e-commerce frontend.
- Admin portal with shared navigation and access-controlled routes.
- Form-heavy workflows with validation and pending states.
- Design system with accessible compound components.
- Large team monorepo with independently owned feature modules.

## 6. Trade-offs
- Feature-based organization improves ownership but can duplicate some shared utilities.
- Compound components create expressive APIs but require context and accessibility expertise.
- Shared global state can reduce prop passing but increases coupling.
- Runtime schemas add validation cost but protect trust boundaries.
- End-to-end tests give workflow confidence but are slower and more brittle than focused tests.

## 7. Best Practices
- Organize around features and stable responsibilities.
- Prefer composition and explicit props.
- Keep business logic testable outside rendering where possible.
- Validate untrusted API data at runtime.
- Test user-visible behavior and critical workflows.
- Build accessible components with semantic HTML.
- Keep authorization on the server; hiding a UI control is not access control.

## 8. Common Mistakes
- Creating abstractions before repeated needs are understood.
- Building a generic component with dozens of boolean props.
- Sharing backend database models directly with UI components.
- Trusting TypeScript types as runtime API validation.
- Testing private implementation details instead of behavior.
- Ignoring keyboard interaction and focus management.
- Treating client-side route guards as security.

## 9. Interview Questions and Answers

**Q1. How would you structure a large React application?**  
Use clear feature boundaries, colocate related components/hooks/API code, keep shared UI and utilities focused, and establish stable app-level routing and providers. Structure should reflect ownership and change patterns rather than dogmatic folder rules.

**Q2. What is component composition?**  
Building complex UI by combining smaller components and passing content through props/children instead of relying on inheritance or one highly configurable component.

**Q3. What is a compound component pattern?**  
A set of related components that share state/context and expose a declarative API, such as Tabs with List, Trigger, and Panel subcomponents.

**Q4. What is the difference between controlled and uncontrolled component APIs?**  
Controlled components receive their current value and change callback from the parent. Uncontrolled components manage their own state and may expose an initial/default value or ref-based access.

**Q5. How should a React app handle API response types?**  
Treat payloads as untrusted, validate them at runtime, map them into domain/UI models, and model loading, success, and error states explicitly.

**Q6. Should frontend and backend share the same domain models?**  
Not automatically. Share stable API contracts or generated schemas when useful, but avoid coupling UI code to internal database or domain implementation details.

**Q7. How do you test React components?**  
Render them, interact through accessible user-facing controls, and assert visible behavior. Use unit tests for pure logic and end-to-end tests for critical workflows.

**Q8. What is the principle behind React Testing Library?**  
Tests should resemble how users interact with the application and query elements by accessible roles, labels, and text rather than implementation details.

**Q9. What is the purpose of act?**  
It ensures React updates related to a unit of interaction are processed before assertions. Many testing utilities wrap it automatically.

**Q10. How do you make a custom dialog accessible?**  
Use dialog semantics, manage focus on open, trap focus when modal, support Escape where appropriate, restore focus on close, provide an accessible name, and prevent background interaction according to modal behavior.

**Q11. Is hiding an admin button sufficient authorization?**  
No. Client UI can be modified. The server must authenticate and authorize every protected operation.

**Q12. How would you avoid overengineering shared components?**  
Start with a concrete use case, extract only stable repeated behavior, keep the API small, and avoid speculative flags or generic abstractions that make callers harder to understand.

**Q13. What belongs in a custom Hook?**  
Reusable stateful behavior or synchronization logic with a coherent purpose. A custom Hook should expose a useful contract and clean up any external subscriptions it creates.

**Q14. What should a React CI pipeline include?**  
Dependency installation, linting, type checking, tests, production build, and appropriate security/dependency checks. Add browser-level tests for critical user journeys.

## 10. Practical Exercises
1. Organize a small storefront by feature and shared UI.
2. Build a compound Tabs component with keyboard-accessible behavior.
3. Create an API module that validates an unknown response at runtime.
4. Write component tests using roles and user interactions.
5. Implement an accessible modal with focus handling.
6. Add CI commands for lint, type check, tests, and production build.

## 11. Key Takeaways
- Architecture should reflect feature ownership and change boundaries.
- Composition and custom Hooks provide reusable behavior without inheritance.
- Runtime validation is necessary at untrusted boundaries.
- Test behavior, not internal implementation details.
- Accessibility and server-side authorization are production requirements.

## Further Reading
- [Thinking in React](https://react.dev/learn/thinking-in-react)
- [Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [React Accessibility](https://react.dev/learn)
