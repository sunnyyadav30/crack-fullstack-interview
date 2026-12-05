# Chapter 05: Accessible Interactive Components and React

## Learning Objectives

- Design reusable accessible components with stable semantic contracts.
- Implement accessible dialogs, tabs, accordions, menus, and async feedback.
- Understand React-specific accessibility risks caused by rendering and state changes.
- Manage focus across conditional rendering and route transitions.
- Avoid common component-library anti-patterns.
- Test components at both unit and user-workflow levels.

## 1. Accessibility as a Component Contract

A reusable component should define more than props and visual states. Its contract includes:
- Semantic element and role.
- Accessible name source.
- Supported states and their meaning.
- Keyboard interactions.
- Focus entry, movement, and exit.
- Error and status announcements.
- Expected behavior when content changes.

For example, a dialog component must define its accessible name, initial focus strategy, Escape behavior, modal semantics, focus containment, and restoration target. If these behaviors are not part of the component contract, every product team may implement them differently.

## 2. React Fundamentals That Affect Accessibility

### 2.1 Declarative state and semantic state

React state should be the source of truth for dynamic ARIA attributes. Do not update visual content in one place and ARIA state imperatively elsewhere.

```tsx
import { useState } from "react";

export function Disclosure() {
  const [open, setOpen] = useState(false);
  const panelId = "shipping-details";

  return (
    <section>
      <h2>
        <button
          type="button"
          aria-expanded={open}
          aria-controls={panelId}
          onClick={() => setOpen(value => !value)}
        >
          Shipping details
        </button>
      </h2>
      <div id={panelId} hidden={!open}>
        Orders usually ship within two business days.
      </div>
    </section>
  );
}
```

The visual panel, `aria-expanded`, and `hidden` attribute all derive from the same state. This prevents a common bug where a screen reader hears "collapsed" while the panel is visible.

### 2.2 Stable IDs

Use React's `useId` to associate labels, descriptions, and controls in reusable components. Do not generate IDs randomly during render or use array indexes when list items can reorder.

```tsx
import { useId } from "react";

function EmailField() {
  const id = useId();
  return (
    <div>
      <label htmlFor={id}>Email address</label>
      <input id={id} type="email" autoComplete="email" />
    </div>
  );
}
```

For server rendering, use the same React tree and hydration assumptions so generated IDs remain consistent. Do not use useId as a list key; list keys should come from stable data identity.

## 3. Accessible Component Patterns

### 3.1 Accordion / disclosure

Use a native button for the trigger and synchronize `aria-expanded` with visibility. The panel relationship can be expressed with `aria-controls`. If the content is simple, native `details` and `summary` may be sufficient.

### 3.2 Tabs

Tabs are a composite widget, not just styled buttons. A complete implementation needs:
- A tablist with an accessible name when context is unclear.
- Tabs with stable IDs and `aria-controls`.
- One selected tab represented by `aria-selected="true"`.
- Associated tabpanel with `aria-labelledby`.
- A defined arrow-key and activation model.
- Correct tabIndex so the widget has an expected Tab sequence.

Automatic activation is appropriate when switching panels is immediate. If activation causes noticeable latency, manual activation (arrows move focus; Enter/Space selects) may be preferable.

### 3.3 Dialogs

Prefer native `dialog` when it fits. For custom dialogs, do not assume `role="dialog"` alone makes the component modal or manages focus.

A production React dialog needs:
- An accessible name via heading or label.
- Modal semantics when it truly blocks background interaction.
- Initial focus chosen for the content and task.
- Focus containment while modal.
- Escape and explicit close behavior.
- Focus restoration after unmount.
- Background interaction suppression and scroll strategy.
- Nested-dialog and portal behavior defined.

Do not put focus on a tiny close icon by default if the user should first understand a long dialog. For destructive confirmations, focusing the safe action can reduce accidental activation.

### 3.4 Menus versus navigation

