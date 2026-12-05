# Chapter 06 — CSS Typography, Colors and Visual Styling

> **Level:** Intermediate  
> **Focus:** Readable type systems, color models, text layout, visual hierarchy, backgrounds, borders, shadows, and maintainable styling tokens.

## Learning objectives

By the end of this chapter, you should be able to:

- Explain font selection, font metrics, font loading, and fallback behavior.
- Use font size, weight, line height, spacing, and text alignment to build readable interfaces.
- Choose CSS color formats and understand alpha transparency.
- Apply backgrounds, gradients, borders, outlines, and shadows appropriately.
- Build a consistent visual hierarchy using design tokens and custom properties.
- Understand inheritance, currentColor, and logical text properties in styling.
- Diagnose common typography and visual rendering issues.
- Make visual decisions that remain maintainable and responsive.

---

## 1. Typography and color fundamentals

### 1.1 Why typography matters

Typography is the visual system used to present written content. It affects:

- Readability and scanning speed.
- Information hierarchy.
- Perceived brand personality.
- Layout dimensions and responsive behavior.
- Accessibility and usability.

A good typography system establishes predictable relationships between headings, body text, labels, and supporting text rather than styling each element independently.

### 1.2 Font family and fallback stacks

The `font-family` property specifies an ordered list of preferred fonts. The browser uses the first available font that can render the requested characters.

```css
body {
  font-family: Arial, Helvetica, sans-serif;
}

code,
pre {
  font-family: "SFMono-Regular", Consolas, "Liberation Mono", monospace;
}
```

Common generic families:

- `serif`: glyphs commonly have finishing strokes.
- `sans-serif`: generally lacks finishing strokes.
- `monospace`: characters generally occupy equal advance widths.
- `cursive`: handwriting-like designs.
- `fantasy`: decorative display designs.
- `system-ui`: uses the platform's default interface font.
- `ui-serif`, `ui-sans-serif`, `ui-monospace`: platform-oriented interface family categories.

Always provide a generic fallback. A named font may not be installed or available.

### 1.3 Font size and units

`font-size` controls the size of text. Common units:

| Unit | Meaning | Typical use |
|---|---|---|
| `px` | CSS pixel | Precise UI details; use thoughtfully for scalable text. |
| `em` | Relative to the computed font size of the relevant parent for `font-size`; relative to the element's own computed font size for many other properties | Component-relative sizing. |
| `rem` | Relative to the root element's font size | Consistent type scales and spacing. |
| `%` | Percentage relative to the inherited font size for `font-size` | Relative sizing. |
| `vw`, `vh` | Viewport-relative units | Fluid sizing, usually with bounds. |
| `ch` | Based on the advance measure of the "0" glyph in the font | Approximate line-length constraints. |

Example:

```css
html {
  font-size: 100%;
}

body {
  font-size: 1rem;
}

h1 {
  font-size: 2.5rem;
}
```

A root font-size of 100% generally respects the browser's default sizing preferences. Avoid globally forcing a small pixel root size.

### 1.4 Font weight and style

```css
.title {
  font-weight: 700;
}

.emphasis {
  font-style: italic;
}

.label {
  font-weight: 600;
}
```

Common font-weight values range from 100 to 900, though a particular font may support only a subset. Variable fonts can support a continuous range.

If a requested weight is unavailable, the browser may choose a nearby face or synthesize a style depending on the font and browser. Use font files that provide the weights you actually need.

### 1.5 Line height

`line-height` controls the height of a line box and strongly affects readability.

```css
body {
  line-height: 1.5;
}

h1,
h2,
h3 {
  line-height: 1.15;
}
```

A unitless line-height is usually a good default because it scales with the element's font size and is inherited as a multiplier.

For body text, a value around 1.4–1.7 is a useful starting point, not a universal rule. Headings often need tighter line-height. Evaluate the actual font, size, language, and line length.

### 1.6 Text alignment and decoration

```css
.article {
  text-align: start;
}

.article-title {
  text-align: center;
}

.link {
  text-decoration: underline;
  text-decoration-thickness: 0.08em;
  text-underline-offset: 0.15em;
}
```

Useful properties:

- `text-align`: inline content alignment within a line box.
- `text-decoration`: underlines, overlines, and line-through decorations.
- `text-transform`: uppercase, lowercase, or capitalization transformations.
- `text-indent`: indentation of the first formatted line.
- `text-overflow`: how clipped inline overflow is signaled, commonly with an ellipsis.
- `white-space`: controls whitespace collapsing and wrapping behavior.
- `overflow-wrap`: allows long words or strings to break to prevent overflow.
- `word-break`: controls word-breaking behavior.
- `hyphens`: controls automatic or manual hyphenation where supported.

