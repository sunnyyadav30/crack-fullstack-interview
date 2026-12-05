# Chapter 10 — CSS Architecture, Design Systems and Performance

> **Level:** Expert  
> **Focus:** Organizing CSS at scale, component styling strategies, naming conventions, design tokens, theming, maintainability, performance, and team workflows.

## Learning objectives

By the end of this chapter, you should be able to:

- Explain why CSS architecture matters as an application and team grow.
- Choose and apply a naming convention such as BEM.
- Organize styles by layers, components, utilities, and application scope.
- Understand CSS Modules, utility-first CSS, CSS-in-JS, and scoped component styles.
- Design token systems for color, typography, spacing, and other design decisions.
- Build themes using custom properties and semantic tokens.
- Manage specificity, cascade layers, global styles, and component boundaries.
- Reduce unused CSS and avoid performance anti-patterns.
- Establish practical standards for consistency, documentation, testing, and migration.
- Evaluate architecture trade-offs instead of treating one methodology as universally best.

---

## 1. Why CSS architecture matters

### 1.1 What is CSS architecture?

CSS architecture is the set of conventions and structures used to organize styles so they remain understandable and predictable as an application grows.

A small page may need only a stylesheet with a few rules. A large application can have:

- Hundreds of components.
- Multiple teams contributing styles.
- Several themes and brand variants.
- Shared UI packages.
- Legacy styles that must coexist with new code.
- Responsive, accessibility, and state variations.

Without a clear architecture, common problems emerge:

- Selectors unintentionally affect unrelated components.
- Specificity increases until styles are difficult to override.
- Duplicate values drift apart.
- Global styles create regressions.
- Components become tightly coupled to page structure.
- Developers add increasingly specific overrides instead of fixing the source.

Architecture is not about adding the most folders or abstractions. It is about making styling decisions easy to locate, reason about, reuse, and change.

### 1.2 Goals of a good CSS architecture

A maintainable architecture should aim for:

1. **Predictability:** a developer can tell which rule controls an element.
2. **Low coupling:** changing one component has limited unintended impact.
3. **Reuse:** common patterns can be shared without copying arbitrary declarations.
4. **Consistency:** design decisions use shared tokens and conventions.
5. **Scalability:** new features do not require an ever-growing specificity battle.
6. **Debuggability:** styles can be traced to their source.
7. **Performance:** unnecessary CSS and expensive rendering work are avoided.
8. **Accessibility:** state, focus, contrast, and motion behavior are consistently supported.

### 1.3 Global styles vs component styles

Global styles are appropriate for application-wide defaults:

- Box sizing.
- Document typography defaults.
- Base body colors.
- Default focus behavior.
- Shared reset or normalization rules.
- Design tokens.

Component styles should generally own the presentation of a particular component.

Example global baseline:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

:root {
  font-family: system-ui, sans-serif;
  color: #172033;
  background: #fff;
}

body {
  margin: 0;
  line-height: 1.5;
}
```

Example component style:

```css
.product-card {
  padding: 1rem;
  border: 1px solid #d8dee8;
  border-radius: 0.75rem;
}
```

Avoid using global element selectors to implement component-specific behavior. A rule such as `.page article h2` ties a heading's appearance to its ancestors and can break when the component is reused elsewhere.

### 1.4 Naming classes by responsibility

Class names should communicate purpose rather than incidental appearance.

Less maintainable:

```css
.red-text {}
.big-box {}
.left-side {}
```

More meaningful:

```css
.error-message {}
.product-summary {}
.primary-navigation {}
```

A semantic class describes the role of the element. It is easier to change the visual treatment without renaming the class.

### 1.5 BEM naming convention

BEM stands for Block, Element, Modifier.

- **Block:** a standalone component.
- **Element:** a part of that component.
- **Modifier:** a variation or state of the block or element.

```html
<article class="card card--featured">
  <h2 class="card__title">Wireless Headphones</h2>
  <p class="card__description">Studio-quality sound.</p>
  <button class="card__action">View product</button>
</article>
```

```css
.card {
  padding: 1rem;
  border: 1px solid var(--border);
  border-radius: 0.75rem;
}

.card__title {
  margin-block: 0;
}

