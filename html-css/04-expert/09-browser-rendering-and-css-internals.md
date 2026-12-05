# Chapter 09 — Browser Rendering and CSS Internals

> **Level:** Expert  
> **Focus:** How browsers turn HTML, CSS, and assets into pixels; DOM and CSSOM construction; style calculation; layout; paint; compositing; rendering performance; and practical debugging.

## Learning objectives

By the end of this chapter, you should be able to:

- Describe the major stages between receiving a document and displaying pixels.
- Explain how HTML parsing creates the DOM and how CSS parsing creates CSSOM data.
- Understand how scripts, stylesheets, images, and fonts can affect parsing and rendering.
- Explain style calculation, inheritance, cascade resolution, and computed values.
- Distinguish layout, paint, rasterization, and compositing.
- Recognize layout thrashing and reduce unnecessary synchronous layout work.
- Explain critical rendering path concepts and render-blocking resources.
- Understand how browser scheduling, requestAnimationFrame, and observers relate to rendering.
- Use DevTools to diagnose rendering bottlenecks.
- Apply CSS and DOM techniques that improve rendering efficiency without premature optimization.

---

## 1. How browsers render a page

### 1.1 The browser rendering pipeline

A browser does more than display HTML. It parses documents and stylesheets, resolves styles, calculates geometry, paints visual content, and presents composited output.

A simplified pipeline is:

1. **Parse HTML** and construct the DOM.
2. **Parse CSS** and construct CSSOM-related style data.
3. **Calculate styles** for elements.
4. **Build layout information** and calculate geometry.
5. **Paint** visual instructions such as text, borders, backgrounds, and shadows.
6. **Rasterize** drawing instructions into pixels or tiles.
7. **Composite** layers and present the frame.

The exact implementation differs across browser engines, and some work can happen incrementally or in parallel. The stages are a useful mental model, not a promise that every frame runs one rigid sequence.

```mermaid
flowchart TD
  A[HTML bytes] --> B[HTML parser]
  B --> C[DOM]
  D[CSS bytes] --> E[CSS parser]
  E --> F[CSS rules and style data]
  C --> G[Style calculation]
  F --> G
  G --> H[Layout]
  H --> I[Paint records]
  I --> J[Rasterization]
  J --> K[Compositing]
  K --> L[Presented frame]
```

### 1.2 DOM: Document Object Model

The DOM is the browser's object representation of the HTML document. It represents elements, text nodes, comments, and relationships between nodes.

Example HTML:

```html
<main>
  <h1>Welcome</h1>
  <p>Learn browser rendering.</p>
</main>
```

A simplified tree:

```text
Document
└── html
    └── body
        └── main
            ├── h1
            │   └── "Welcome"
            └── p
                └── "Learn browser rendering."
```

JavaScript can inspect and modify this tree:

```js
const heading = document.querySelector("h1");
heading.textContent = "Rendering explained";
```

Changing the DOM may cause style recalculation, layout, paint, or compositing work depending on what changed.

### 1.3 CSS parsing and CSSOM

The browser parses CSS into internal rule and style data commonly described as the CSS Object Model (CSSOM).

```css
.card {
  padding: 1rem;
  color: navy;
}

.card h2 {
  font-size: 1.25rem;
}
```

The browser must determine which declarations apply to each element. This includes selector matching, cascade resolution, inheritance, and computation of values.

The CSSOM is a useful conceptual counterpart to the DOM, although browser engines use internal data structures that are more complex than a simple public tree.

### 1.4 Style calculation

For each element that needs style information, the browser determines the applicable styles.

The result depends on:

- User-agent styles.
- User styles, where applicable.
- Author stylesheets and inline declarations.
- Cascade origin, importance, layers, specificity, and source order.
- Inheritance from parent elements.
- Custom properties and value computation.
- Pseudo-classes, media queries, and other conditions.

Example:

```css
body {
  color: #222;
}

.notice {
  color: darkred;
}
```

A paragraph inside an element with class `notice` may inherit the notice's color unless another applicable declaration overrides it.

### 1.5 Layout (reflow)

Layout calculates the size and position of boxes in the document.

It considers:

- Available containing-block dimensions.
- Font metrics and line wrapping.
- Width, height, margins, padding, and borders.
- Display and formatting context.
- Flexbox and Grid constraints.
- Intrinsic sizing and replaced elements.
- Positioning and fragmentation.

Example:

```css
.article {
  width: min(100% - 2rem, 65rem);
  margin-inline: auto;
}
```

The browser must calculate the article's used width and its position within the containing block.

A change to an element's width can affect its descendants and neighboring elements. That may require layout work beyond the changed element itself.

### 1.6 Paint

Paint determines how visual content should be drawn.

Examples include:

- Text glyphs.
- Background colors and images.
- Borders and outlines.
- Shadows.
- Image content.
- Decorations and clipping.

Changing a background color often requires repainting affected pixels, but does not usually require recalculating layout.

### 1.7 Rasterization and compositing

**Rasterization** turns drawing instructions into pixels, often in tiles.

**Compositing** combines rasterized layers or surfaces into the final frame. A compositor can sometimes update a transform or opacity without requiring the main thread to recalculate layout or repaint the content.

Not every element gets a dedicated composited layer. Layers have memory and management costs, so more layers are not automatically better.

### 1.8 The main thread and rendering work

The browser main thread commonly handles JavaScript execution, DOM operations, style calculation, and layout. Browser architectures differ, and rasterization/compositing can use other threads or processes.

Long JavaScript tasks can delay input handling and rendering opportunities. Even if CSS is efficient, a busy main thread can make the page feel unresponsive.

### 1.9 A first performance mental model

A change can trigger different amounts of work:

| Change | Typical required work |
|---|---|
| Change an element's width | Style calculation, layout, paint, possibly compositing |
| Change text content | DOM update, style/layout as needed, paint |
| Change background color | Style calculation and paint |
| Change opacity | Style calculation; may be composited depending on context |
| Change transform | Style calculation; often composited, but not guaranteed |
| Change document structure | DOM update and potentially broad style/layout/paint work |

These are typical outcomes, not absolute guarantees. Browser optimizations and surrounding layout determine the actual work.

---

## 2. Parsing, dependencies, and rendering behavior

### 2.1 HTML parsing is incremental

Browsers can begin parsing HTML as bytes arrive. The parser tokenizes markup and constructs the DOM progressively.

A simplified process:

1. Decode incoming bytes into characters.
2. Tokenize characters into tags, attributes, and text.
3. Process tokens according to HTML parsing rules.
4. Construct and update the DOM tree.
5. Discover referenced resources such as stylesheets, scripts, and images.

HTML parsing is error-tolerant. Browsers apply defined recovery rules to malformed markup rather than simply stopping at the first error.

### 2.2 The preload scanner

Modern browsers can use a speculative or preload scanner to discover resources while the main HTML parser is paused or busy.

For example, it may discover:

```html
<link rel="stylesheet" href="/styles.css">
<script src="/app.js"></script>
<img src="/hero.webp" alt="Hero">
```

The browser can start fetching discoverable resources earlier. Exact behavior depends on markup, resource priority, browser engine, and network conditions.

The preload scanner does not replace the HTML parser and cannot resolve every resource that JavaScript might create dynamically.

### 2.3 Stylesheets and render blocking

A stylesheet can block rendering because the browser needs applicable styles to avoid displaying incorrectly styled content.

Stylesheets can also affect script execution: a classic script that must execute at a particular point may wait for stylesheets that precede it, because script code can inspect computed styles.

```html
<link rel="stylesheet" href="/critical.css">
<script src="/app.js"></script>
```

A stylesheet is not generally a parser-blocking resource in the same way a classic synchronous script is, but it can delay rendering and can indirectly delay scripts.

### 2.4 Script loading attributes

Classic script behavior:

```html
<script src="/classic.js"></script>
<script defer src="/deferred.js"></script>
<script async src="/independent.js"></script>
```

| Form | Download | Execution |
|---|---|---|
| Classic script | Fetches as parser encounters it | Executes when available at that parser position; pauses parsing |
| `defer` | Fetches in parallel with parsing | Executes after parsing, before `DOMContentLoaded`, in document order |
| `async` | Fetches in parallel with parsing | Executes as soon as available; order is not guaranteed; can interrupt parsing |
| Module script | Deferred by default | Executes as a module after parsing; dependency graph is fetched and evaluated |

Important details:

- `defer` applies to classic external scripts; it has no effect on inline classic scripts.
- `async` is useful for independent scripts that do not depend on document order.
- Module scripts are deferred by default unless configured otherwise.
- A module's dependency graph and top-level await can affect when evaluation completes.
- Scripts dynamically inserted by JavaScript have their own loading behavior.

### 2.5 Critical rendering path

The critical rendering path is the sequence of resources and processing required to render the initial visible content.

A simplified dependency graph:

```mermaid
flowchart TD
  A[HTML response] --> B[DOM construction]
  C[Critical CSS] --> D[Style calculation]
  B --> D
  D --> E[Layout]
  E --> F[Paint and rasterize]
  F --> G[First rendered frame]
  H[Non-critical resources] -. later work .-> I[Enhanced page]
```

To improve initial rendering:

- Keep critical CSS small and discoverable.
- Avoid unnecessary render-blocking resources.
- Defer non-critical JavaScript.
- Make critical images discoverable early.
- Avoid large synchronous tasks during startup.
- Use resource hints only when they address a real discovery or connection problem.

