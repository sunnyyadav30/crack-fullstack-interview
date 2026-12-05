# Chapter 05 — CSS Box Model, Display and Positioning

> **Level:** Intermediate  
> **Focus:** How CSS calculates element dimensions, controls layout participation, and places elements in a document.

## Learning objectives

By the end of this chapter, you should be able to:

- Explain the content, padding, border, and margin areas of the CSS box model.
- Calculate an element's rendered dimensions under `content-box` and `border-box`.
- Understand margin collapsing, overflow, and intrinsic sizing.
- Distinguish block, inline, inline-block, and other display behaviors.
- Explain normal flow, containing blocks, and the positioning schemes.
- Use relative, absolute, fixed, and sticky positioning appropriately.
- Diagnose stacking contexts and common `z-index` surprises.
- Build predictable layouts using sizing constraints, spacing, and positioning.

---

## 1. The CSS box model

### 1.1 Everything is a box

CSS lays out elements using rectangular boxes. Even when an element contains text or an image, the browser computes a box (or, for some inline content, a set of fragments) that participates in layout and painting.

The classic box model has four nested areas:

1. **Content** — text, image, or child content.
2. **Padding** — space between content and border.
3. **Border** — the edge around padding and content.
4. **Margin** — outside space separating the element from neighboring boxes.

<figure>
  <img alt="CSS box model illustration" src="https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model/box-model.png">
</figure>

The browser calculates these areas from CSS properties such as `width`, `height`, `padding`, `border`, and `margin`.

### 1.2 Content-box sizing

By default, CSS uses `box-sizing: content-box`.

```css
.card {
  width: 300px;
  padding: 20px;
  border: 5px solid #333;
  margin: 12px;
}
```

For a horizontal dimension:

- Content width = 300px
- Left and right padding = 40px total
- Left and right border = 10px total
- Border-box width = 350px
- Margin-box width, including both margins = 374px

The declared `width` describes the content box, not the outside edge.

[
\text{border-box width} = \text{content width} + P_L + P_R + B_L + B_R
]

Margins are outside the border box and are not included in the element's border-box width.

### 1.3 Border-box sizing

With `box-sizing: border-box`, the declared width includes content, padding, and border.

```css
.card {
  box-sizing: border-box;
  width: 300px;
  padding: 20px;
  border: 5px solid #333;
}
```

The border-box remains 300px wide. The content area becomes 250px:

[
\text{content width} = \text{declared width} - P_L - P_R - B_L - B_R
]

A common project-wide reset is:

```css
*, 
*::before,
*::after {
  box-sizing: border-box;
}
```

This makes component dimensions easier to reason about because padding and borders are included in declared sizes. It does not mean margins are included.

### 1.4 Width, height, and sizing constraints

Common sizing properties:

- `width`, `height`: preferred dimensions, subject to layout rules and constraints.
- `min-width`, `min-height`: lower bounds.
- `max-width`, `max-height`: upper bounds.
- `inline-size`, `block-size`: logical equivalents that follow writing mode.
- `min-inline-size`, `max-inline-size`, `min-block-size`, `max-block-size`: logical constraints.

```css
.article {
  width: 80%;
  max-width: 70rem;
  min-width: 18rem;
  margin-inline: auto;
}
```

A percentage width is generally resolved against a containing block's relevant dimension. The exact containing block depends on the formatting and positioning context.

For images and other replaced elements, constrain dimensions without distorting the intrinsic aspect ratio:

```css
img {
  max-width: 100%;
  height: auto;
}
```

### 1.5 Margins and padding

Padding is inside the border; margin is outside it.

```css
.panel {
  padding: 1.5rem;
  margin-block: 2rem;
  margin-inline: auto;
}
```

- Padding contributes to the box's border-box dimensions.
- Margins create separation outside the border.
- Backgrounds generally paint through the padding area, but not the margin area.
- Margins can be negative; padding cannot.
- `margin-inline: auto` can center a block with a constrained width when the layout has available inline space.

