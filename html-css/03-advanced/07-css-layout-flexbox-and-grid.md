# Chapter 07 — CSS Layout: Flexbox and Grid

> **Level:** Advanced  
> **Focus:** One-dimensional and two-dimensional layout, alignment, sizing, responsive tracks, and practical composition patterns.

## Learning objectives

By the end of this chapter, you should be able to:

- Explain when Flexbox or Grid is the better layout model.
- Configure flex containers and understand how flex items grow, shrink, and wrap.
- Use alignment properties on main, cross, and block/inline axes.
- Define grid tracks, gaps, implicit tracks, and placement.
- Use fractional units, `minmax()`, `repeat()`, `auto-fit`, and `auto-fill`.
- Build responsive layouts without relying on fixed widths or unnecessary media queries.
- Understand intrinsic sizing, automatic minimum sizes, and common overflow problems.
- Combine Grid and Flexbox to create robust application layouts.

---

## 1. Choosing a layout model

### 1.1 Why layout systems exist

CSS layout determines how elements are sized and positioned relative to their container and to one another.

Common approaches include:

- Normal flow for ordinary document content.
- Flexbox for arranging items along one primary axis.
- Grid for arranging items across rows and columns.
- Positioning for overlays and local offsets.
- Multi-column layout for flowing text into columns.

Flexbox and Grid solve different but complementary problems:

| Flexbox | Grid |
|---|---|
| Primarily one-dimensional | Two-dimensional |
| Distributes items along a main axis | Controls rows and columns together |
| Content often determines item sizing | Track definitions help control overall structure |
| Great for navigation, toolbars, and component internals | Great for page shells, galleries, and dashboard regions |

These are not strict limits. Flexbox can wrap into multiple lines, and Grid can lay out a single row or column. Choose based on the relationship you need to express.

### 1.2 A mental model

A flex container distributes items along one main axis and aligns them on a cross axis.

A grid container defines tracks in two dimensions and places items into grid cells or areas.

```mermaid
flowchart TD
  A[Choose layout relationship] --> B{Primary requirement?}
  B -->|Arrange items along one axis| C[Flexbox]
  B -->|Control rows and columns together| D[Grid]
  B -->|Ordinary reading content| E[Normal flow]
  C --> F[Navigation, toolbar, aligned controls]
  D --> G[Page shell, dashboard, gallery]
```

### 1.3 Establishing a flex container

Set `display: flex` on a parent. Its in-flow children become flex items.

```html
<nav class="navigation">
  <a href="/">Home</a>
  <a href="/products">Products</a>
  <a href="/about">About</a>
</nav>
```

```css
.navigation {
  display: flex;
  gap: 1rem;
}
```

By default, flex items are arranged in a row along the inline axis in the usual horizontal writing mode.

### 1.4 Main axis and cross axis

The axes are defined by `flex-direction`:

| Value | Main axis |
|---|---|
| `row` | Inline direction |
| `row-reverse` | Reverse inline direction |
| `column` | Block direction |
| `column-reverse` | Reverse block direction |

The cross axis is perpendicular to the main axis. It changes when `flex-direction` changes.

```css
.toolbar {
  display: flex;
  flex-direction: row;
}

.stack {
  display: flex;
  flex-direction: column;
}
```

Do not equate row with physical left-to-right in every writing mode. Flex axes are defined relative to writing direction.

### 1.5 Aligning flex items

The most frequently used properties are:

- `justify-content`: distributes free space along the main axis.
- `align-items`: aligns items along the cross axis within a flex line.
- `align-self`: overrides cross-axis alignment for one item.
- `gap`: sets spacing between items.

```css
.toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}
```

Common `justify-content` values include `start`, `end`, `center`, `space-between`, `space-around`, and `space-evenly`.

Common `align-items` values include `stretch`, `start`, `end`, `center`, and `baseline`.

The available space and item sizes determine the final positions. Alignment does not override all sizing constraints.

### 1.6 Flex wrapping

By default, flex items stay on one line and may shrink. Enable wrapping when items should flow onto additional lines:

```css
.tag-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}
```

- `nowrap`: one flex line (initial value).
- `wrap`: items can form multiple lines.
- `wrap-reverse`: multiple lines are placed in reverse cross-axis order.