.card--featured {
  border-color: var(--accent);
}
```

BEM is a naming convention, not a browser feature. It can make ownership explicit, but it can also produce verbose names if applied mechanically.

### 1.6 Avoid deeply nested selectors

Fragile:

```css
.application .catalog .product-list .product-card h2 {
  font-size: 1.5rem;
}
```

More resilient:

```css
.product-card__title {
  font-size: 1.5rem;
}
```

Deep selectors couple a component to its current location and often increase specificity. Prefer selectors that target the component's own contract.

### 1.7 A simple folder structure

One possible structure:

```text
styles/
├── base/
│   ├── reset.css
│   ├── document.css
│   └── typography.css
├── tokens/
│   ├── colors.css
│   ├── spacing.css
│   └── typography.css
├── components/
│   ├── button.css
│   ├── card.css
│   └── dialog.css
├── utilities/
│   └── helpers.css
└── app.css
```

There is no universally correct folder structure. Choose one that matches how the application is built and how the team finds and owns code.

---

## 2. CSS organization methodologies

### 2.1 ITCSS: organize by specificity and reach

ITCSS (Inverted Triangle CSS) is a way to order styles from broad, low-specificity rules to narrow, high-specificity rules.

A common conceptual sequence:

1. Settings — variables and configuration.
2. Tools — mixins and functions in preprocessing environments.
3. Generic — resets and broad defaults.
4. Elements — bare HTML element styling.
5. Objects — layout patterns and structural abstractions.
6. Components — specific UI components.
7. Utilities — explicit override helpers.

The exact categories vary by implementation. The core principle is to keep broad rules early and narrowly scoped rules later.

### 2.2 SMACSS: categorize styles by role

SMACSS (Scalable and Modular Architecture for CSS) groups styles into categories such as:

- Base rules.
- Layout rules.
- Module rules.
- State rules.
- Theme rules.

It provides a vocabulary for separating default element styling, page structure, reusable modules, state variations, and themes.

### 2.3 BEM vs ITCSS vs SMACSS

These approaches solve related but different problems:

| Approach | Main concern | Useful when |
|---|---|---|
| BEM | Naming and component ownership | Teams need explicit, predictable class names |
| ITCSS | Ordering and specificity management | Large stylesheets need a consistent cascade structure |
| SMACSS | Categorizing rules by responsibility | A project needs clear separation of base, layout, module, state, and theme styles |

They can be combined. For example, a project may use ITCSS ordering, BEM names for components, and SMACSS-like categories.

### 2.4 CSS cascade layers as architecture

Cascade layers provide native control over precedence without relying only on selector specificity.

```css
@layer reset, base, tokens, components, utilities, overrides;

@layer reset {
  *,
  *::before,
  *::after {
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
    border-radius: 0.5rem;
  }
}

@layer utilities {
  .u-visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip-path: inset(50%);
    white-space: nowrap;
  }
}
```

For normal declarations within the same origin and importance, later layers outrank earlier layers. Important declarations reverse layer order. Unlayered normal declarations outrank layered normal declarations in the same origin.

Declare the intended layer order early. Otherwise, the first appearance of a layer can determine its position.

### 2.5 Component boundaries and ownership

A component should own the styles necessary for its appearance and states. Its public styling contract may include:

- Supported variants.
- Supported sizes.
- Disabled, loading, selected, and error states.
- Slots or sub-elements.
- Customization hooks.
- Responsive behavior.

Avoid allowing every consumer to reach into component internals with selectors such as:

```css
.checkout-page .dialog .dialog-content > div:first-child {
  margin-top: 2rem;
}
```

Prefer an explicit component option, a documented class hook, or a composition API.

### 2.6 CSS Modules

CSS Modules scope class names locally at build time in supported toolchains.

Example source:

```css
/* Button.module.css */
.button {
  padding: 0.75rem 1rem;
}

.primary {
  background: royalblue;
  color: white;
}
```

Example usage in a component:

```jsx
import styles from "./Button.module.css";

function Button({ primary, children }) {
  const className = primary
    ? `${styles.button} ${styles.primary}`
    : styles.button;

  return <button className={className}>{children}</button>;
}
```

The build tool transforms local class names into generated identifiers, reducing accidental collisions.

Trade-offs:

- Good local scoping and straightforward CSS authoring.
- Requires build-tool support.
- Generated class names can make manual inspection less direct, although DevTools source mapping helps.
- Global styles and shared tokens still need an intentional strategy.

### 2.7 Utility-first CSS

Utility-first approaches compose small classes that represent individual styling decisions.

```html
<div class="flex items-center gap-4 rounded-xl p-4 shadow-sm">
  <h2 class="text-lg font-semibold">Account settings</h2>