Use logical properties such as `margin-inline` and `padding-block` when the design should adapt to different writing directions.

### 1.6 Borders and outlines

A border is part of the box model and affects the border-box dimensions under `content-box` sizing. An outline is painted outside the border and does not take up layout space.

```css
.input {
  border: 1px solid #777;
}

.input:focus-visible {
  outline: 3px solid royalblue;
  outline-offset: 2px;
}
```

Do not remove visible focus indicators without providing a clear replacement.

### 1.7 Margin collapsing

In normal block flow, vertical margins of certain adjacent block boxes can collapse rather than add together.

For two positive adjoining margins, the resulting gap is typically the larger margin, not their sum.

```css
.first {
  margin-bottom: 24px;
}

.second {
  margin-top: 16px;
}
```

In a common normal-flow case, the vertical gap is 24px rather than 40px.

Important boundaries and exceptions:

- Horizontal margins do not collapse.
- Margins between flex items and grid items do not collapse.
- Floats and absolutely positioned boxes do not participate in ordinary vertical margin collapsing.
- Borders, padding, inline content, or a new block formatting context can prevent certain parent/child or adjoining margin collapses.
- Empty blocks can have their own margins collapse in ways that surprise developers.

Margin collapsing is a layout rule, not a browser bug. When predictable spacing is important, use a parent layout with `gap`, or establish a suitable formatting context rather than relying on collapsed margins.

### 1.8 Overflow

Overflow describes what happens when content does not fit its box.

```css
.code-panel {
  max-height: 18rem;
  overflow: auto;
}
```

Common values:

| Value | Behavior |
|---|---|
| `visible` | Content can paint outside the box; this is the initial value in common cases. |
| `hidden` | Overflow is clipped; no user-facing scrollbars are provided. |
| `clip` | Clips overflow and does not create a scroll container. |
| `scroll` | Provides scrolling mechanism even when content currently fits. |
| `auto` | Provides scrolling when needed. |

The two axes can be configured independently with `overflow-x` and `overflow-y`, subject to computed-value interactions in the CSS specification.

Use clipping intentionally. It can cut off focus outlines, shadows, menus, and content that users need to reach.

---

## 2. Display and formatting contexts

### 2.1 The display property

The `display` property controls how an element participates in layout and, in modern CSS, can specify both its outer and inner display behavior.

Common values:

| Value | Outer behavior | Inner layout behavior |
|---|---|---|
| `block` | Block-level participation | Flow layout |
| `inline` | Inline-level participation | Inline formatting |
| `inline-block` | Inline-level participation | Block-like internal box |
| `flex` | Block-level flex container | Flex layout for children |
| `inline-flex` | Inline-level flex container | Flex layout for children |
| `grid` | Block-level grid container | Grid layout for children |
| `inline-grid` | Inline-level grid container | Grid layout for children |
| `none` | No generated box | Descendants are not rendered as boxes |

Modern two-value syntax makes the outer/inner distinction explicit:

```css
/* Conceptual equivalents */
.block-like { display: block flow; }
.inline-like { display: inline flow; }
.inline-flex-like { display: inline flex; }
```

Browsers commonly accept familiar single-keyword forms such as `block`, `inline`, and `inline-flex`.

### 2.2 Block-level behavior

A block-level box generally starts on a new line in normal flow and participates in its parent block formatting context.

```html
<div class="card">First card</div>
<div class="card">Second card</div>
```

```css
.card {
  width: 20rem;
  padding: 1rem;
  border: 1px solid #bbb;
}
```

A block box's auto inline size typically fills the available space in its containing block, subject to constraints and other layout rules.

### 2.3 Inline behavior

Inline boxes participate in an inline formatting context, flowing with text. Their line boxes can wrap across lines.

```html
<p>
  Read the <a href="/guide">guide</a> and
  <strong>remember this point</strong>.
</p>
```