With wrapping, each line is laid out as a flex line. The container's cross-axis distribution can be controlled with `align-content` when there is extra cross-axis space.

### 1.7 A simple responsive card row

```html
<section class="cards">
  <article class="card">One</article>
  <article class="card">Two</article>
  <article class="card">Three</article>
</section>
```

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.card {
  flex: 1 1 16rem;
  padding: 1rem;
  border: 1px solid #d8dee8;
  border-radius: 0.75rem;
}
```

Each card has a preferred flex basis of 16rem, can grow to use available space, and can shrink as needed subject to its minimum-size constraints.

---

## 2. Flexbox sizing and alignment

### 2.1 The flex shorthand

The `flex` shorthand controls three important properties:

```css
.item {
  flex: 1 1 12rem;
}
```

It represents:

- `flex-grow`: how the item receives positive free space.
- `flex-shrink`: how the item participates in negative free-space distribution.
- `flex-basis`: its initial main-size basis before free-space distribution.

A common pattern:

```css
.main {
  flex: 1;
}

.sidebar {
  flex: 0 0 18rem;
}
```

The main region can grow and shrink; the sidebar starts at 18rem and does not grow or shrink.

The single-value shorthand `flex: 1` is commonly expanded by browsers to a grow factor of 1, shrink factor of 1, and a zero-percentage basis. It does not mean “set width to 1”.

### 2.2 Flex growth

When the flex line has positive free space, items with a positive grow factor share that space proportionally.

```css
.first { flex-grow: 1; }
.second { flex-grow: 2; }
.third { flex-grow: 1; }
```

Ignoring min/max constraints and other sizing complications, the second item receives twice the positive free space of either other item.

Grow factors distribute available free space; they are not direct percentages of the container's total width.

### 2.3 Flex shrinking

When the items' base sizes exceed available space, shrink factors determine how negative free space is distributed. The algorithm uses scaled shrink factors involving the flex base size, then applies min/max constraints and may repeat freezing steps.

```css
.sidebar {
  flex: 0 1 18rem;
}

.content {
  flex: 1 1 30rem;
}
```

If an item refuses to shrink, inspect its automatic minimum size and content. A common fix for a flex child that must shrink below its min-content contribution:

```css
.flex-child {
  min-width: 0;
}
```

Use `min-inline-size: 0` when you want the rule to follow the inline axis.

### 2.4 Order and accessibility

`order` changes the visual order of flex and grid items without changing their source order.

```css
.sidebar {
  order: 2;
}

.main {
  order: 1;
}
```

Use it carefully. Keyboard navigation and assistive-technology reading order generally follow document order, not the visual order produced by `order`. Keep source order logical and avoid large visual/source mismatches.

### 2.5 Align-content vs align-items

These properties are often confused:

- `align-items` aligns items within each flex line on the cross axis.
- `align-content` distributes flex lines within the container when there is extra cross-axis space and multiple lines.

```css
.gallery {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  align-content: space-between;
  min-height: 30rem;
}
```

For a single flex line, `align-content` generally has no visible distribution effect.

### 2.6 Auto margins in Flexbox

Auto margins can absorb free space and are useful for pushing one item away from others.

```css
.header {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.header__actions {
  margin-inline-start: auto;
}
```

This pushes the actions toward the end of the inline axis when free space is available. Auto margins can take precedence over alignment distribution in the relevant axis.

### 2.7 Establishing a grid container

Set `display: grid` to create a grid formatting context.

```html
<div class="dashboard">
  <header class="header">Header</header>
  <aside class="sidebar">Sidebar</aside>
  <main class="main">Main content</main>
  <footer class="footer">Footer</footer>
</div>
```

```css
.dashboard {
  display: grid;
  grid-template-columns: 16rem minmax(0, 1fr);
  grid-template-rows: auto 1fr auto;
  gap: 1rem;
}
```

Grid lays out direct grid items along row and column tracks. Nested descendants are not automatically part of the outer grid unless the structure uses a feature such as subgrid.

### 2.8 Defining grid tracks

`grid-template-columns` and `grid-template-rows` define explicit tracks.

```css
.layout {
  display: grid;
  grid-template-columns: 200px 1fr 2fr;
  grid-template-rows: auto 1fr;
  gap: 1rem;
}
```

Track sizing functions include:

- Fixed lengths such as `16rem`.
- Percentages.
- `auto`.
- Fractional units such as `1fr`.
- `min-content` and `max-content`.
- `minmax(min, max)`.
- `fit-content()`.

### 2.9 The fr unit

The `fr` unit represents a share of leftover space in the grid container after relevant non-flexible sizing contributions are considered.

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
}
```

The flexible tracks receive free space in a 1:2:1 ratio, subject to intrinsic sizing, minimums, maximums, and the grid sizing algorithm. An `fr` track is not simply a percentage of the container.

### 2.10 repeat() and minmax()

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}
```

- `repeat()` repeats a track pattern.
- `minmax()` defines a minimum and maximum track sizing function.
- `minmax(0, 1fr)` is useful when the track should be allowed to shrink below its min-content contribution.

### 2.11 Grid placement

Items can be positioned using line numbers:

```css
.featured {
  grid-column: 1 / 3;
  grid-row: 1 / 2;
}
```

Or named lines:

```css
.layout {
  display: grid;
  grid-template-columns:
    [sidebar-start] 16rem
    [sidebar-end content-start] minmax(0, 1fr)
    [content-end];
}

