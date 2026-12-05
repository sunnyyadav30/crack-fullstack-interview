# Chapter 07: Accessibility Auditing and Real-World Debugging

## Learning Objectives

- Plan an accessibility audit around users, workflows, and product risk.
- Combine automated scans, expert inspection, keyboard testing, and assistive-technology evaluation.
- Map findings to WCAG success criteria without overclaiming conformance.
- Prioritize issues by impact, reach, and workflow criticality.
- Debug common failures in navigation, dialogs, forms, dynamic content, and responsive layouts.
- Define remediation, regression testing, and evidence of completion.

## 1. Audit Scope and Preparation

An audit should answer a product question, not merely produce a scanner report. Start by defining:
- Product, pages, routes, and user journeys in scope.
- Supported browsers, devices, and assistive technologies.
- Applicable standard and target conformance level.
- User roles and authentication requirements.
- Critical workflows and business impact.
- Known defects and previous remediation.
- Evidence and reporting expectations.

A checkout audit should include the full process: product selection, cart, authentication, address, payment, validation, confirmation, and recovery. Auditing only the landing page does not establish that checkout is accessible.

### 1.1 Representative sampling

When a product has hundreds of pages, group them by template and shared component. Sample representative pages, but include every unique interaction pattern and critical process. A shared header bug may affect many pages; a unique payment widget may need dedicated evaluation.

## 2. Audit Methods

### 2.1 Automated scans

Run automated tools on representative routes and component states. Capture tool version, browser, route, and scan date. Automated results are useful for repeatability and regression detection.

### 2.2 Expert review

Review semantic structure, content alternatives, keyboard behavior, focus, errors, contrast, zoom, and dynamic updates. Evaluate the full interaction rather than relying on static screenshots.

### 2.3 Assistive-technology review

Use relevant screen readers and alternative input methods. Focus on user tasks and practical barriers. Document the environment because behavior can differ across browser and assistive-technology versions.

### 2.4 User research

When possible, include disabled participants in usability research. Expert review is valuable, but it does not replace the lived experience and strategies of users with disabilities. Avoid asking one participant to represent an entire disability group.

## 3. Mapping Findings to WCAG

WCAG success criteria are testable requirements, but a defect should not be mapped to a criterion merely because the issue sounds related. Record:
- Observed behavior and reproduction steps.
- Affected user task and user impact.
- Relevant success criterion and conformance level.
- Whether the criterion is applicable to the content.
- Evidence supporting the finding.
- Proposed remediation and retest method.

Distinguish a confirmed failure from a potential issue requiring further investigation. Avoid making legal conclusions based solely on a technical audit. Applicable laws, regulations, contracts, and jurisdictional interpretations require separate review.

## 4. Prioritization and Remediation

A useful prioritization model considers:

`Priority = f(severity, reach, workflow criticality, frequency, remediation leverage)`

This is a decision aid, not a normative WCAG formula.

Examples:
- A keyboard trap in account recovery: high impact and blocks a critical workflow.
- Missing names on shared icon buttons: potentially broad reach across many screens.
- A low-contrast decorative border: may be lower impact if it conveys no information.
- A missing alternative for a product image: impact depends on whether the image conveys product information needed for selection.

Prefer fixes in shared components when they address the root cause. Avoid a local patch that duplicates behavior or creates inconsistent semantics.

## 5. Real-World Debugging Scenarios

### 5.1 Keyboard cannot open a dropdown

**Symptoms:** The menu opens on hover but not from keyboard.

**Investigation:** Inspect whether the trigger is a native button, whether it receives focus, and whether Enter/Space changes expanded state. Check whether the popup is reachable and whether Escape closes it.

**Fix:** Use a button trigger, synchronize `aria-expanded`, implement the correct interaction model, and preserve predictable focus. For ordinary site navigation, a disclosure pattern may be more appropriate than an application menu role.

### 5.2 Dialog opens but focus remains behind it

**Symptoms:** A modal appears visually, but keyboard focus remains on background content.

**Investigation:** Check whether it is truly modal, how it is mounted, whether focus is moved, and whether background interaction is suppressed.

**Fix:** Prefer native dialog behavior when suitable or implement modal semantics and complete focus management. Test focus entry, containment, Escape, and restoration.

### 5.3 Form errors are not announced

**Symptoms:** Sighted users see an error message, but screen-reader users do not discover it.

**Investigation:** Check whether the error is in the DOM, whether the input has `aria-invalid`, whether the error is associated by `aria-describedby`, and whether submission feedback is announced.

**Fix:** Associate inline errors with fields and provide an error summary for long forms. Do not rely only on a transient alert or red border.

### 5.4 Focus disappears after deleting a row

**Symptoms:** A user activates Delete and focus moves to the page body.

**Investigation:** The focused row action was removed. The application did not define a successor.

**Fix:** After deletion, focus the next row's equivalent action, previous row, or a meaningful list heading/status depending on the remaining content. Announce the deletion result when useful.

### 5.5 Dynamic search results are silent

**Symptoms:** Results update visually, but screen-reader users do not know the count changed.

**Investigation:** Determine whether the result region is updated in place and whether a concise status is exposed.

**Fix:** Add a polite status message such as "8 results found" and keep the result list structure navigable. Avoid announcing the entire result set.

### 5.6 Layout breaks at zoom

