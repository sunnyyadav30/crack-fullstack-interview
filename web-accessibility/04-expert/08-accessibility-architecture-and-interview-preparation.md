# Chapter 08: Accessibility Architecture and Interview Preparation

## Learning Objectives

- Design an accessibility strategy that scales across a product and engineering organization.
- Explain how design systems, component libraries, governance, and CI support accessibility.
- Define ownership, standards, release gates, and remediation workflows.
- Evaluate trade-offs between native platform behavior and custom components.
- Approach product-engineering interview scenarios with a user-task and systems mindset.
- Build a practical plan for sustaining accessibility as a product evolves.

## 1. Accessibility Is a System Property

A single accessible component does not guarantee an accessible product. Users experience complete journeys across routes, services, content, design patterns, and asynchronous states.

A product-scale approach needs coordinated work across:
- Product management and requirements.
- Design and content.
- Frontend and platform engineering.
- Quality engineering.
- Accessibility specialists and user research.
- Engineering leadership and release management.

The goal is to make accessible outcomes repeatable, not dependent on one expert reviewing every screen.

## 2. Architecture Layers

```mermaid
flowchart TD
  A[Product requirements and user journeys] --> B[Design principles and tokens]
  B --> C[Accessible design system]
  C --> D[Application components and templates]
  D --> E[Feature workflows]
  E --> F[Automated and manual verification]
  F --> G[Release and production feedback]
  G --> A
```

### 2.1 Requirements layer

Write accessibility acceptance criteria alongside functional requirements. For example:
- A user can complete the task with keyboard only.
- Every form control has a persistent name and associated instructions.
- Validation errors identify fields and explain correction.
- Dynamic updates provide appropriate feedback.
- Content remains usable at increased zoom.

Avoid vague criteria such as "make it accessible." State the expected behavior and how it will be verified.

### 2.2 Design-system layer

Design tokens should support contrast, focus indicators, target sizes, spacing, and reduced-motion preferences. Components should expose semantic behavior consistently.

A component specification should document:
- Semantic element and role.
- Accessible name strategy.
- States and state transitions.
- Keyboard interactions.
- Focus behavior.
- Error and status behavior.
- Supported and unsupported use cases.
- Test coverage and known limitations.

### 2.3 Application layer

Applications compose shared components into journeys. Product teams remain responsible for content meaning, page hierarchy, workflow behavior, and correct component configuration. A shared button cannot compensate for a page with an incoherent heading structure or a checkout flow that loses focus.

### 2.4 Verification layer

Use automation for repeatable detectable issues and manual testing for contextual behavior. Define release gates for critical workflows and track unresolved exceptions with owners and dates.

## 3. Governance and Ownership

A sustainable operating model assigns clear responsibilities:

| Role | Typical responsibility |
|---|---|
| Product | Include accessibility in requirements and prioritization |
| Design | Design accessible patterns, states, and content hierarchy |
| Engineering | Implement semantics, keyboard behavior, and state |
| QA | Verify workflows and regression coverage |
| Accessibility specialists | Advise on standards, audits, and complex patterns |
| Leadership | Fund remediation, define policy, and track outcomes |

Avoid treating accessibility as the sole responsibility of a specialist. Specialists provide expertise; every team that ships a feature owns its quality.

### 3.1 Definition of done

A feature's definition of done can require:
- Semantic HTML and accessible names.
- Keyboard operation and visible focus.
- Accessible validation and status feedback.
- Responsive behavior and zoom checks.
- Automated checks on relevant routes.
- Manual review of high-risk interactions.
- Documentation for reusable component changes.

The criteria should be proportional to feature risk. A static content change and a complex custom combobox do not require identical test effort.

## 4. Design-System Strategy

### 4.1 Prefer platform primitives

Native controls reduce implementation complexity and provide browser behavior. Use custom widgets only when the product requirement justifies the additional interaction and maintenance cost.

### 4.2 Centralize patterns, not all decisions

A component library can standardize buttons, fields, dialogs, and disclosure behavior. It cannot decide whether an image is decorative, whether link text is meaningful in a particular sentence, or whether a chart's text alternative conveys its key insight. Contextual decisions remain with feature teams.

### 4.3 Versioning and regression

Changes to shared components can affect many products. Treat accessibility behavior as part of API compatibility. A change to focus behavior or accessible naming can be a breaking behavioral change even when TypeScript props remain unchanged.