### 2.6 Resource hints

Common hints:

```html
<link rel="preconnect" href="https://cdn.example.com">
<link rel="preload" href="/fonts/interface.woff2" as="font" type="font/woff2" crossorigin>
<link rel="prefetch" href="/next-page.js">
```

- `preconnect` can establish an early connection to a known critical origin.
- `preload` fetches a resource needed soon with a specified destination.
- `prefetch` hints that a resource may be needed for a future navigation.

Overusing hints can waste bandwidth, compete with more important resources, or create duplicate downloads if URLs and request modes do not match.

### 2.7 DOM size and selector matching

Large DOM trees can increase memory usage and the amount of work involved in style calculation, layout, accessibility tree updates, and scripting.

However, there is no universal DOM-node threshold at which a page becomes slow. Cost depends on:

- Tree depth and breadth.
- Number and complexity of style rules.
- How often the DOM changes.
- Layout dependencies.
- Amount of visible content.
- Browser implementation and device capability.

Prefer meaningful structure and avoid unnecessary wrappers, but do not sacrifice semantics or maintainability for tiny theoretical savings.

### 2.8 Style invalidation

When a class, attribute, pseudo-class state, or DOM relationship changes, the browser must determine which styles may have become invalid.

Example:

```js
element.classList.toggle("is-expanded");
```

This can affect the element and potentially descendants or related selectors. The browser uses invalidation strategies to limit recalculation to affected portions of the document where possible.

Broad selectors and relational selectors are not automatically slow. Actual cost depends on selector shape, DOM changes, and engine optimizations. Measure before rewriting readable CSS.

### 2.9 Layout dependencies

Layout is not always a one-element calculation.

For example, changing the width of a text container can change line wrapping, which changes its height, which moves following content.

```css
.content {
  width: 30rem;
}
```

Reducing that width may produce additional lines and increase the content block's height.

Flexbox and Grid can also have intrinsic sizing dependencies where one item's minimum size influences track or container dimensions. Use `min-width: 0` or `minmax(0, 1fr)` when a flexible item must be allowed to shrink below its min-content contribution.

### 2.10 Reflow vs repaint

- **Reflow/layout:** recalculates geometry and relationships.
- **Repaint:** redraws visual output after style or content changes.
- **Composite:** combines existing surfaces/layers into the output.

A layout change often leads to paint and compositing work. A paint-only change can avoid layout. A compositing-only update can avoid both layout and paint if the browser has suitable resources.

These are useful categories for reasoning, but DevTools traces are the authority for what a specific browser actually did.

---

## 3. JavaScript, scheduling, and layout performance

### 3.1 Layout thrashing

Layout thrashing occurs when code repeatedly alternates between DOM/style writes and geometry reads that force the browser to synchronously calculate up-to-date layout.

Problematic example:

```js
const items = document.querySelectorAll(".item");

items.forEach((item) => {
  item.style.width = "200px";
  console.log(item.offsetHeight);
});
```

A write can invalidate layout. Reading `offsetHeight` may force the browser to flush pending style and layout work. Repeating this sequence can cause multiple forced layouts.

Better: batch writes, then read:

```js
const items = [...document.querySelectorAll(".item")];

// Write phase
items.forEach((item) => {
  item.style.width = "200px";
});

// Read phase
const heights = items.map((item) => item.offsetHeight);
console.log(heights);
```

The browser may still need layout, but batching avoids repeatedly forcing it between writes.

### 3.2 Geometry reads that may force layout

Examples include:

- `offsetWidth`, `offsetHeight`.
- `clientWidth`, `clientHeight`.
- `scrollWidth`, `scrollHeight`.
- `getBoundingClientRect()`.
- Some uses of `getComputedStyle()`, depending on the property and invalidation state.

These APIs are not inherently bad. They become expensive when used in a read/write pattern that repeatedly invalidates and flushes layout.

### 3.3 requestAnimationFrame

`requestAnimationFrame()` schedules a callback before the browser's next repaint opportunity.

```js
let frameId;

function updatePosition(x, y) {
  cancelAnimationFrame(frameId);

  frameId = requestAnimationFrame(() => {
    const panel = document.querySelector(".panel");
    panel.style.transform = `translate(${x}px, ${y}px)`;
  });
}
```

Use it to coordinate visual updates with rendering. It is not a guarantee that work will be performed at a fixed 60 Hz; refresh rates vary, and callbacks may be paused or throttled in background tabs.

Avoid doing heavy computation inside the callback. It still runs on the main thread in the common case.

### 3.4 Avoiding unnecessary DOM work

Instead of appending many nodes one by one while repeatedly changing layout-sensitive styles, construct a fragment and append it once:

```js
const fragment = document.createDocumentFragment();

for (const product of products) {
  const card = document.createElement("article");
  card.className = "product-card";
  card.textContent = product.name;
  fragment.append(card);
}

document.querySelector(".products").append(fragment);
```

Document fragments can make code easier to structure and can reduce repeated insertion work. Modern browsers batch many DOM operations efficiently, so do not assume fragments always produce a measurable performance improvement. Measure the actual bottleneck.

### 3.5 CSS containment

Containment can limit how changes in one subtree affect surrounding layout and rendering.

```css
.widget {
  contain: layout paint;
}
```

Containment types include:

- `size`: size can be computed without depending on descendants, subject to sizing rules.
- `layout`: establishes layout containment.
- `paint`: descendants are painted within the containing element's bounds.
- `style`: provides style containment for specified effects such as counters and quotes.
- `content`: shorthand for common layout, paint, and style containment.
- `strict`: shorthand including size containment as well.

Containment changes layout and painting semantics. For example, paint containment can clip visual overflow, and layout containment can establish containing-block or formatting-context behavior. Apply it only when those consequences are acceptable.

### 3.6 content-visibility

`content-visibility` can allow the browser to skip rendering work for content that is not currently needed.

```css
.long-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 40rem;
}
```

- `content-visibility: auto` allows offscreen content to skip some rendering work until needed.
- `contain-intrinsic-size` provides a placeholder size so skipped content can reserve space.

This can help long pages with independent sections. It is not a substitute for reducing unnecessary content or measuring performance. Be aware of accessibility, find-in-page, focus navigation, and size-estimation behavior when applying it.

### 3.7 Compositor-friendly animation

Animations of `transform` and `opacity` can often be handled by the compositor without repeated layout and paint.

```css
.drawer {
  transform: translateX(100%);
  opacity: 0;
  transition: transform 180ms ease, opacity 180ms ease;
}

.drawer.is-open {
  transform: translateX(0);
  opacity: 1;
}
```

Animating layout properties such as `width`, `height`, `top`, or `left` can require layout and paint on each frame.

But transform and opacity are not a universal performance guarantee: filters, clipping, blending, large textures, and layer promotion can still be expensive.

### 3.8 will-change

`will-change` gives the browser a hint that a property is likely to change.

```css
.dragging {
  will-change: transform;
}
```

Do not apply `will-change` to every element. It can increase memory use and create extra layers or other resource costs. Apply it sparingly, close to the period of active change, and remove it when no longer needed if appropriate.

### 3.9 ResizeObserver and IntersectionObserver

**ResizeObserver** observes changes to an element's content or border box size.

```js
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    console.log(entry.contentRect.width, entry.contentRect.height);
  }
});

observer.observe(document.querySelector(".chart"));
```

It is useful when a component must respond to its actual rendered size rather than the viewport.

**IntersectionObserver** asynchronously observes intersection changes between a target and a root or viewport.

```js
const observer = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (entry.isIntersecting) {
      entry.target.classList.add("is-visible");
      observer.unobserve(entry.target);
    }
  }
});

document.querySelectorAll(".reveal").forEach((element) => {
  observer.observe(element);
});
```

Use these observers instead of repeatedly polling geometry in scroll handlers. Avoid expensive work in observer callbacks and disconnect observers when they are no longer needed.

### 3.10 Long tasks and responsiveness

A long task occupies the main thread long enough to delay other work such as input processing and rendering.

Common causes:

- Large synchronous JavaScript bundles.
- Expensive event handlers.
- Repeated DOM reads and writes.
- Large JSON parsing or transformations.
- Excessive rendering work in a single update.
- Synchronous third-party scripts.

Ways to reduce long tasks:

- Split work into smaller chunks.
- Defer non-critical code.
- Use Web Workers for suitable CPU-heavy tasks.
- Avoid unnecessary DOM updates.
- Virtualize very large lists when justified.
- Profile before and after changes.

### 3.11 Rendering performance and Core Web Vitals

Three important user-experience metrics:

- **Largest Contentful Paint (LCP):** measures when the largest relevant content element is rendered.
- **Interaction to Next Paint (INP):** measures interaction responsiveness across a page visit.
- **Cumulative Layout Shift (CLS):** measures unexpected visual instability.

Rendering internals affect these metrics:

| Metric | Common contributing factors |
|---|---|
| LCP | Server response, resource discovery, image/font loading, render-blocking CSS, main-thread work |
| INP | Event-handler work, JavaScript execution, style/layout/paint after interaction |
| CLS | Images without reserved space, injected content, font swaps, unstable dimensions |

These metrics represent user experience, not just raw rendering-stage timings. Diagnose the complete loading and interaction path.

---

