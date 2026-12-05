# Chapter 02: Semantic HTML and Accessible Content

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain how HTML semantics communicate structure and purpose beyond visual styling.
- Choose native elements for navigation, actions, headings, landmarks, lists, tables, and forms.
- Explain accessible names, descriptions, roles, states, and relationships.
- Write useful text alternatives for images and accessible names for controls.
- Structure links, buttons, headings, and page regions for keyboard and assistive-technology users.
- Identify common semantic HTML anti-patterns and verify the resulting accessibility information.

## 1. Why Semantics Matter

HTML is not merely a language for arranging pixels. It describes the meaning and relationships of content. A browser parses HTML into a DOM, applies styles and behavior, and derives accessibility information from native semantics, ARIA, and computed properties.

A visual design might show a large bold string as a heading. Unless it is marked up as a heading, assistive technology may expose it as ordinary text. Likewise, a clickable `div` may look like a button but does not automatically provide a button role, keyboard activation, or native disabled behavior.

Semantic markup gives browsers and assistive technologies a shared contract.

### 1.1 From source to accessible interface

```mermaid
flowchart TD
  A[HTML source] --> B[DOM tree]
  B --> C[Browser computes semantics]
  D[CSS and computed style] --> C
  E[ARIA attributes and states] --> C
  C --> F[Accessibility tree]
  F --> G[Platform accessibility API]
  G --> H[Screen reader or other assistive technology]
```

The accessibility tree is not a literal copy of the DOM. Browsers may omit nodes that do not contribute useful accessibility information, compute accessible names from multiple sources, and map HTML semantics to platform APIs.

### 1.2 Core accessibility concepts

- **Role:** What an element is, such as button, link, heading, navigation, or textbox.
- **Accessible name:** The concise label identifying a control or object.
- **Description:** Additional explanatory information, such as instructions or error details.
- **State:** A dynamic property such as checked, expanded, selected, disabled, or invalid.
- **Value:** A value associated with a control, such as the selected option or entered text.
- **Relationship:** A programmatic connection, such as a label associated with an input or an error associated with a field.

These properties answer different questions. A button can have the correct role but a useless name. A field can have a name but fail to expose its invalid state.

## 2. Document Structure and Landmarks

### 2.1 Page language and title

Set the primary language on the root element. This helps assistive technology choose pronunciation rules and supports language processing.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Account settings | Acme</title>
  </head>
  <body>
    <h1>Account settings</h1>
  </body>
</html>
```

The document title should describe the page's purpose and distinguish it from other open pages. In a single-page application, update the title when navigation changes the page context.

### 2.2 Headings form an outline

Use headings to communicate the hierarchy of content, not to obtain a particular font size. Start with a meaningful page-level heading and nest sections according to their relationships.

```html
<main>
  <h1>Order history</h1>
  <section aria-labelledby="recent-orders">
    <h2 id="recent-orders">Recent orders</h2>
    <article>
      <h3>Order #1042</h3>
      <p>Delivered on 12 October.</p>
    </article>
  </section>
</main>
```

Do not select heading levels based only on their default visual size. Use CSS for appearance. Avoid skipping levels when it obscures the document hierarchy, and do not create headings solely to style text.

### 2.3 Landmark elements

Landmarks let users jump between major regions. Prefer native elements:

| Element | Typical purpose |
|---|---|
| `header` | Introductory content for a page or section |
| `nav` | A significant group of navigation links |
| `main` | The primary content of the page |
| `aside` | Complementary content |
| `footer` | Footer for a page or section |
| `section` | Thematic grouping, usually with a heading |
| `article` | Self-contained composition |

Use one primary `main` landmark per page. A page can contain multiple navigation regions when they represent distinct navigation groups; give each a distinguishable accessible name.

```html
<header>
  <a href="/" aria-label="Acme home">Acme</a>
  <nav aria-label="Primary">
    <a href="/products">Products</a>
    <a href="/pricing">Pricing</a>
  </nav>
</header>
<main>
  <h1>Products</h1>
</main>
<footer>
  <nav aria-label="Legal">
    <a href="/privacy">Privacy</a>
  </nav>
</footer>
```

Do not add landmark roles redundantly to elements that already have the correct native semantics unless there is a specific reason.

### 2.4 Lists and grouping

Use `ul` for unordered collections, `ol` for ordered sequences, and `dl` for name-value groups. Lists communicate that items belong together and can expose item counts and positions in assistive technology.

Do not use lists only to obtain indentation. Conversely, do not replace a real list with a series of paragraphs when the relationship is meaningful.

## 3. Links, Buttons, and Other Controls

### 3.1 Links navigate; buttons perform actions

A link changes location or moves to a resource. A button performs an action in the current application context.

```html
<a href="/orders/1042">View order 1042</a>
<button type="button">Refresh orders</button>
```

Avoid `href="#"` as a substitute for a button. It can change the URL fragment and create misleading navigation behavior. Avoid clickable spans and divs.

A native button supports keyboard focus and activation with Enter and Space. A link supports standard navigation behaviors such as opening in a new tab, copying its destination, and viewing its URL.

### 3.2 Accessible names

A control's accessible name should communicate its purpose without requiring surrounding visual context.

```html
<!-- Visible text supplies the name. -->
<button type="button">Save changes</button>