</div>
```

Advantages:

- Fast composition.
- Consistent values when utilities map to a token scale.
- Fewer bespoke selector names.
- Styles are visible near markup.

Trade-offs:

- Markup can become class-heavy.
- Repeated combinations may need component extraction.
- Dynamic class construction must work with the framework's build-time class detection.
- Design consistency depends on a disciplined configuration and token system.

Utility-first CSS is an architectural choice, not inherently better or worse than semantic component styles.

### 2.8 CSS-in-JS

CSS-in-JS refers to approaches that define or generate styles through JavaScript.

Common models include:

- Runtime style generation.
- Build-time extraction.
- Tagged template styles.
- Object-based style definitions.
- Component-scoped styling systems.

Potential advantages:

- Styles can be colocated with component logic.
- Dynamic values can be derived from component state.
- Theme objects can be shared through application context.
- Some systems provide automatic scoping.

Potential trade-offs:

- Runtime systems may add JavaScript work and style insertion overhead.
- Server rendering and hydration require careful integration.
- Generated CSS can be harder to inspect.
- Build-time extraction and runtime libraries have different constraints.
- Framework or library coupling can make migration more expensive.

Modern frameworks and libraries differ substantially. Evaluate the actual implementation rather than treating all CSS-in-JS tools as one technology.

### 2.9 Choosing a styling strategy

| Strategy | Strengths | Costs and constraints |
|---|---|---|
| Global CSS with conventions | Simple, native, low tooling overhead | Requires discipline to prevent collisions |
| BEM-style component CSS | Clear naming and ownership | Verbose names; does not enforce isolation |
| CSS Modules | Local class scoping | Build tooling and global-style strategy needed |
| Utility-first CSS | Fast composition and token-driven consistency | Dense markup and extraction/configuration concerns |
| CSS-in-JS | Dynamic styling and component colocation | Runtime/build complexity and library coupling vary |
| Native scoped patterns / component shadow DOM | Strong encapsulation boundaries in suitable designs | Cross-boundary styling and theming require explicit APIs |

There is no universal winner. Consider team familiarity, application framework, SSR needs, design-system reuse, runtime constraints, and migration costs.

---

## 3. Design tokens and theming

### 3.1 What are design tokens?

Design tokens are named values that represent reusable design decisions.

Examples:

- Color roles.
- Spacing steps.
- Typography scales.
- Border radii.
- Shadows.
- Breakpoint conventions.
- Motion durations.
- Layer or z-index conventions.

Instead of repeating arbitrary values:

```css
.card {
  padding: 17px;
  border-radius: 11px;
}

.dialog {
  padding: 17px;
  border-radius: 11px;
}
```

Use shared tokens:

```css
:root {
  --space-4: 1rem;
  --radius-medium: 0.75rem;
}

.card,
.dialog {
  padding: var(--space-4);
  border-radius: var(--radius-medium);
}
```

Tokens make design changes more systematic and communicate intent.

### 3.2 Primitive and semantic tokens

A useful distinction:

- **Primitive tokens:** raw palette or scale values, such as `blue-600` or `space-4`.
- **Semantic tokens:** purpose-based values, such as `text-primary`, `surface-raised`, or `action-primary`.
- **Component tokens:** values specific to a component, such as `button-primary-background`.

Example:

```css
:root {
  /* Primitive tokens */
  --blue-600: #2457c5;
  --gray-900: #172033;
  --gray-100: #f1f4f8;
  --space-4: 1rem;
  --radius-2: 0.75rem;

  /* Semantic tokens */
  --color-text-primary: var(--gray-900);
  --color-surface: #ffffff;
  --color-action-primary: var(--blue-600);

  /* Component tokens */
  --button-primary-bg: var(--color-action-primary);
}
```

Semantic tokens allow themes to change the underlying palette without changing every component.

### 3.3 Naming tokens by purpose

Prefer:

```css
--color-text-muted
--color-surface-raised
--color-border-subtle
--color-action-primary
--space-content
--radius-control
```

Over names that encode only a temporary appearance:

```css
--light-gray
--dark-blue
--large-gap
```

Primitive names are useful at the foundation layer. Components should usually consume semantic or component tokens.

### 3.4 Theme with CSS custom properties

```css
:root {
  color-scheme: light;
  --surface: #ffffff;
  --surface-raised: #f5f7fb;
  --text: #172033;
  --text-muted: #586273;
  --border: #d8dee8;
  --accent: #2457c5;
}

[data-theme="dark"] {
  color-scheme: dark;
  --surface: #111722;
  --surface-raised: #1b2635;
  --text: #edf2f8;
  --text-muted: #aab6c7;
  --border: #344154;
  --accent: #8ab4ff;
}

body {
  color: var(--text);
  background: var(--surface);
}