For non-replaced inline boxes, `width` and `height` generally do not apply in the same way they do to block boxes. Vertical padding and borders can paint around inline fragments without increasing line box height as a block's padding would.

### 2.4 Inline-block behavior

An inline-block participates in inline flow externally but behaves like a block container internally.

```css
.badge {
  display: inline-block;
  padding: 0.25rem 0.6rem;
  width: max-content;
  border-radius: 999px;
}
```

It can have width and height while sitting alongside text or other inline-level boxes. Inline-block elements align on the baseline by default, which can produce unexpected vertical alignment.

### 2.5 display: none vs visibility: hidden vs opacity

| Property | Takes layout space? | Normally visible? | Pointer/interaction implications |
|---|---:|---:|---|
| `display: none` | No | No | Element is removed from the rendered box tree. |
| `visibility: hidden` | Yes | No | Hidden element generally cannot be interacted with. |
| `opacity: 0` | Yes | Transparent | Can still receive pointer or keyboard interaction unless separately managed. |

These are not interchangeable. If content is visually hidden but should remain available to assistive technology, use an appropriate visually-hidden pattern rather than assuming `display: none` or `visibility: hidden` is suitable.

### 2.6 Normal flow

Normal flow is the default layout behavior for block and inline content when no other layout or positioning mechanism changes its participation.

A simplified block-flow example:

```html
<main>
  <h1>Page title</h1>
  <p>Introductory paragraph.</p>
  <section>Additional content.</section>
</main>
```

The browser lays out block boxes in sequence and inline content within line boxes. Floats, positioned elements, flex, and grid can alter the ordinary flow model.

### 2.7 Block formatting contexts

A block formatting context (BFC) is a self-contained block layout environment with specific rules for floats, margins, and containment.

Common ways to establish a BFC include:

- A float.
- An absolutely positioned element.
- An inline-block.
- A flex container or grid container.
- An element with `display: flow-root`.
- Certain overflow values other than `visible` or `clip`.

For modern containment of floats, `display: flow-root` is often the clearest intent:

```css
.article {
  display: flow-root;
}
```

A BFC prevents its contents' floats from escaping its block layout boundary and prevents its own margins from collapsing with adjoining outside margins in relevant cases. It is not the same thing as a stacking context.

### 2.8 Floats and clearing

Floats were designed primarily to let content, especially text, wrap around an element.

```css
.figure {
  float: inline-start;
  max-width: 14rem;
  margin-inline-end: 1rem;
}
```

Floats are not a general-purpose modern page layout system. Prefer Flexbox or Grid for component and page layout.

If older markup needs a parent to contain floated children, a clearfix pattern or `display: flow-root` can help. Avoid adding floats to new layouts merely to position columns.

---

## 3. Positioning and containing blocks

### 3.1 The position property

CSS positioning changes how a box is placed and whether it participates in normal flow.

| Value | In normal flow? | Main behavior |
|---|---:|---|
| `static` | Yes | Default positioning; inset properties do not offset it. |
| `relative` | Yes | Box keeps its original flow space and is visually offset from its normal position. |
| `absolute` | No | Removed from normal flow and positioned against its containing block. |
| `fixed` | No | Usually positioned relative to the viewport; may use a different containing block in special ancestor contexts. |
| `sticky` | Yes | Behaves like relative until a scroll threshold, then sticks within its scroll container constraints. |

### 3.2 Static positioning

`position: static` is the default. Properties such as `top`, `right`, `bottom`, and `left` do not reposition a statically positioned box.

```css
.item {
  position: static;
  top: 1rem; /* has no positioning effect */
}
```

### 3.3 Relative positioning

Relative positioning offsets an element from its normal position while preserving its original space in normal flow.

```css
.avatar {
  position: relative;
  top: 4px;
  left: 4px;
}
```

It is commonly used to establish a containing block for absolutely positioned descendants:

```css
.card {
  position: relative;
}

.card__badge {
  position: absolute;
  inset-block-start: 0.75rem;
  inset-inline-end: 0.75rem;
}
```

The card remains in normal flow. The badge is positioned relative to the card's padding box in the usual case.

### 3.4 Absolute positioning

An absolutely positioned element is removed from normal flow. It does not reserve its ordinary layout space.

```html
<div class="card">
  <span class="badge">New</span>
  <h2>Product title</h2>
  <p>Product description.</p>
</div>
```

```css
.card {
  position: relative;
  padding: 2rem;
}

.badge {
  position: absolute;
  inset-block-start: 0.5rem;
  inset-inline-end: 0.5rem;
}
```

The containing block is determined by CSS rules. For a positioned descendant, it is commonly formed by the padding box of the nearest ancestor that establishes the relevant positioned containing block. Transforms and some other properties can also establish containing blocks for positioned descendants.

Avoid assuming every absolute element is positioned relative to the viewport. Inspect its ancestor chain.

### 3.5 Fixed positioning

A fixed element is removed from normal flow and is commonly positioned relative to the viewport.

```css
.support-button {
  position: fixed;
  inset-inline-end: 1.5rem;
  inset-block-end: 1.5rem;
}
```

Fixed positioning is useful for persistent controls, but consider:

- It can obscure content at small viewport sizes.
- Mobile browser viewport behavior can differ from a simplistic desktop mental model.
- A transformed or otherwise qualifying ancestor can establish a containing block, changing the expected reference from the viewport.
- Keyboard focus and reading order must still make sense.

### 3.6 Sticky positioning

Sticky positioning combines normal-flow placement with scroll-dependent sticking.

```css
.table-heading {
  position: sticky;
  top: 0;
  z-index: 2;
  background: white;
}
```

A sticky element:

- Retains its place in normal flow.
- Requires a non-auto inset threshold on the relevant axis to stick.
- Sticks relative to its nearest relevant scroll container, subject to containing block boundaries.
- Can be constrained by ancestor overflow and available space.

Common reasons sticky appears not to work:

1. No inset such as `top: 0` is set on the intended axis.
2. An ancestor creates an unexpected scrolling mechanism.
3. The sticky box has no room to move within its containing block.
4. The scroll is happening on a different ancestor than expected.

### 3.7 Inset and logical positioning properties

Physical inset properties:

- `top`
- `right`
- `bottom`
- `left`

Logical inset properties:

- `inset-block-start`
- `inset-block-end`
- `inset-inline-start`
- `inset-inline-end`
- `inset-block`
- `inset-inline`
- `inset`

Logical properties adapt to writing mode and text direction. Prefer them for internationalized interfaces where appropriate.

### 3.8 z-index and stacking contexts

`z-index` controls stack level within a stacking context for applicable boxes. A larger integer does not guarantee that an element appears above every other element on the page.

A stacking context is created by several CSS conditions, including (not exhaustive):

- The root element.
- Positioned elements with a non-auto `z-index`.
- Fixed and sticky positioned elements.
- Flex or grid items with a non-auto `z-index`.
- Elements with `opacity` less than 1.
- Elements with transforms, filters, or certain other effects.
- Elements with `isolation: isolate`.
- Certain containment and blending configurations.

Example:

```css
.modal-layer {
  position: fixed;
  z-index: 100;
}

.modal {
  position: relative;
  z-index: 1;
}
```

If a child belongs to a stacking context below a sibling context, increasing the child's `z-index` may not let it escape. The parent context is stacked as a unit against sibling contexts.

Conceptual example:

```mermaid
flowchart TD
  A[Root stacking context] --> B[Context A: z-index 1]
  A --> C[Context B: z-index 2]
  B --> D[Child: z-index 9999]
  C --> E[Child: z-index 0]
  F[Context B is painted above Context A as a unit]
```

