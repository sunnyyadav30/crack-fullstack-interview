# Chapter 08 — Responsive Web Design and Modern CSS

> **Level:** Advanced  
> **Focus:** Responsive principles, viewport behavior, fluid layouts, media and container queries, modern CSS functions, logical properties, and robust cross-device interfaces.

## Learning objectives

By the end of this chapter, you should be able to:

- Explain responsive web design and the difference between responsive and adaptive approaches.
- Design mobile-first layouts using fluid sizing and content-driven breakpoints.
- Configure the viewport and understand CSS pixels, device pixels, and zoom.
- Use media queries for viewport size, orientation, resolution, and user preferences.
- Use container queries to make components adapt to their available space.
- Apply modern CSS functions such as `clamp()`, `min()`, `max()`, and `minmax()`.
- Use logical properties and modern layout features to support different writing modes.
- Build robust interfaces for touch, keyboard, different densities, and reduced-motion preferences.
- Understand progressive enhancement, feature queries, and fallback strategies.
- Test responsive behavior systematically.

---

## 1. Responsive design foundations

### 1.1 What is responsive web design?

Responsive web design (RWD) is an approach to building interfaces that adapt to different viewport sizes, device capabilities, and user preferences.

A responsive page may change:

- Number of columns.
- Navigation presentation.
- Spacing and typography.
- Image dimensions and cropping.
- Visibility or arrangement of secondary content.
- Interaction targets and control layout.

The goal is not to reproduce a particular phone or desktop screenshot. The goal is to keep content usable as the available space and environment change.

### 1.2 Responsive vs adaptive design

| Responsive approach | Adaptive approach |
|---|---|
| Uses fluid rules that continuously adjust across available space | Often selects among predefined layouts or experiences |
| Commonly uses flexible tracks, percentages, and constraints | Commonly uses explicit breakpoints or device/context-specific variants |
| Handles intermediate sizes naturally when well designed | Can provide precise layouts for known ranges |
| Often one document and component system | May use distinct layouts or experiences |

Real products frequently combine both approaches. A responsive layout can use breakpoints, and an adaptive experience can still use fluid sizing within each range.

### 1.3 The viewport meta element

Responsive layout adapts through a feedback loop: available space and device capabilities inform CSS rules, while the browser computes layout and renders the result.

```mermaid
flowchart TD
  A[Viewport and device capabilities] --> B[Media and container conditions]
  B --> C[CSS layout and responsive assets]
  C --> D[Browser layout and rendering]
  D --> E[Usable page at current context]
  E -->|Viewport or context changes| B
```


Mobile browsers may use a layout viewport that differs from the device's physical screen width. Set the viewport metadata so the page uses the device's CSS viewport width:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Without this declaration, some mobile browsers historically used a wider virtual layout viewport and scaled the page down, making desktop-width layouts appear tiny.

Avoid disabling user zoom with `user-scalable=no` or restrictive maximum-scale settings. Users need to be able to zoom content.

### 1.4 CSS pixels and device pixels

A CSS pixel is a reference unit used by CSS layout. It is not necessarily one physical display pixel.

The device pixel ratio (DPR) describes the relationship between physical device pixels and CSS pixels for a given display configuration.

For example, a device with a DPR of 2 may use approximately two physical pixels per CSS pixel in each dimension. The browser handles mapping CSS layout and rasterization to the output device.

Do not assume that every mobile device has a fixed DPR or that DPR alone identifies a device category.

### 1.5 Fluid layouts

Fixed-width layout:

```css
.container {
  width: 960px;
}
```

This can overflow on a narrow viewport.

A more flexible pattern:

```css
.container {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}
```

This gives the container fluid width with a maximum readable width and horizontal breathing room.

Other useful sizing patterns:

```css
.sidebar {
  width: 30%;
  min-width: 14rem;
}

.hero {
  min-height: 60vh;
}
```

Use percentages when the relationship to a containing block is meaningful. Combine fluid dimensions with sensible minimums and maximums.

### 1.6 Mobile-first CSS

Mobile-first design starts with a usable narrow layout and progressively enhances it when more space is available.

```css
.product-layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 1rem;
}

@media (min-width: 48rem) {
  .product-layout {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1.5rem;
  }
}

@media (min-width: 72rem) {
  .product-layout {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
```

Advantages:

- Core content and layout work at narrow sizes first.
- Enhancements are added as space becomes available.
- Base CSS is often simpler.
- Encourages prioritizing content.

Mobile-first is a strategy, not a rule that every site must use.

### 1.7 Breakpoints should follow content

