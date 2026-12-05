# Chapter 06: Browser Accessibility Internals and Testing

## Learning Objectives

- Trace how DOM, CSS, HTML semantics, and ARIA produce accessibility information.
- Explain accessible-name computation and platform accessibility APIs at a high level.
- Distinguish DOM tree, render tree, and accessibility tree.
- Use browser developer tools to inspect accessibility properties.
- Build a layered testing strategy with automation, keyboard, screen readers, and user tasks.
- Understand the limits of automated accessibility testing.

## 1. Browser Pipeline and Accessibility

The browser transforms source documents into structures used for layout, painting, interaction, and assistive technology. The DOM is only one representation.

```mermaid
flowchart TD
  A[HTML] --> B[DOM]
  C[CSS] --> D[Style calculation]
  B --> D
  D --> E[Layout and paint]
  B --> F[Semantic computation]
  G[ARIA and native states] --> F
  H[Accessible name and description computation] --> F
  F --> I[Accessibility tree]
  I --> J[Platform accessibility API]
  J --> K[Assistive technology]
```

The accessibility tree exposes relevant properties such as role, name, value, state, and relationships. The browser maps those properties to platform APIs such as UI Automation, NSAccessibility, or AT-SPI depending on operating system and browser implementation.

The exact internal pipeline differs by browser. The diagram is a conceptual model, not a guarantee that every browser uses identical internal stages.

## 2. DOM Tree, Render Tree, and Accessibility Tree

| Representation | Main purpose | Contains |
|---|---|---|
| DOM | Document structure and script interaction | Elements, text, attributes, relationships |
| Render/layout structures | Visual presentation | Boxes, geometry, style-dependent rendering information |
| Accessibility tree | Assistive-technology interface | Roles, names, values, states, relationships |

These structures are related but not interchangeable. A node can exist in the DOM but not appear as a meaningful accessibility node. CSS can affect visibility and presentation, while ARIA and native semantics affect exposed accessibility information.

### 2.1 Hidden content

Different hiding techniques have different effects:
- `display: none` and the `hidden` attribute generally remove content from visual and accessibility presentation.
- `visibility: hidden` generally hides content from both.
- Off-screen positioning may leave content available to assistive technology, but can create confusing focus and reading order if misused.
- `aria-hidden="true"` removes an element and its descendants from the accessibility tree, but does not visually hide them or prevent focus by itself.

Never put `aria-hidden="true"` on a focusable element or an ancestor containing focusable descendants that users can still reach. This creates a contradiction: keyboard users can focus something that assistive technology cannot perceive.

## 3. Accessible Name and Description Computation

A name is not simply the nearest text node. The Accessible Name and Description Computation specification defines how user agents derive names and descriptions based on role, host-language features, and ARIA references.

Examples of common sources:
- A button's text content.
- An input's associated label.
- An image's alt text.
- `aria-labelledby` references.
- `aria-label` text.
- `aria-describedby` references for description.

The exact computation rules have precedence and role-specific details. When debugging, inspect the computed name in browser tools rather than guessing from source.

Example:

```html
<h2 id="dialog-title">Delete project?</h2>
<p id="dialog-description">This permanently removes the project and its data.</p>
<dialog aria-labelledby="dialog-title" aria-describedby="dialog-description">
  ...
</dialog>
```

The title supplies the dialog's name; the description supplies context. A correct dialog role with a generic name such as "Dialog" would provide much less useful context.

## 4. Inspecting the Accessibility Tree

Use browser developer tools to inspect:
- Computed role.
- Computed accessible name.
- Description.
- State and value.
- Focusability.
- Parent and child relationships.
- Ignored or hidden status.

When a screen reader announces something unexpected, work from the computed accessibility properties:
1. Inspect the target element.
2. Confirm its native element and attributes.
3. Inspect the computed role and name.
4. Inspect relevant states and relationships.
5. Check whether an ancestor is hidden or has `aria-hidden`.
6. Reproduce the behavior in the target browser and assistive technology.

