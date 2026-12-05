# Chapter 02: Critical Rendering Path and Browser Rendering

## Learning Objectives

- Explain how HTML, CSS, and JavaScript become pixels on screen.
- Distinguish DOM, CSSOM, render tree, layout, paint, and compositing.
- Identify parser-blocking scripts and render-blocking stylesheets.
- Explain reflow, repaint, compositing, and layout thrashing.
- Optimize the discovery and rendering of critical content.
- Diagnose rendering bottlenecks using browser developer tools.

## 1. From Response Bytes to Pixels

The browser does not display an HTML response directly. It parses markup, discovers dependent resources, computes styles, calculates geometry, paints visual output, and composites layers. This sequence is commonly called the **critical rendering path**: the work required to produce the initial rendered page.

A simplified model:

```mermaid
flowchart TD
  A[HTML bytes] --> B[DOM construction]
  C[CSS bytes] --> D[CSSOM construction]
  B --> E[Render tree]
  D --> E
  E --> F[Layout]
  F --> G[Paint]
  G --> H[Compositing]
  H --> I[Pixels on screen]
  J[JavaScript] --> B
  J --> D
  J --> K[DOM and style changes]
  K --> E
```

This is a conceptual pipeline, not a strictly one-time sequence. Browsers stream parsing, fetch resources in parallel, perform incremental rendering, and repeat style, layout, paint, or compositing work as the page changes.

## 2. DOM and CSSOM

### 2.1 DOM construction

The HTML parser tokenizes markup and builds a tree of nodes. The DOM represents document structure and provides the API through which scripts read and modify elements.

```html
<main>
  <h1>Product details</h1>
  <p>Explore the latest model.</p>
</main>
```

Conceptually produces a tree with a document node, main element, heading and paragraph nodes, and text nodes. Invalid or incomplete HTML is handled using defined parser error-recovery rules; the resulting DOM may differ from what a developer expects from source indentation.

### 2.2 CSSOM construction

The browser parses stylesheets into CSSOM data used to determine applicable styles. CSS rules can be matched against DOM elements, and the cascade resolves competing declarations using origin, importance, layers, specificity, and source order.

A stylesheet can affect rendering beyond the element that references it. The browser may delay first render until it has enough style information to avoid presenting an incorrectly styled page. Stylesheets can also affect script execution when scripts may query computed styles.

### 2.3 Render tree

The browser combines DOM content with computed style to determine what participates in visual rendering. The render tree is not identical to the DOM:
- Elements with `display: none` do not generate ordinary rendered boxes.
- Pseudo-elements can contribute rendered content without corresponding ordinary DOM elements.
- Some DOM nodes do not produce their own visual boxes.
- Accessibility representation is a separate concern from the render tree.

Do not confuse the render tree with the accessibility tree. One describes visual rendering; the other exposes semantics to assistive technology.

## 3. Layout, Paint, and Compositing

### 3.1 Layout

Layout calculates the size and position of boxes. It considers containing blocks, formatting contexts, intrinsic sizes, fonts, viewport dimensions, and CSS layout algorithms such as normal flow, flexbox, and grid.

A change to an element's width can affect its descendants and neighboring content. The browser may need to recalculate geometry for a large part of the document.

### 3.2 Paint

Painting records visual instructions for content such as text, backgrounds, borders, shadows, and images. A paint invalidation does not necessarily mean that the browser must redo all layout.

### 3.3 Compositing

The browser combines painted layers into the final frame. Some operations can be performed efficiently by updating composited layers without recalculating the entire page. Layer promotion has memory and management costs, however; creating layers indiscriminately is not a performance strategy.

### 3.4 Rendering cost depends on the property

A rough mental model:

| Change | Typical work it may trigger |
|---|---|
| `width`, `height`, `top`, `left` | Layout, then paint and composite |
| `color`, `background-color` | Paint and composite |
| `transform`, `opacity` | Often compositing when eligible |
| DOM insertion/removal | Style recalculation and potentially layout/paint |
| Font load or font metric change | Text layout and downstream geometry changes |

These are typical tendencies, not universal guarantees. The actual work depends on browser implementation, containment, property, layerization, and affected elements. Profile rather than relying on a static list.

## 4. Blocking and Resource Discovery

### 4.1 Parser-blocking JavaScript

A classic script without `async` or `defer` can pause HTML parsing while it is fetched and executed. The script may use document-writing behavior or inspect earlier document content, so the browser preserves ordering semantics.