The child with 9999 cannot escape Context A to overtake Context B. Diagnose the ancestor stacking contexts rather than endlessly increasing numbers.

### 3.9 Positioning and normal-flow space

The following diagram summarizes the high-level difference:

```mermaid
flowchart TD
  A[Element in normal flow] --> B{Position value}
  B -->|static| C[Normal flow; no inset offset]
  B -->|relative| D[Flow space retained; visual offset]
  B -->|sticky| E[Flow space retained; sticks at threshold]
  B -->|absolute| F[Removed from normal flow]
  B -->|fixed| G[Removed from normal flow]
```

This is a conceptual guide. Actual containing blocks, scroll containers, and stacking contexts depend on ancestor styles and CSS layout rules.

---

## 4. Intrinsic sizing, layout debugging, and production patterns

### 4.1 Intrinsic and extrinsic sizing

CSS sizing is not only about fixed pixel values.

- **Intrinsic sizing** uses the content's natural size or content-based contributions.
- **Extrinsic sizing** uses constraints supplied by the layout context, such as a definite width.
- **Min-content size** is the smallest size a box can take without avoidable overflow under the relevant intrinsic sizing rules.
- **Max-content size** is the size needed to lay out content without soft wrapping opportunities.
- **Fit-content** applies available-space constraints while respecting intrinsic limits.

Useful sizing keywords:

```css
.title {
  inline-size: max-content;
}

.sidebar {
  inline-size: min-content;
}

.panel {
  inline-size: fit-content(32rem);
}
```

The `min()`, `max()`, and `clamp()` functions allow fluid constraints:

```css
.page {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}

.heading {
  font-size: clamp(2rem, 4vw, 4rem);
}
```

### 4.2 The automatic minimum size in flex and grid

Flex and grid items can have an automatic minimum size that is content-based. This may prevent a child from shrinking and cause unexpected overflow.

A common fix for a flex child that must be allowed to shrink:

```css
.layout {
  display: flex;
}

.main {
  min-width: 0;
}
```

For writing-mode-aware code, use `min-inline-size: 0` when the constrained dimension is the inline axis.

For a grid track, `minmax(0, 1fr)` can prevent a min-content contribution from forcing a track wider than intended:

```css
.dashboard {
  display: grid;
  grid-template-columns: 16rem minmax(0, 1fr);
}
```

Do not apply these mechanically. First identify which item or track is imposing an unwanted minimum size.

### 4.3 Aspect ratio and replaced elements

The `aspect-ratio` property expresses a preferred width-to-height ratio:

```css
.thumbnail {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
```

For images, `object-fit` controls how replaced content fits its content box:

- `fill`: stretches to fill, potentially distorting.
- `contain`: preserves aspect ratio and fits the whole image.
- `cover`: preserves aspect ratio and fills, potentially cropping.
- `none`: uses the object's intrinsic size.
- `scale-down`: chooses between `none` and `contain` based on which produces the smaller rendered object.

### 4.4 Containing block diagnosis

When an offset or percentage size seems incorrect, inspect the containing block.

Ask:

1. Which ancestor establishes the containing block for this element?
2. Is the element positioned, or participating in normal flow?
3. Does a transform or another property establish a containing block?
4. Is the percentage based on the dimension you expect?
5. Is the element constrained by min/max sizing or intrinsic content?

Percentage heights are especially easy to misunderstand. A percentage height generally needs a definite containing-block height to resolve as expected; otherwise it may behave as `auto` under the applicable rules.

### 4.5 Layout, paint, and compositing

A simplified rendering pipeline:

```mermaid
flowchart LR
  A[DOM and CSS] --> B[Style calculation]
  B --> C[Layout: box geometry]
  C --> D[Paint: visual instructions]
  D --> E[Compositing]
  E --> F[Displayed frame]
```

- **Style calculation** determines which declarations apply and computes styles.
- **Layout** determines box geometry and positions.
- **Paint** records how backgrounds, text, borders, and other visuals are drawn.
- **Compositing** combines layers into the final frame.