A breakpoint is a point where layout rules change. It should be selected when the current design no longer works, not because a particular device model is popular.

A practical process:

1. Start with the content and simplest layout.
2. Resize the viewport gradually.
3. Identify where lines become too long, columns become cramped, or controls collide.
4. Add a breakpoint at the point the design needs a different arrangement.
5. Test just below and above the breakpoint.

Avoid accumulating many device-specific breakpoints without a clear layout need.

### 1.8 Images that adapt

A responsive image should not exceed its containing block:

```css
img,
video {
  max-width: 100%;
  height: auto;
}
```

For art direction or different image sources, HTML offers `picture` and `source`:

```html
<picture>
  <source
    media="(min-width: 60rem)"
    srcset="/images/hero-wide.webp"
  >
  <img
    src="/images/hero-compact.webp"
    alt="People collaborating around a table"
  >
</picture>
```

Use `srcset` and `sizes` when the browser should choose among image resolutions based on the rendered slot and device conditions:

```html
<img
  src="/images/team-800.jpg"
  srcset="
    /images/team-400.jpg 400w,
    /images/team-800.jpg 800w,
    /images/team-1200.jpg 1200w
  "
  sizes="(min-width: 60rem) 50vw, 100vw"
  alt="Team collaborating in an office"
>
```

The browser uses the source candidates, slot-size hint, and device characteristics to choose a resource. The `sizes` attribute should describe the expected rendered slot, not merely repeat the image's intrinsic width.

### 1.9 Responsive typography

Typography should remain readable at different viewport sizes.

```css
.page-title {
  font-size: clamp(2rem, 1.2rem + 3vw, 4rem);
  line-height: 1.1;
}

.article {
  max-width: 70ch;
  margin-inline: auto;
}
```

- `clamp(min, preferred, max)` bounds a fluid value.
- `ch` can provide a useful approximate line-length constraint.
- Unitless line-height scales with text size.

Always test with browser zoom, increased default text size, and real content.

---

## 2. Media queries and responsive behavior

### 2.1 Media query syntax

Media queries apply styles when a media feature matches.

```css
@media (min-width: 48rem) {
  .navigation {
    display: flex;
  }
}
```

A query can include multiple conditions:

```css
@media (min-width: 48rem) and (orientation: landscape) {
  .sidebar {
    display: block;
  }
}
```

The `not`, `and`, and comma-separated query list syntax allow more complex conditions. A comma acts like logical OR between media queries.

### 2.2 Common media features

| Feature | What it describes |
|---|---|
| `width`, `min-width`, `max-width` | Viewport width |
| `height`, `min-height`, `max-height` | Viewport height |
| `orientation` | Viewport orientation |
| `resolution` | Output resolution |
| `prefers-color-scheme` | User's light/dark preference |
| `prefers-reduced-motion` | User's motion preference |
| `prefers-contrast` | User's contrast preference, where supported |
| `hover` | Whether the primary input mechanism can hover |
| `pointer` | Accuracy characteristics of the primary pointing device |
| `any-hover`, `any-pointer` | Capabilities of any available pointing device |

Do not use media queries to infer a device brand or exact device model. Query capabilities and available space instead.

### 2.3 Orientation

```css
@media (orientation: portrait) {
  .media-layout {
    grid-template-columns: 1fr;
  }
}

@media (orientation: landscape) {
  .media-layout {
    grid-template-columns: 1fr 1fr;
  }
}
```

Orientation describes the viewport shape, not necessarily how the physical device is held. A desktop browser window can also be portrait-shaped.

### 2.4 Pointer and hover capabilities

A touch-first device may not have a precise hover pointer. Some devices combine touch, mouse, trackpad, or pen input.

```css
@media (hover: hover) and (pointer: fine) {
  .card:hover {
    transform: translateY(-2px);
  }
}

@media (pointer: coarse) {
  .icon-button {
    min-width: 2.75rem;
    min-height: 2.75rem;
  }
}
```

Do not make essential actions available only on hover. Touch users may not have a hover state, and keyboard users need visible focus behavior.

### 2.5 User preference media queries

Respect user settings when styling motion and color:

```css
@media (prefers-color-scheme: dark) {
  :root {
    color-scheme: dark;
    --surface: #151a23;
    --text: #edf1f7;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

The reduced-motion example is a broad fallback. A mature application should selectively remove non-essential motion while preserving meaningful state changes and usability.

### 2.6 Resolution and high-density displays

```css
.logo {
  background-image: url("/images/logo-1x.png");
}