**Symptoms:** Enlarged text is clipped or primary actions become unreachable.

**Investigation:** Inspect fixed heights, absolute positioning, horizontal overflow, and media queries. Check whether content reflows at narrow effective viewport widths.

**Fix:** Use flexible sizing, allow content to grow, preserve reading order, and test at relevant zoom and viewport combinations.

## 6. Defect Report Template

A useful issue report is reproducible and user-centered:

| Field | Example |
|---|---|
| Title | Checkout payment error is not associated with card number |
| Environment | Browser, OS, screen reader and versions |
| Route / state | Checkout, payment step, invalid card |
| Steps | Enter invalid number and submit |
| Expected | Error is announced and associated with card field |
| Actual | Error appears visually but is not exposed |
| User impact | Screen-reader user may not know why submission failed |
| Standard mapping | Relevant WCAG criterion after verification |
| Severity / priority | Based on task impact and reach |
| Owner | Team or component owner |
| Retest | Keyboard and screen-reader workflow |

## 7. Regression Prevention

For each resolved issue:
- Add a regression test at the correct layer.
- Fix shared components where possible.
- Update component documentation and design guidance.
- Include the defect in the audit evidence.
- Re-test affected routes and dependent workflows.
- Monitor recurrence after release.

A defect should not be closed merely because a code change was merged. Verify the behavior in the affected environment.

## 8. Common Audit Mistakes and Best Practices

**Mistakes**
- Scanning only the home page.
- Reporting tool output without reproduction steps.
- Mapping every issue to WCAG without verifying applicability.
- Prioritizing by raw violation count.
- Treating one assistive-technology combination as universal.
- Closing issues without retesting the full task.
- Fixing symptoms in a single page while leaving a shared component broken.
- Treating technical conformance as a substitute for user research.

**Best practices**
- Define scope and critical journeys before testing.
- Combine automated, manual, and user-centered methods.
- Record environment and reproducible evidence.
- Prioritize blockers and high-reach shared defects.
- Separate confirmed failures from hypotheses.
- Assign owners and regression tests.
- Report user impact and task completion, not only counts.

## 9. Interview Questions and Answers

### Q1. How would you plan an accessibility audit for a large application?
Define the scope, critical journeys, standards, supported environments, templates, and shared components. Combine automated scans with expert review, keyboard testing, assistive-technology workflows, and user research where possible.

### Q2. Why is scanning every page not always the best strategy?
Many pages share templates and components. Representative sampling can find shared defects efficiently, but every unique pattern and critical workflow must still be evaluated. Sampling must not hide unique high-risk functionality.

### Q3. How do you prioritize accessibility defects?
Consider whether the issue blocks a task, how many users and routes it affects, workflow criticality, frequency, and whether a shared fix can remove the root cause. A raw violation count is not enough.

### Q4. How do you map a defect to WCAG?
Describe the observed behavior, identify the relevant success criterion, verify applicability and conformance level, and retain evidence. Do not select a criterion based only on keyword similarity.

### Q5. What should an accessibility bug report contain?
Environment, route, reproduction steps, expected and actual behavior, affected task, user impact, relevant standard mapping, priority, owner, and retest plan.

### Q6. A dialog looks correct but screen-reader users cannot interact with it. How do you debug it?
Inspect its role and name, modal state, focus entry, focus containment, keyboard controls, background interaction, and focus restoration. Reproduce with the target assistive technology and test the complete lifecycle.

### Q7. How do you prevent regressions after an audit?
Add regression tests, fix shared components, document expected behavior, run automated checks in CI, and re-test the full user workflow after release.

### Q8. Why include disabled users in product research?
Expert testing identifies many technical barriers, but disabled participants bring real-world experience and strategies that may not be represented by a checklist. Research should include a range of users rather than treating one person as representative of everyone.

### Q9. Is a WCAG audit a legal compliance opinion?
No. A technical evaluation can document conformance findings against a specified standard and scope. Legal obligations and interpretations depend on jurisdiction, sector, and applicable rules and require appropriate legal review.

### Q10. How would you communicate audit results to engineering leadership?
Summarize critical blocked workflows, affected reach, systemic component causes, remediation owners, risk, and measurable next steps. Include evidence and distinguish confirmed failures from items needing investigation.

## 10. Practical Exercises

1. Audit a multi-step workflow and document scope, environments, and representative components.
2. Run an automated scan, then manually investigate at least five findings or potential findings.
3. Create a prioritized remediation backlog using severity, reach, workflow criticality, and remediation leverage.
4. Reproduce and fix a lost-focus bug after deleting a list item.
5. Write a defect report for a form error that is visually present but not programmatically associated.

## Key Takeaways

- Audits should focus on real user tasks and product risk.
- Automated scanning is one method among several.
- WCAG mapping requires evidence and correct applicability.
- Prioritization should reflect user impact and systemic reach.
- Reproducible bug reports and regression tests make remediation sustainable.
- User research complements technical evaluation.

## Further Reading

- [W3C WAI: Evaluating Web Accessibility](https://www.w3.org/WAI/test-evaluate/)
- [W3C WAI: Easy Checks](https://www.w3.org/WAI/test-evaluate/preliminary/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [Deque University](https://dequeuniversity.com/)
- [axe-core](https://github.com/dequelabs/axe-core)

---
**Next chapter:** Accessibility Architecture and Interview Preparation.