.card {
  background: var(--surface-raised);
  border: 1px solid var(--border);
}
```

The component uses semantic variables and does not need separate light and dark selectors.

### 3.5 System preference and user-selected theme

A system preference can establish a default:

```css
:root {
  color-scheme: light;
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    color-scheme: dark;
    --surface: #111722;
    --text: #edf2f8;
  }
}
```

A user-selected theme can be represented by an explicit attribute such as `data-theme="light"` or `data-theme="dark"`. Define precedence clearly: explicit user choice should generally override the system default.

The application layer is responsible for persisting and applying the selected preference. CSS can respond to the attribute but does not itself persist user settings.

### 3.6 Token scales

A spacing scale provides consistent rhythm:

```css
:root {
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-12: 3rem;
}
```

A typography scale:

```css
:root {
  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.25rem;
  --font-size-xl: 1.5rem;
  --font-size-display: clamp(2rem, 1.3rem + 3vw, 3.5rem);
}
```

Scales should be useful rather than exhaustive. Avoid creating a token for every isolated pixel value unless the system has a clear reason.

### 3.7 Component tokens and variants

```css
.button {
  --button-bg: var(--color-action-primary);
  --button-fg: white;
  --button-radius: var(--radius-control);

  color: var(--button-fg);
  background: var(--button-bg);
  border-radius: var(--button-radius);
  padding: 0.7rem 1rem;
}

.button--secondary {
  --button-bg: transparent;
  --button-fg: var(--color-text-primary);
}
```

Local custom properties can make variants explicit while keeping the component's declarations centralized.

### 3.8 Token governance

A design-token system needs rules for change:

- Who owns token definitions?
- Which tokens are public API?
- How are deprecated tokens announced?
- How are names and values documented?
- How are themes validated?
- How are tokens distributed across applications?
- How are design and code sources kept aligned?

Treat shared tokens as an API. Renaming or removing them can affect many consuming applications.

### 3.9 Design tokens and design tools

Tokens can be shared between design and engineering through structured formats and build pipelines.

A typical flow:

```mermaid
flowchart TD
  A[Design decisions] --> B[Token source]
  B --> C[Validation and transformation]
  C --> D[CSS custom properties]
  C --> E[Platform-specific outputs]
  D --> F[Components and applications]
  E --> G[Other platforms]
```

The source of truth may be a repository, design tool, or token management platform. Whatever the source, establish validation, versioning, naming, and review processes.

---

## 4. Scaling, performance, and governance

### 4.1 CSS performance: what actually matters?

Modern browsers optimize CSS heavily. Avoid assuming that a particular selector or declaration is automatically slow.

More meaningful areas to investigate include:

- Large amounts of unused CSS transferred and parsed.
- Excessive style recalculation caused by frequent DOM changes.
- Layout thrashing.
- Expensive paint effects over large areas.
- Large images and font resources.
- Too many runtime style insertions.
- Long JavaScript tasks that delay rendering.
- Repeated component mounts that generate unnecessary work.

Measure the actual bottleneck with browser performance tools before changing architecture.

### 4.2 Reduce unused CSS

Ways to control CSS growth:

- Remove obsolete styles during feature deletion.
- Use build tooling to identify unused selectors.
- Split styles by route or feature when it improves delivery.
- Keep component styles close to component ownership.
- Avoid shipping every theme or feature stylesheet to every route when unnecessary.
- Review third-party CSS and icon libraries.
- Track CSS transfer size and coverage over time.

Coverage tools identify CSS not used during a particular recording. They do not prove that a rule is never used on another route, state, viewport, or user journey. Do not delete styles solely from one coverage session.

### 4.3 Critical CSS

Critical CSS is the subset of styles required to render the initial visible content.

Possible strategies:

- Keep a small base stylesheet discoverable early.
- Extract route-specific critical styles where the delivery stack supports it.
- Avoid inlining an enormous stylesheet.
- Ensure critical CSS and the deferred stylesheet do not cause inconsistent rendering.
- Measure the impact on LCP and overall resource delivery.

Inlining can reduce an additional request but increases HTML size and can prevent efficient stylesheet caching. The correct strategy depends on page and caching behavior.

### 4.4 Avoid expensive paint effects without evidence

Potentially costly visual effects include:

- Large blurred shadows.
- Large-area filters and backdrop filters.
- Complex clipping and masks.
- Huge fixed backgrounds.
- Animations that repaint large regions every frame.

These are not categorically bad. A small shadow on a card may be insignificant. Profile the actual page and device.

### 4.5 Runtime style generation

For styling systems that generate CSS at runtime, consider:

- How many unique style combinations are produced?
- Are dynamic values creating a new rule for every instance?
- Does style insertion happen during frequent renders?
- How does server rendering and hydration work?
- Can static styles be extracted at build time?
- Are generated rules cached or deduplicated?

Prefer CSS custom properties for frequently changing values when appropriate, rather than creating many unique stylesheet rules.

Example:

```css
.progress {
  width: var(--progress, 0%);
}
```

```js
progressElement.style.setProperty("--progress", "65%");
```

This keeps the structural rule static while updating one custom property.

### 4.6 Shadow DOM and style encapsulation

Web Components can use Shadow DOM to encapsulate internal markup and styles.

```js
class StatusBadge extends HTMLElement {
  constructor() {
    super();

    const root = this.attachShadow({ mode: "open" });

    root.innerHTML = `
      <style>
        :host {
          display: inline-flex;
          padding: 0.25rem 0.5rem;
          border-radius: 999px;
          background: var(--badge-bg, #e8eefb);
          color: var(--badge-color, #172033);
        }
      </style>
      <slot></slot>
    `;
  }
}