@media (min-resolution: 2dppx) {
  .logo {
    background-image: url("/images/logo-2x.png");
  }
}
```

For images in content, prefer `srcset` resolution candidates or width-descriptor candidates rather than relying only on CSS media queries.

### 2.7 Breakpoint ranges and range syntax

Modern media queries support range comparisons:

```css
@media (width >= 48rem) {
  .layout {
    grid-template-columns: 16rem minmax(0, 1fr);
  }
}

@media (width < 48rem) {
  .layout {
    grid-template-columns: 1fr;
  }
}
```

Traditional `min-width` and `max-width` syntax remains widely used. Choose a consistent style and check the browser support required by your project.

### 2.8 Responsive spacing

Use fluid spacing where it improves the layout:

```css
.page {
  padding-inline: clamp(1rem, 4vw, 3rem);
}

.section {
  padding-block: clamp(2rem, 6vw, 5rem);
}
```

Avoid tying every spacing value directly to viewport width. A consistent spacing scale with a few fluid values is usually easier to maintain.

### 2.9 Viewport units

Common viewport units:

- `vw`, `vh`: 1% of the large/initial viewport dimensions in traditional usage.
- `svh`, `svw`: small viewport dimensions.
- `lvh`, `lvw`: large viewport dimensions.
- `dvh`, `dvw`: dynamic viewport dimensions, which can change as browser UI expands or retracts.
- `vi`, `vb`: viewport-relative inline and block dimensions.

For full-height mobile layouts:

```css
.app {
  min-height: 100vh;
  min-height: 100dvh;
}
```

The first declaration is a fallback; browsers that understand `dvh` use the later declaration. Dynamic viewport units can change during scrolling as browser chrome changes, so consider whether that movement is appropriate for the component.

### 2.10 Safe area insets

Devices with display cutouts or rounded screen edges can expose safe-area environment variables.

```css
.app-footer {
  padding-block-end: max(1rem, env(safe-area-inset-bottom));
  padding-inline-start: max(1rem, env(safe-area-inset-left));
  padding-inline-end: max(1rem, env(safe-area-inset-right));
}
```

These values help keep controls away from unsafe screen regions. They are most relevant for edge-to-edge layouts and installed web apps. Test on actual devices and ensure the viewport configuration supports the intended behavior.

### 2.11 Responsive navigation patterns

A navigation bar may change layout when links no longer fit:

```css
.site-header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 1rem;
}

.site-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

@media (max-width: 42rem) {
  .site-header {
    align-items: flex-start;
    flex-direction: column;
  }
}
```

If a product uses a collapsed menu, the interactive behavior must be implemented with semantic controls and appropriate state management. CSS alone should not make essential navigation inaccessible.

---

## 3. Container queries and modern CSS

### 3.1 Why container queries?

A media query responds to the viewport or environment. But reusable components may appear in different-sized regions of the same viewport.

For example, a product card might be wide in the main content area and narrow in a sidebar. Its layout should respond to its own available space.

Container queries let a component adapt to a query container rather than the whole viewport.

### 3.2 Size container queries

```css
.product-card-shell {
  container-type: inline-size;
}