.sidebar {
  grid-column: sidebar-start / sidebar-end;
}
```

Grid lines are numbered from 1 in the explicit grid and can be addressed with positive or negative indices. Named lines can make complex templates easier to understand.

### 2.12 Named grid areas

```css
.page {
  display: grid;
  grid-template-columns: 16rem minmax(0, 1fr);
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  gap: 1rem;
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```

Named areas create a readable visual map of the page structure. The strings must form valid rectangular areas; invalid area shapes cause the declaration to be invalid.

### 2.13 Explicit and implicit grids

The explicit grid is created by `grid-template-rows`, `grid-template-columns`, and `grid-template-areas`.

If auto-placement needs more tracks than the explicit grid provides, the browser creates implicit tracks. Their sizing is controlled with:

- `grid-auto-rows`
- `grid-auto-columns`
- `grid-auto-flow`

```css
.feed {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  grid-auto-rows: minmax(10rem, auto);
  grid-auto-flow: row;
  gap: 1rem;
}
```

### 2.14 Grid auto-placement

The browser places grid items using an auto-placement algorithm when explicit placement is not provided.

```css
.grid {
  display: grid;
  grid-auto-flow: row;
}
```

`grid-auto-flow: dense` allows the algorithm to backfill earlier holes with later items when possible. This can create visual order that differs from source order. Use it only when that difference is safe and understandable.

### 2.15 Grid alignment

Grid alignment properties include:

- `justify-items`: inline-axis alignment of items within their grid areas.
- `align-items`: block-axis alignment of items within their grid areas.
- `place-items`: shorthand for align-items and justify-items.
- `justify-content`: alignment of the grid within its container in the inline axis.
- `align-content`: alignment of the grid within its container in the block axis.
- `place-content`: shorthand for align-content and justify-content.
- `justify-self` and `align-self`: per-item alignment.

```css
.grid {
  display: grid;
  place-items: center;
}
```

Remember the distinction between aligning an item inside its area and aligning the entire grid inside the container.

---

## 3. Responsive and intrinsic layout

### 3.1 auto-fit vs auto-fill

These keywords work with repeatable auto-repeat track patterns.

```css
.cards {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, 16rem), 1fr)
  );
  gap: 1rem;
}
```

- `auto-fill` creates as many tracks as can fit, retaining empty tracks.
- `auto-fit` collapses empty repeated tracks after placement, allowing occupied tracks to expand.

In a grid with enough items to fill all tracks, they can look identical. The difference is most visible when there are fewer items than the available track count.

### 3.2 Responsive grid without media queries

```css
.product-grid {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, 15rem), 1fr)
  );
  gap: clamp(0.75rem, 2vw, 1.5rem);
}
```

This creates as many columns as fit while preserving a preferred minimum track size. The `min(100%, 15rem)` expression prevents the minimum from exceeding a narrow container.

This technique is useful for cards, products, and image galleries where content can reflow naturally.

### 3.3 Responsive page shell

```css
.app {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 16rem minmax(0, 1fr);
  grid-template-rows: auto minmax(0, 1fr);
  grid-template-areas:
    "header header"
    "sidebar main";
}

