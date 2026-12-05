# HTML & CSS

A structured, interview-focused learning path for building well-structured, accessible, maintainable, and responsive web interfaces with HTML and CSS.

This section progresses from document fundamentals to production-grade layout systems, browser rendering behavior, and large-scale CSS architecture. It follows the repository's four learning levels: Basic, Intermediate, Advanced, and Expert.

## Learning Path

| Level | Focus | Chapters |
|---|---|---:|
| [01. Basic](#1-basic) | HTML document foundations, semantic markup, CSS syntax, and core styling | 4 |
| [02. Intermediate](#2-intermediate) | Forms, media, box model, selectors, typography, and practical layouts | 5 |
| [03. Advanced](#3-advanced) | Flexbox, Grid, positioning, responsive design, and browser style/layout behavior | 5 |
| [04. Expert](#4-expert) | CSS architecture, design systems, rendering performance, and complex UI engineering | 4 |
| **Total** | | **18** |

---

## 1. Basic

Build a reliable foundation in HTML as a document language and CSS as a presentation language.

| Chapter | Title | Key areas |
|---|---|---|
| 01 | HTML Fundamentals and Document Structure | HTML syntax, elements, tags, attributes, nesting, document outline, doctype, head, body |
| 02 | Text, Links, Lists and Semantic HTML | Headings, paragraphs, links, lists, landmarks, semantic elements, meaning vs presentation |
| 03 | HTML Metadata, Head Resources and Page Structure | title, meta, viewport, canonical basics, favicon, script and stylesheet linking, resource hints overview |
| 04 | CSS Fundamentals and Styling Model | CSS rules, declarations, selectors, cascade introduction, inheritance, colors, units, external/internal/inline styles |

## 2. Intermediate

Learn the structures and styling techniques used in common production interfaces.

| Chapter | Title | Key areas |
|---|---|---|
| 05 | HTML Forms and User Input | form controls, labels, input types, validation attributes, submission, GET vs POST, form semantics |
| 06 | Images, Audio, Video and Embedded Content | img, picture, srcset, sizes, alt text, audio, video, iframe, intrinsic dimensions |
| 07 | CSS Selectors, Specificity and the Cascade | combinators, pseudo-classes, pseudo-elements, specificity, source order, inheritance, cascade layers introduction |
| 08 | CSS Box Model, Display and Overflow | content-box, border-box, margin, padding, border, block/inline/inline-block, overflow, margin collapsing |
| 09 | CSS Typography, Colors and Visual Styling | font stacks, web fonts, line height, text layout, color systems, backgrounds, borders, shadows, custom properties introduction |

## 3. Advanced

Compose reliable page layouts and adapt them across viewport sizes and input contexts.

| Chapter | Title | Key areas |
|---|---|---|
| 10 | CSS Positioning and Stacking Contexts | static, relative, absolute, fixed, sticky, containing blocks, z-index, stacking contexts |
| 11 | Flexbox Layout | main/cross axes, flex container and items, sizing, wrapping, alignment, gaps, common layout patterns |
| 12 | CSS Grid Layout | tracks, lines, areas, implicit/explicit grids, minmax, auto-fit/auto-fill, subgrid, grid alignment |
| 13 | Responsive Web Design | mobile-first, media/container queries, fluid sizing, breakpoints, responsive images, viewport behavior |
| 14 | CSS Layout Composition and Modern Features | intrinsic sizing, aspect-ratio, object-fit, logical properties, overflow patterns, transforms, transitions, animations |

## 4. Expert

Understand browser behavior and make architecture-level decisions for complex, long-lived interfaces.

| Chapter | Title | Key areas |
|---|---|---|
| 15 | Browser Rendering and CSS Internals | DOM/CSSOM relationship, style calculation, computed values, layout, paint, compositing, invalidation |
| 16 | CSS Architecture and Maintainable Styling | naming strategies, BEM, utility CSS, CSS Modules, scoping, cascade layers, component boundaries |
| 17 | Design Systems, Theming and Scalable UI Foundations | tokens, custom properties, themes, component contracts, variants, typography/spacing scales, governance |
| 18 | Production CSS Engineering and Performance | critical CSS, stylesheet loading, selector cost myths, containment, rendering cost, animation choices, debugging and regression testing |

---

## Chapter Format

Each chapter is designed to include:

1. **Learning objectives and prerequisites** — what to learn and what concepts it builds on.
2. **Progressive explanations** — beginner-friendly foundations followed by deeper technical detail.
3. **Internal workings** — browser and platform behavior behind the feature.
4. **Code examples** — realistic HTML/CSS snippets with explanations.
5. **Diagrams** — Mermaid diagrams or structured illustrations where they clarify a process or relationship.
6. **Trade-offs and best practices** — when to use a technique, alternatives, and common mistakes.
7. **Interview questions and answers** — conceptual, practical, debugging, and scenario-based questions.
8. **Practical exercises** — tasks that reinforce the chapter's concepts.
9. **Key takeaways** — concise recap.

## Scope and Boundaries

To avoid duplicating other repository subjects:

- Semantic HTML is covered here; full WCAG, ARIA patterns, and assistive technology testing are covered in **Web Accessibility**.
- CSS and responsive layout techniques are covered here; Core Web Vitals and end-to-end performance measurement are covered in **Web Optimization**.
- Browser rendering concepts are covered here at the HTML/CSS and rendering-pipeline level; JavaScript execution, event loop, and browser APIs belong in **JavaScript**.
- XSS, CSRF, CSP, and other application security concerns belong in **Web Security**.
- Framework-specific styling integrations belong in the relevant framework sections.

## Recommended Learning Order

Follow the sequence **Basic → Intermediate → Advanced → Expert**. Build small pages as you progress: a semantic article, a validated form, a responsive card layout, and finally a reusable component-based page with a documented styling system.

---

[← Back to the repository home](../README.md)