Changing width, height, padding, or many positioning values can require layout. Color changes may often require paint without layout. Some transforms and opacity changes can be handled during compositing, but this is implementation-dependent.

Do not assume a CSS property always triggers one exact pipeline stage across all browsers. Use browser performance tools to measure actual behavior.

### 4.6 Common layout debugging workflow

When a box is unexpectedly too large, too small, clipped, or misplaced:

1. Inspect the element's computed styles.
2. Check `box-sizing`, width/height, padding, border, and margins.
3. Inspect min/max constraints and intrinsic content sizes.
4. Identify the formatting context: normal flow, flex, grid, inline, or float.
5. Check overflow on the element and its ancestors.
6. For positioned elements, find the containing block.
7. For overlap, inspect stacking contexts from the element up to the root.
8. Disable declarations incrementally and verify the actual cause.

Browser DevTools commonly show a box-model diagram and computed layout information. Use them instead of guessing based only on source CSS.

### 4.7 Practical component patterns

#### Centered content container

```css
.container {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}
```

#### Card with predictable sizing

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

.card {
  width: 100%;
  max-width: 24rem;
  padding: 1.25rem;
  border: 1px solid #d5d5d5;
  border-radius: 0.75rem;
}
```

#### Badge anchored to a card

```css
.product-card {
  position: relative;
}