```html
<script src="/assets/app.js"></script>
```

For many application scripts, `defer` is a better default:

```html
<script defer src="/assets/app.js"></script>
```

Deferred classic scripts download in parallel with parsing and execute after parsing, before DOMContentLoaded, in document order. Module scripts are deferred by default unless behavior is changed.

### 4.2 Async versus defer

- `async`: downloads in parallel and executes as soon as available; execution order is not guaranteed.
- `defer`: downloads in parallel and executes after document parsing, preserving order among deferred classic scripts.
- `type="module"`: module scripts are deferred by default and use module dependency semantics.

Use async for independent scripts where execution order is not required, such as some analytics integrations. Use defer for scripts that depend on parsed DOM and need predictable order. Do not add attributes without understanding dependencies.

### 4.3 Render-blocking CSS

Stylesheets referenced in the document head can block rendering because the browser needs style information before presenting correctly styled content. Keep critical styles available early, remove unused CSS, and avoid loading large stylesheets that are not needed for the initial viewport.

Do not inline every stylesheet. Excessive critical CSS increases HTML size and duplication, while complex asynchronous stylesheet tricks can cause flashes of unstyled content and maintenance problems.

### 4.4 Resource hints

Resource hints can improve discovery when used selectively:
- `preconnect` establishes an early connection to a known critical origin.
- `dns-prefetch` performs DNS resolution.
- `preload` fetches a resource needed soon by the current page.
- `prefetch` can fetch resources likely to be needed by a future navigation.

Incorrect hints compete for bandwidth and may slow more important resources. Chapter 05 covers network prioritization in depth.

## 5. Avoiding Layout Thrashing

Layout thrashing occurs when JavaScript repeatedly alternates between DOM/style writes and layout-dependent reads. A read such as `offsetHeight` may force the browser to calculate pending layout work before returning a value.

Problematic pattern:

```js
const cards = document.querySelectorAll(".card");

cards.forEach((card) => {
  const height = card.offsetHeight; // may force layout
  card.style.height = height + 20 + "px"; // write
});
```

A better approach batches reads before writes:

```js
const cards = [...document.querySelectorAll(".card")];
const heights = cards.map((card) => card.offsetHeight);

cards.forEach((card, index) => {
  card.style.height = heights[index] + 20 + "px";
});
```

This reduces repeated read-write alternation. Prefer CSS layout when possible, and avoid measuring geometry if the design can be expressed declaratively.

## 6. Practical Rendering Optimization

### 6.1 Keep the critical path small

- Return useful HTML quickly.
- Keep critical CSS small and discoverable.
- Avoid parser-blocking scripts where unnecessary.
- Make the LCP resource discoverable in initial HTML.
- Avoid loading below-the-fold resources at high priority.
- Reduce expensive synchronous work before first interaction.

### 6.2 Reserve layout space

Specify intrinsic dimensions or aspect ratios for images and embeds:

```html
<img
  src="/images/product.avif"
  width="1200"
  height="900"
  alt="Blue travel backpack"
/>
```

```css
.product-media {
  aspect-ratio: 4 / 3;
}
```

Reserving space helps the browser calculate layout before the resource finishes loading and reduces unexpected movement.

### 6.3 Use content visibility carefully

`content-visibility: auto` can allow the browser to skip rendering work for off-screen content until it approaches the viewport. Pair it with an appropriate intrinsic size estimate to reduce layout shifts.

```css
.article-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 700px;
}
```

It is not a replacement for virtualization in every large interactive list, and it should be tested with accessibility, find-in-page, and scroll behavior.

## 7. Browser Tooling

Use Chrome DevTools Performance panel to inspect:
- Main-thread activity and scripting.
- Recalculate Style, Layout, Paint, and Composite Layers events.
- Long tasks and frame timing.
- Screenshots and layout shifts.
- Forced reflow warnings.
- Resource loading relative to rendering milestones.

Use the Rendering panel to visualize paint flashing, layout shift regions, and frame performance where supported. Use the Network panel to identify stylesheets and scripts that delay resource discovery or rendering.

A useful debugging sequence:
1. Record a representative page load.
2. Identify when the LCP element appears.
3. Inspect tasks and resource requests before that point.
4. Find blocking scripts, late-discovered resources, or expensive style/layout work.
5. Change one cause and record again under comparable conditions.

## 8. Common Mistakes and Best Practices