customElements.define("status-badge", StatusBadge);
```

Important concepts:

- Shadow DOM creates a separate tree boundary for much of CSS selector matching.
- `:host` styles the custom element from inside its shadow tree.
- `slot` allows consumer-provided content.
- CSS custom properties can provide theming hooks across the boundary.
- Parts can expose selected internals through `::part()`.

Encapsulation improves isolation but requires a deliberate styling API. Avoid exposing every internal node as a public customization point.

### 4.7 CSS APIs and component contracts

A shared component should define stable ways to customize it:

- Variant and size attributes or props.
- Semantic custom properties.
- Documented slots.
- Exposed shadow parts, where relevant.
- State classes or attributes.
- Supported responsive behavior.

Avoid requiring consumers to depend on internal DOM structure. Internal refactors should not break every consuming application.

### 4.8 Monorepos and shared design systems

A design system may be consumed by several applications in a monorepo or across repositories.

A robust distribution model considers:

- Token package and versioning.
- Component package and peer dependencies.
- CSS entry points and side-effect behavior.
- Theme delivery.
- Tree-shaking and code splitting.
- SSR compatibility.
- Documentation and examples.
- Migration guides and deprecation policy.

A CSS package should make it clear which entry point imports global foundations and which styles are component-scoped.

### 4.9 Versioning and deprecation

Treat tokens and component styling hooks as public contracts.

A migration process can include:

1. Mark the old token or class as deprecated.
2. Document its replacement.
3. Provide a codemod or migration example when feasible.
4. Track usage in consuming applications.
5. Remove it in a planned breaking release.
6. Communicate the change and update examples.

Avoid silently changing the meaning of a semantic token if consumers depend on it.

### 4.10 CSS testing strategy

CSS requires several complementary test types:

- **Unit/component tests:** verify class/state/attribute output and interaction states.
- **Visual regression tests:** compare screenshots across representative viewports and themes.
- **Accessibility checks:** verify focus visibility, contrast, reflow, and reduced-motion behavior.
- **Cross-browser tests:** validate the supported browser matrix.
- **Performance tests:** detect major regressions in CSS delivery and rendering.
- **Design-system tests:** ensure tokens and variants remain consistent.

Screenshot tests are sensitive to fonts, antialiasing, browser versions, and animation timing. Stabilize test conditions and use meaningful thresholds.

### 4.11 Governance and team conventions

A practical CSS contribution standard should answer:

- Where should a new style live?
- Which naming convention is used?
- Are global selectors permitted?
- How are tokens added or deprecated?
- How are responsive rules organized?
- How are component states represented?
- What is the policy for `!important`?
- Which browser support matrix applies?
- How are visual changes reviewed?
- Who owns shared foundations?

Keep the standard short enough that developers actually follow it. Automate formatting, linting, and simple policy checks where possible.

---

## 5. Example — A small token-driven component system

### 5.1 Layer and token setup

```css
@layer reset, tokens, base, components, utilities;

@layer reset {
  *,
  *::before,
  *::after {
    box-sizing: border-box;
  }
}

@layer tokens {
  :root {
    --color-text: #172033;
    --color-surface: #ffffff;
    --color-surface-muted: #f1f4f8;
    --color-border: #d8dee8;
    --color-primary: #2457c5;
    --color-on-primary: #ffffff;

    --space-1: 0.25rem;
    --space-2: 0.5rem;
    --space-3: 0.75rem;
    --space-4: 1rem;
    --space-6: 1.5rem;

    --radius-card: 0.875rem;
    --radius-control: 0.5rem;

    --content-width: 72rem;
  }

  [data-theme="dark"] {
    color-scheme: dark;
    --color-text: #edf2f8;
    --color-surface: #111722;
    --color-surface-muted: #1b2635;
    --color-border: #344154;
    --color-primary: #8ab4ff;
    --color-on-primary: #101827;
  }
}

