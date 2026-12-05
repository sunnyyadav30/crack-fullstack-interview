# Chapter 03: CSS Fundamentals, Selectors and Cascade

## Introduction

CSS (Cascading Style Sheets) is the language used to describe how HTML documents are presented. It controls visual properties such as color, typography, spacing, borders, and layout, while allowing the same HTML structure to adapt to different screen sizes and presentation contexts.

The word **cascading** is central to CSS. Multiple style rules can apply to the same element, and the browser must determine which declarations win. That decision is based on a defined cascade algorithm involving origin, importance, cascade layers, specificity, scope proximity, and source order.

This chapter builds a mental model of CSS rules, selectors, values, inheritance, specificity, and the cascade. Understanding these fundamentals makes later topics such as the box model, Flexbox, Grid, responsive design, and CSS architecture much easier.

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain what CSS is and how it works with HTML.
- Write CSS rules using selectors, declarations, properties, and values.
- Load CSS through external, internal, and inline styles.
- Select elements using type, class, ID, attribute, combinator, and pseudo selectors.
- Explain inheritance, initial values, computed values, and the cascade.
- Calculate and compare selector specificity.
- Understand cascade origins, importance, layers, and source order.
- Use CSS units, colors, and custom properties appropriately.
- Debug unexpected styles using browser developer tools.

## 1. CSS Foundations

### 1.1 What is CSS?

CSS stands for **Cascading Style Sheets**. It describes the presentation of a document written in a markup language such as HTML.

Typical responsibilities:

- Colors, backgrounds, borders, and shadows.
- Fonts, text size, line height, and alignment.
- Spacing and sizing.
- Layout and positioning.
- Responsive presentation across viewport sizes.
- Transitions and animations.

HTML describes the content and its meaning. CSS controls its presentation.

### 1.2 CSS syntax

A CSS rule consists of a selector and a declaration block.

```css
h1 {
  color: navy;
  font-size: 2rem;
}
```

- **Selector:** `h1` identifies the elements to which the rule applies.
- **Declaration block:** the declarations inside `{ }`.
- **Property:** `color` or `font-size`.
- **Value:** `navy` or `2rem`.
- **Declaration:** a property-value pair ending in a semicolon.

A stylesheet contains one or more rules. Whitespace and indentation improve readability but generally do not change the meaning of the rule.

### 1.3 Ways to add CSS

There are three common ways to apply CSS.

**External stylesheet**

```html
<head>
  <link rel="stylesheet" href="/styles.css" />
</head>
```

```css
/* styles.css */
body {
  font-family: system-ui, sans-serif;
}
```

This is the preferred default for most application styling because it separates content from presentation and allows stylesheets to be reused and cached.

**Internal stylesheet**

```html
<head>
  <style>
    .notice {
      color: darkgreen;
    }
  </style>
</head>
```

Useful for small, document-specific styles or generated documents. Large internal stylesheets are harder to reuse and maintain.

**Inline style**

```html
<p style="color: darkred;">Important message</p>
```

Inline styles are attached directly to an element. They can be useful for tightly scoped dynamic values or certain generated content, but widespread use makes styling harder to organize, override, and maintain.

### 1.4 CSS comments

```css
/* This is a CSS comment. */
.card {
  padding: 1rem;
}
```

Comments are useful for explaining non-obvious decisions. Avoid leaving obsolete or misleading comments in production stylesheets.

### 1.5 Basic selectors

Selectors identify the elements to style.

**Type selector**

```css
p {
  color: #333;
}
```

Selects all `p` elements.

**Class selector**

```css
.card {
  padding: 1rem;
}
```

Matches elements whose class list contains `card`.

```html
<article class="card">A card</article>
```

**ID selector**

```css
#site-header {
  background: #f4f4f4;
}
```

Matches the element with that ID. IDs should be unique within a document. For reusable styling, classes are usually preferable.

**Universal selector**

```css
* {
  box-sizing: border-box;
}
```

Matches all elements. The universal selector is often used in small reset or normalization rules.

**Grouping selector**

```css
h1,
h2,
h3 {
  line-height: 1.2;
}
```

Applies the same declarations to multiple selector lists.

### 1.6 Colors and common value formats

CSS supports several color formats.

```css
.example {
  color: red;
  background-color: #f2f2f2;
  border-color: rgb(20 40 80);
  outline-color: hsl(210 70% 40%);
}
```