Maintain component examples and regression tests. When a component changes, test consumers and representative workflows, not just the isolated story.

## 5. Metrics That Reflect Outcomes

Useful measures include:
- Critical user journeys that pass defined accessibility tests.
- Number and age of high-impact blockers.
- Regression rate for previously fixed defects.
- Shared components with documented and tested keyboard contracts.
- Time to remediate high-priority issues.
- Coverage of representative routes and workflows.
- Feedback from users with disabilities.

Be careful with vanity metrics:
- Raw scanner violation count can rise when coverage improves.
- A single accessibility score can hide blocked workflows.
- Number of ARIA attributes is not a measure of accessibility.
- Training completion does not prove product behavior.

Pair engineering metrics with task-based evidence.

## 6. Trade-offs and Engineering Decisions

### 6.1 Native versus custom components

Native controls offer built-in semantics and interaction but may have styling or platform limitations. Custom controls can meet specialized product needs but require ownership of roles, states, keyboard behavior, focus, and testing.

Choose custom behavior only when the benefit justifies ongoing complexity.

### 6.2 Automated coverage versus manual depth

Automation scales and catches regressions. Manual review evaluates meaning, usability, and assistive-technology behavior. A mature strategy uses both rather than choosing one.

### 6.3 Strict release gates versus incremental remediation

A strict gate can prevent severe regressions but may block releases when legacy debt is large. An incremental model can prioritize critical workflows and new regressions while tracking existing debt with owners and deadlines. The decision should be explicit, risk-based, and transparent.

### 6.4 Shared component ownership versus team autonomy

Central components reduce duplication and inconsistency, but a central team can become a bottleneck. A federated model often works: a platform team owns foundational patterns and guidance; product teams own correct composition and workflow testing; specialists provide consultation and audits.

## 7. Product Engineering Scenario: Accessible Checkout

Suppose a commerce product has a checkout flow with address autocomplete, payment selection, validation, and asynchronous order submission.

A strong architecture review asks:

1. Are fields native and correctly labeled?
2. Does autocomplete expose its role, value, popup, active option, and keyboard model?
3. Can payment methods be selected without pointer input?
4. Are errors associated with fields and summarized after submission?
5. Does focus move logically between checkout steps?
6. Is the submission state communicated without repeated activation?
7. Is the final confirmation announced and navigable?
8. Can the full task be completed with supported assistive technologies?
9. Are these behaviors implemented in shared components and covered by regression tests?

The architecture should make the accessible path the default, while the feature team verifies that the complete workflow remains coherent.

## 8. Interview Preparation Framework

For product-based engineering interviews, accessibility questions often assess frontend fundamentals, semantic HTML, browser behavior, component design, debugging, and product judgment.

Use this response structure:

1. **Clarify the user task:** What is the user trying to accomplish?
2. **Identify interaction barriers:** Which sensory, input, or cognitive assumptions may fail?
3. **Choose platform semantics:** Can native HTML solve the problem?
4. **Define behavior:** What are the keyboard, focus, state, and feedback contracts?
5. **Explain implementation:** Describe DOM, ARIA, CSS, React state, and browser behavior.
6. **Discuss trade-offs:** Why this pattern rather than a custom alternative?
7. **Define verification:** How will you test the full workflow and prevent regression?

### Example: Design an accessible autocomplete

A strong answer should cover:
- A labeled text input.
- A clearly defined combobox pattern and popup relationship.
- Current value versus active option versus selected value.
- Arrow-key movement and Enter/Escape behavior.
- Screen-reader announcements where needed.
- Loading, no-results, error, and disabled states.
- Async race handling so stale responses do not replace newer results.
- Focus retention and predictable popup dismissal.
- Tests for keyboard and screen-reader workflows.

Avoid saying "I will add role=combobox" and stopping there. The interaction model is the hard part.

## 9. Interview Questions and Detailed Answers

### Q1. How would you make accessibility scale across a large engineering organization?
Establish product requirements, a tested design system, clear ownership, CI checks, manual review for critical workflows, and a remediation process. Shared components should encode common behavior while feature teams remain responsible for contextual content and end-to-end workflows.

### Q2. What belongs in an accessible component contract?
Role, accessible name, states, keyboard interactions, focus entry and exit, announcements, disabled behavior, loading and error states, and supported usage patterns. Tests and documentation should verify the contract.