.app-header { grid-area: header; }
.app-sidebar { grid-area: sidebar; }
.app-main { grid-area: main; }

@media (max-width: 48rem) {
  .app {
    grid-template-columns: minmax(0, 1fr);
    grid-template-areas:
      "header"
      "main"
      "sidebar";
  }
}
```

The mobile order here is a design decision. Keep it consistent with the meaningful source order, or ensure visual rearrangement does not create confusing keyboard or reading sequences.

### 3.4 Intrinsic sizing and min-content constraints

Grid and Flexbox both interact with intrinsic sizes. A long unbroken word, URL, or large image can force a track or item wider than expected.

Common techniques:

```css
.grid {
  display: grid;
  grid-template-columns: 16rem minmax(0, 1fr);
}

.grid-child {
  min-width: 0;
  overflow-wrap: anywhere;
}
```

- `minmax(0, 1fr)` gives a track a zero minimum rather than a content-based minimum.
- `min-width: 0` allows a child to shrink below its automatic minimum size in the horizontal writing mode.
- `overflow-wrap: anywhere` creates additional soft wrap opportunities for long strings.

Use the smallest targeted fix. Do not hide overflow when the actual problem is an intrinsic minimum constraint.

### 3.5 Subgrid

Subgrid allows a nested grid to use track sizing from its parent grid on one or both axes.

```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}

.card {
  display: grid;
  grid-template-rows: subgrid;
  grid-row: span 3;
}
```

Subgrid is useful when repeated nested components need their internal rows or columns aligned across sibling components, such as card headings, content, and actions.

A subgrid participates in the parent grid's track structure; it does not create an independent copy of the parent's tracks. Check support requirements for your target browsers.

### 3.6 Masonry-like layouts

CSS Grid's ordinary row placement creates a shared row track structure. It is not a general masonry layout algorithm. A masonry-like appearance can be approximated with columns or other techniques, but those approaches can change visual/source order and create accessibility concerns.

Do not describe ordinary `grid-auto-flow: dense` as true masonry. Dense packing fills holes in the grid; it does not create independent-height masonry columns.

### 3.7 Combining Grid and Flexbox

A common production approach is to use Grid for the outer structure and Flexbox inside components.

```css
.dashboard {
  display: grid;
  grid-template-columns: 16rem minmax(0, 1fr);
  gap: 1.5rem;
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.75rem;
}