Common formats:

- Named colors: `tomato`, `rebeccapurple`, `black`.
- Hexadecimal: `#336699`, with optional alpha in 8-digit notation.
- RGB/RGBA: `rgb(51 102 153)`, with optional alpha.
- HSL/HSLA: hue, saturation, lightness, with optional alpha.
- Modern color spaces: such as `lab()`, `lch()`, `oklab()`, and `oklch()`.

Choose color formats that make design tokens and color relationships easy to maintain. Color contrast and accessible color use are explored in the Web Accessibility track.

### 1.7 CSS units

CSS uses different units for size, distance, and time.

**Absolute unit**

- `px`: CSS pixel, a reference unit for screen layout. It is not necessarily one physical device pixel.

**Font-relative units**

- `em`: relative to the computed font size of the relevant element; in properties such as `font-size`, it is based on the parent's font size.
- `rem`: relative to the root element's font size.

**Viewport-relative units**

- `vw`, `vh`: relative to viewport dimensions.
- `svh`, `lvh`, `dvh): small, large, and dynamic viewport height units.
- `vmin`, `vmax`: relative to the smaller or larger viewport dimension.

**Percentage**

A percentage is resolved according to the property-specific rules and the relevant reference value, often a containing block dimension.

Example:

```css
.page {
  width: 90%;
  max-width: 70rem;
  margin-inline: auto;
  padding: 1rem;
}

h1 {
  font-size: 2rem;
}
```

Use `rem` for scalable type and spacing systems, percentages for relationships to a containing context, and viewport units when the design genuinely depends on viewport dimensions. The exact choice depends on the property and layout.

## 2. Selectors and Relationships

### 2.1 Attribute selectors

Attribute selectors match elements based on the presence or value of attributes.

```css
/* Has the attribute */
input[required] {
  border-color: crimson;
}

/* Exact value */
input[type="email"] {
  max-width: 24rem;
}

/* Value begins with */
a[href^="https"] {
  text-decoration-thickness: 2px;
}

/* Value ends with */
a[href$=".pdf"] {
  font-weight: 600;
}

/* Value contains */
[data-state*="open"] {
  display: block;
}
```

Attribute selectors are useful when the attribute itself is meaningful to the styling rule. Avoid creating brittle selectors that depend on incidental content values.

### 2.2 Combinators

Combinators describe relationships between elements.

| Combinator | Meaning | Example |
|---|---|---|
| Descendant (space) | Any descendant | `.card p` |
| Child (`>`) | Direct child | `.card > p` |
| Adjacent sibling (`+`) | Immediately following sibling | `h2 + p` |
| General sibling (`~`) | Later sibling with same parent | `h2 ~ p` |

Example:

```css
/* Any paragraph inside a card */
.card p {
  color: #444;
}

/* Only direct child paragraphs */
.card > p {
  margin-block: 0.5rem;
}

/* First paragraph immediately after a heading */
h2 + p {
  font-size: 1.1rem;
}

/* All paragraphs after a heading at the same parent level */
h2 ~ p {
  line-height: 1.6;
}
```

Prefer selectors that express a stable relationship. Deeply nested selectors can couple styling to markup structure and make components difficult to refactor.

### 2.3 Pseudo-classes

A pseudo-class selects an element based on a state, position, or condition.

```css
a:hover {
  text-decoration: underline;
}

button:focus-visible {
  outline: 3px solid royalblue;
  outline-offset: 3px;
}

li:first-child {
  font-weight: 700;
}

li:nth-child(odd) {
  background: #f7f7f7;
}

input:disabled {
  opacity: 0.6;
}

input:checked {
  accent-color: seagreen;
}
```

Common pseudo-classes:

- Interaction: `:hover`, `:active`, `:focus`, `:focus-visible`.
- Structural: `:first-child`, `:last-child`, `:nth-child()`, `:only-child`.
- Form state: `:checked`, `:disabled`, `:required`, `:valid`, `:invalid`.
- Relationship and logic: `:not()`, `:is()`, `:where()`, `:has()`.
- Targeting: `:target`, `:root`.

Do not rely on hover alone for important information because touch and keyboard users may not have the same hover interaction.

### 2.4 Pseudo-elements

Pseudo-elements style a specific part of an element or create a generated box.

```css
.note::before {
  content: "Note: ";
  font-weight: 700;
}