A site navigation dropdown often works best as a navigation landmark containing links and disclosure buttons. Do not apply `role="menu"` simply because a visual menu appears. The menu role implies desktop-application-style keyboard behavior and can make a simple navigation list harder to use.

### 3.5 Async actions

A button that starts a save operation should retain a meaningful name and communicate progress and completion. Avoid disabling a control in a way that unexpectedly removes focus. Use a status region for concise feedback, and prevent duplicate submission in application logic.

## 4. Focus Across React Rendering

### 4.1 Conditional rendering can destroy focus

If a focused element is removed by a state update, focus may be lost. Before changing the tree, determine where focus should go next.

Common cases:
- Closing a dialog: restore focus to the trigger.
- Deleting a row: focus the next row's action, previous row, or a summary.
- Changing routes: move focus to the new page heading or main region when appropriate.
- Showing validation errors: focus the error summary or first invalid field according to the form design.

### 4.2 useEffect and refs

Refs can focus an element after it appears. Use effects for synchronization with the DOM, not as a substitute for a clear focus policy.

```tsx
import { useEffect, useRef } from "react";

function Results({ heading }: { heading: string }) {
  const headingRef = useRef<HTMLHeadingElement>(null);

  useEffect(() => {
    headingRef.current?.focus();
  }, [heading]);

  return (
    <main>
      <h1 ref={headingRef} tabIndex={-1}>{heading}</h1>
      {/* Results */}
    </main>
  );
}
```

Only move focus when the user action changes context in a way that warrants it. Automatically focusing content on every render is disruptive. Coordinate route-level focus management with the routing framework and avoid competing effects.

### 4.3 Portals

React portals render content elsewhere in the DOM. A portal does not automatically make a dialog accessible. The component still needs correct semantics, focus handling, stacking behavior, and background interaction management. Test the actual DOM order and accessibility tree, not just the React component tree.

## 5. Component API Design

Prefer APIs that make correct usage straightforward.

Good component API characteristics:
- Accepts a visible label or explicit accessible name.
- Exposes descriptions and error text as structured props.
- Uses native HTML attributes where possible.
- Does not hide keyboard behavior behind undocumented handlers.
- Prevents contradictory state combinations.
- Has predictable focus and disabled semantics.

For example, a reusable field can accept `label`, `hint`, `error`, and native input props, then generate stable IDs and associations. Avoid a component that requires every consumer to manually invent ARIA IDs and remember to connect them.

Do not over-generalize. A universal "Clickable" component that can render a div, span, link, or button often makes semantics ambiguous. Prefer focused components such as Button, Link, Checkbox, and Dialog.

## 6. Testing React Accessibility

Use multiple layers:

1. **Static and lint checks:** catch invalid markup, missing names, and some unsafe patterns.
2. **Component tests:** assert roles, names, states, keyboard interactions, and focus.
3. **Browser tests:** verify real tab order, focus restoration, scrolling, and portal behavior.
4. **Assistive-technology tests:** evaluate complete tasks with representative screen readers.
5. **Regression checks:** run automated scans on critical routes and component examples.

Testing Library encourages queries based on user-perceived semantics:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { Disclosure } from "./Disclosure";