.toolbar__actions {
  margin-inline-start: auto;
}
```

Use the layout system that expresses the relationship at each level. There is no need to force an entire page into one model.

### 3.8 Alignment and baseline details

Baseline alignment is useful when items contain text of different sizes or controls that should visually share a text baseline.

```css
.inline-controls {
  display: flex;
  align-items: baseline;
  gap: 0.75rem;
}
```

Baseline behavior can depend on the items' formatting contexts and whether they expose a suitable baseline. For complex forms and mixed components, inspect the actual result rather than assuming every box has an equivalent text baseline.

### 3.9 Gap vs margins

Flexbox and Grid support `gap`, `row-gap`, and `column-gap`.

```css
.layout {
  display: grid;
  column-gap: 2rem;
  row-gap: 1rem;
}
```

Advantages over child margins:

- Spacing is defined by the parent relationship.
- No need to remove trailing margins.
- Wrapping and track layout handle gaps consistently.
- The spacing intent is clear.

Margins are still useful for spacing outside a component or for relationships not represented by a flex/grid parent.

---

## 4. Layout algorithms and architecture

### 4.1 Flexbox layout algorithm, conceptually

A simplified conceptual sequence:

1. Determine the flex container's inner main and cross sizes.
2. Determine each item's flex base size and hypothetical main size.
3. Collect items into flex lines if wrapping is enabled.
4. Calculate free space for each line.
5. Distribute positive or negative free space using grow or scaled shrink factors.
6. Clamp items against min/max constraints and freeze items as required.
7. Determine cross sizes and align items/lines.
8. Resolve final positions and dimensions.

The real specification includes detailed rules for indefinite sizes, automatic minimums, baseline alignment, aspect ratios, and rounding. This sequence is a mental model, not a substitute for the full algorithm.

### 4.2 Grid track sizing algorithm, conceptually

Grid track sizing considers:

- Track minimum and maximum sizing functions.
- Item min-content and max-content contributions.
- Available space in the grid container.
- Flexible track factors such as `fr`.
- Spanning items that contribute to multiple tracks.
- Implicit track creation and alignment.

A simplified conceptual sequence:

1. Establish explicit and implicit tracks.
2. Determine intrinsic track sizing contributions.
3. Resolve base sizes and growth limits.
4. Distribute space to flexible tracks.
5. Stretch auto tracks when applicable.
6. Place and size grid items within their areas.

This is why `1fr` is not always equivalent to a simple percentage. Intrinsic contributions and minimum constraints can change the result.

### 4.3 Layout selection decision guide

| Requirement | Usually prefer | Reason |
|---|---|---|
| Navigation items in a row | Flexbox | One-axis distribution and alignment |
| Toolbar with actions pushed to an edge | Flexbox | Main-axis alignment and auto margins |
| Repeated card gallery | Grid | Shared columns and responsive tracks |
| Dashboard with sidebar and content | Grid | Explicit two-dimensional structure |
| Button with icon and label | Flexbox | Align component internals |
| Form with aligned label/control columns | Grid | Shared column tracks |
| Content-heavy article | Normal flow | Natural document progression |
| Badge over a card image | Positioning | Local overlay independent of flow |

These are defaults, not rigid rules. Use the model that best describes the relationship.

### 4.4 Performance considerations

Flexbox and Grid are native browser layout systems. They are usually preferable to scripting element positions manually.

However, complex nested layouts, large DOM trees, expensive intrinsic sizing, and frequent changes to layout-affecting properties can still require significant layout work.

Best practices:

- Keep DOM structure as simple as the content semantics allow.
- Avoid reading layout measurements and then writing styles repeatedly in a tight loop.
- Prefer CSS layout and responsive constraints over JavaScript-driven coordinates.
- Use containment only when its effects on layout, paint, and sizing are understood.
- Profile real pages instead of assuming Grid or Flexbox is inherently faster.

### 4.5 Container queries as a component-level complement

Media queries respond to viewport or other media features. Container queries let a component adapt to the size of a containing context.

```css
.card-shell {
  container-type: inline-size;
}

@container (min-width: 34rem) {
  .card {
    display: grid;
    grid-template-columns: 10rem minmax(0, 1fr);
    align-items: center;
  }
}
```

This is useful for reusable components placed in different page regions. Container queries are covered more deeply in the Responsive Web Design and Modern CSS chapter.

### 4.6 Layout debugging checklist

When a Flexbox or Grid layout looks wrong:

1. Confirm which element is the flex or grid container.
2. Inspect the direct children; only direct children become flex/grid items.
3. Check container dimensions and available free space.
4. Verify main/cross axes or grid rows/columns.
5. Inspect `flex-basis`, grow/shrink factors, and min/max constraints.
6. Inspect grid track definitions and implicit tracks.
7. Check intrinsic minimum sizes and long content.
8. Check `gap`, margins, and box sizing.
9. Check source order if visual placement uses `order` or dense grid placement.
10. Use DevTools overlays to inspect flex lines, grid tracks, and item sizing.

---

## 5. Complete practical examples

### 5.1 Flexbox navigation

```html
<header class="site-header">
  <a class="brand" href="/">Acme</a>
  <nav class="site-nav" aria-label="Primary navigation">
    <a href="/features">Features</a>
    <a href="/pricing">Pricing</a>
    <a href="/docs">Docs</a>
  </nav>
  <div class="site-actions">
    <a href="/login">Log in</a>
    <a href="/signup">Sign up</a>
  </div>
</header>
```

```css
.site-header {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  padding: 1rem 1.5rem;
}