.product-card {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@container (min-width: 32rem) {
  .product-card {
    grid-template-columns: 10rem minmax(0, 1fr);
    align-items: center;
  }
}
```

The ancestor establishes a query container. Descendants can then respond to its available inline size.

Important points:

- `container-type: inline-size` establishes an inline-size query container and introduces relevant containment behavior.
- The query styles descendants, not the container itself.
- A component should not accidentally query a container that is itself sized by the queried descendants in a circular way.
- Container names can make nested component queries more predictable.

### 3.3 Named container queries

```css
.sidebar {
  container: sidebar / inline-size;
}

@container sidebar (width < 24rem) {
  .sidebar-widget {
    grid-template-columns: 1fr;
  }
}
```

Naming a container allows a query to target a specific ancestor container when several query containers are nested.

### 3.4 Container query units

Container query length units include:

- `cqw`: 1% of query container width.
- `cqh`: 1% of query container height.
- `cqi`: 1% of query container inline size.
- `cqb`: 1% of query container block size.
- `cqmin`, `cqmax`: smaller/larger of the relevant container query dimensions.

```css
.card-title {
  font-size: clamp(1.1rem, 4cqi, 2rem);
}
```

If no eligible query container exists for the requested axis, container query units fall back to the corresponding small viewport unit. Prefer clear container structure so the sizing source is predictable.

### 3.5 min(), max(), and clamp()

These functions allow values to respond to constraints:

```css
.container {
  width: min(100% - 2rem, 72rem);
}

.sidebar {
  width: max(14rem, 22%);
}

.heading {
  font-size: clamp(2rem, 4vw, 4rem);
}
```

- `min()` returns the smallest supplied value.
- `max()` returns the largest supplied value.
- `clamp(min, preferred, max)` constrains the preferred value between the bounds.

They can combine different units and are useful for fluid layouts without many breakpoints.

### 3.6 calc() and arithmetic

`calc()` allows arithmetic between compatible CSS values:

```css
.content {
  width: calc(100% - 2 * 1rem);
}

.sidebar-layout {
  grid-template-columns: 18rem calc(100% - 19rem);
}
```

Prefer `minmax()` and flexible tracks for grid relationships where they express the intent more clearly than manually subtracting widths.

### 3.7 aspect-ratio

`aspect-ratio` expresses a preferred width-to-height ratio:

```css
.video-frame {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}

.avatar {
  width: 4rem;
  aspect-ratio: 1;
  border-radius: 50%;
}
```

The preferred ratio participates in sizing when one dimension is automatic. It does not force both dimensions if other constraints determine the used size.

### 3.8 object-fit and object-position

These properties control how replaced content such as images and videos fits within its box.

```css
.thumbnail {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  object-position: center;
}
```

- `contain`: preserve the entire object, potentially leaving empty space.
- `cover`: fill the box, potentially cropping content.
- `fill`: stretch to fill and may distort aspect ratio.
- `none`: use the object's intrinsic size.
- `scale-down`: choose between `none` and `contain` based on which results in a smaller object.

Use `object-position` to control which region remains visible when cropping.

### 3.9 Logical properties

Logical properties map to writing-mode axes instead of physical directions.

```css
.card {
  padding-inline: 1.25rem;
  padding-block: 1rem;
  margin-inline: auto;
  border-inline-start: 3px solid currentColor;
  inline-size: min(100%, 42rem);
}
```

Examples:

| Physical property | Logical counterpart |
|---|---|
| `width` | `inline-size` |
| `height` | `block-size` |
| `margin-left/right` | `margin-inline-start/end` |
| `padding-top/bottom` | `padding-block-start/end` |
| `left/right` | `inset-inline-start/end` |
| `border-top/bottom` | `border-block-start/end` |

Logical properties make components more resilient to right-to-left languages and vertical writing modes.

### 3.10 Modern viewport and dynamic sizing

Use viewport units for viewport-relative sizing, but do not assume browser UI is static on mobile.

```css
.hero {
  min-height: 100svh;
}

.fullscreen-experience {
  min-height: 100dvh;
}
```

- Small viewport units are based on the viewport with dynamic browser interfaces expanded.
- Large viewport units are based on the viewport with those interfaces retracted.
- Dynamic viewport units can change as browser interfaces change.

Choose based on whether the component should fit the currently visible area, the largest possible area, or a stable small viewport.

### 3.11 Feature queries with @supports

Feature queries enable progressive enhancement:

```css
.card {
  display: block;
}

@supports (display: grid) {
  .card-list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
    gap: 1rem;
  }
}
```

A feature query checks whether the browser supports a CSS declaration. It does not guarantee that the feature behaves exactly as desired in every browser version, so test important features.

### 3.12 CSS nesting

Modern CSS supports native nesting in current browsers:

```css
.card {
  padding: 1rem;
  border: 1px solid #d8dee8;

  & .card__title {
    margin-block: 0;
  }

  &:hover {
    border-color: #2457c5;
  }
}
```

Nesting can group component rules, but excessive nesting increases specificity and makes styles harder to override. Keep selectors shallow.

### 3.13 Cascade layers

Cascade layers help organize CSS precedence:

```css
@layer reset, base, components, utilities;

@layer base {
  body {
    margin: 0;
    line-height: 1.5;
  }
}

@layer components {
  .card {
    border-radius: 0.75rem;
  }
}

@layer utilities {
  .u-hidden {
    display: none;
  }
}
```

For normal declarations, later layers have precedence over earlier layers within the same origin and importance. Important declarations reverse layer precedence. Unlayered normal declarations take precedence over layered normal declarations in the same origin. Cascade layers are useful for architecture, not a replacement for understanding specificity and origin.

---

## 4. Robust responsive architecture

### 4.1 Content-first responsive workflow

A reliable process:

1. Define the content hierarchy and semantic structure.
2. Establish a narrow-screen baseline that preserves essential tasks.
3. Use normal flow, flexible sizing, and intrinsic layout first.
4. Add breakpoints only when the content requires a structural change.
5. Use container queries for reusable components that live in different contexts.
6. Add responsive images and appropriate resource candidates.
7. Respect user preferences such as reduced motion and color scheme.
8. Test zoom, keyboard, touch, long content, and localization.
9. Profile performance and validate across real browsers and devices.

### 4.2 Progressive enhancement

Progressive enhancement starts with a functional baseline and adds capabilities where supported.

```css
.results {
  display: block;
}