Use `text-align: start` instead of hardcoding left alignment when writing direction may vary.

### 1.7 Text wrapping and truncation

Prevent long content from breaking a layout:

```css
.message {
  overflow-wrap: anywhere;
}
```

Single-line truncation:

```css
.title {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

The ellipsis pattern requires overflow to be clipped and wrapping to be prevented. It does not automatically make hidden text accessible in every interaction; provide a sensible way to access the full content when it matters.

Multi-line truncation can use line-clamping support:

```css
.summary {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
}
```

Test this behavior across target browsers and ensure essential content is not made inaccessible.

### 1.8 Color basics

The `color` property sets the foreground color of text and can be inherited.

CSS supports several color notations:

```css
.example {
  color: red;                    /* named color */
  background: #f5f5f5;           /* hex */
  border-color: rgb(30 60 90);   /* RGB */
  outline-color: hsl(210 50% 40%); /* HSL */
}
```

Common formats:

- Named colors: `tomato`, `rebeccapurple`, `transparent`.
- Hex: `#RGB`, `#RRGGBB`, and alpha variants `#RGBA`, `#RRGGBBAA`.
- RGB: `rgb()` and `rgba()` (modern syntax can express alpha in `rgb()`).
- HSL: `hsl()` and `hsla()`.
- HWB: `hwb()`.
- Lab-family color spaces: `lab()`, `lch()`, `oklab()`, `oklch()`.
- Device-oriented color functions such as `color()` where supported.

### 1.9 RGB and hexadecimal

RGB represents red, green, and blue channels. In common CSS notation, channel values can be expressed with numbers or percentages.

```css
.primary {
  color: rgb(20 90 180);
}

.translucent {
  background: rgb(20 90 180 / 50%);
}
```

Hexadecimal is a compact notation:

```css
.colors {
  color: #145ab4;
  background: #145ab480;
}
```

The final two hex digits in an eight-digit hex color represent alpha. Alpha controls transparency of the color itself.

### 1.10 HSL and perceptual color models

HSL represents hue, saturation, and lightness:

```css
:root {
  --brand: hsl(215 75% 45%);
  --brand-soft: hsl(215 75% 95%);
}
```

HSL can be convenient for generating related shades by adjusting lightness or saturation. However, equal numeric changes in HSL do not correspond to perceptually equal changes in brightness.

Modern perceptual spaces such as OKLCH can make it easier to create more consistent palettes:

```css
:root {
  --brand: oklch(0.55 0.16 255);
  --brand-hover: oklch(0.48 0.16 255);
}
```

Color gamut and browser support matter. A color may be outside the display's gamut and be mapped by the browser. Provide fallbacks when supporting older target browsers is necessary.

### 1.11 Backgrounds

```css
.hero {
  background-color: #14213d;
  background-image: linear-gradient(120deg, #14213d, #315b8a);
  background-position: center;
  background-size: cover;
  background-repeat: no-repeat;
}
```

Important background properties:

- `background-color`
- `background-image`
- `background-position`
- `background-size`
- `background-repeat`
- `background-attachment`
- `background-origin`
- `background-clip`

A background image does not provide alternative text. If an image conveys essential information, use semantic HTML image content with appropriate alternative text instead of relying on a CSS background.

### 1.12 Borders, outlines, and shadows

```css
.card {
  border: 1px solid #d7dce2;
  border-radius: 0.75rem;
  box-shadow: 0 8px 24px rgb(0 0 0 / 10%);
}

.card:focus-within {
  outline: 2px solid #2563eb;
  outline-offset: 3px;
}
```

- **Border** is part of the box model and can affect dimensions.
- **Outline** is painted outside the border and does not consume layout space.
- **Box shadow** adds visual depth and does not affect layout dimensions.
- **Border radius** rounds the corners of a box.

Use shadows and borders to communicate grouping and hierarchy, not as decoration on every element.

---

## 2. Building a consistent visual system

### 2.1 Establish a type scale

A type scale defines a limited set of sizes with deliberate relationships.

Example scale:

| Role | Size | Typical use |
|---|---:|---|
| Display | 3rem | Large marketing headline |
| H1 | 2.25rem | Page title |
| H2 | 1.75rem | Major section |
| H3 | 1.25rem | Subsection |
| Body | 1rem | Main reading text |
| Small | 0.875rem | Supporting information |
| Caption | 0.75rem | Secondary metadata, used sparingly |

These are starting values. Real systems should test the scale against content, font metrics, and viewport sizes.

Define tokens:

```css
:root {
  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.25rem;
  --font-size-xl: 1.75rem;
  --font-size-2xl: 2.25rem;

  --line-height-tight: 1.15;
  --line-height-normal: 1.5;
  --line-height-relaxed: 1.7;
}
```