.article p::first-line {
  font-weight: 600;
}

input::placeholder {
  color: #777;
}
```

Common examples include:

- `::before` and `::after`: generated content.
- `::first-letter` and `::first-line`: parts of text.
- `::marker`: list marker.
- `::selection`: selected text.
- `::placeholder`: placeholder text in form controls.

Generated content should not be the only place where essential information is provided. A screen reader or other consumer may not interpret decorative generated content in the same way as real document text.

### 2.5 The :is(), :where(), :not(), and :has() selectors

These functional pseudo-classes make selector logic more expressive.

```css
/* Match any listed heading */
:is(h1, h2, h3) {
  font-family: system-ui, sans-serif;
}

/* Same matching behavior, but zero specificity */
:where(header, main, footer) a {
  color: inherit;
}

/* Match paragraphs that are not muted */
p:not(.muted) {
  color: #222;
}

/* Match a card that contains a featured badge */
.card:has(.badge--featured) {
  border-color: gold;
}
```

Specificity behavior:

- `:is()` takes the specificity of the most specific selector in its argument list.
- `:not()` takes the specificity of its argument selector list.
- `:has()` takes the specificity of its argument selector list.
- `:where()` always has zero specificity, including its arguments.

These selectors can reduce repetition, but complex relational selectors should still be understandable and tested in supported browsers.

## 3. Cascade, Inheritance and Specificity

### 3.1 What is the CSS cascade?

The cascade is the algorithm browsers use to determine which declaration applies when multiple declarations set the same property on the same element.

It is not simply “the most specific selector wins.” Before specificity is compared, the browser considers factors such as origin, importance, and cascade layer. Scope proximity and source order can also matter.

A simplified mental model:

```text
Collect declarations that apply
        ↓
Compare origin and importance
        ↓
Compare cascade layer order
        ↓
Compare specificity
        ↓
Compare scoping proximity (where applicable)
        ↓
Use source order as the final tie-breaker
```

The complete cascade includes additional details such as animations, transitions, encapsulation contexts, and the special handling of CSS-wide keywords. The ordering above is a learning model, not a complete specification table.

### 3.2 Cascade origins

Declarations can come from different origins:

- **User-agent styles:** browser defaults.
- **User styles:** styles supplied by the user or user environment.
- **Author styles:** styles supplied by the website or application.

The cascade compares origin and importance according to defined precedence rules. Important declarations have a different ordering from normal declarations; user-important declarations can outrank author-important declarations.

Browser defaults are not a reliable design system. Applications should define the styles they depend on.

### 3.3 Specificity

Specificity is a weight used to compare selectors within the relevant cascade origin, importance, and layer context.

A common representation uses four components:

```text
(inline, IDs, classes/attributes/pseudo-classes, types/pseudo-elements)
```

For ordinary author selectors, compare the columns from left to right. This is not a decimal number; one column does not carry into another.

Examples:

| Selector | Specificity |
|---|---|
| `p` | `(0,0,0,1)` |
| `.card` | `(0,0,1,0)` |
| `#header` | `(0,1,0,0)` |
| `main .card p` | `(0,0,1,2)` |
| `#app .card button` | `(0,1,1,1)` |
| `[type="email"]` | `(0,0,1,0)` |
| `:where(#app .card)` | `(0,0,0,0)` |

Inline style declarations are treated specially in the cascade and are not simply another ordinary ID selector.

### 3.4 Specificity of functional selectors

Important rules:

- `:is()` contributes the specificity of its most specific argument.
- `:not()` contributes the specificity of its most specific argument.
- `:has()` contributes the specificity of its most specific argument.
- `:where()` contributes zero specificity.
- The pseudo-element itself contributes a type-level component.
- The selector list in `:nth-child(An+B of S)` contributes the specificity of the most specific selector in `S`, in addition to the pseudo-class specificity.

Example:

```css
:is(.card, #featured) p {
  color: navy;
}
```

The `:is()` argument list contributes the specificity of `#featured`, even when the element happens to match through `.card`.

### 3.5 Inheritance

Some CSS properties are inherited from the parent to descendants; others are not.

Common inherited properties:

- `color`
- `font-family`
- `font-size`
- `font-weight`
- `line-height`
- `visibility)

Common non-inherited properties:

- `margin`
- `padding`
- `border`
- `width`
- `height`
- `display`
- `position`

Example:

```css
body {
  color: #222;
  font-family: system-ui, sans-serif;
}

.card {
  border: 1px solid #ddd;
  padding: 1rem;
}
```

Text inside `.card` inherits the body's color and font family unless another applicable declaration changes them. The card's border and padding do not propagate to its descendants.

Inheritance is a property-specific behavior, not a general rule that all styles flow down the DOM.

### 3.6 CSS-wide keywords

CSS provides keywords that control how a property's value is resolved.

| Keyword | Meaning |
|---|---|
| `inherit` | Use the parent's computed value |
| `initial` | Use the property's initial value |
| `unset` | Behave as `inherit` for inherited properties and `initial` otherwise |
| `revert` | Roll back the value to the previous cascade origin |
| `revert-layer` | Roll back the value to a previous cascade layer |

Example:

```css
.card {
  color: inherit;
  border-color: initial;
}

.button {
  all: unset;
}
```

Be careful with `all: unset`: it resets nearly all CSS properties on the element, subject to the property's definition and the exceptions for direction and unicode-bidi. It can remove useful native control behavior and defaults.

### 3.7 Cascade layers

Cascade layers allow authors to establish an explicit ordering among groups of CSS rules.

```css
@layer reset, base, components, utilities;

@layer reset {
  * {
    box-sizing: border-box;
  }
}

@layer base {
  body {
    margin: 0;
    font-family: system-ui, sans-serif;
  }
}

@layer components {
  .button {
    padding: 0.75rem 1rem;
    border-radius: 0.5rem;
  }
}

@layer utilities {
  .text-center {
    text-align: center;
  }
}
```

For normal declarations, later layers have precedence over earlier layers. For important declarations, the layer order is reversed. Normal unlayered author declarations take precedence over normal declarations in named layers.

Layers help organize CSS by intent and reduce the need for specificity escalation. They do not eliminate the need to understand origin, importance, and specificity.

### 3.8 Source order

When declarations are otherwise equal in the cascade, the later declaration wins.

```css
.notice {
  color: green;
}

.notice {
  color: darkgreen;
}
```

The computed color is `darkgreen`, assuming no other cascade factor changes the result.

Source order is a tie-breaker, not a universal override mechanism. A later low-specificity rule does not automatically beat an earlier high-specificity rule in the same layer and origin.

## 4. Values, Custom Properties and Debugging

### 4.1 Specified, computed, used and actual values

CSS values pass through several stages:

- **Declared value:** a value written in a CSS declaration.
- **Cascaded value:** the declaration selected by the cascade.
- **Specified value:** the value after cascade and defaulting rules.
- **Computed value:** the value after inheritance and computation steps defined for the property.
- **Used value:** the value after layout-dependent calculations.
- **Actual value:** the value after implementation-specific constraints and final adjustments.

For example, a percentage width may remain a percentage at one stage and resolve against a containing block during layout. Font-relative values may be converted according to the property's computation rules.

This explains why the value written in a stylesheet, the value shown as computed in developer tools, and the final rendered pixels are not always identical.

### 4.2 CSS custom properties

Custom properties store reusable values and are accessed using `var()`.

```css
:root {
  --color-primary: #2457c5;
  --color-text: #20242a;
  --space-md: 1rem;
  --radius-card: 0.75rem;
}

.button {
  color: white;
  background: var(--color-primary);
  border-radius: var(--radius-card);
  padding: var(--space-md);
}

.card {
  color: var(--color-text);
}
```

Custom properties:

- Are declared with names beginning with `--`.
- Participate in inheritance.
- Are resolved where they are used.
- Can be overridden in narrower scopes.
- Can provide fallback values.

```css
.button {
  background: var(--button-bg, royalblue);
}
```

The fallback is used when the custom property is missing or invalid at computed-value time. A fallback does not automatically rescue every invalid value or type mismatch in every context.

### 4.3 Scope and theming with custom properties

```css
:root {
  color-scheme: light;
  --surface: white;
  --text: #20242a;
}

[data-theme="dark"] {
  color-scheme: dark;
  --surface: #17191d;
  --text: #f4f5f7;
}