@supports (display: grid) {
  .results {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
    gap: 1rem;
  }
}
```

For many modern projects, the baseline can target an agreed browser support matrix rather than very old browsers. The key is to make support decisions explicit and ensure essential content remains available.

### 4.3 Responsive component architecture

A component should respond to its context where possible, not assume it always occupies the full viewport.

Good practices:

- Use container queries for component-level layout changes.
- Use semantic custom properties for spacing, type, and color.
- Avoid hard-coded assumptions about the page's column width.
- Keep intrinsic content constraints and overflow behavior explicit.
- Ensure a component works in both narrow and wide parent containers.
- Document any minimum supported size or content assumption.

### 4.4 Accessibility and input capability

Responsive design includes more than screen dimensions:

- Touch targets should be comfortably usable.
- Hover must not be the only way to reveal information or actions.
- Focus styles must remain visible.
- Text should remain usable when zoomed or resized.
- Reduced-motion preferences should be respected.
- Orientation changes should not block essential functionality.
- Content should reflow without unnecessary two-dimensional scrolling at common zoom levels, subject to content that genuinely requires it.

Detailed conformance criteria and assistive-technology testing belong in the Web Accessibility topic, but responsive CSS must not undermine them.

### 4.5 Responsive images and art direction strategy

Use:

- `srcset` with width descriptors for different source resolutions.
- `sizes` to describe the expected layout slot.
- `picture` and media-specific `source` elements for art direction or format selection.
- CSS `object-fit` when the same image is cropped into a fixed aspect ratio.
- Intrinsic `width` and `height` attributes to reserve space and reduce layout shifts.

Example:

```html
<img
  src="/images/story-800.webp"
  srcset="
    /images/story-480.webp 480w,
    /images/story-800.webp 800w,
    /images/story-1200.webp 1200w
  "
  sizes="(min-width: 70rem) 50rem, (min-width: 40rem) 70vw, 100vw"
  width="1200"
  height="800"
  alt="A cyclist riding along a coastal road"
  loading="lazy"
>
```

Do not lazy-load the page's likely largest contentful image by default. Prioritize critical above-the-fold images appropriately, and use lazy loading for offscreen content.

### 4.6 Avoiding layout shift

Layout shift can occur when content changes size after initial rendering.

Helpful techniques:

- Reserve image dimensions using `width` and `height` or `aspect-ratio`.
- Avoid inserting content above existing content without reserving space.
- Use stable font loading and compatible fallback metrics.
- Avoid late-loading banners that push the page unexpectedly.
- Test with throttled network and CPU settings.

### 4.7 Testing responsive interfaces

Test more than a few named device presets.

| Test | What to look for |
|---|---|
| Very narrow viewport | Overflow, cramped controls, long words |
| Intermediate widths | Awkward transitions and breakpoint gaps |
| Wide desktop | Excessive line length and stretched components |
| Browser zoom | Clipping and inaccessible controls |
| Increased text size | Fixed heights and overlap |
| Keyboard navigation | Focus visibility and logical order |
| Touch input | Hover-only behavior and small targets |
| Reduced motion | Unnecessary animation |
| Dark/light preference | Theme completeness and contrast |
| Long localized text | Truncation and broken layouts |
| Landscape and short viewport | Vertical overflow and hidden controls |
| High-density display | Image and icon sharpness |

Use browser DevTools device emulation for initial checks, then test real devices and browsers for critical user journeys.

### 4.8 Responsive design trade-offs

| Technique | Advantages | Trade-offs |
|---|---|---|
| Fluid sizing | Smooth adaptation and fewer breakpoints | Can produce awkward intermediate sizes without bounds |
| Media queries | Explicit control over structural changes | Too many can become difficult to maintain |
| Container queries | Components adapt to their local context | Requires clear container boundaries and support planning |
| Fixed dimensions | Predictable for bounded assets and controls | Can overflow or waste space in variable contexts |
| Intrinsic sizing | Adapts to actual content | Long or unbounded content can create unexpected minimums |
| Responsive image sources | Can reduce bandwidth and support art direction | Requires correct candidates and slot-size hints |

---

## 5. Complete practical example — Responsive product page

### HTML

```html
<meta name="viewport" content="width=device-width, initial-scale=1">