### Q3. How do you balance native controls and custom design requirements?
Start with native controls because they provide semantics and behavior. Use custom widgets only when the product requirement cannot be met adequately with native elements. Account for the additional keyboard, focus, state, compatibility, and testing cost.

### Q4. How should accessibility fit into CI/CD?
Automate checks that are deterministic and detectable, run them on critical routes and shared components, and prevent new high-impact regressions. Keep manual keyboard and assistive-technology evaluation for contextual requirements that automation cannot prove.

### Q5. Which accessibility metrics would you report to leadership?
Report critical workflow completion, high-impact blockers and their age, recurrence, remediation time, component coverage, and user feedback. Explain the limits of scanner counts and scores.

### Q6. A shared component is accessible in isolation but fails in one product. Who owns the issue?
Ownership depends on the root cause. The component team owns a defect in shared behavior; the product team owns incorrect configuration, content, or workflow composition. Both teams should collaborate on the end-to-end fix and regression coverage.

### Q7. How do you handle legacy accessibility debt?
Inventory critical journeys, establish a baseline, prioritize blockers and shared components, assign owners and deadlines, prevent new regressions, and track progress. Do not claim the product conforms while known applicable failures remain in the claimed scope.

### Q8. How would you design an accessible autocomplete in an interview?
Clarify the interaction and data behavior, select the appropriate APG pattern, define name/role/value/state, keyboard controls, active and selected option behavior, async loading and errors, focus behavior, and screen-reader feedback. Then explain how you would test each state and the full user task.

### Q9. Why is accessibility a system property?
Users experience a complete journey across components, content, routes, and asynchronous states. A defect in any transition can block the task even if every isolated control appears correct. Architecture and process must support consistency across the whole product.

### Q10. How would you respond when a release deadline conflicts with an accessibility blocker?
Assess the affected user task, severity, reach, applicable obligations, and available mitigations. Escalate transparently, prioritize blockers, and agree on an owned remediation plan. Do not silently waive a critical barrier or misrepresent conformance.

### Q11. What is the risk of centralizing all accessibility work in one team?
The central team can become a bottleneck and feature teams may avoid ownership. A better model combines platform-owned patterns and expertise with product-team responsibility for implementation and user journeys.

### Q12. How do you prove a fix is complete?
Reproduce the original issue, verify the corrected behavior in the relevant environment, test the complete workflow, add a regression test, and record evidence. A merged code change alone is not proof.

## 10. Practical Exercises

1. Write an accessibility definition of done for a new checkout feature.
2. Design a component contract for a dialog, including roles, names, states, keyboard behavior, and focus lifecycle.
3. Propose a governance model for five product teams sharing one design system.
4. Create a dashboard of outcome-oriented accessibility metrics and explain the limitations of each metric.
5. Practice an interview design exercise for an autocomplete or date picker, covering semantics, keyboard behavior, asynchronous state, testing, and trade-offs.
6. Create an incremental remediation plan for a legacy application with many routes and a small accessibility team.

## 11. Final Review Checklist

Before shipping a feature, ask:

- Is the user task clear and usable with different input and output modalities?
- Is semantic HTML used wherever possible?
- Are accessible names, descriptions, states, and relationships correct?
- Can the task be completed with keyboard only?
- Is focus visible and managed across dynamic changes?
- Are errors and status updates understandable and discoverable?
- Does content remain usable at zoom and narrow viewports?
- Have automated checks and manual reviews been performed?
- Are shared component changes covered by regression tests?
- Are known issues documented with owners and remediation plans?

## Key Takeaways

- Accessibility scales through architecture, design systems, ownership, and repeatable verification.
- Shared components should encode accessible defaults and documented interaction contracts.
- Product teams remain accountable for contextual content and complete workflows.
- Metrics should reflect user outcomes, not only scanner counts.
- Engineering interviews reward clear reasoning about semantics, behavior, browser internals, trade-offs, and testing.
- Accessibility is ongoing product engineering, not a one-time audit.

## Further Reading

- [W3C WAI: Planning and Managing Web Accessibility](https://www.w3.org/WAI/planning-and-managing/)
- [W3C WAI: Organizational Policies](https://www.w3.org/WAI/policies/)
- [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [Inclusive Components](https://inclusive-components.design/)
- [A11Y Project Checklist](https://www.a11yproject.com/checklist/)

---
**Web Accessibility learning track complete.** Revisit the standards and test the patterns in real browser and assistive-technology combinations as the platform evolves.