.site-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.site-actions {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-inline-start: auto;
}
```

### 5.2 Responsive product grid

```html
<section class="product-grid" aria-label="Products">
  <article class="product-card">Product A</article>
  <article class="product-card">Product B</article>
  <article class="product-card">Product C</article>
  <article class="product-card">Product D</article>
</section>
```

```css
.product-grid {
  display: grid;
  grid-template-columns: repeat(
    auto-fit,
    minmax(min(100%, 16rem), 1fr)
  );
  gap: 1.25rem;
}

.product-card {
  min-width: 0;
  padding: 1.25rem;
  border: 1px solid #d8dee8;
  border-radius: 0.75rem;
}
```

### 5.3 Dashboard shell with Grid and Flexbox

```html
<div class="dashboard">
  <header class="dashboard__header">
    <strong>Analytics</strong>
    <button type="button">Account</button>
  </header>
  <aside class="dashboard__sidebar">Navigation</aside>
  <main class="dashboard__main">
    <div class="dashboard__toolbar">
      <h1>Overview</h1>
      <button type="button">Export</button>
    </div>
    <section class="dashboard__cards">
      <article>Revenue</article>
      <article>Users</article>
      <article>Conversion</article>
    </section>
  </main>
</div>
```

```css
.dashboard {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 15rem minmax(0, 1fr);
  grid-template-rows: auto minmax(0, 1fr);
  grid-template-areas:
    "header header"
    "sidebar main";
  gap: 1rem;
}

.dashboard__header { grid-area: header; }
.dashboard__sidebar { grid-area: sidebar; }
.dashboard__main { grid-area: main; min-width: 0; }

.dashboard__toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 1rem;
}

.dashboard__cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
  gap: 1rem;
}