<main class="page">
  <header class="page-header">
    <a class="brand" href="/">Northstar</a>
    <nav class="navigation" aria-label="Primary navigation">
      <a href="/products">Products</a>
      <a href="/stories">Stories</a>
      <a href="/support">Support</a>
    </nav>
  </header>

  <section class="product-layout">
    <picture class="product-media">
      <source
        media="(min-width: 60rem)"
        srcset="/images/headphones-wide.webp"
      >
      <img
        src="/images/headphones-compact.webp"
        alt="Black wireless headphones on a neutral background"
        width="1000"
        height="800"
      >
    </picture>

    <div class="product-details">
      <p class="eyebrow">WIRELESS AUDIO</p>
      <h1>Studio Headphones</h1>
      <p>
        Comfortable wireless headphones designed for focused listening
        at home, in the office, or while travelling.
      </p>
      <p class="price">$199</p>
      <button type="button">Add to cart</button>
    </div>
  </section>
</main>
```

### CSS

```css
:root {
  color-scheme: light;
  --page-width: 76rem;
  --space-page: clamp(1rem, 4vw, 3rem);
  --surface: #ffffff;
  --text: #172033;
  --muted: #5b6472;
  --border: #d8dee8;
  --action: #2457c5;
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  color: var(--text);
  background: var(--surface);
  font-family: system-ui, sans-serif;
  line-height: 1.5;
}

.page {
  width: min(100% - 2rem, var(--page-width));
  margin-inline: auto;
}

.page-header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 1rem;
  padding-block: 1.25rem;
}

.brand {
  color: inherit;
  font-weight: 750;
  text-decoration: none;
}

.navigation {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin-inline-start: auto;
}

.navigation a {
  color: var(--muted);
}

.product-layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: clamp(1.5rem, 4vw, 3rem);
  align-items: center;
  padding-block: 2rem 4rem;
}

.product-media {
  display: block;
  overflow: hidden;
  border-radius: 1rem;
  background: #f1f4f8;
}

.product-media img {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 5 / 4;
  object-fit: cover;
}

.product-details {
  min-width: 0;
  max-width: 34rem;
}

.eyebrow {
  color: var(--muted);
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.08em;
}

h1 {
  margin-block: 0.5rem 1rem;
  font-size: clamp(2rem, 1.2rem + 3vw, 3.5rem);
  line-height: 1.1;
}

.price {
  font-size: 1.5rem;
  font-weight: 700;
}

button {
  min-height: 2.75rem;
  padding-inline: 1.25rem;
  color: white;
  background: var(--action);
  border: 0;
  border-radius: 0.5rem;
  font: inherit;
  font-weight: 650;
  cursor: pointer;
}

button:focus-visible,
a:focus-visible {
  outline: 3px solid currentColor;
  outline-offset: 3px;
}

