# Web Accessibility — Learning Roadmap

A practical, interview-oriented guide to building accessible web experiences, understanding browser accessibility behavior, and integrating accessibility into frontend engineering.

The roadmap contains **8 chapters** organized by difficulty. It focuses on the concepts most useful for day-to-day product development and software engineering interviews, without splitting every WCAG criterion, ARIA attribute, or testing tool into a separate chapter.

## Learning Levels

- **Beginner:** Accessibility foundations, WCAG, semantic HTML, and accessible content.
- **Intermediate:** ARIA, keyboard interaction, focus, forms, screen readers, and visual accessibility.
- **Advanced:** Interactive components, React implementation, browser internals, testing, auditing, and debugging.
- **Expert:** Product-scale accessibility architecture, design systems, engineering processes, and interview scenarios.

## Table of Contents

### Beginner

1. [Introduction to Web Accessibility and WCAG](01-beginner/01-introduction-to-web-accessibility-and-wcag.md)
2. [Semantic HTML and Accessible Content](01-beginner/02-semantic-html-and-accessible-content.md)

### Intermediate

3. [ARIA, Keyboard Navigation and Focus Management](02-intermediate/03-aria-keyboard-navigation-and-focus-management.md)
4. [Accessible Forms, Screen Readers and Visual Design](02-intermediate/04-accessible-forms-screen-readers-and-visual-design.md)

### Advanced

5. [Accessible Interactive Components and React](03-advanced/05-accessible-interactive-components-and-react.md)
6. [Browser Accessibility Internals and Testing](03-advanced/06-browser-accessibility-internals-and-testing.md)
7. [Accessibility Auditing and Real-World Debugging](03-advanced/07-accessibility-auditing-and-real-world-debugging.md)

### Expert

8. [Accessibility Architecture and Interview Preparation](04-expert/08-accessibility-architecture-and-interview-preparation.md)

## Scope and Learning Priorities

The chapters concentrate on:

- WCAG 2.2 principles, conformance levels, and practical success criteria.
- Semantic HTML and accessible names, roles, states, and relationships.
- Keyboard interaction, focus behavior, forms, and screen-reader feedback.
- Accessible patterns for common interactive components.
- Browser accessibility trees and the relationship between DOM semantics and assistive technology.
- React component implementation and reusable design-system patterns.
- Automated and manual testing, debugging, and remediation.
- Product-scale accessibility practices and engineering trade-offs.

Individual WCAG success criteria, ARIA attributes, assistive technology products, and testing tools are covered where they are relevant. They do not become standalone chapters unless they warrant substantial independent treatment.

## Chapter Standard

Each chapter focuses on its own topic; difficulty is represented by the folder rather than repeated as sections inside every chapter. Depending on the topic, chapters include:

- Learning objectives and prerequisites.
- Clear conceptual explanations and why the concepts matter.
- Browser behavior and internal workings where relevant.
- Practical HTML, CSS, JavaScript, and React examples.
- Real-world implementation scenarios and debugging approaches.
- Trade-offs, best practices, and common mistakes.
- Meaningful interview questions with actual, reasoned answers.
- Practical exercises, key takeaways, and authoritative references.

The material is oriented toward product-based software engineering interviews, with emphasis on implementation quality, browser behavior, reusable components, debugging, and engineering decisions.

## Standards and References

Use normative standards for conformance decisions and developer resources for implementation guidance.

- [W3C — Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/)
- [W3C WAI — WCAG Overview](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [W3C WAI — ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [MDN — Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [web.dev — Learn Accessibility](https://web.dev/learn/accessibility/)
- [Deque — axe-core](https://github.com/dequelabs/axe-core)

## Prerequisites

Basic knowledge of HTML, CSS, JavaScript, and browser rendering is recommended. Familiarity with React is useful for Chapter 05 but is not required to understand the foundational chapters.

---

**Build interfaces everyone can use. Understand browser accessibility. Engineer inclusive products.**