.page {
  color: var(--text);
  background: var(--surface);
}
```

Because custom properties inherit, a subtree can override tokens for its own theme. This makes them useful for component themes and design tokens.

Custom properties are not the same as preprocessor variables. They exist in the browser's CSS model, participate in the cascade, and can be changed at runtime.

### 4.4 The var() dependency cycle

Custom properties can reference one another. A cycle makes the involved custom properties invalid at computed-value time.

```css
:root {
  --a: var(--b);
  --b: var(--a);
}
```

Avoid cyclic token references. Keep token dependencies simple and use fallbacks where a sensible default exists.

### 4.5 Debugging the cascade in browser developer tools

When a style does not apply as expected:

1. Inspect the target element in the Elements/Inspector panel.
2. Find the property in the Styles panel.
3. Identify declarations that match the element.
4. Look for crossed-out declarations and the winning declaration.
5. Compare selector specificity and cascade layer.
6. Check origin and importance, including inline styles and `!important`.
7. Inspect inherited values and the computed value.
8. Check whether a media query or state selector currently matches.
9. Disable declarations one at a time to isolate the cause.

The Computed panel is useful for understanding the final resolved property value. The Styles panel helps explain which rules contributed to it and why other declarations lost.

### 4.6 Why !important should be used carefully

```css
.button {
  color: white !important;
}
```

`!important` changes the priority of a declaration in the cascade. It is sometimes appropriate for user-required overrides or narrowly defined utility behavior, but frequent use makes the cascade harder to reason about.

Before adding it, check:

- Is the selector targeting the right element?
- Is the declaration in the intended cascade layer?
- Is an inline or third-party style involved?
- Can the rule be corrected at its source?
- Is a component boundary or design token missing?

Do not treat `!important` as a substitute for understanding the cascade.

## 5. Practical Cascade Walkthrough

Consider:

```html
<p id="intro" class="message">Hello CSS</p>
```

```css
p {
  color: black;
}

.message {
  color: blue;
}

#intro {
  color: purple;
}

p.message {
  color: green;
}
```

All four selectors match the paragraph. Their specificity values:

| Selector | Specificity |
|---|---|
| `p` | `(0,0,0,1)` |
| `.message` | `(0,0,1,0)` |
| `#intro` | `(0,1,0,0)` |
| `p.message` | `(0,0,1,1)` |

The ID selector wins in this example, so the text is purple. This assumes the declarations are otherwise in the same relevant origin, importance, and layer context.

Now add:

```css
@layer components {
  #intro {
    color: orange;
  }
}
```

If the earlier rules are normal unlayered author declarations, the unlayered normal declaration wins over the normal declaration inside the named layer, despite the ID selector's specificity being the same. This demonstrates why cascade layers are evaluated before specificity.

## 6. Common Mistakes

| Mistake | Why it causes problems | Better approach |
|---|---|---|
| Styling everything with IDs | High specificity makes reuse and overrides difficult | Prefer classes for reusable styling |
| Deeply nested selectors | Couples CSS to exact markup structure | Use shallow component-oriented selectors |
| Assuming specificity is the whole cascade | Origin, importance, and layers are evaluated earlier | Debug the full cascade order |
| Using `!important` everywhere | Makes overrides difficult to maintain | Fix the rule or layer at its source |
| Using inline styles for all styling | Couples presentation to markup | Prefer external stylesheets and tokens |
| Confusing `em` and `rem` | Can produce unexpected compounded sizing | Understand the reference font size |
| Using viewport units for every dimension | Can cause awkward scaling and overflow | Choose units based on the layout relationship |
| Using `:hover` as the only interaction state | Touch and keyboard interactions differ | Provide focus and other relevant states |
| Using generated content for essential information | Content may not be exposed consistently | Put essential information in the document |
| Overusing `all: unset` | Can remove useful native styles and behavior | Reset only the properties you need |

## 7. Best Practices

- Prefer external stylesheets for shared application styling.
- Use classes for reusable styling and reserve IDs primarily for unique identification and fragment targets.
- Keep selectors shallow and understandable.
- Choose units according to the relationship being expressed.
- Understand which properties inherit and which do not.
- Treat specificity as one part of the cascade, not the entire algorithm.
- Use cascade layers to establish predictable styling precedence in larger projects.
- Avoid escalating specificity to override unrelated styles.
- Use `!important` sparingly and document exceptional use.
- Store repeated design values in custom properties.
- Keep essential content in HTML rather than generated pseudo-element content.
- Use browser developer tools to inspect matching, overridden, inherited, and computed declarations.
- Test interaction states such as focus, hover, active, and disabled.