Do not assume the accessibility tree is a complete transcript of what a screen reader will say. Screen readers add navigation context, verbosity settings, and platform-specific behavior.

## 5. Accessibility Testing Pyramid

```mermaid
flowchart TD
  A[Static analysis and lint] --> B[Automated DOM checks]
  B --> C[Component interaction tests]
  C --> D[Keyboard and visual review]
  D --> E[Screen-reader workflow tests]
  E --> F[User testing with disabled participants]
```

The layers catch different classes of defects. The pyramid is not a strict rule that every test suite must have identical proportions. It illustrates that low-cost automated checks are valuable, but higher-context evaluation is essential.

### 5.1 Automated checks

Tools such as axe-core and browser audits can detect many issues:
- Missing accessible names in detectable cases.
- Invalid ARIA attributes and some role conflicts.
- Certain contrast failures.
- Some form and landmark problems.
- Duplicate IDs and structural defects.

They generally cannot determine:
- Whether alternative text conveys the correct information.
- Whether link text makes sense in context.
- Whether instructions are understandable.
- Whether a keyboard workflow is efficient.
- Whether focus moves to the correct place after a complex action.
- Whether a screen-reader user can complete the entire task.

A clean automated report is evidence that certain detectable issues were not found, not proof of conformance.

### 5.2 Component tests

Test the user-visible contract:
- Query by role and accessible name.
- Verify states such as expanded, selected, checked, invalid, and disabled.
- Exercise keyboard actions.
- Verify focus changes and restoration.
- Test error and loading states.

Avoid tests that only assert implementation details such as a particular CSS class or internal component state.

### 5.3 Browser-level tests

Browser tests should verify:
- Sequential keyboard order.
- Visible focus.
- Dialog focus containment and restoration.
- Responsive behavior and zoom.
- Route-level focus behavior.
- Dynamic announcements where practical.
- Real rendered contrast and layout.

Automation can emulate keyboard input and inspect the DOM, but screen-reader output still needs manual evaluation.

### 5.4 Assistive-technology testing

Select representative combinations based on the product's users and support commitments. Examples include NVDA with Firefox or Chrome, JAWS with supported Windows browsers, VoiceOver with Safari on Apple platforms, and TalkBack with Chrome on Android. These are examples, not a claim that one combination represents every user.

Test complete tasks rather than isolated elements:
- Sign in and recover from an error.
- Search and filter results.
- Add an item to a cart.
- Complete a checkout.
- Open, interact with, and close a dialog.

Record browser, operating system, assistive technology, version, steps, expected result, actual result, and user impact.

## 6. Continuous Integration

Run automated accessibility checks on high-value routes and reusable components. A practical pipeline might:
1. Run lint and unit tests.
2. Build the application.
3. Start a test server.
4. Navigate critical routes with browser automation.
5. Run axe checks.
6. Fail on agreed blocking violations.
7. Publish reports for triage.

Do not make CI a noisy gate with thousands of unowned findings. Establish a baseline, prioritize new regressions, assign ownership, and keep manual testing in the release process.

## 7. Debugging Method

When a defect is reported:

1. Reproduce it using the same browser and assistive technology where possible.
2. Identify the affected user task and interaction modality.
3. Inspect the DOM and computed accessibility properties.
4. Check focus, state synchronization, and dynamic updates.
5. Reduce the issue to a small reproducible case.
6. Fix the underlying semantic or behavioral cause.
7. Add a regression test at the appropriate layer.
8. Re-test the complete workflow.

For example, if a custom checkbox is announced as "group", inspect whether the element has a valid checkbox role and checked state. Then verify Space toggles it and the state updates in the accessibility tree. Adding a role alone is not enough if keyboard behavior is missing.

## 8. Common Mistakes and Best Practices