## 4. Browser internals and performance diagnosis

### 4.1 Browser process architecture

A modern browser commonly uses multiple processes and threads for isolation and performance. Exact architecture varies by browser and platform.

A simplified conceptual model:

- **Browser process:** coordinates tabs, windows, navigation, and browser UI.
- **Renderer process:** handles a page or group of pages, including DOM, style, layout, and much JavaScript execution.
- **Compositor thread:** coordinates compositing and frame production.
- **Raster worker threads:** rasterize paint data into tiles.
- **Network service:** handles resource requests and responses.
- **GPU process:** coordinates GPU-related work where applicable.

Do not treat this as a fixed one-process-per-tab model. Site isolation, process reuse, and browser architecture affect process assignment.

### 4.2 Main thread vs compositor thread

The main thread commonly performs JavaScript, DOM work, style calculation, and layout. The compositor thread can coordinate composited updates and input-related work independently in some cases.

This distinction explains why a transform animation may remain smooth while main-thread JavaScript is busy, if the animation is fully compositor-driven. It also explains why a layout-dependent animation can stutter when the main thread is overloaded.

### 4.3 Layers and layer promotion

A browser may create compositing layers for reasons such as:

- Certain transforms or opacity animations.
- Video or canvas content.
- Fixed-position or other rendering constraints.
- Explicit hints such as `will-change`, when honored.

Layerization is an implementation decision, not a direct one-to-one mapping from DOM elements to layers.

Potential benefits:

- Independent updates.
- Less repainting for certain animations.
- Efficient compositing of transformed content.

Potential costs:

- GPU memory usage.
- Rasterization overhead.
- More compositing work.
- Texture upload and management costs.

Use DevTools layer inspection and performance traces rather than guessing which elements should be promoted.

### 4.4 Paint invalidation

When visual output changes, the browser identifies the region that needs repainting. Some changes affect only a small region; others can invalidate a larger area.

Examples:

- Changing a border color may repaint a limited region.
- Changing a large background can invalidate a large surface.
- Changing geometry can alter positions of many descendants and siblings.
- Scrolling may reuse rasterized content, but newly exposed regions still need to be drawn or rasterized.

The exact invalidation strategy is browser-specific.

### 4.5 Forced synchronous layout

Consider:

```js
box.style.width = "500px";
const width = box.getBoundingClientRect().width;
box.style.height = width + "px";
```

The geometry read may force pending style/layout work to complete so the browser can return current geometry. The subsequent write can invalidate layout again.

A robust approach separates reads from writes and minimizes layout-dependent reads in hot paths.

### 4.6 Rendering lifecycle and event-loop timing

A simplified conceptual frame cycle:

1. Run queued JavaScript tasks and microtasks according to event-loop rules.
2. When a rendering opportunity occurs, process relevant style and layout updates.
3. Run animation frame callbacks.
4. Update rendering state and paint/composite as required.
5. Present the frame.

Actual ordering has specification-defined details and browser implementation differences. Not every task is followed by a frame, and rendering can be skipped when the document is not visible or no update is needed.

`requestAnimationFrame` callbacks run before a repaint opportunity, which makes them useful for visual updates. Microtasks are not a rendering scheduler; a continuously replenished microtask queue can delay rendering.

### 4.7 DevTools performance investigation

A disciplined investigation:

1. Reproduce the issue in a representative browser and device profile.
2. Record a Performance trace while performing the slow interaction or loading the page.
3. Identify long tasks and expensive event handlers.
4. Inspect style recalculation, layout, paint, and compositing events.
5. Check whether forced reflow or repeated layout occurs.
6. Inspect network waterfalls and resource priorities for loading issues.
7. Compare traces after a focused change.
8. Validate on a real device where possible.

Useful browser tools:

- Performance panel: main-thread activity, frame timing, layout, paint, long tasks.
- Rendering panel: paint flashing, layer borders, frame statistics (availability varies).
- Layers panel: compositing layer inspection (availability varies).
- Network panel: resource timing, caching, priority, and waterfall.
- Coverage panel: unused CSS and JavaScript discovery.
- Lighthouse: lab diagnostics and opportunities, not a replacement for field data.

### 4.8 Performance budgets and measurement

Set budgets around user-visible outcomes, not only implementation details.

Examples:

- Initial JavaScript transfer and execution budget.
- Maximum image dimensions and bytes for key slots.
- Number and cost of third-party scripts.
- LCP and CLS targets for important page types.
- Interaction responsiveness under representative CPU/network conditions.

Use both:

- **Lab data:** controlled tests for repeatability and debugging.
- **Field data:** real-user measurements across actual devices, networks, and behavior.

A good optimization should improve the user-visible result without creating regressions in accessibility, reliability, or maintainability.

### 4.9 Common performance myths