### 2.2 Fluid typography

Fluid typography scales between a minimum and maximum size as the viewport changes.

```css
.page-title {
  font-size: clamp(2rem, 1.2rem + 3vw, 4rem);
}
```

The three arguments are:

1. Minimum permitted size.
2. Preferred fluid expression.
3. Maximum permitted size.

Use `clamp()` carefully. A purely viewport-based size can become too small or too large, and users may zoom or change default font sizes. Always test text resizing and narrow viewports.

### 2.3 Font loading and web fonts

A web font can be declared using `@font-face`:

```css
@font-face {
  font-family: "Product Sans";
  src: url("/fonts/product-sans-regular.woff2") format("woff2");
  font-style: normal;
  font-weight: 400;
  font-display: swap;
}

@font-face {
  font-family: "Product Sans";
  src: url("/fonts/product-sans-semibold.woff2") format("woff2");
  font-style: normal;
  font-weight: 600;
  font-display: swap;
}

body {
  font-family: "Product Sans", system-ui, sans-serif;
}
```

Key considerations:

- Prefer efficient modern font formats such as WOFF2 where appropriate.
- Declare the correct family, style, and weight for each face.
- Use `font-display` to control how text is displayed while a font loads.
- Provide fallbacks to avoid invisible or unexpectedly styled text.
- Subset fonts only when language and glyph coverage are understood.
- Self-host or use a trusted font provider according to product, privacy, and licensing requirements.

Common `font-display` values include:

| Value | High-level behavior |
|---|---|
| `auto` | Browser-defined strategy. |
| `block` | Brief period where text may be invisible while the font loads, followed by fallback behavior. |
| `swap` | Shows fallback text quickly and swaps when the web font loads. |
| `fallback` | Short block period and limited swap period. |
| `optional` | Gives the browser discretion to use the web font when it is available promptly. |

Font loading can cause layout shifts when fallback and web-font metrics differ. Metric-compatible fallbacks and deliberate font-loading strategies can reduce visible movement.

### 2.4 Variable fonts

A variable font stores one or more continuous design axes in a font file, such as weight or width.

```css
@font-face {
  font-family: "Variable Sans";
  src: url("/fonts/variable-sans.woff2") format("woff2");
  font-weight: 100 900;
}

.heading {
  font-family: "Variable Sans", sans-serif;
  font-weight: 650;
}
```

Common registered axes include:

- `wght`: weight.
- `wdth`: width.
- `slnt`: slant.
- `ital`: italic.
- `opsz`: optical size.

Custom axes can be controlled with `font-variation-settings`, but prefer high-level properties such as `font-weight` when they express the intended behavior.

### 2.5 Letter spacing and word spacing

```css
.eyebrow {
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.article {
  word-spacing: 0.05em;
}
```

- `letter-spacing` adjusts spacing between characters.
- `word-spacing` adjusts spacing between words.

Large positive letter spacing can reduce readability, especially for long body text. Negative spacing can cause letters to collide. Apply spacing to short labels and display text only when it improves the design.

### 2.6 Text direction and writing modes

CSS has logical properties and direction-aware values to support international layouts.

```css
.card {
  padding-inline: 1.25rem;
  margin-block: 1rem;
  text-align: start;
  border-inline-start: 3px solid currentColor;
}
```

Logical dimensions and edges:

- Inline axis: `inline-size`, `margin-inline`, `padding-inline`.
- Block axis: `block-size`, `margin-block`, `padding-block`.
- Logical edges: `inset-inline-start`, `border-block-end`.

Text direction is not merely a visual flip. Use appropriate document language and direction metadata, and test mixed-direction content. Detailed internationalization and accessibility requirements belong in their dedicated topics.

### 2.7 Text rendering and font smoothing

Text rasterization depends on the browser, operating system, device pixel ratio, and font. Properties such as `font-smooth` or platform-specific smoothing settings are not a reliable cross-browser typography system.

Prefer:

- Correct font files and weights.
- Appropriate font sizes and line heights.
- Adequate contrast.
- Tested fallback stacks.
- Real-device verification.

Do not globally force non-standard font smoothing in an attempt to make every platform render identically.

### 2.8 Color tokens and themes

A maintainable visual system maps raw values to semantic roles and then to components:

```mermaid
flowchart TD
  A[Primitive tokens: blue 600, gray 100] --> B[Semantic tokens: action, surface, text]
  B --> C[Component styles: button, card, alert]
  D[Theme override] --> B
```


Centralize colors with custom properties:

```css
:root {
  color-scheme: light;

  --color-text: #172033;
  --color-muted: #5b6472;
  --color-surface: #ffffff;
  --color-surface-raised: #f5f7fa;
  --color-border: #d8dee8;
  --color-primary: #2457c5;
  --color-on-primary: #ffffff;
  --color-danger: #b42318;
}

.card {
  color: var(--color-text);
  background: var(--color-surface);
  border: 1px solid var(--color-border);
}
```