test("disclosure exposes and updates its expanded state", async () => {
  const user = userEvent.setup();
  render(<Disclosure />);

  const trigger = screen.getByRole("button", { name: /shipping details/i });
  expect(trigger).toHaveAttribute("aria-expanded", "false");

  await user.click(trigger);
  expect(trigger).toHaveAttribute("aria-expanded", "true");
  expect(screen.getByText(/business days/i)).toBeVisible();
});
```

A test that queries by role and name validates a useful part of the semantic contract. It does not replace keyboard and screen-reader testing in a browser.

## 7. Production Engineering Considerations

- Keep component behavior consistent across applications and teams.
- Version and document accessibility behavior as part of design-system APIs.
- Include accessibility acceptance criteria in product stories.
- Avoid regressions when refactoring DOM structure.
- Test loading, empty, error, disabled, and success states.
- Ensure localization does not break labels, focus, or layout.
- Treat user-generated content and rich text as untrusted content that still needs semantic review.
- Make accessibility checks part of pull-request and release workflows.

## 8. Common Mistakes and Best Practices

**Mistakes:** state and ARIA values diverge; IDs are unstable; custom dialogs omit focus containment; route changes leave focus behind; role=menu is applied to ordinary navigation; tests assert implementation details rather than user-facing semantics; portals are assumed to handle accessibility automatically.

**Best practices:** make semantics a first-class component API; derive ARIA state from React state; use useId for associations; define keyboard and focus contracts; test role/name/state and real browser behavior; include all component states in the design system.

## 9. Interview Questions and Answers

### Q1. How can React state cause accessibility bugs?
If visual state and ARIA attributes are updated separately, they can become inconsistent. Derive visibility, selected state, expanded state, and accessible feedback from the same source of truth.

### Q2. Why use React useId?
It creates stable IDs for associating labels, descriptions, and controls in reusable components. It is not intended as a list key and should not be replaced with random IDs generated during render.

### Q3. Does a React portal make a dialog accessible?
No. A portal changes where DOM nodes are mounted. The dialog still needs a name, modal behavior, focus management, keyboard handling, background suppression, and focus restoration.

### Q4. How should focus be handled after route navigation?
For client-side navigation that changes page context, move focus to a logical new-page target such as the main heading or main region, and ensure the document title is updated. Avoid moving focus for every minor state update.

### Q5. What is the difference between automatic and manual tab activation?
With automatic activation, arrow-key focus also selects and displays the tab. With manual activation, arrows move focus and Enter or Space activates the tab. Manual activation is useful when panel activation has noticeable latency.

### Q6. Why is role=menu often wrong for website navigation?
The menu role implies a specialized keyboard interaction model. A normal site navigation region containing links and disclosure buttons is usually more predictable and requires less custom behavior.

### Q7. How do you test an accessible React component?
Test semantic role, accessible name, state changes, keyboard behavior, and focus. Use component tests for logic, browser tests for real DOM behavior, and screen-reader testing for complete workflows.

### Q8. What happens when React removes the focused element?
The browser may move focus to the document body or another fallback. The component or workflow should deliberately place focus on a logical successor or restore it to the invoking control.

### Q9. What belongs in a design-system accessibility contract?
Roles, names, states, keyboard interactions, focus entry and exit, announcements, disabled behavior, and expected behavior for loading, error, and empty states.

### Q10. How would you prevent accessibility regressions in a component library?
Document behavior, test semantics and keyboard interactions, add automated checks to CI, maintain browser-level examples, and manually validate representative components with assistive technology.

## 10. Practical Exercises

1. Build a reusable Field component with label, hint, error, required state, and generated IDs.
2. Implement a disclosure and tabs component with synchronized React state and ARIA attributes.
3. Build a dialog with initial focus, Escape handling, focus containment, and restoration.
4. Simulate route navigation and move focus to the new page heading without stealing focus on unrelated renders.
5. Add Testing Library tests for roles, names, states, keyboard activation, and error feedback.

## Key Takeaways

- Accessibility should be part of the component API and behavior contract.
- React state should drive both visual and semantic state.
- Conditional rendering and portals introduce focus-management concerns.
- Reusable components should make accessible usage the easiest usage.
- Role/name/state tests are useful, but browser and assistive-technology testing remain necessary.

## Further Reading

- [React: useId](https://react.dev/reference/react/useId)
- [React: Refs and the DOM](https://react.dev/learn/manipulating-the-dom-with-refs)
- [Testing Library: ByRole](https://testing-library.com/docs/queries/byrole/)
- [Testing Library: user-event](https://testing-library.com/docs/user-event/intro/)
- [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [React Aria](https://react-spectrum.adobe.com/react-aria/)

---
**Next chapter:** Browser Accessibility Internals and Testing.