<!-- An icon-only button needs a name. -->
<button type="button" aria-label="Close dialog">
  <svg aria-hidden="true" viewBox="0 0 24 24"><path d="..." /></svg>
</button>

<!-- An image link needs a meaningful alternative. -->
<a href="/reports">
  <img src="/report-icon.svg" alt="" />
  Reports
</a>
```

Prefer visible text because it helps more than one user group and is easier to maintain. Use `aria-label` when a concise visible label is not practical. Do not add an accessible name that conflicts with visible text.

### 3.3 Native controls and default behavior

Use the native element that matches the interaction:

- `button` for actions.
- `a` with a meaningful `href` for navigation.
- `input`, `select`, and `textarea` for data entry.
- `details` and `summary` for a simple disclosure.
- `dialog` for modal or non-modal dialog behavior when its support and lifecycle fit the product.

Native elements provide behavior that custom widgets must otherwise recreate. Replacing a native control with a generic element often increases code and introduces keyboard, focus, state, and compatibility defects.

## 4. Images and Text Alternatives

### 4.1 Decide the image's purpose

The correct alternative depends on why the image is present, not merely what objects appear in it.

| Image purpose | Appropriate approach |
|---|---|
| Informative | Concise alternative conveying the information relevant to the task |
| Functional | Name the action or destination, not just the visual |
| Decorative | Empty alternative: `alt=""` |
| Complex chart or diagram | Short identification plus a nearby detailed text explanation or data table |
| Text embedded in an image | Provide the same text in accessible HTML where possible |

Example:

```html
<img src="/team.jpg" alt="The support team at the annual planning meeting" />
<img src="/divider.svg" alt="" />
<a href="/download">
  <img src="/download.svg" alt="" />
  Download the report
</a>
```

The final link's visible text already provides its name, so the decorative icon should have an empty alternative. Repeating the same phrase in the image alternative can create a verbose name.

### 4.2 Avoid filename alternatives and redundant text

Bad: `alt="IMG_2048_final_v3.jpg"`

Bad: `alt="image of a chart"` when the relevant information is the chart's trend and values.

Better: describe the information the user needs. For a complex visualization, do not try to encode every data point into one long alt string. Provide a concise summary and a structured data alternative.

### 4.3 Background images

CSS background images are generally not exposed as meaningful content. Use them for decoration. If an image communicates information, place it in the document with appropriate alternative text or provide an equivalent text presentation.

## 5. Accessible Tables and Media

### 5.1 Data tables

Use tables for tabular data, not page layout. Associate header cells with data cells. For simple tables, `th` with `scope` is often sufficient.

```html
<table>
  <caption>Quarterly revenue by region</caption>
  <thead>
    <tr>
      <th scope="col">Region</th>
      <th scope="col">Q1</th>
      <th scope="col">Q2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">North</th>
      <td>$120,000</td>
      <td>$135,000</td>
    </tr>
  </tbody>