## 8. Practical Examples

### Example 1: A small stylesheet

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>CSS Basics</title>
    <link rel="stylesheet" href="/styles.css" />
  </head>
  <body>
    <main class="page">
      <article class="card">
        <h1 class="card__title">Learn CSS</h1>
        <p class="card__description">
          Understand selectors, values, and the cascade.
        </p>
        <a class="button" href="/learn">Start learning</a>
      </article>
    </main>
  </body>
</html>
```

```css
:root {
  --color-text: #20242a;
  --color-primary: #2457c5;
  --surface: #ffffff;
  --space: 1rem;
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  color: var(--color-text);
  font-family: system-ui, sans-serif;
}

.page {
  width: min(90%, 70rem);
  margin-inline: auto;
  padding-block: 3rem;
}

.card {
  padding: calc(var(--space) * 1.5);
  background: var(--surface);
  border: 1px solid #d8dce2;
  border-radius: 0.75rem;
}

.card__title {
  margin-block-start: 0;
}

.card__description {
  line-height: 1.6;
}

.button {
  display: inline-block;
  padding: 0.75rem 1rem;
  color: white;
  background: var(--color-primary);
  text-decoration: none;
  border-radius: 0.4rem;
}

.button:focus-visible {
  outline: 3px solid orange;
  outline-offset: 3px;
}
```

### Example 2: Selector relationships

```html
<article class="card">
  <h2>CSS selectors</h2>
  <p>First paragraph</p>
  <div>
    <p>Nested paragraph</p>
  </div>
  <a href="/selectors">Read more</a>
</article>
```

```css
.card > p {
  color: navy;
}

.card p {
  line-height: 1.6;
}

.card h2 + p {
  font-weight: 700;
}