| Myth | More accurate view |
|---|---|
| Every CSS animation is slow | Cost depends on the animated property and rendering context. |
| Transform is always free | It can still require rasterization, large layers, or expensive compositing. |
| More layers always improve performance | Layers consume memory and can increase compositing overhead. |
| A smaller DOM always guarantees speed | DOM size is one factor among scripting, styles, layout, paint, and network. |
| DocumentFragment always makes rendering faster | It can improve code structure; measurable gains depend on the workload and browser. |
| CSS selectors are the main source of slowness | Repeated layout, large scripts, resource loading, and paint can dominate. |
| requestAnimationFrame makes code fast | It aligns work with frame timing but does not make expensive work cheaper. |
| Lighthouse score is the whole truth | Lab scores are diagnostic; field metrics reveal real-user experience. |

---

## 5. Practical debugging examples

### 5.1 Find and fix layout thrashing

Problem:

```js
const rows = document.querySelectorAll(".row");

for (const row of rows) {
  row.style.height = "auto";
  const height = row.getBoundingClientRect().height;
  row.style.height = `${height}px`;
}
```

This interleaves writes and reads.

A better first step is to gather required measurements before applying writes, or redesign the layout so JavaScript does not need to set dimensions manually.

```js
const rows = [...document.querySelectorAll(".row")];

const heights = rows.map((row) => row.getBoundingClientRect().height);

rows.forEach((row, index) => {
  row.style.setProperty("--measured-height", `${heights[index]}px`);
});
```

This avoids repeated write/read alternation, though the initial reads can still require a layout flush if the document is dirty.

### 5.2 Avoid animating layout geometry

Less ideal:

```css
.panel {
  width: 0;
  transition: width 200ms ease;
}

.panel.is-open {
  width: 20rem;
}
```

Often more efficient for an overlay-style panel:

```css
.panel {
  transform: translateX(-100%);
  transition: transform 200ms ease;
}

.panel.is-open {
  transform: translateX(0);
}
```

The transform approach avoids changing normal-flow width, but it may overlap content rather than push it. Choose based on the intended layout behavior, not performance alone.

### 5.3 Reserve image geometry

```html
<img
  src="/images/article-cover.webp"
  width="1200"
  height="800"
  alt="Mountain landscape at sunrise"
>
```

```css
.article-cover {
  display: block;
  width: 100%;
  height: auto;
}
```

The browser can derive an intrinsic aspect ratio from dimensions and reserve space before the image loads.

### 5.4 Defer non-critical JavaScript

```html
<script defer src="/scripts/analytics-ui.js"></script>
<script type="module" src="/scripts/app.js"></script>
```

Use appropriate loading behavior for each script's dependencies and execution requirements. Do not add `async` indiscriminately to scripts that depend on one another.

---

## 6. Best practices

1. Understand the full rendering pipeline before optimizing a single CSS property.
2. Keep critical resources discoverable early and avoid unnecessary render-blocking work.
3. Use `defer` or module scripts for application code when appropriate.
4. Keep startup JavaScript and event handlers short.
5. Batch DOM reads and writes to avoid forced synchronous layout.
6. Prefer transforms and opacity for suitable animations, while measuring actual results.
7. Avoid broad use of `will-change`.
8. Use containment and `content-visibility` only after understanding their semantics.
9. Reserve space for images, embeds, and dynamically loaded content.
10. Use observers instead of continuous geometry polling where appropriate.
11. Reduce unnecessary DOM updates, but preserve semantic structure.
12. Measure with performance traces and real-user data.
13. Test on representative low-end devices and constrained networks.
14. Treat layer count and selector complexity as measured concerns, not automatic optimization targets.
15. Re-test accessibility and visual stability after performance changes.

## 7. Common mistakes

| Mistake | Why it is a problem | Better approach |
|---|---|---|
| Assuming every style change triggers full layout | Many changes only require paint or compositing | Inspect the actual rendering trace. |
| Calling geometry APIs after every style write | Can force repeated synchronous layout | Batch reads and writes. |
| Treating all scripts the same | Loading attributes have different ordering and blocking behavior | Choose classic, defer, async, or module semantics deliberately. |
| Putting all CSS in one blocking file without considering critical needs | Can delay initial styled rendering | Keep critical styles discoverable and defer truly non-critical styles carefully. |
| Preloading every asset | Important resources compete for bandwidth | Preload only high-confidence critical resources. |
| Adding will-change everywhere | Can increase memory and layer overhead | Apply sparingly to elements with measured needs. |
| Promoting every animated element | More layers can hurt rather than help | Inspect layers and traces. |
| Animating width or height for every transition | May trigger layout repeatedly | Consider transform/opacity when semantics allow. |
| Using content-visibility without a size estimate | Can cause unexpected layout shifts | Pair with an appropriate intrinsic size where useful. |
| Assuming requestAnimationFrame runs at 60 FPS | Refresh rates and scheduling vary | Use the timestamp and keep callbacks small. |
| Optimizing selectors based on folklore | Often targets the wrong bottleneck | Profile style recalculation before changing selectors. |
| Relying only on Lighthouse | Lab conditions do not represent every user | Combine lab and field measurements. |
| Ignoring image dimensions | Late image sizing can shift content | Supply width/height or aspect ratio. |
| Over-optimizing DOM size | Can damage semantics and maintainability | Remove genuinely unnecessary nodes only. |