</table>
```

For complex multi-level headers, use explicit header associations such as `id` and `headers` only when simpler table structure cannot express the relationship clearly.

### 5.2 Audio and video

Provide captions for prerecorded video with meaningful audio, and transcripts where appropriate. Audio-only content needs a text alternative. Captions should include relevant speech and meaningful non-speech audio, not only a rough summary.

Use native media controls where possible. If custom controls are necessary, each control needs an accessible name, keyboard operation, visible focus, and state feedback.

## 6. Accessible Content and Writing

Semantic HTML cannot compensate for confusing content. Use descriptive headings, clear link text, plain language appropriate to the audience, and instructions that do not depend only on position, shape, or color.

Prefer:

- "Download the annual report" over "Click here".
- "Enter the 6-digit code sent to your phone" over "Enter the code below" when context could be lost.
- Explicit date formats and examples for ambiguous input.
- Error messages that explain both what happened and how to correct it.

Do not use color as the only indicator. A required field can have a visible "Required" label in addition to a visual marker. Ensure the meaning remains clear in text and programmatic information.

## 7. Verification Workflow

1. Inspect the DOM and confirm the correct native elements are used.
2. Navigate using only the keyboard.
3. Inspect the accessibility pane/tree in browser developer tools.
4. Check names, roles, states, descriptions, and relationships for important controls.
5. Test representative screen-reader workflows.
6. Test zoom, reflow, contrast, and content alternatives.
7. Run automated checks, then manually review issues that require context.

A page can have a clean DOM and still have inaccessible behavior. Verify the user task, not just the markup.

## 8. Common Mistakes and Best Practices

**Common mistakes**

- Using headings for visual styling instead of document structure.
- Using clickable divs or spans instead of links and buttons.
- Giving icon-only controls no accessible name.
- Repeating nearby link text in an image's alt text.
- Writing generic alt text such as "image" or copying a filename.
- Using tables for layout or failing to identify table headers.
- Using placeholder text as the only instruction or label.
- Creating multiple indistinguishable navigation landmarks.
- Hiding meaningful content in CSS backgrounds.
- Treating semantic HTML as sufficient without testing keyboard behavior and dynamic states.

**Best practices**

- Choose the most specific native HTML element that matches the content or interaction.
- Keep DOM order aligned with the intended reading and interaction order.
- Use headings and landmarks to make long pages navigable.
- Write alternatives based on the image's purpose and context.
- Make links understandable out of context when practical.
- Give controls concise, unique, action-oriented names.
- Use visible text whenever possible.
- Test the accessibility tree and complete workflows after component changes.

## 9. Interview Questions and Answers

### Q1. Why is semantic HTML important?

Semantic HTML communicates the purpose and relationships of content to browsers and assistive technologies. It provides native roles and behavior, improves keyboard and screen-reader support, and reduces the amount of custom code required. Visual styling alone does not provide equivalent programmatic meaning.

### Q2. What is the difference between a link and a button?

A link navigates to a resource or location and should have a meaningful `href`. A button performs an action such as submitting, opening, or updating something. Native elements provide different keyboard and browser behaviors, so they should not be substituted for one another.

### Q3. What is an accessible name?

It is the programmatically determined label that identifies an element. It may come from visible text, an associated label, an image alternative, or ARIA naming attributes. A correct role with a missing or vague name can still make a control unusable.

### Q4. When should an image use an empty alt attribute?

When the image is decorative or its information is already conveyed by adjacent text and it does not add a distinct meaning. Empty alt tells assistive technology to ignore the image. Omitting alt entirely can cause some screen readers to announce the filename.

### Q5. How do headings improve accessibility?

Headings expose the content hierarchy and allow assistive-technology users to navigate by section. They also improve scanability for everyone. Heading levels should reflect document structure, not desired font size.

### Q6. What are landmarks?

Landmarks are programmatic regions such as main, navigation, banner/header, complementary, and contentinfo/footer. They allow users to jump to major page regions. Native landmark elements should be preferred over manually assigning equivalent roles.

### Q7. Why should tables have captions and header cells?

Captions identify the table's subject, while header cells expose relationships between row or column labels and data. This helps users understand a cell's context when navigating the table.

### Q8. Is ARIA a replacement for semantic HTML?

No. ARIA can expose roles, names, states, and relationships, but it does not automatically recreate native behavior. Use native HTML first and add ARIA only when native semantics do not express the required interaction.

### Q9. How would you make an icon-only button accessible?

Use a native button and provide a concise accessible name, commonly with visible text or `aria-label`. Mark a purely decorative SVG as hidden from assistive technology. Verify the button's role, name, focus visibility, and keyboard activation.

### Q10. How do you test semantic correctness?

Inspect the DOM and accessibility tree, verify roles and names, navigate by headings and landmarks, test keyboard behavior, and complete representative tasks with a screen reader. Automated scanners can help but cannot judge every contextual relationship.

## 10. Practical Exercises

1. **Semantic refactor:** Take a page built mostly from divs and replace generic wrappers with headings, lists, navigation, main, sections, buttons, and links where appropriate. Explain each choice.
2. **Image alternatives:** Collect five images from a product page. Classify each as informative, functional, decorative, or complex and write the corresponding alternative strategy.
3. **Control audit:** Find every clickable element in a page. Confirm whether it should be a link or button, and test its keyboard behavior.
4. **Data table:** Build a responsive data table with a caption and row/column headers. Test navigation with a screen reader.
5. **Accessible content review:** Rewrite vague links, ambiguous instructions, and color-only messages into clear text and programmatic relationships.

## 11. Key Takeaways

- HTML semantics are part of the browser-to-assistive-technology contract.
- Accessible interfaces expose meaningful roles, names, states, values, and relationships.
- Native HTML usually provides more reliable behavior than generic elements with custom ARIA.
- Headings and landmarks create navigable document structure.
- Alternative text depends on image purpose and context.
- Tables, links, buttons, and media require meaningful structure and behavior.
- Semantic correctness must be verified in the accessibility tree and through real interaction.

## Further Reading

- [WHATWG HTML Living Standard](https://html.spec.whatwg.org/)
- [W3C WAI: Images Tutorial](https://www.w3.org/WAI/tutorials/images/)
- [W3C WAI: Page Structure Tutorial](https://www.w3.org/WAI/tutorials/page-structure/)
- [W3C WAI: Tables Tutorial](https://www.w3.org/WAI/tutorials/tables/)
- [MDN: HTML Accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML)
- [HTML-AAM: HTML Accessibility API Mappings](https://www.w3.org/TR/html-aam/)

---
**Next chapter:** ARIA, Keyboard Navigation and Focus Management.