Benefits:

- Consistent design decisions.
- Easier theme changes.
- Reduced repeated literals.
- Clearer semantic intent.
- Easier maintenance and component reuse.

Prefer semantic names such as `--color-text-muted` or `--color-surface` over names tied only to a hue such as `--blue-500` for component-facing tokens. Primitive palette tokens can still use scale names.

### 2.9 Dark theme with custom properties

```css
:root {
  color-scheme: light;
  --surface: #ffffff;
  --text: #172033;
  --border: #d8dee8;
}

[data-theme="dark"] {
  color-scheme: dark;
  --surface: #151a23;
  --text: #edf1f7;
  --border: #343d4b;
}

body {
  color: var(--text);
  background: var(--surface);
}
```

A theme should update the full semantic palette, not just invert the page background. Review text, borders, shadows, charts, form controls, focus indicators, and states.

The `color-scheme` property informs the browser which color schemes an element can support, affecting native controls and other browser-provided UI. It does not automatically create a complete application theme.

### 2.10 currentColor

`currentColor` resolves to the element's computed `color` value.

```css
.icon {
  color: #2457c5;
  fill: currentColor;
}

.callout {
  color: #7a3e00;
  border-inline-start: 4px solid currentColor;
}
```

This is useful for icons, borders, outlines, and other details that should follow text color.

---

## 3. Color science and visual effects

### 3.1 Alpha transparency vs opacity

These mechanisms behave differently.

```css
.overlay {
  background: rgb(0 0 0 / 50%);
}

.translucent-component {
  opacity: 0.5;
}
```

- Alpha on a background color makes that color translucent while child content can remain fully opaque.
- `opacity` applies to the rendered element and its descendants as a group.
- An element with opacity less than 1 creates a stacking context.

Use alpha colors for translucent surfaces. Use element opacity when the whole rendered group should fade.

### 3.2 Gradients

CSS gradients are images generated by the browser.

Linear gradient:

```css
.banner {
  background-image: linear-gradient(
    120deg,
    #13213c 0%,
    #2457c5 55%,
    #6aa6e8 100%
  );
}
```

Radial gradient:

```css
.glow {
  background-image: radial-gradient(
    circle at top right,
    rgb(80 150 255 / 35%),
    transparent 60%
  );
}
```

Conic gradient:

```css
.chart-ring {
  background-image: conic-gradient(
    #2457c5 0 70%,
    #d8dee8 70% 100%
  );
  border-radius: 50%;
}
```

Gradients can be layered with images and multiple backgrounds. Use them to support visual hierarchy, not to reduce text legibility.

### 3.3 Background layering

Multiple backgrounds are painted in layers. The first listed background image is closest to the user.

```css
.hero {
  background-image:
    linear-gradient(rgb(10 20 40 / 65%), rgb(10 20 40 / 20%)),
    url("/images/hero.jpg");
  background-position: center, center;
  background-size: cover, cover;
  background-repeat: no-repeat, no-repeat;
}
```

The background color is painted beneath background images. The `background` shorthand can reset several longhand properties, so avoid mixing it casually with longhand declarations in a way that unintentionally clears earlier settings.

### 3.4 Borders and border radius

Borders can be set per side or through shorthand:

```css
.panel {
  border: 1px solid #d8dee8;
  border-block-end-width: 2px;
  border-radius: 1rem;
}
```

`border-radius` can have different horizontal and vertical radii and supports elliptical corners.

```css
.pill {
  border-radius: 999px;
}
```

Rounded corners affect clipping and painting of backgrounds and borders. They do not change the basic rectangular layout dimensions.

### 3.5 Box shadows and text shadows

```css
.card {
  box-shadow:
    0 1px 2px rgb(15 23 42 / 8%),
    0 12px 32px rgb(15 23 42 / 10%);
}

.hero-title {
  text-shadow: 0 2px 12px rgb(0 0 0 / 35%);
}
```

A box shadow can be:

- Outer or inset.
- Offset on the x and y axes.
- Blurred.
- Spread.
- Colored.

Shadows do not change layout geometry, but they can be clipped by ancestor overflow and may affect paint cost. Use a small, consistent elevation scale.

### 3.6 Filters and backdrop filters

```css
.thumbnail {
  filter: grayscale(100%);
}

.glass-panel {
  background: rgb(255 255 255 / 70%);
  backdrop-filter: blur(12px);
}
```

- `filter` applies graphical effects to an element's rendered content.
- `backdrop-filter` applies effects to the area behind an element, where supported.