.product-card__badge {
  position: absolute;
  inset-block-start: 0.75rem;
  inset-inline-end: 0.75rem;
}
```

#### Scrollable code region

```css
.code-window {
  max-width: 100%;
  overflow: auto;
  padding: 1rem;
}
```

#### Sticky section header

```css
.section-heading {
  position: sticky;
  top: 0;
  z-index: 1;
  padding: 0.75rem 1rem;
  background: white;
}
```

---

## 5. Best practices

1. Apply a consistent `box-sizing: border-box` strategy.
2. Use `min-width`, `max-width`, and fluid sizing to make components resilient.
3. Prefer Flexbox and Grid for layout; reserve floats for text wrapping around content.
4. Use `gap` for spacing between flex/grid items rather than relying on margin behavior.
5. Use logical properties for direction-aware layouts.
6. Use `flow-root` when a block should contain its floats or establish a BFC intentionally.
7. Use absolute positioning for overlays and local decoration, not primary document structure.
8. Give sticky elements an inset threshold and inspect ancestor scrolling behavior.
9. Treat stacking contexts as independent layers; do not solve every overlap with a huge `z-index`.
10. Avoid clipping interactive content and focus outlines with overflow rules.
11. Preserve intrinsic image ratios with `height: auto` or `aspect-ratio`.
12. Use DevTools to inspect computed dimensions and containing blocks.

## 6. Common mistakes

| Mistake | Why it happens | Better approach |
|---|---|---|
| Miscalculating declared width | Forgetting padding and borders under `content-box` | Use `border-box` consistently or calculate all edges. |
| Expecting margins to add | Vertical block margins can collapse | Use parent `gap` or understand the collapse context. |
| Applying width/height to inline text | Non-replaced inline boxes do not size like blocks | Use block, inline-block, flex, or grid as appropriate. |
| Using `display: none` to hide but preserve layout | It removes the generated box | Use `visibility: hidden` if space must remain. |
| Using opacity to disable interaction | Transparency does not disable hit testing or focus | Manage interaction and focus separately. |
| Expecting absolute elements to reserve space | Absolute positioning removes them from normal flow | Use normal flow or layout systems when space should be reserved. |
| Setting `z-index: 999999` repeatedly | Ancestor stacking contexts constrain descendants | Inspect the stacking-context hierarchy. |
| Sticky not sticking | Missing inset or unexpected scroll ancestor | Inspect scroll containers and containing block limits. |
| Flex child refuses to shrink | Automatic minimum size based on content | Consider `min-width: 0` or logical equivalent. |
| Using overflow hidden as a clearfix | It can clip content and create scrolling behavior | Prefer `display: flow-root` when a BFC is intended. |
| Distorted images | Fixed width and height ignore intrinsic ratio | Use `object-fit` and `aspect-ratio` intentionally. |
| Positioning the entire page with absolute coordinates | Layout breaks with content and viewport changes | Use normal flow, Flexbox, or Grid for structure. |

---

## 7. Interview questions and answers

### Foundational questions
**1. What is the CSS box model?**  
It describes the rectangular areas used to lay out an element: content, padding, border, and margin.

**2. What is the difference between content-box and border-box?**  
With `content-box`, declared width and height apply to the content area. With `border-box`, they include content, padding, and border.

**3. Are margins included in an element's width?**  
No. The border box excludes margins. Margins affect the space outside that box.

**4. What is the difference between margin and padding?**  
Padding is inside the border and contributes to the border box. Margin is outside the border and separates neighboring boxes.

**5. What is margin collapsing?**  
In certain block formatting situations, adjoining vertical margins combine according to CSS rules rather than simply adding together.

**6. What does `box-sizing: border-box` do?**  
It makes declared width and height include content, padding, and border, simplifying dimension calculations.

**7. What is the difference between block and inline elements?**  
Block-level boxes generally participate as blocks in normal flow. Inline boxes participate within line layout and can wrap with text.

### Applied understanding questions
**8. What is the difference between inline and inline-block?**  
An inline box participates in text flow and does not accept width/height like a block. An inline-block participates inline externally but has a block-like internal box that can be sized.

**9. What is the difference between `display: none` and `visibility: hidden`?**  
`display: none` removes the generated box from layout. `visibility: hidden` hides it while preserving its layout space.

**10. What is a block formatting context?**  
It is a self-contained block layout environment with rules for float interaction and margin behavior. `display: flow-root` is a clear way to create one.

**11. What is the purpose of `overflow`?**  
It controls how content that exceeds a box's padding box is handled, such as being visible, clipped, or scrollable.

**12. Why are Flexbox and Grid preferred over floats for page layout?**  
They are designed for one-dimensional and two-dimensional layout, respectively, and provide explicit alignment, sizing, and spacing controls.

**13. What does `position: relative` do?**  
It keeps the element's normal-flow space while allowing a visual offset. It also commonly establishes a containing block for absolute descendants.

### Layout, rendering and debugging questions
**14. How does absolute positioning affect normal flow?**  
The element is removed from normal flow, so it does not reserve its ordinary space. It is positioned relative to its containing block.

**15. What is a containing block?**  
It is the reference rectangle used to resolve certain sizes and offsets. Its establishing ancestor depends on positioning and other CSS properties.

**16. How is fixed positioning different from absolute positioning?**  
Fixed positioning is usually viewport-relative, while absolute positioning uses a containing block established by an ancestor. Certain ancestor properties can change the fixed element's containing block.

**17. How does sticky positioning work?**  
A sticky box remains in normal flow and is offset relative to its nearest relevant scroll container after reaching an inset threshold, within its containing block constraints.

**18. Why might `z-index` not work as expected?**  
The element may be constrained inside a stacking context. Its z-index is compared within that context, not globally against every element.

**19. What creates a stacking context?**  
Examples include the root, positioned elements with non-auto z-index, fixed/sticky elements, opacity below one, transforms, isolation, and certain other CSS properties.

**20. What is the difference between a stacking context and a block formatting context?**  
A stacking context controls painting order and layering. A BFC controls aspects of block layout, float interaction, and margin behavior. They solve different problems.

### Engineering scenario questions
**21. What are min-content and max-content sizes?**  
They are intrinsic sizing contributions: min-content represents a constrained minimum based on wrapping opportunities, while max-content represents the size without soft wrapping.

**22. Why does a flex item sometimes overflow instead of shrinking?**  
Its automatic minimum size can be based on its min-content contribution. Setting an appropriate `min-width: 0` or logical equivalent can allow shrinking.

**23. Why use `minmax(0, 1fr)` in CSS Grid?**  
It allows the track's minimum to be zero rather than allowing an intrinsic minimum contribution to force unwanted overflow.

**24. What is the difference between overflow hidden and overflow clip?**  
Both clip overflowing content, but hidden establishes a scroll container that can be scrolled programmatically, while clip does not create a scroll container.

**25. How do transforms affect positioning and stacking?**  
A non-none transform creates a stacking context and can establish a containing block for positioned descendants, which can change fixed/absolute positioning behavior.

**26. When should logical properties be used?**  
When styles should adapt to writing modes and text direction. Examples include `margin-inline`, `padding-block`, and `inset-inline-start`.

**27. What is the difference between layout, paint, and compositing?**  
Layout calculates geometry, paint records visual drawing operations, and compositing combines layers into the displayed frame. A style change may require one or several stages.

**28. Why is a large z-index value not a universal fix?**  
Stacking contexts are nested. A child cannot escape the paint order of its ancestor stacking context simply by using a larger local z-index.

**29. How would you debug an element that is unexpectedly clipped?**  
Inspect overflow on the element and ancestors, check scroll containers and containing blocks, and determine whether the clipping is intentional or caused by a layout context.

**30. How would you center a fixed-width content block horizontally?**  
Give it a width or max-width and use auto inline margins, for example `max-width: 70rem; margin-inline: auto;`, while ensuring it can shrink on narrow viewports.

---

## 8. Practical exercises

1. **Box model calculator:** Create a box with a declared width, padding, border, and margin. Calculate its content, border-box, and margin-box widths under both sizing modes.
2. **Global box sizing:** Add a border-box reset and compare how a card's rendered width changes.
3. **Margin collapse lab:** Create adjacent block elements with different vertical margins. Add padding, borders, or `flow-root` and observe which margins collapse.
4. **Overflow experiments:** Test `visible`, `hidden`, `clip`, `scroll`, and `auto` with long content. Check keyboard focus and clipped descendants.
5. **Display comparison:** Render the same elements as block, inline, and inline-block. Compare line wrapping, dimensions, and alignment.
6. **Float containment:** Float an image beside text, then make the parent contain the float using `flow-root`.
7. **Positioning badge:** Anchor a badge to the corner of a card using a positioned ancestor and an absolute child.
8. **Sticky navigation:** Build a sticky section heading inside a scrolling container. Experiment with ancestor overflow and inset values.
9. **Stacking context lab:** Create nested stacking contexts and demonstrate why a child with a large z-index cannot overtake a sibling context.
10. **Flex/grid sizing bug:** Reproduce a long unbroken string causing overflow in a flex or grid child. Fix it with an appropriate minimum size.
11. **Responsive image:** Constrain an image to its container while preserving its aspect ratio. Compare `contain` and `cover`.
12. **DevTools investigation:** Inspect a real page element and document its box-model values, containing block, overflow ancestors, and stacking context.

---

## 9. Key takeaways

- CSS layout is built from boxes: content, padding, border, and margin.
- `border-box` includes padding and border in declared dimensions; margin remains outside.
- Vertical margins can collapse in normal block flow.
- `display` controls outer participation and inner layout behavior.
- Normal flow is the default; Flexbox and Grid provide dedicated layout systems.
- Relative and sticky positioning preserve flow space; absolute and fixed positioning do not.
- Containing blocks determine the reference for positioned offsets and some dimensions.
- Stacking contexts are nested; a large child z-index cannot escape its parent context.
- Intrinsic sizing and automatic minimum sizes explain many unexpected overflow problems.
- Use browser DevTools to diagnose computed geometry and layout rather than guessing.

**Next chapter:** Chapter 06 — CSS Typography, Colors and Visual Styling.