@media (max-width: 48rem) {
  .dashboard {
    grid-template-columns: minmax(0, 1fr);
    grid-template-areas:
      "header"
      "main"
      "sidebar";
  }
}
```

The mobile source order should be reviewed to ensure it matches the intended reading and keyboard order. If the sidebar is navigation, consider whether it belongs before main content in the document structure.

---

## 6. Best practices

1. Use Flexbox for one-axis alignment and distribution; use Grid for explicit two-dimensional relationships.
2. Combine layout systems when different levels of a page have different needs.
3. Prefer `gap` for spacing between flex and grid items.
4. Use `minmax(0, 1fr)` and `min-width: 0` when intrinsic minimums cause unwanted overflow.
5. Use `auto-fit` and `minmax()` for fluid repeated card layouts.
6. Prefer named grid areas for readable page shells.
7. Keep source order meaningful; visual reordering can confuse keyboard and assistive-technology users.
8. Avoid fixed track widths when content and viewport sizes vary.
9. Use `align-items` for item alignment and `align-content` for distributing lines or tracks.
10. Understand `flex-basis` before reaching for `width` on a flex item.
11. Avoid `grid-auto-flow: dense` when it creates confusing visual/source order.
12. Use DevTools flex/grid overlays to inspect real track and item geometry.

## 7. Common mistakes

| Mistake | Why it happens | Better approach |
|---|---|---|
| Confusing main and cross axes | Axis direction changes with `flex-direction` | Determine axes before choosing alignment properties. |
| Using `align-content` to center one flex line | It distributes lines, not individual items | Use `align-items` or `align-self`. |
| Assuming `flex: 1` means 100% width | It sets flex factors and a basis, not a width percentage | Understand grow, shrink, and basis. |
| Expecting flex items never to shrink | Default shrink behavior and min-size constraints interact | Set explicit flex values and inspect minimum sizes. |
| Flex child overflows | Automatic minimum size may be content-based | Use `min-width: 0` when appropriate. |
| Using `1fr` as a percentage | Intrinsic track sizing and free-space distribution differ | Use percentages only when fixed proportional sizing is intended. |
| Grid track overflows | Track minimum may be min-content based | Consider `minmax(0, 1fr)`. |
| Confusing `auto-fit` and `auto-fill` | Both create repeatable tracks but treat empty tracks differently | Choose based on whether empty track slots should remain. |
| Using margins for every item gap | Last-child cleanup and wrapping become harder | Use parent `gap`. |
| Reordering with CSS only | Visual order can differ from source and focus order | Keep DOM order logical. |
| Using dense packing without considering reading order | Later items can visually fill earlier holes | Use only when visual reordering is safe. |
| Treating Grid as a masonry engine | Standard grid tracks share row sizing | Use a deliberate masonry solution when true masonry is required. |
| Using Grid for every nested component | Adds unnecessary complexity | Use Flexbox or normal flow for simpler one-axis relationships. |
| Forgetting implicit tracks | Auto-placement creates tracks beyond the explicit grid | Define `grid-auto-rows` or `grid-auto-columns` when needed. |

---

## 8. Interview questions and answers

### Foundational questions
**1. What is the difference between Flexbox and Grid?**  
Flexbox is primarily a one-dimensional layout model for arranging items along a main axis. Grid is a two-dimensional model for controlling rows and columns together.

**2. What makes an element a flex container?**  
Setting `display: flex` or `display: inline-flex` on it. Its in-flow children become flex items.

**3. What are the main and cross axes in Flexbox?**  
The main axis is determined by `flex-direction`; the cross axis is perpendicular to it.

**4. What does `justify-content` do in Flexbox?**  
It distributes or aligns flex items along the main axis, subject to available free space.

**5. What does `align-items` do?**  
It aligns flex items along the cross axis within each flex line.

**6. What is the purpose of `gap`?**  
It defines spacing between rows and/or columns in layout containers such as Flexbox and Grid.

**7. What is the `fr` unit in CSS Grid?**  
It represents a fraction of leftover space distributed among flexible grid tracks, subject to track sizing constraints.

### Applied understanding questions
**8. What are `flex-grow`, `flex-shrink`, and `flex-basis`?**  
They control how a flex item receives positive free space, participates in negative free-space distribution, and establishes its initial main-size basis.

**9. What does `flex-wrap: wrap` do?**  
It allows flex items to form multiple flex lines when they cannot fit on one line under the layout algorithm.

**10. What is the difference between `align-items` and `align-content`?**  
`align-items` aligns items within a line or area. `align-content` distributes multiple flex lines or grid tracks within the container when there is extra space.

**11. What is the difference between `grid-template-columns` and `grid-auto-columns`?**  
The former defines explicit column tracks. The latter sizes implicit columns created when placement requires tracks outside the explicit grid.

**12. What does `minmax()` do in Grid?**  
It defines a track's minimum and maximum sizing functions, allowing flexible constraints such as `minmax(0, 1fr)`.

**13. What is the purpose of `grid-template-areas`?**  
It defines a named visual map of rectangular grid areas that items can occupy through `grid-area`.

**14. What is the difference between `auto-fit` and `auto-fill`?**  
Both repeat tracks to fit available space. `auto-fill` retains empty repeated tracks, while `auto-fit` collapses empty tracks after placement so occupied tracks can expand.

**15. What is an implicit grid?**  
It consists of tracks created automatically when grid placement requires more rows or columns than the explicit grid defines.

### Deeper implementation and engineering scenario questions
**16. Why might a flex item refuse to shrink?**  
Its automatic minimum size may be based on its min-content contribution. Setting an appropriate minimum such as `min-width: 0` can allow it to shrink.

**17. Why is `minmax(0, 1fr)` often used for a main grid column?**  
It permits the flexible track to shrink to zero rather than being constrained by a content-based minimum that can cause overflow.

**18. How does Flexbox distribute negative free space?**  
It uses scaled shrink factors involving each item's flex base size, then applies min/max constraints and freezing steps as defined by the flex layout algorithm.

**19. Does `flex: 1` mean the item takes 100% width?**  
No. It commonly sets grow and shrink factors to 1 and a zero-percentage basis. The final size depends on the other items and available space.

**20. What is the difference between `justify-items` and `justify-content` in Grid?**  
`justify-items` aligns each item inside its grid area along the inline axis. `justify-content` aligns the grid tracks as a group inside the grid container.

**21. What does `grid-auto-flow: dense` do?**  
It allows auto-placement to backfill earlier holes with later items when possible. Visual order may then differ from source order.

**22. What is subgrid?**  
It allows a nested grid to use its parent grid's track sizing on a selected axis, helping align nested content across sibling components.

**23. Why is standard CSS Grid not the same as masonry layout?**  
Standard grid uses shared row and column tracks. Masonry-style layouts allow independent item heights to pack vertically without every item sharing the same row track sizing.

**24. How would you decide between Grid and Flexbox for a dashboard?**  
Use Grid for the outer page regions because the sidebar, header, and main content form a two-dimensional structure. Use Flexbox inside toolbars or controls that primarily align along one axis.

**25. Why can CSS visual reordering be an accessibility problem?**  
Keyboard focus and assistive-technology reading order generally follow source order, which may differ from the visual order created by `order` or dense placement.

**26. What is the difference between `align-self` and `align-items`?**  
`align-items` sets cross-axis alignment for the container's items. `align-self` overrides that alignment for an individual item.

**27. When would you use auto margins in Flexbox?**  
When one item should absorb available free space and push itself or another group toward an edge, such as actions at the end of a toolbar.

**28. How do intrinsic sizes affect Grid and Flexbox?**  
Min-content and max-content contributions influence item and track minimums and maximums. They can prevent shrinking or cause overflow unless constraints are designed appropriately.

**29. How does subgrid differ from nesting an ordinary grid?**  
An ordinary nested grid defines its own independent tracks. A subgrid adopts the relevant parent tracks so nested items can align with the parent grid structure.

**30. How would you debug an unexpected grid overflow?**  
Inspect the grid container's width, track definitions, implicit tracks, item intrinsic sizes, min/max constraints, and long content. Test `minmax(0, 1fr)`, `min-width: 0`, and wrapping where appropriate.

---

## 9. Practical exercises

1. **Navigation bar:** Build a responsive navigation bar with a brand, links, and actions using Flexbox.
2. **Flex axes lab:** Change `flex-direction` among row, row-reverse, column, and column-reverse. Observe how main and cross axes change.
3. **Flex sizing:** Create three items with different grow, shrink, and basis values. Resize the container and document the resulting sizes.
4. **Wrapping tag list:** Create a tag list using `flex-wrap` and `gap`. Test long labels and narrow containers.
5. **Toolbar alignment:** Push an action group to the end of a toolbar using an auto margin.
6. **Three-column grid:** Create a grid with fixed, flexible, and content-based tracks. Test long text in each column.
7. **Named page areas:** Build a header/sidebar/main/footer layout using `grid-template-areas`.
8. **Responsive card gallery:** Use `repeat(auto-fit, minmax())` to build a card gallery without a breakpoint for each column count.
9. **auto-fit vs auto-fill:** Use the same card content with each keyword and compare the layout when there are only two items.
10. **Intrinsic overflow:** Reproduce overflow with a long URL in a grid or flex child. Fix it using the appropriate minimum size and wrapping rule.
11. **Subgrid alignment:** Build sibling cards whose title, body, and action rows align using subgrid where supported.
12. **Dashboard composition:** Build an application shell with Grid and an internal toolbar with Flexbox. Test narrow and wide viewports.
13. **Source-order audit:** Reorder visual items with CSS, then compare the visual sequence with keyboard focus order. Refactor to keep them consistent.
14. **DevTools investigation:** Inspect flex and grid overlays on a real interface. Record track sizes, gaps, item sizes, and constraints.

---

## 10. Key takeaways

- Flexbox is primarily for one-axis relationships; Grid is for two-dimensional relationships.
- Main and cross axes depend on `flex-direction` and writing mode.
- Flex sizing is controlled by grow, shrink, and basis, with min/max constraints.
- Grid uses explicit and implicit tracks, track sizing functions, and placement rules.
- `fr` distributes leftover space; it is not a simple percentage.
- `auto-fit` collapses empty repeated tracks; `auto-fill` retains them.
- Intrinsic minimum sizes are a frequent source of unexpected overflow.
- Grid and Flexbox work well together at different levels of a component hierarchy.
- Keep DOM source order meaningful even when visual placement changes.
- Use browser layout overlays to debug actual track and item geometry.

**Next chapter:** Chapter 08 — Responsive Web Design and Modern CSS.