---

## 8. Interview questions and answers

### Foundational questions
**1. What happens after a browser receives HTML?**  
The browser decodes and parses the HTML, builds the DOM, discovers resources, parses CSS, calculates styles, performs layout, paints, rasterizes, and composites the result. Work can be incremental and parallel.

**2. What is the DOM?**  
The Document Object Model is the browser's object representation of the document, exposing nodes and their relationships to scripts and browser subsystems.

**3. What is the CSSOM?**  
It is the conceptual object model of CSS rules and style information parsed from stylesheets. Browsers use internal representations to resolve applicable styles.

**4. What is style calculation?**  
It is the process of determining the styles that apply to elements by considering cascade, specificity, inheritance, conditions, and value computation.

**5. What is layout?**  
Layout calculates the geometry and position of boxes, including dimensions, line wrapping, and relationships between elements.

**6. What is paint?**  
Paint creates drawing instructions for visual content such as text, backgrounds, borders, shadows, and images.

**7. What is compositing?**  
Compositing combines rendered surfaces or layers into the frame presented to the user.

**8. What is the difference between reflow and repaint?**  
Reflow is another term commonly used for layout recalculation. Repaint redraws visual output. Layout changes often lead to repainting, but paint-only changes may avoid layout.

### Applied understanding questions
**9. Why can a stylesheet delay rendering?**  
The browser needs applicable styles to render correctly. A stylesheet can delay the first styled rendering and may also delay scripts that need style information.

**10. What is a parser-blocking script?**  
A classic synchronous script encountered by the HTML parser can pause parsing while it is fetched and executed, subject to stylesheet dependencies.

**11. What is the difference between async and defer?**  
Both external classic scripts can download in parallel with parsing. Async executes as soon as ready and has no guaranteed document order. Defer executes after parsing and preserves document order.

**12. What is the critical rendering path?**  
It is the set of dependencies and processing steps required to produce the initial visible rendering, including critical HTML, CSS, and relevant resources.

**13. What does a preload hint do?**  
It asks the browser to fetch a resource early because it is expected to be needed soon. Incorrect or excessive preloads can waste bandwidth.

**14. What is style invalidation?**  
It is the process of determining which elements may need their styles recalculated after changes to DOM, classes, attributes, state, or stylesheet rules.

**15. What is layout thrashing?**  
It is repeated alternation between layout-invalidating writes and geometry reads that force synchronous style/layout recalculation.

**16. Name some DOM geometry APIs that can force layout.**  
Examples include `offsetWidth`, `offsetHeight`, `clientWidth`, `scrollHeight`, and `getBoundingClientRect()`, depending on whether layout is pending.

**17. Why can changing text cause layout?**  
Text affects glyph runs and line wrapping. Different text length or font metrics can change an element's dimensions and move subsequent content.

**18. Why do images without dimensions contribute to layout shift?**  
The browser may not know how much space to reserve before the image loads, so surrounding content can move when intrinsic dimensions become available.

### Deeper implementation and engineering scenario questions
**19. Why are transform and opacity often preferred for animation?**  
They can often be updated by the compositor without recalculating layout or repainting the element on every frame. This is not guaranteed and must be measured.

**20. What is a compositing layer?**  
It is a browser-managed surface that can be composited independently. Layers can enable efficient updates but consume memory and processing resources.

**21. Why is will-change not a universal optimization?**  
It is a hint that may cause resource allocation or layer promotion. Applying it broadly can increase memory usage and compositing overhead.

**22. What does CSS containment do?**  
It limits certain layout, style, size, or paint relationships between a subtree and the rest of the document. It can reduce the scope of rendering work but changes layout and paint semantics.

**23. What is content-visibility: auto?**  
It allows the browser to skip some rendering work for content not currently needed, often paired with `contain-intrinsic-size` to reserve an estimated size.

**24. What is requestAnimationFrame used for?**  
It schedules a callback before a repaint opportunity, making it useful for coordinating visual updates. It does not make heavy work inexpensive or guarantee a fixed frame rate.

**25. What is the purpose of ResizeObserver?**  
It reports changes to an element's observed box size, enabling components to respond to their actual layout size without polling.