@media (min-width: 60rem) {
  .product-layout {
    grid-template-columns: minmax(0, 1.15fr) minmax(20rem, 0.85fr);
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
  }
}
```

The example starts with a single-column product layout, adds a two-column layout when the content has enough room, uses fluid type and spacing, and includes a reduced-motion preference rule. The image sources are illustrative paths and should be replaced with real assets.

---

## 6. Best practices

1. Start with a content-first layout and let the design determine breakpoints.
2. Include the viewport meta element and do not disable user zoom.
3. Prefer fluid constraints such as `min()`, `max()`, and `clamp()` over many arbitrary fixed values.
4. Use mobile-first CSS when it makes the base experience simpler.
5. Use media queries for viewport and user-environment conditions.
6. Use container queries when a reusable component must adapt to its parent region.
7. Use responsive image sources and accurate `sizes` values.
8. Reserve image space with intrinsic dimensions or aspect ratios.
9. Respect reduced-motion and color-scheme preferences.
10. Do not make essential interactions hover-only.
11. Prefer logical properties for writing-mode and direction resilience.
12. Use `minmax(0, 1fr)` and appropriate minimum sizes to prevent intrinsic overflow.
13. Keep breakpoints few, meaningful, and based on content.
14. Test intermediate widths, zoom, text scaling, and long content—not only device presets.
15. Use feature queries when progressive enhancement is required.

## 7. Common mistakes

| Mistake | Why it is a problem | Better approach |
|---|---|---|
| Forgetting the viewport meta element | Mobile browsers may use an unexpected layout viewport | Set width to device width and initial scale. |
| Designing only for named devices | Real viewport sizes and browser environments vary | Let content determine breakpoints. |
| Using fixed-width page containers | Narrow screens can overflow | Use fluid width with a maximum. |
| Adding too many breakpoints | CSS becomes difficult to reason about | Add breakpoints only when the layout fails. |
| Using viewport width for every font size | Text can become too small or too large | Use `clamp()` with limits. |
| Assuming orientation identifies a phone | Desktop windows can also be portrait or landscape | Query the actual capability or space needed. |
| Making hover the only interaction | Touch and keyboard users may not access the action | Provide persistent or focus-accessible controls. |
| Using `100vh` blindly on mobile | Browser UI can change the visible viewport | Consider `svh`, `lvh`, or `dvh`. |
| Ignoring safe areas | Edge controls can sit under cutouts or system UI | Use safe-area environment variables where appropriate. |
| Using container queries on the container itself | Queries style descendants, not the query container itself | Establish a wrapper and style its descendants. |
| Incorrect `sizes` on responsive images | Browser may download an unnecessarily large or small candidate | Describe the actual rendered slot. |
| Lazy-loading the main hero image | Can delay the likely largest contentful image | Prioritize critical above-the-fold imagery. |
| Using physical left/right properties everywhere | Layout may break in right-to-left or vertical writing modes | Use logical properties where appropriate. |
| Treating `@supports` as full behavior testing | Syntax support does not guarantee every desired behavior | Test actual target browsers and scenarios. |
| Disabling motion without considering state feedback | Important transitions may become confusing | Remove non-essential motion while preserving clear feedback. |
| Testing only at exact breakpoints | Bugs often occur between common device widths | Test a continuous range and just above/below breakpoints. |

---

## 8. Interview questions and answers

### Foundational questions
**1. What is responsive web design?**  
It is an approach to building interfaces that adapt to different viewport sizes, device capabilities, and user preferences while keeping content and tasks usable.

**2. What is the difference between responsive and adaptive design?**  
Responsive design commonly uses fluid rules that adjust across available space. Adaptive design often selects among predefined layouts or experiences. Real systems can combine both.

**3. Why is the viewport meta tag important?**  
It tells mobile browsers to use the device-width CSS viewport rather than an older virtual desktop-width layout viewport, helping responsive CSS work as expected.

**4. What is a CSS pixel?**  
A CSS pixel is a reference unit used for CSS layout. It does not necessarily correspond to one physical display pixel.

**5. What is mobile-first design?**  
It starts with a usable narrow-screen baseline and adds layout enhancements as more space becomes available.

**6. What is a breakpoint?**  
A breakpoint is a condition, commonly a viewport-width threshold, at which a layout or style changes.

**7. Why should breakpoints be content-driven?**  
Because content and layout constraints determine when a design stops working. Device-specific breakpoints can miss intermediate viewport sizes.

### Applied understanding questions
**8. What is the difference between min-width and max-width media queries?**  
A min-width query applies at or above a threshold; a max-width query applies at or below a threshold.

**9. What does prefers-reduced-motion do?**  
It exposes a user's operating-system or browser preference for reduced motion so the page can reduce or remove non-essential animations and transitions.

**10. What is the difference between hover and pointer media features?**  
`hover` describes whether the primary input mechanism can hover. `pointer` describes the accuracy of the primary pointing device, such as fine or coarse.

**11. What is the difference between srcset and sizes?**  
`srcset` lists image resource candidates. `sizes` tells the browser the expected rendered slot size so it can select an appropriate candidate.

**12. What is art direction in responsive images?**  
It uses different image sources or crops for different conditions, often through `picture` and media-specific `source` elements.

**13. What is the difference between 100vh and 100dvh?**  
`vh` traditionally corresponds to the large viewport unit in modern viewport-unit definitions, while `dvh` tracks the dynamic viewport and can change as browser UI expands or retracts.

**14. What are safe-area inset environment variables?**  
Values such as `env(safe-area-inset-bottom)` provide information about unsafe display regions so content can be padded away from cutouts and screen edges.

**15. What is the purpose of object-fit?**  
It controls how replaced content such as an image or video is resized to fit its content box, including whether it is cropped or letterboxed.

### Deeper implementation and engineering scenario questions
**16. What problem do container queries solve?**  
They let components respond to the size of their containing region rather than the viewport, making reusable components adapt to different layout contexts.

**17. What is the difference between a media query and a container query?**  
A media query evaluates the viewport or user environment. A container query evaluates a qualifying ancestor query container.

**18. Why does a container query need a query container?**  
The browser needs an ancestor that establishes the relevant containment and sizing context. Descendants can then query that container's dimensions or features.

**19. What are container query units?**  
Units such as `cqi`, `cqw`, `cqb`, and `cqh` are relative to the relevant query container dimensions. If no eligible container exists for the axis, they fall back to small viewport units.

**20. What is the difference between min(), max(), and clamp()?**  
`min()` selects the smallest argument, `max()` selects the largest, and `clamp()` constrains a preferred value between a minimum and maximum.

**21. Why use logical CSS properties?**  
They map to writing-mode axes rather than physical left/right/top/bottom directions, improving support for right-to-left and vertical writing modes.

**22. What is the difference between svh, lvh, and dvh?**  
They represent small, large, and dynamic viewport heights. Dynamic units can change as browser interfaces expand or retract; small and large units represent stable extremes.

**23. What is progressive enhancement?**  
It is an approach that provides a functional baseline and adds enhanced features when the browser supports them.

**24. What does @supports check?**  
It checks whether a browser supports a CSS declaration or feature syntax. It does not prove that every aspect of the feature behaves correctly for the product.

**25. What are CSS cascade layers?**  
They let authors organize declarations into named precedence layers. For normal declarations, later layers outrank earlier layers, while important declarations reverse layer order.

**26. How would you make a component responsive inside a sidebar and main content area?**  
Establish a named or unnamed inline-size query container around the component and use `@container` rules to switch its internal layout when the container has sufficient space.

**27. How do you avoid layout shift from responsive images?**  
Provide intrinsic width and height or an aspect ratio, use appropriate source candidates, and reserve the image's layout space before it loads.

**28. Why should the hero image usually not be lazy-loaded?**  
It may be immediately visible and contribute to the largest contentful paint. Delaying it can hurt perceived loading performance; prioritize critical imagery appropriately.

**29. How do you test responsive design beyond device emulation?**  
Test real devices and browsers, intermediate widths, zoom, text scaling, touch and keyboard interaction, reduced motion, orientation, long localized content, and network conditions.

**30. What is the difference between responsive layout and responsive interaction?**  
Responsive layout adapts geometry and presentation. Responsive interaction adapts controls and behavior to input capabilities and user preferences, such as touch, hover, keyboard, and reduced motion.

---

## 9. Practical exercises

1. **Viewport setup:** Create a page with and without the viewport meta element. Compare mobile rendering.
2. **Fluid container:** Build a centered content container with a maximum width and responsive inline padding.
3. **Mobile-first cards:** Create a one-column card layout that becomes two and then three columns as content space increases.
4. **Breakpoint audit:** Resize a page continuously and document the exact points where its layout becomes cramped.
5. **Responsive images:** Use `srcset`, `sizes`, and `picture` to provide resolution candidates and an art-directed crop.
6. **Fluid typography:** Use `clamp()` for headings and body spacing. Test zoom and increased default text size.
7. **Input capability:** Create hover enhancements that are not required for functionality, and add keyboard focus styles.
8. **Reduced motion:** Add a reduced-motion rule and verify that essential state changes remain understandable.
9. **Viewport units:** Compare `vh`, `svh`, `lvh`, and `dvh` on a mobile browser with dynamic browser chrome.
10. **Safe areas:** Build an edge-to-edge footer that respects safe-area insets on a compatible device or simulator.
11. **Container query card:** Place the same card in a wide main column and narrow sidebar. Make the card adapt using `@container`.
12. **Container units:** Use `cqi` to scale a component heading within reasonable bounds.
13. **Logical properties:** Refactor a component to logical sizing, padding, margin, and borders. Test right-to-left direction.
14. **Feature query:** Add a modern layout enhancement inside `@supports` with a usable baseline.
15. **Responsive audit:** Test a page at narrow, intermediate, and wide widths; with zoom; keyboard; touch; reduced motion; and long content.

---

## 10. Key takeaways

- Responsive design adapts content and interaction to available space and user capabilities.
- The viewport meta element is essential for predictable mobile layout.
- Use CSS pixels as layout units, not as a count of physical display pixels.
- Start with flexible constraints and add breakpoints when content needs structural changes.
- Media queries respond to viewport and environment features; container queries respond to component context.
- Use `min()`, `max()`, and `clamp()` for fluid values with clear constraints.
- Use `svh`, `lvh`, and `dvh` deliberately for mobile viewport behavior.
- Responsive images need appropriate candidates, accurate `sizes`, and reserved layout space.
- Logical properties help components adapt to different writing modes.
- Respect user preferences and test real interaction capabilities.
- Progressive enhancement and real-device testing make responsive interfaces more robust.

**Next chapter:** Chapter 09 — Browser Rendering and CSS Internals.