These effects can create stacking contexts and have rendering costs. Provide a usable opaque or less decorative fallback when necessary, and do not depend on blur alone to distinguish content.

### 3.7 Color contrast and accessible visual design

Text and essential visual information need sufficient contrast against their backgrounds. Contrast depends on the foreground and background colors, not on the color names or perceived brightness alone.

Practical guidance:

- Check text contrast for normal and large text.
- Do not communicate state using color alone.
- Include text, icons, patterns, or other redundant cues for status.
- Check contrast in all themes and interaction states.
- Ensure focus indicators remain visible.
- Test gradients and images at every point behind text, not just at one sampled location.

WCAG contrast calculations and conformance criteria are covered in the Web Accessibility topic. A color that looks readable on one display may not be readable for every user or device.

### 3.8 Color interpolation and modern color spaces

CSS color interpolation can occur in different color spaces depending on the function and syntax. Modern color functions allow explicit interpolation choices in gradients and color mixing.

```css
.gradient {
  background: linear-gradient(
    90deg in oklab,
    oklch(0.65 0.18 30),
    oklch(0.65 0.18 250)
  );
}
```

Perceptual spaces such as OKLab/OKLCH can produce smoother-looking transitions for some palettes than simple RGB interpolation. They do not guarantee brand suitability or contrast. Always inspect the result on actual target displays.

### 3.9 CSS custom properties and computed values

Custom properties participate in the cascade and inherit by default.

```css
:root {
  --space: 1rem;
  --surface: white;
}

.card {
  padding: var(--space);
  background: var(--surface);
}
```

They are resolved where used and can be overridden by descendants or themes. Invalid values after substitution can cause the consuming declaration to become invalid at computed-value time.

Fallbacks:

```css
.card {
  padding: var(--card-padding, 1rem);
  color: var(--card-text, #172033);
}
```

The fallback is used when the referenced custom property is missing or invalid for substitution. It is not a general fallback for every invalid final declaration.

### 3.10 Typed custom properties with @property

The `@property` at-rule can register a custom property with syntax, inheritance, and an initial value:

```css
@property --progress {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 0%;
}

.progress {
  --progress: 65%;
  background: conic-gradient(
    #2457c5 var(--progress),
    #e5eaf1 0
  );
}
```

Registration enables browser validation and can make certain custom properties animatable according to their declared syntax. Check browser support for the target environment.

---

## 4. Typography internals and production design systems

### 4.1 Font metrics and line box construction

A font contains metrics used by the browser to position glyphs and construct line boxes. Common concepts include:

- **Baseline:** the line on which most glyphs sit.
- **Ascender:** space used by glyphs extending above the baseline.
- **Descender:** space used by glyphs extending below the baseline.
- **Cap height:** approximate height of uppercase letters.
- **x-height:** approximate height of lowercase x.
- **Advance width:** horizontal amount allocated when moving to the next glyph.
- **Kerning:** adjustments to spacing between particular glyph pairs.

The CSS line box is not simply the visible height of the glyphs. It is calculated from inline formatting rules, font metrics, line-height, and participating inline boxes. This explains why text can appear vertically misaligned even when elements have the same nominal font size.

### 4.2 Font fallback and layout shifts

When a web font has not loaded, the browser can render a fallback font. If the fallback has different glyph widths or vertical metrics, text can reflow when the intended font replaces it.

Ways to reduce layout shifts:

- Choose a fallback with similar metrics.
- Use `font-display` deliberately.
- Preload only critical font files when the performance trade-off is justified.
- Use `size-adjust`, `ascent-override`, `descent-override`, or `line-gap-override` on a fallback face where appropriate and supported.
- Avoid loading many unnecessary weights and subsets.

Example:

```css
@font-face {
  font-family: "Product Fallback";
  src: local("Arial");
  size-adjust: 98%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}

body {
  font-family: "Product Sans", "Product Fallback", sans-serif;
}
```

Metric overrides should be measured against the actual font pair; arbitrary values can create clipping or worse layout.

### 4.3 Optical sizing and variable axes

Variable fonts can adjust letterforms across sizes or weights. Optical sizing can alter spacing and stroke details to improve appearance at different sizes.

```css
.heading {
  font-optical-sizing: auto;
  font-variation-settings: "wght" 680;
}
```

Prefer `font-optical-sizing`, `font-weight`, and other high-level properties when possible. Use `font-variation-settings` for axes that lack a corresponding high-level CSS property.

### 4.4 A design token architecture

A robust system often separates tokens into layers:

1. **Primitive tokens:** raw palette, spacing, and type values.
2. **Semantic tokens:** purpose-based meanings such as text, surface, border, and action.
3. **Component tokens:** component-specific values such as button padding or card radius.

Example:

```css
:root {
  /* Primitive tokens */
  --blue-600: #2457c5;
  --gray-900: #172033;
  --gray-100: #f1f4f8;
  --space-2: 0.5rem;
  --space-4: 1rem;
  --radius-md: 0.75rem;

  /* Semantic tokens */
  --color-action: var(--blue-600);
  --color-text: var(--gray-900);
  --color-surface-muted: var(--gray-100);

  /* Component tokens */
  --button-padding-inline: var(--space-4);
  --card-radius: var(--radius-md);
}
```

This separation makes it possible to change a brand palette or theme without rewriting every component.

### 4.5 Theme scoping and inheritance

Theme variables can be scoped to a subtree:

```css
.theme-dark {
  --color-text: #edf1f7;
  --color-surface: #151a23;
  --color-border: #343d4b;
}

.theme-dark .panel {
  color: var(--color-text);
  background: var(--color-surface);
  border-color: var(--color-border);
}
```

This is useful for embedded widgets, previews, and mixed-theme interfaces. Be deliberate about inherited properties such as `color`, `font-family`, and custom properties. A component should either intentionally inherit from its context or establish its own contract.

### 4.6 Rendering performance and visual effects

Typography and styling can affect rendering work:

- Large web fonts increase transfer and decoding cost.
- Many font weights and subsets increase requests or resource size.
- Large blurred shadows and filters can increase paint cost.
- Large fixed backgrounds and complex gradients can increase rendering work on some devices.
- Animating layout-affecting properties can cause repeated layout and paint.

Performance is browser- and device-dependent. Profile real pages using browser performance tools. Prefer simpler effects when they provide the same visual value.

### 4.7 Design-system review checklist

Before shipping a typography and visual system, verify:

- Font family fallbacks and required glyph coverage.
- Font loading behavior and layout stability.
- Type scale and line-height at narrow and wide sizes.
- Long words, URLs, translated text, and mixed-direction content.
- Color contrast across light/dark themes and states.
- Focus, hover, active, disabled, and error styling.
- Shadows, borders, and gradients against varied content.
- Semantic tokens and component-level overrides.
- Browser support for advanced color and font features.
- Licensing, privacy, and loading cost of external fonts.

---

## 5. Complete practical example — A reusable card theme

```html
<article class="profile-card">
  <p class="profile-card__eyebrow">TEAM MEMBER</p>
  <h2 class="profile-card__title">Frontend Engineer</h2>
  <p class="profile-card__description">
    Builds accessible, reliable interfaces with reusable components.
  </p>
  <a class="profile-card__link" href="/team">View profile</a>
</article>
```

```css
:root {
  --font-body: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --color-text: #172033;
  --color-muted: #5b6472;
  --color-surface: #ffffff;
  --color-border: #d8dee8;
  --color-action: #2457c5;
  --radius-card: 1rem;
  --shadow-card: 0 8px 28px rgb(15 23 42 / 9%);
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  font-family: var(--font-body);
  color: var(--color-text);
  line-height: 1.5;
}

.profile-card {
  width: min(100% - 2rem, 28rem);
  margin: 2rem auto;
  padding: clamp(1.25rem, 3vw, 2rem);
  color: var(--color-text);
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-card);
  box-shadow: var(--shadow-card);
}

.profile-card__eyebrow {
  margin: 0 0 0.5rem;
  color: var(--color-muted);
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.08em;
}

.profile-card__title {
  margin: 0;
  font-size: clamp(1.5rem, 1.2rem + 1vw, 2rem);
  line-height: 1.2;
}

.profile-card__description {
  color: var(--color-muted);
  line-height: 1.65;
}

.profile-card__link {
  color: var(--color-action);
  font-weight: 650;
  text-underline-offset: 0.18em;
}

.profile-card__link:focus-visible {
  outline: 3px solid currentColor;
  outline-offset: 3px;
}
```

The example uses semantic custom properties, fluid sizing, readable line-height, and a visible focus treatment. A real design system should also define hover, active, visited, and dark-theme behavior as required by the product.

---

## 6. Best practices

1. Define a small, consistent typography scale instead of styling every text element independently.
2. Prefer unitless line-height for scalable text.
3. Use robust font stacks and provide generic fallbacks.
4. Load only the font weights, styles, and character subsets the product needs.
5. Use `clamp()` for fluid type only with sensible minimum and maximum limits.
6. Use semantic color tokens and centralize theme values with custom properties.
7. Choose color formats based on the task; HSL is convenient, while OKLCH can help with perceptual palette work.
8. Check text and essential UI contrast in every theme and state.
9. Use alpha colors when only a surface should be translucent; use opacity when the whole group should fade.
10. Use gradients, filters, and shadows with restraint and test their performance.
11. Prefer logical text and spacing properties for internationalized layouts.
12. Avoid clipping essential text or focus indicators when truncating content.
13. Keep design tokens separate from component implementation details.
14. Test with real content, including long labels, localization, and user text scaling.