@layer base {
  body {
    margin: 0;
    color: var(--color-text);
    background: var(--color-surface);
    font-family: system-ui, sans-serif;
    line-height: 1.5;
  }

  button,
  input {
    font: inherit;
  }
}

@layer components {
  .page-shell {
    width: min(100% - 2rem, var(--content-width));
    margin-inline: auto;
  }

  .card {
    padding: var(--space-4);
    background: var(--color-surface-muted);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-card);
  }

  .button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 2.75rem;
    padding-inline: var(--space-4);
    color: var(--button-fg, var(--color-on-primary));
    background: var(--button-bg, var(--color-primary));
    border: 0;
    border-radius: var(--radius-control);
    cursor: pointer;
  }

  .button--secondary {
    --button-bg: transparent;
    --button-fg: var(--color-text);
    border: 1px solid var(--color-border);
  }

  .button:focus-visible {
    outline: 3px solid currentColor;
    outline-offset: 3px;
  }
}

@layer utilities {
  .u-stack {
    display: flex;
    flex-direction: column;
    gap: var(--stack-gap, var(--space-4));
  }

  .u-visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border: 0;
  }
}
```

### 5.2 Markup

```html
<main class="page-shell u-stack">
  <section class="card u-stack">
    <h1>Account settings</h1>
    <p>Manage your profile and preferences.</p>
    <div>
      <button class="button">Save changes</button>
      <button class="button button--secondary">Cancel</button>
    </div>
  </section>