.card a[href^="/"] {
  text-decoration-thickness: 2px;
}
```

The direct-child selector targets only the first paragraph. The descendant selector targets both paragraphs. The adjacent sibling selector targets the paragraph immediately following the heading.

## 9. Interview Questions and Answers

### Foundational questions
**1. What is CSS?**

CSS is a style sheet language that describes how HTML and other structured documents are presented. It controls typography, colors, spacing, layout, and visual behavior across different contexts.

**2. What is the difference between a CSS property and a value?**

A property identifies what aspect is being configured, such as `color`. A value specifies the setting, such as `blue`. Together they form a declaration: `color: blue;`.

**3. What are the three ways to apply CSS to HTML?**

External stylesheets loaded with `link`, internal stylesheets written in a `style` element, and inline styles written in an element's `style` attribute.

**4. What is the difference between a class selector and an ID selector?**

A class selector begins with a dot and can match many elements. An ID selector begins with a hash and matches the element with that ID. Classes are generally better for reusable styling.

**5. What is the difference between `em` and `rem`?**

`em` is relative to the relevant element's computed font size, with special reference rules for the `font-size` property. `rem` is relative to the root element's font size.

### Applied understanding questions
**6. What is the difference between a pseudo-class and a pseudo-element?**

A pseudo-class selects an element based on state, position, or condition, such as `:hover` or `:first-child`. A pseudo-element represents or styles a specific part of an element or generated box, such as `::before` or `::first-line`.

**7. What is the difference between a descendant and child combinator?**

A descendant combinator (space) matches elements at any depth inside another element. A child combinator (`>`) matches only direct children.

**8. What is CSS inheritance?**

Inheritance is the process by which certain properties obtain their values from an ancestor when no other value overrides them. Text-related properties commonly inherit; margins and borders generally do not.

**9. What does `:nth-child()` do?**

It selects elements based on their position among siblings. For example, `:nth-child(odd)` matches elements in odd-numbered positions.

**10. What is the purpose of `:focus-visible`?**

It matches an element when the browser determines that focus should be visibly indicated, commonly for keyboard navigation. It helps provide clear focus styling without necessarily showing the same treatment for every pointer interaction.

**11. What is the difference between `:is()` and `:where()`?**

Both can group selectors. `:is()` contributes the specificity of its most specific argument, while `:where()` always has zero specificity.

### Layout, rendering and debugging questions
**12. What is the CSS cascade?**

The cascade is the algorithm that resolves competing declarations. It considers origin, importance, cascade layers, specificity, scope proximity where relevant, and source order.

**13. Does the most specific selector always win?**

No. Origin, importance, and cascade layer precedence are considered before specificity. For example, a normal unlayered author declaration outranks a normal author declaration inside a named layer.

**14. How is CSS specificity calculated?**

Specificity is compared in columns: inline style level, IDs, classes/attributes/pseudo-classes, and types/pseudo-elements. Compare from left to right. It is not a decimal score where values carry between columns.

**15. What is the specificity of `:where(.card #main)`?**

Zero. The `:where()` pseudo-class and its selector arguments contribute no specificity.

**16. What are cascade layers?**

Cascade layers let authors define explicit precedence groups using `@layer`. For normal declarations, later layers take precedence over earlier layers, and unlayered normal declarations take precedence over named-layer normal declarations. Important declarations reverse layer order.

**17. What does `inherit`, `initial`, and `unset` mean?**

`inherit` uses the parent's computed value. `initial` uses the property's initial value. `unset` behaves like `inherit` for inherited properties and `initial` for non-inherited properties.

### Architecture and scenario questions
**18. Why is using IDs for all CSS selectors discouraged?**

IDs have high specificity and are intended to identify a unique element. Repeated ID-based styling creates difficult override relationships and reduces reuse. Classes are generally easier to compose and maintain.

**19. Two declarations have the same specificity, but the earlier one wins. What might explain this?**

Specificity is not the only factor. The declarations may differ in origin, importance, or cascade layer. Transitions and animations can also affect the final value. Inspect the complete cascade rather than assuming source order is decisive.

**20. What are CSS custom properties, and how do they differ from Sass variables?**

CSS custom properties are runtime values that participate in the cascade and inheritance and can be read or changed by the browser. Sass variables are generally resolved during preprocessing and do not remain as runtime CSS variables.

**21. What is the difference between computed and used values?**

A computed value is produced after the relevant cascade, inheritance, and property computation rules. A used value is determined after additional layout-dependent calculations. A percentage width, for example, may need its containing block's dimensions to become a used length.

**22. How would you debug a CSS rule that appears not to work?**

Inspect the element, verify the selector matches, find the declaration in the Styles panel, identify overridden rules, check origin/importance/layer/specificity, inspect inherited and computed values, and verify relevant media or state conditions.

## 10. Practical Exercises

1. Create an external stylesheet and connect it to an HTML page using `link`.
2. Style headings, paragraphs, links, and buttons using type and class selectors.
3. Write examples of ID, attribute, grouping, descendant, child, adjacent sibling, and general sibling selectors.
4. Use pseudo-classes to style hover, focus-visible, checked, disabled, and nth-child states.
5. Use `:is()`, `:where()`, `:not()`, and `:has()` in a small component stylesheet.
6. Given five competing declarations, calculate their specificity and determine the winner under the same origin and layer.
7. Create three cascade layers named `reset`, `components`, and `utilities`. Test normal and important declarations across them.
8. Define a small set of custom properties for colors, spacing, and border radius. Override them inside a themed container.
9. Use browser developer tools to debug a declaration that is overridden by another selector.
10. Build a simple card component using external CSS, reusable classes, and a visible keyboard focus state.

## 11. Key Takeaways

- CSS controls presentation while HTML describes content and meaning.
- A CSS rule consists of a selector and one or more declarations.
- Selectors can target elements by type, class, ID, attributes, relationships, and states.
- Pseudo-classes represent states or conditions; pseudo-elements target parts or generated boxes.
- The cascade considers origin, importance, layers, specificity, scope proximity, and source order.
- Specificity is compared by columns and is not a simple decimal score.
- Inheritance applies only to properties defined to inherit or explicitly assigned inheritance behavior.
- Cascade layers provide a deliberate way to organize precedence.
- Custom properties are runtime CSS values that participate in inheritance and the cascade.
- Browser developer tools are essential for understanding matched, overridden, inherited, and computed styles.

---

[← Previous: Semantic HTML, Text, Links and Media](02-semantic-html-text-links-and-media.md) · [Back to HTML & CSS](../README.md) · [Next: HTML Forms and User Input](../02-intermediate/04-html-forms-and-user-input.md)