## 7. Common mistakes

| Mistake | Why it is a problem | Better approach |
|---|---|---|
| Using one font with no fallback | Text may render unpredictably if the font is unavailable | Provide a robust fallback stack. |
| Setting every font size in pixels | Can make a type system harder to scale consistently | Use a deliberate relative type scale. |
| Using fixed line-height units everywhere | Can produce awkward inheritance and scaling | Prefer unitless line-height for general text. |
| Using `em` without understanding context | Nested font-size calculations can compound | Use `rem` for global scale and `em` intentionally within components. |
| Loading every font weight | Increases resource cost | Load only needed faces or use a suitable variable font. |
| Using placeholder gray as body text | May have insufficient contrast | Check actual foreground/background contrast. |
| Using color alone for status | Meaning may be lost for some users | Add text, icons, or patterns. |
| Applying opacity to a container to fade its background | It also fades child text and controls | Use an alpha background color. |
| Using a background image for meaningful content | CSS backgrounds do not provide image alternative text | Use an HTML image with appropriate text alternative. |
| Applying `text-overflow: ellipsis` alone | Ellipsis requires clipping and no wrapping | Set the required overflow and white-space properties. |
| Using excessive letter spacing | Reduces word-shape recognition and readability | Apply modest spacing only where useful. |
| Using HSL lightness as a contrast guarantee | HSL is not perceptually uniform | Measure contrast and inspect perceptual results. |
| Defining colors separately in every component | Causes inconsistent themes and maintenance problems | Use semantic design tokens. |
| Using blur and shadows everywhere | Can add paint cost and visual noise | Establish a restrained elevation scale. |
| Removing outlines without replacement | Keyboard focus becomes difficult to locate | Provide a visible `:focus-visible` style. |

---

## 8. Interview questions and answers

### Foundational questions
**1. What is typography in web design?**  
Typography is the system of selecting and arranging type, including font family, size, weight, line height, spacing, and alignment, to make content readable and establish hierarchy.

**2. What is the difference between serif and sans-serif fonts?**  
Serif fonts have finishing strokes on many letterforms; sans-serif fonts generally do not. The choice is stylistic and should be evaluated for the intended content and context.

**3. What is the difference between `em` and `rem`?**  
For `font-size`, `em` is relative to the parent element's computed font size, while `rem` is relative to the root element's font size. For many other properties, `em` is relative to the element's own computed font size.

**4. Why is unitless line-height recommended?**  
It scales with the element's font size and is inherited as a multiplier, helping nested text maintain proportional line spacing.

**5. What is the difference between font-weight and font-style?**  
Font weight controls stroke emphasis, such as regular or bold. Font style controls styles such as normal, italic, or oblique.

**6. What color formats does CSS support?**  
CSS supports named colors, hexadecimal, RGB, HSL, HWB, Lab, LCH, OKLab, OKLCH, and other color functions depending on browser support.

**7. What does alpha mean in a CSS color?**  
Alpha represents the color's transparency. An alpha value of zero is fully transparent and one (or 100%) is fully opaque.

### Applied understanding questions
**8. What is a fallback font stack?**  
It is an ordered list of font families. The browser uses the first available family that can render the needed glyphs and falls back through the list.

**9. What is `font-display: swap`?**  
It allows fallback text to appear quickly and swaps to the web font when it loads, reducing the chance of invisible text during font loading.

**10. What is a variable font?**  
A variable font contains one or more adjustable design axes, such as weight or width, within a single font resource.

**11. What is the difference between `opacity` and alpha on a background color?**  
Background alpha makes the background translucent while child content can remain opaque. Element opacity applies to the entire rendered element group and its descendants.

**12. What does `currentColor` do?**  
It resolves to the element's computed `color`, allowing borders, icons, and other properties to follow the text color.

**13. What is the purpose of `clamp()` in typography?**  
It constrains a preferred fluid value between a minimum and maximum, allowing text to scale with available space without becoming arbitrarily small or large.

**14. What is the difference between letter-spacing and word-spacing?**  
Letter spacing adjusts character spacing; word spacing adjusts the spacing between words.

**15. How do you truncate a single line of text with an ellipsis?**  
Use a constrained box with `overflow: hidden`, `white-space: nowrap`, and `text-overflow: ellipsis`.

### Deeper implementation and engineering scenario questions
**16. What causes layout shift when a web font loads?**  
The fallback and final fonts can have different glyph widths and vertical metrics, causing text to reflow and change element dimensions.