**Mistakes**
- Treating the pipeline as a strict one-pass sequence.
- Assuming every DOM node appears in the render tree.
- Loading all JavaScript synchronously in the document head.
- Preloading resources without checking whether they are critical.
- Repeatedly reading layout values between style writes.
- Animating layout-heavy properties unnecessarily.
- Promoting many elements to layers without profiling.
- Using content-visibility without checking intrinsic sizing and accessibility behavior.

**Best practices**
- Understand which stage is expensive before optimizing.
- Keep critical CSS and JavaScript small.
- Use async/defer/module semantics intentionally.
- Batch DOM reads and writes.
- Reserve space for images, embeds, and dynamic content.
- Use browser traces to validate rendering hypotheses.
- Re-test on representative hardware and viewport sizes.

## 9. Interview Questions and Answers

### Q1. Explain the critical rendering path.
It is the browser work required to turn document and style resources into the first rendered output. It involves HTML parsing and DOM construction, CSS parsing and CSSOM construction, style calculation, render-tree construction, layout, paint, and compositing. JavaScript and resource dependencies can delay or change these stages.

### Q2. What is the difference between DOM and CSSOM?
DOM represents document structure and content. CSSOM represents parsed stylesheet rules and style information. The browser combines them through style calculation to determine how elements are presented.

### Q3. Why can a stylesheet block rendering?
The browser needs style information to avoid displaying content with incomplete or incorrect styling. A stylesheet can also affect script execution if scripts depend on computed styles. The exact blocking behavior depends on document and resource dependencies.

### Q4. Explain async and defer.
Both allow classic scripts to download without pausing HTML parsing. Async executes as soon as the script is ready and does not preserve order. Defer executes after parsing and preserves order among deferred classic scripts. Modules are deferred by default.

### Q5. What is layout thrashing?
It is repeated alternation between DOM/style writes and layout-dependent reads, causing the browser to perform forced synchronous layout repeatedly. Batch reads and writes or use declarative CSS to reduce the work.

### Q6. What is the difference between layout, paint, and compositing?
Layout calculates geometry; paint records visual output; compositing combines layers into the displayed frame. A change can trigger one or more stages depending on the property and browser implementation.

### Q7. Why specify image dimensions?
Dimensions or aspect ratio allow the browser to reserve space before image bytes arrive. This reduces layout movement and helps stabilize the page.

### Q8. Does transform always avoid layout and paint?
No. Transform and opacity are often composited efficiently when an element is eligible, but layerization and rendering behavior depend on browser conditions. Profile the actual animation and avoid assuming every transform is free.

### Q9. How would you find a render-blocking resource?
Record the page in DevTools, inspect the network waterfall and performance trace, and correlate resource completion with parsing and rendering milestones. Then verify whether the resource is needed for initial content and choose an appropriate loading strategy.

### Q10. What does content-visibility do?
It allows the browser to skip much of the rendering work for content that is not currently relevant to the viewport. Intrinsic sizing can reserve approximate space. It should be validated for scrolling, find-in-page, and assistive-technology behavior.

## 10. Practical Exercises

1. Create a page with a synchronous script in the head, then compare it with defer and async using the Network and Performance panels.
2. Record a page load and annotate DOMContentLoaded, FCP, LCP, layout, paint, and long tasks.
3. Build a layout-thrashing example and refactor it to batch reads and writes. Compare forced reflow events.
4. Add intrinsic dimensions to images and embeds, then compare layout shifts.
5. Apply content-visibility to long article sections and evaluate rendering cost, scroll behavior, and accessibility.

## Key Takeaways

- The critical rendering path converts HTML and CSS into visible pixels.
- DOM, CSSOM, render tree, layout, paint, and compositing represent different responsibilities.
- Script and stylesheet dependencies can delay rendering.
- Repeated layout reads and writes can cause forced synchronous work.
- Reserving media dimensions improves layout stability.
- Browser performance traces reveal the stage that needs optimization.

## Further Reading

- [web.dev: Critical Rendering Path](https://web.dev/articles/critical-rendering-path)
- [MDN: How Browsers Work](https://developer.mozilla.org/en-US/docs/Web/Performance/How_browsers_work)
- [HTML Standard: Scripting](https://html.spec.whatwg.org/multipage/scripting.html)
- [MDN: Script Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
- [MDN: content-visibility](https://developer.mozilla.org/en-US/docs/Web/CSS/content-visibility)
- [Chrome DevTools: Performance](https://developer.chrome.com/docs/devtools/performance/)

---
**Next chapter:** Core Web Vitals and Performance Measurement.