**26. What is the purpose of IntersectionObserver?**  
It asynchronously reports when a target intersects a root or viewport, useful for visibility-driven loading and behavior.

**27. What is the difference between the main thread and compositor thread?**  
The main thread commonly handles JavaScript, DOM, style, and layout. The compositor thread coordinates composited output and can handle some updates independently when the rendering path permits.

**28. How do LCP, INP, and CLS relate to rendering?**  
LCP reflects when the largest relevant content appears, INP measures interaction responsiveness, and CLS measures unexpected visual movement. Resource loading, main-thread work, layout, and paint can influence them.

**29. How would you diagnose a page that stutters while scrolling?**  
Record a Performance trace, inspect long tasks, scroll handlers, style/layout/paint events, large raster work, and compositing. Then isolate the cause and compare traces after a focused change.

**30. How would you investigate a slow button interaction?**  
Measure the interaction in DevTools, inspect event-handler duration and subsequent rendering work, look for forced layout and long tasks, reduce synchronous work, and validate INP or interaction timing in representative conditions.

**31. Does a large DOM always make a page slow?**  
No. It can increase memory and rendering costs, but the impact depends on structure, style complexity, update frequency, layout dependencies, and the amount of visible content.

**32. Why can microtask-heavy code delay rendering?**  
The event loop processes microtasks before yielding to a rendering opportunity. A microtask chain that continually adds more microtasks can starve rendering and input work.

**33. What is the difference between lab and field performance data?**  
Lab data is collected in controlled conditions for repeatable diagnosis. Field data represents real users, devices, networks, and interactions. Both are necessary for a reliable view.

**34. When should you use a Web Worker?**  
Use one for suitable CPU-intensive work that can be separated from DOM access, such as parsing or data transformations. Workers cannot directly manipulate the document DOM.

**35. Why is a performance trace better than guessing based on CSS properties?**  
It shows where time is actually spent—JavaScript, style, layout, paint, raster, or compositing—so optimization targets the real bottleneck.

---

## 9. Practical exercises

1. **Pipeline diagram:** Draw the rendering pipeline from HTML and CSS bytes to a presented frame. Explain where JavaScript can intervene.
2. **DOM inspection:** Build a small page and inspect its DOM tree. Modify nodes and observe the changes.
3. **CSS cascade experiment:** Create competing rules with inheritance, specificity, and layers. Inspect computed styles.
4. **Script loading:** Compare classic, `defer`, `async`, and module scripts using timestamps and DOM access.
5. **Critical path audit:** Use the Network panel to identify critical CSS, fonts, images, and scripts on a page.
6. **Layout vs paint:** Change width, color, opacity, and transform separately. Record the resulting rendering events.
7. **Layout thrashing:** Create a read/write loop using `getBoundingClientRect()`; then batch reads and writes and compare traces.
8. **Animation comparison:** Animate width and transform. Compare frame timing and main-thread activity.
9. **Image stability:** Remove and restore image dimensions. Observe layout shift and document the difference.
10. **ResizeObserver:** Build a chart component that changes its layout based on its rendered container width.
11. **IntersectionObserver:** Implement lazy activation for offscreen content and disconnect observers when appropriate.
12. **Containment experiment:** Apply `contain: layout paint` to an independent widget. Test overflow, positioning, and rendering behavior.
13. **content-visibility:** Apply it to long independent sections with an intrinsic size estimate. Check scrolling, find-in-page, and layout stability.
14. **Long-task diagnosis:** Record a page interaction that performs expensive synchronous work. Break it into smaller tasks or move suitable work to a Worker.
15. **Performance report:** Produce a short before/after report with traces, identified bottlenecks, changes, and field or lab measurements.

---

## 10. Key takeaways

- Browsers parse HTML into the DOM and CSS into style-rule data before resolving styles.
- The rendering pipeline includes style calculation, layout, paint, rasterization, and compositing.
- Rendering is incremental; the simplified pipeline is a reasoning model, not a rigid sequence.
- Classic synchronous scripts can block HTML parsing; `defer`, `async`, and module scripts have distinct execution semantics.
- Stylesheets can delay rendering and affect script execution.
- Layout changes can propagate through the document; paint-only and compositing updates can be cheaper.
- Layout thrashing comes from interleaving invalidating writes with synchronous geometry reads.
- `requestAnimationFrame` aligns visual work with rendering opportunities but does not make expensive work fast.
- Containment, `content-visibility`, observers, and compositor-friendly animation are useful when applied with care.
- Performance should be measured using traces, lab tests, and real-user data.
- Optimize the bottleneck users experience, not a performance myth.

**Next chapter:** Chapter 10 — CSS Architecture, Design Systems and Performance.