**17. How can font metric overrides reduce layout shift?**  
Fallback font descriptors such as `size-adjust`, `ascent-override`, `descent-override`, and `line-gap-override` can make fallback metrics closer to the intended font.

**18. Why is HSL not perceptually uniform?**  
Equal numeric changes in HSL do not produce equal perceived changes in brightness or color difference. It is useful for convenient hue manipulation but not a guarantee of perceptual consistency.

**19. What is OKLCH and why might a design system use it?**  
OKLCH is a cylindrical representation of the OKLab perceptual color space using lightness, chroma, and hue. It can make palette adjustments more perceptually consistent, though contrast and gamut still need checking.

**20. What is the difference between a primitive token and a semantic token?**  
A primitive token describes a raw value such as a palette color. A semantic token describes purpose, such as text, surface, border, or action, and maps to primitives.

**21. What does `color-scheme` do?**  
It informs the browser which color schemes an element supports, affecting browser-provided UI such as form controls. It does not automatically theme an application's own components.

**22. Why can a custom property cause a declaration to become invalid at computed-value time?**  
Custom property substitution happens when the consuming declaration is computed. If the substituted value does not satisfy the consuming property's grammar and no valid fallback applies, that declaration becomes invalid at computed-value time.

**23. What is the difference between `filter` and `backdrop-filter`?**  
`filter` affects an element's rendered content. `backdrop-filter` affects the pixels behind an element within its backdrop area.

**24. How would you design a dark theme in CSS?**  
Use semantic custom properties for text, surfaces, borders, actions, and states, then override those tokens in a theme scope. Test native controls, focus indicators, contrast, shadows, and all interaction states.

**25. Why should meaningful images not be implemented only as CSS backgrounds?**  
Background images do not provide semantic alternative text. Meaningful content should use an appropriate HTML image element and text alternative.

**26. What are font ascenders, descenders, and baselines?**  
The baseline is the line on which most glyphs sit. Ascenders extend above the main body of lowercase letters, and descenders extend below the baseline.

**27. What is optical sizing in variable fonts?**  
It adjusts glyph design for different sizes, potentially changing details such as spacing and stroke proportions to improve appearance.

**28. How would you reduce font-related performance cost?**  
Load only required families, weights, styles, and subsets; use efficient font formats; choose loading behavior deliberately; and measure layout stability and network cost.

**29. Why use logical properties for typography and spacing?**  
They adapt to writing modes and text direction, reducing assumptions that inline always means left-to-right or block always means top-to-bottom.

**30. How do you validate a visual design system before release?**  
Test type hierarchy and scaling, font loading, content edge cases, color contrast, themes, focus and interaction states, localization, browser support, and performance on real devices.

---

## 9. Practical exercises

1. **Typography scale:** Define tokens for display, heading, body, small, and caption text. Apply them to a sample article.
2. **Line-height experiment:** Compare unitless, pixel, and em-based line heights across nested elements with different font sizes.
3. **Font fallback:** Create a font stack and simulate a missing primary font. Verify that text remains readable.
4. **Web font loading:** Define a local `@font-face` with `font-display: swap`. Observe the fallback-to-web-font transition.
5. **Fluid heading:** Use `clamp()` to create a responsive page title with a minimum and maximum size.
6. **Text overflow:** Test long URLs, unbroken strings, single-line ellipsis, and multi-line clamping.
7. **Color palette:** Create a primary color palette in HSL and OKLCH. Compare perceived changes and check contrast.
8. **Theme tokens:** Build light and dark themes using semantic custom properties. Test controls, borders, links, and focus states.
9. **Background layers:** Combine a photo and gradient overlay. Ensure text remains legible over the entire image.
10. **Visual elevation:** Create a card, popover, and modal with a restrained shadow scale. Check clipping and stacking behavior.
11. **Logical styling:** Refactor a component from left/right properties to logical properties and test a right-to-left direction.
12. **Design-system audit:** Review a page and document duplicated values, inconsistent type sizes, weak contrast, missing focus styles, and unnecessary font resources.

---

## 10. Key takeaways

- Typography combines font selection, size, weight, line-height, spacing, and alignment.
- Use font fallbacks and deliberate font loading to keep text available and reduce layout shifts.
- Use a small, consistent type scale and fluid sizing with appropriate bounds.
- CSS supports multiple color spaces; HSL is convenient, while OKLCH can help with perceptual palette adjustments.
- Alpha transparency affects a color; opacity affects the entire rendered element group.
- Gradients, borders, shadows, filters, and backgrounds should support hierarchy rather than overwhelm content.
- Semantic custom properties make themes and design systems maintainable.
- Logical properties support writing modes and text direction.
- Check contrast, focus, font loading, and real content before shipping.

**Next chapter:** Chapter 07 — CSS Layout: Flexbox and Grid.