**Mistakes:** equating DOM inspection with screen-reader testing; treating the accessibility tree as identical to DOM; trusting automated scores as conformance proof; testing only isolated controls; ignoring browser/AT version differences; suppressing CI violations without ownership; using aria-hidden on focusable content.

**Best practices:** inspect computed properties; test complete user journeys; combine automated and manual methods; record environment details; use CI to prevent regressions; prioritize barriers by user impact; keep the accessibility test suite actionable.

## 9. Interview Questions and Answers

### Q1. What is the accessibility tree?
It is the browser's representation of accessibility-relevant information such as roles, names, states, values, and relationships. It is derived from DOM semantics, ARIA, and computed properties and is exposed through platform accessibility APIs.

### Q2. Is the accessibility tree the same as the DOM?
No. The DOM represents document structure and script interaction. The accessibility tree exposes information needed by assistive technology and may omit nodes or compute properties differently.

### Q3. What is an accessible name?
It is the programmatic label identifying an element. It can come from visible text, native labeling, alt text, or ARIA naming mechanisms according to defined computation rules.

### Q4. What does aria-hidden do?
It removes an element and its descendants from the accessibility tree. It does not visually hide them or disable focus. Using it on focusable content can make keyboard focus invisible to screen-reader users.

### Q5. Can axe or Lighthouse prove WCAG conformance?
No. Automated tools find a subset of detectable issues. Human evaluation is required for contextual content, keyboard interaction, screen-reader workflows, and complete-process conformance.

### Q6. What should you inspect when a screen reader announces the wrong label?
Inspect the computed accessible name, native label association, aria-labelledby and aria-label, referenced node text, hidden ancestors, and role-specific naming rules. Then reproduce with the target browser and screen reader.

### Q7. How do you build an accessibility test strategy?
Combine static checks, automated scans, semantic component tests, browser keyboard and focus tests, manual screen-reader evaluation, and user testing of critical tasks.

### Q8. Why are complete workflow tests important?
A sequence of individually accessible controls can still produce an inaccessible workflow because focus, context, validation, or asynchronous feedback fails between steps.

### Q9. How should accessibility checks be integrated into CI?
Run repeatable automated checks on critical routes and components, establish ownership and thresholds, prevent new regressions, and retain manual testing for issues automation cannot judge.

### Q10. What information belongs in an accessibility bug report?
Environment, assistive technology, exact steps, expected and actual behavior, affected task, user impact, relevant WCAG criterion when applicable, reproduction evidence, and proposed remediation.

## 10. Practical Exercises

1. Inspect a page's DOM and accessibility tree. Compare the computed role and name for a button, link, image, and form field.
2. Create an element with aria-hidden and a focusable descendant. Reproduce the contradiction, then fix it.
3. Add axe-core checks to a sample app and classify findings into automated-fixable and human-review categories.
4. Write browser tests for dialog focus entry, containment, Escape, and restoration.
5. Test a multi-step form with a screen reader and document the environment and task completion barriers.

## Key Takeaways

- The accessibility tree is a browser-computed representation, not a copy of the DOM.
- Computed names and states should be inspected rather than guessed.
- Automated tools detect only a subset of accessibility problems.
- Testing must include keyboard, browser behavior, assistive technology, and complete workflows.
- CI is useful for regression prevention when findings have ownership and clear thresholds.

## Further Reading

- [W3C: Core Accessibility API Mappings](https://www.w3.org/TR/core-aam-1.2/)
- [W3C: HTML Accessibility API Mappings](https://www.w3.org/TR/html-aam/)
- [W3C: Accessible Name and Description Computation](https://www.w3.org/TR/accname-1.2/)
- [Chrome DevTools Accessibility](https://developer.chrome.com/docs/devtools/accessibility/reference/)
- [axe-core](https://github.com/dequelabs/axe-core)
- [Testing Library](https://testing-library.com/docs/)
- [W3C WAI: Evaluating Web Accessibility](https://www.w3.org/WAI/test-evaluate/)

---
**Next chapter:** Accessibility Auditing and Real-World Debugging.