</main>
```

This example demonstrates explicit cascade order, semantic tokens, a theme override, component variants, and small utilities. In a larger system, split foundations and component styles into separate files or packages according to ownership and delivery needs.

---

## 6. Best practices

1. Choose a small set of conventions and apply them consistently.
2. Keep global styles limited to true application-wide foundations.
3. Give components clear ownership of their styles and states.
4. Prefer shallow selectors with predictable specificity.
5. Use cascade layers to define intentional precedence.
6. Name classes and tokens by purpose rather than temporary appearance.
7. Separate primitive tokens from semantic and component tokens.
8. Treat tokens and component customization hooks as public APIs.
9. Document supported variants, states, themes, and browser requirements.
10. Choose CSS Modules, utility-first CSS, CSS-in-JS, or global CSS based on actual project constraints.
11. Avoid creating abstractions for one-off styles without a reuse or consistency need.
12. Remove obsolete CSS as features are retired.
13. Use coverage and build tooling carefully; one test journey cannot prove a rule is unused.
14. Profile style, layout, paint, and runtime style generation before optimizing.
15. Use visual regression tests for high-value shared components.
16. Keep focus, contrast, reduced-motion, and zoom behavior in shared foundations.
17. Version and deprecate shared tokens and component APIs deliberately.
18. Provide migration guidance for breaking design-system changes.

## 7. Common mistakes

| Mistake | Why it is a problem | Better approach |
|---|---|---|
| Treating one methodology as universally best | Projects have different teams, tools, and constraints | Choose based on explicit requirements and trade-offs |
| Putting every rule in one global stylesheet | Ownership and unintended interactions become difficult to track | Separate foundations, components, and utilities |
| Using deep descendant selectors | Couples styles to markup and increases specificity | Prefer component-level selectors |
| Naming classes by color or size | Names become misleading when visual design changes | Name by semantic role |
| Overusing `!important` | Hides cascade conflicts and makes future overrides harder | Fix layer order, ownership, or selector design |
| Creating too many design tokens | Token discovery and governance become harder | Promote repeated, meaningful decisions into tokens |
| Using primitive color tokens everywhere | Themes and semantic changes require broad edits | Let components consume semantic tokens |
| Allowing arbitrary component overrides | Shared components lose predictable behavior | Define supported variants and customization APIs |
| Mixing unrelated styling systems without rules | Developers cannot predict where styles belong | Document boundaries and intended use |
| Assuming CSS Modules eliminate all global concerns | Resets, tokens, fonts, and global elements still need ownership | Keep an explicit global foundation |
| Treating utility classes as a design system by themselves | Utilities alone do not define coherent design decisions | Connect utilities to governed tokens and patterns |
| Generating unique runtime styles for every value | Can increase style insertion and memory costs | Reuse rules and consider custom properties |
| Deleting CSS based on one coverage run | Other routes and states may still use the rules | Combine static analysis with representative journeys |
| Optimizing selectors without profiling | May add complexity without measurable gain | Diagnose the actual bottleneck |
| Applying will-change or layers everywhere | Can increase memory and compositing overhead | Use rendering tools and apply selectively |
| Changing a shared token silently | Can create regressions across applications | Version, deprecate, and communicate changes |
| Relying only on visual snapshots | May miss keyboard, zoom, and interaction issues | Combine visual, accessibility, functional, and performance tests |

---

## 8. Interview questions and answers

### Foundational questions
**1. What is CSS architecture?**  
It is the set of conventions, structures, and ownership rules used to keep styles predictable, reusable, and maintainable as an application grows.

**2. Why does CSS become difficult to maintain in large applications?**  
Global scope, overlapping selectors, specificity conflicts, duplicated values, unclear component ownership, and inconsistent conventions create unpredictable interactions.

**3. What is BEM?**  
BEM is a naming convention based on Blocks, Elements, and Modifiers. It makes component ownership and variations explicit through class names.

**4. What is the difference between a block and an element in BEM?**  
A block is a standalone component. An element is a part of that block and is named in relation to it.

**5. Why should class names describe purpose rather than appearance?**  
Visual appearance can change during redesign. Semantic names remain meaningful when colors, sizes, or other presentation details change.

**6. What should belong in global CSS?**  
Application-wide foundations such as resets, document defaults, typography baselines, global tokens, and shared focus behavior.

**7. What is a design token?**  
A named representation of a reusable design decision, such as a semantic color, spacing step, font size, radius, or shadow.

### Applied understanding questions
**8. What is ITCSS?**  
ITCSS organizes styles from broad, low-specificity foundations toward more specific component and utility rules to make cascade behavior more predictable.

**9. What is SMACSS?**  
SMACSS categorizes CSS by responsibility, commonly including base, layout, module, state, and theme rules.

**10. Can BEM and ITCSS be used together?**  
Yes. BEM governs class naming and component ownership, while ITCSS governs stylesheet organization and ordering.

**11. What are CSS cascade layers?**  
They are named groups of CSS rules that provide an explicit precedence order within the cascade, reducing the need to manage all conflicts through specificity.

**12. What are CSS Modules?**  
They are a build-tool feature that scopes class names locally by transforming them into generated identifiers, reducing accidental class collisions.

**13. What is utility-first CSS?**  
It is a styling approach that composes small classes representing individual design decisions, often mapped to a shared token scale.

**14. What is CSS-in-JS?**  
It is a family of approaches that define or generate CSS through JavaScript, with runtime and build-time implementations that have different performance and integration trade-offs.

**15. What is the difference between primitive and semantic tokens?**  
Primitive tokens represent raw values or scales. Semantic tokens express the role of a value, such as primary text or raised surface, and can map differently across themes.

**16. Why use CSS custom properties for theming?**  
They allow semantic values to be changed at a scope, such as the root or a theme container, while components continue consuming the same variables.

**17. What is the purpose of a component styling contract?**  
It documents supported variants, sizes, states, slots, and customization hooks so consumers do not depend on internal markup.

### Deeper implementation and engineering scenario questions
**18. How do cascade layers affect specificity?**  
Layer precedence is considered before specificity for declarations in different layers of the same origin and importance. Later layers win for normal declarations; important layer order is reversed.

**19. Why do unlayered styles sometimes override layered styles?**  
For normal declarations in the same origin, unlayered author styles outrank normal declarations inside author cascade layers. This can cause unexpected results if layer policy is not applied consistently.

**20. How would you prevent a shared component from becoming tightly coupled to consumer page structure?**  
Use documented variants, props, semantic custom properties, slots, or stable class hooks. Avoid selectors that reach through consumer ancestors into private component markup.

**21. What are the trade-offs of CSS Modules?**  
They provide local class scoping and familiar CSS, but require build tooling and do not remove the need for global foundations, tokens, or a component API.

**22. When might utility-first CSS be a good choice?**  
When the team values rapid composition, has a governed token scale, and can manage class composition and repeated patterns consistently.

**23. What performance concerns can arise with runtime CSS-in-JS?**  
Frequent style generation or insertion, many unique dynamic rules, extra runtime JavaScript, and SSR/hydration complexity can affect performance. Actual costs depend on the library and usage.

**24. How should a design-token system be versioned?**  
Treat shared tokens as public API: document changes, deprecate old names, provide replacements, track consumers, and remove breaking tokens through planned releases.

**25. How do you identify unused CSS safely?**  
Combine build-time analysis, runtime coverage across representative routes and states, and manual review. A single coverage session cannot prove a rule is unused everywhere.

**26. How would you structure CSS in a large multi-team application?**  
Define global foundations and layer order, establish component ownership, use shared tokens, document naming and customization contracts, and give teams clear package or feature boundaries.

**27. How can CSS custom properties reduce runtime style generation?**  
A static rule can consume a custom property whose value is updated on an element, avoiding the need to generate a new unique stylesheet rule for each dynamic value.

**28. What is Shadow DOM style encapsulation?**  
Shadow DOM creates a separate tree boundary that limits normal selector matching across the boundary. Custom properties, slots, and exposed parts provide intentional styling and composition APIs.

**29. How would you test a design system?**  
Use component tests for variants and states, visual regression across themes and viewports, accessibility checks, cross-browser validation, and performance monitoring.

**30. What should a CSS architecture decision record include?**  
The context and constraints, options considered, chosen approach, trade-offs, conventions, migration plan, ownership, and conditions that would justify revisiting the decision.

**31. Why is excessive selector nesting risky?**  
It couples component styles to markup structure, can increase specificity, and makes reuse and refactoring harder.

**32. How would you migrate a legacy stylesheet incrementally?**  
Inventory styles, establish a new layer and naming convention, migrate one feature or component boundary at a time, add visual regression coverage, and remove old rules only after verifying consumers.

**33. How do you keep design and code tokens synchronized?**  
Use a defined source of truth, automated transformations and validation, versioned outputs, and review processes shared by design and engineering.

**34. What is the difference between encapsulation and reuse in CSS?**  
Encapsulation limits unintended effects across boundaries. Reuse shares common styling decisions. A system may need both, but stronger encapsulation can require explicit APIs for shared themes and customization.

**35. How do you decide whether to introduce a new CSS abstraction?**  
Look for repeated patterns, meaningful shared semantics, or a consistency problem. Consider the abstraction's complexity and maintenance cost, and avoid generalizing isolated one-off cases.

---

## 9. Practical exercises

1. **CSS audit:** Inspect a multi-page application and list global selectors, duplicate declarations, specificity conflicts, and unused styles.
2. **BEM refactor:** Convert a page's ad hoc class names into Blocks, Elements, and Modifiers without changing its appearance.
3. **Shallow selector refactor:** Replace deep descendant selectors with component-level selectors and compare maintainability.
4. **ITCSS structure:** Organize a stylesheet into settings, generic, elements, objects, components, and utilities.
5. **Cascade layers:** Define a layer order and migrate reset, base, component, and utility rules into it.
6. **CSS Modules:** Build a reusable button with local styles and multiple variants.
7. **Utility-first comparison:** Implement the same card using semantic component CSS and utility classes. Compare markup clarity and reuse.
8. **Token extraction:** Identify repeated colors, spacing, radii, and typography values and convert meaningful decisions into tokens.
9. **Semantic themes:** Build light and dark themes by changing semantic custom properties without rewriting component selectors.
10. **Component tokens:** Create button variants using local custom properties for background, foreground, and radius.
11. **Token governance:** Write a short proposal for naming, ownership, deprecation, and versioning of shared tokens.
12. **Shadow DOM:** Build a small custom element with a shadow root, a slot, and a documented custom-property theming API.
13. **Unused CSS analysis:** Use a coverage tool across multiple routes and states. Identify false positives and propose a safe removal plan.
14. **Visual regression:** Create screenshot tests for a shared component across sizes, states, and themes.
15. **Performance investigation:** Profile a page with a large stylesheet and identify whether CSS delivery, style recalculation, layout, or paint is the actual bottleneck.
16. **Architecture decision record:** Compare two styling approaches for a hypothetical multi-team application and document the decision and trade-offs.

---

## 10. Key takeaways

- CSS architecture is about predictable ownership, low coupling, consistency, and maintainability.
- BEM, ITCSS, and SMACSS address different aspects and can be combined.
- Cascade layers provide an explicit precedence structure.
- Component boundaries should expose stable styling contracts rather than internal markup.
- CSS Modules, utility-first CSS, CSS-in-JS, and Shadow DOM have different isolation, tooling, and runtime trade-offs.
- Design tokens encode reusable decisions; semantic tokens make themes easier to maintain.
- Shared tokens and component hooks should be governed and versioned like APIs.
- Modern browser CSS performance is usually best improved by measuring real bottlenecks.
- Remove unused CSS carefully and account for routes, states, and dynamic behavior.
- Visual regression, accessibility, cross-browser, and performance testing complement one another.
- A successful architecture is one the team can understand and consistently maintain.

---

## HTML & CSS — Roadmap completed

This chapter completes the approved 10-chapter HTML & CSS roadmap.

| Level | Chapters | Status |
|---|---:|---|
| Basic | 3 | Complete |
| Intermediate | 3 | Complete |
| Advanced | 2 | Complete |
| Expert | 2 | Complete |
| **Total** | **10** | **Complete** |

**Suggested next step:** Review the chapter exercises, then build a responsive, token-driven component library that applies the concepts across the full HTML & CSS track.
