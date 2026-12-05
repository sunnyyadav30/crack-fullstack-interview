# Chapter 02: Semantic HTML, Text, Links and Media

## Introduction

HTML does more than place content on a page. It communicates the role and relationships of that content. A heading identifies a section; a navigation region identifies a set of links; an article represents a self-contained composition; and an image or video embeds media into the document.

This chapter focuses on the elements used to express content meaning: text structure, semantic page regions, hyperlinks, images, and native audio/video. Choosing the right element makes documents easier to understand, maintain, navigate, index, and adapt to different devices and assistive technologies.

The goal is not to memorize every HTML element. It is to learn how to select elements based on the meaning of the content rather than their default visual appearance.

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain semantic HTML and why meaning matters.
- Structure text using headings, paragraphs, emphasis, quotations, and lists.
- Choose appropriate semantic elements for page regions and self-contained content.
- Create links to pages, sections, email addresses, phone numbers, and downloadable resources.
- Explain safe and predictable link behavior when opening a new browsing context.
- Add images with appropriate alternative text and responsive source selection.
- Embed audio and video using native HTML elements.
- Provide captions and fallback content for media.
- Identify common semantic and media-related markup mistakes.

## 1. Text and Semantic Foundations

### 1.1 What is semantic HTML?

Semantic HTML means choosing elements according to the meaning and purpose of the content.

Compare:

```html
<!-- Generic structure -->
<div class="heading">Latest articles</div>
<div class="navigation">...</div>
<div class="article">...</div>

<!-- Meaningful structure -->
<h1>Latest articles</h1>
<nav>...</nav>
<article>...</article>
```

Both examples can be styled to look identical. The second example communicates more information through the HTML itself.

Semantic markup benefits:

- Developers can understand the document structure more quickly.
- Browsers expose useful roles and relationships to platform accessibility APIs.
- Search engines and other content processors can interpret the page more effectively.
- Native elements provide expected behavior without recreating everything manually.
- CSS can change presentation without changing the underlying meaning.

Semantic HTML does not automatically make a site fully accessible or guarantee search ranking. It provides a stronger structural foundation.

### 1.2 Headings

HTML provides six heading levels: `h1` through `h6`.

```html
<main>
  <h1>Frontend Engineering</h1>

  <section>
    <h2>HTML</h2>
    <h3>Semantic Elements</h3>
  </section>

  <section>
    <h2>CSS</h2>
    <h3>Layout Systems</h3>
  </section>
</main>
```

Use headings to describe the hierarchy of the content:

- `h1` represents the main heading of the page or content.
- `h2` represents a major subsection.
- `h3` represents a subsection within an `h2), and so on.

Do not choose a heading level only because its default font size looks right. CSS controls visual size; heading levels express document structure. Avoid skipping levels when doing so would make the outline confusing.

A page can contain more than one `h1` in HTML, but a clear, predictable heading hierarchy is easier for users and maintainers to follow.

### 1.3 Paragraphs and inline text semantics

Use `p` for a paragraph of text.

```html
<p>HTML describes the structure and meaning of web content.</p>
```

Common inline text elements:

| Element | Meaning and use |
|---|---|
| `strong` | Strong importance, seriousness, or urgency |
| `em` | Stress emphasis that can affect the sentence's meaning |
| `b` | Draws attention without implying added importance |
| `i` | Alternate voice, mood, technical term, or idiomatic text |
| `mark` | Text highlighted for reference or relevance |
| `small` | Side comments or small print |
| `code` | A fragment of computer code |
| `pre` | Preformatted text, preserving whitespace |
| `sub` / `sup` | Subscript and superscript |
| `del` / `ins` | Deleted and inserted content |

Example:

```html
<p>
  <strong>Important:</strong>
  Always validate user input on the server.
</p>

<p>
  Use the <code>querySelector()</code> method to find an element.
</p>

<p>The chemical formula for water is H<sub>2</sub>O.</p>
<p>Einstein's equation is E = mc<sup>2</sup>.</p>
```

Choose elements based on meaning. Do not use `strong` or `em` only to obtain bold or italic styling.

### 1.4 Quotations and citations

Use `blockquote` for an extended quotation and `q` for a short inline quotation.

```html
<blockquote cite="https://example.com/reference">
  <p>Good design makes complexity easier to understand.</p>
</blockquote>

<p>The documentation describes the API as <q>stable</q>.</p>

<p>
  Source: <cite>Engineering Handbook</cite>
</p>
```

The `cite` attribute on a quotation can provide the source URL. The `cite` element represents the title of a cited creative work; it is not a general-purpose element for every person's name or every URL.

### 1.5 Lists

HTML has three common list structures.

**Unordered list — `ul`**

Use when the order of items is not important.

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

**Ordered list — `ol`**

Use when sequence or ranking matters.

```html
<ol>
  <li>Install dependencies</li>
  <li>Run the development server</li>
  <li>Open the application</li>
</ol>
```

**Description list — `dl`**

Use for groups of terms and their descriptions or values.

```html
<dl>
  <dt>HTML</dt>
  <dd>Defines document structure and meaning.</dd>

  <dt>CSS</dt>
  <dd>Controls presentation and layout.</dd>
</dl>
```

List items belong inside `ul` or `ol`. A description list uses `dt` for a term and `dd` for its description or value.

## 2. Semantic Page Structure and Links

### 2.1 Structural semantic elements

HTML provides elements that describe common regions and content types.

| Element | Intended purpose |
|---|---|
| `header` | Introductory content for a page or section |
| `nav` | A major group of navigation links |
| `main` | The dominant content of the document |
| `section` | A thematic grouping of content, usually with a heading |
| `article` | Self-contained content that can make sense independently |
| `aside` | Complementary content related to the surrounding content |
| `footer` | Footer information for a page or section |
| `address` | Contact information for the relevant article or page |
| `figure` | Self-contained content referenced from the main flow |
| `figcaption` | Caption for a figure |

Example page structure:

```html
<body>
  <header>
    <a href="/">Dev Notes</a>
    <nav aria-label="Main navigation">
      <a href="/articles">Articles</a>
      <a href="/about">About</a>
    </nav>
  </header>

  <main>
    <article>
      <header>
        <h1>Understanding Semantic HTML</h1>
        <p>Published on 5 December 2026</p>
      </header>

      <section>
        <h2>Why semantics matter</h2>
        <p>Meaningful elements describe the purpose of content.</p>
      </section>

      <footer>
        <p>Written by the editorial team.</p>
      </footer>
    </article>

    <aside>
      <h2>Related topics</h2>
      <ul>
        <li><a href="/html-basics">HTML basics</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <p>© 2026 Dev Notes</p>
  </footer>
</body>
```

Important distinctions:

- A `section` groups related content; it is not simply a generic styling wrapper.
- An `article` is independently meaningful, such as a post, news story, or forum entry.
- An `aside` is complementary, not necessarily positioned visually at the side.
- A page can have multiple `header` and `footer` elements because they can belong to different sectioning contexts.
- `main` represents the dominant content of the document. A typical page has one visible `main` element.

Use `div` when no semantic element accurately describes the grouping. A generic container is not inherently wrong.

### 2.2 Section vs article vs div

A practical way to decide:

- Use `article` when the content could reasonably be distributed or reused independently.
- Use `section` when the content forms a distinct thematic section of a larger page.
- Use `div` when you need a generic container for styling or scripting and no semantic meaning is appropriate.

Do not select `section` merely because you want a block-level element. A section generally benefits from a heading that identifies its topic.

### 2.3 Hyperlinks with the anchor element

The `a` element creates a hyperlink when it has an `href` attribute.

```html
<a href="https://developer.mozilla.org/">Read the documentation</a>
```

Common link destinations:

```html
<!-- Another website -->
<a href="https://example.com">External website</a>

<!-- A page on the same site -->
<a href="/products">Products</a>

<!-- A section in the current document -->
<a href="#pricing">View pricing</a>

<!-- Email application -->
<a href="mailto:hello@example.com">Email us</a>

<!-- Phone handler -->
<a href="tel:+14155550123">Call us</a>

<!-- Download a resource -->
<a href="/files/guide.pdf" download>Download the guide</a>
```

The `download` attribute is a browser hint and is subject to same-origin and browser behavior restrictions. It does not guarantee that every URL will be downloaded.

### 2.4 Absolute and relative URLs

An absolute URL includes the scheme and host:

```html
<a href="https://example.com/docs/start">Documentation</a>
```

A relative URL is resolved against the current document's base URL:

```html
<a href="/docs/start">Documentation</a>
<a href="../account">Account</a>
<a href="guide.html">Guide</a>
```

Use root-relative paths when the target should be resolved from the site's root. Use document-relative paths when the resource relationship is intentionally relative to the current location. Be aware that a `base` element can affect relative URL resolution.

### 2.5 Opening links in a new browsing context

```html
<a
  href="https://example.com"
  target="_blank"
  rel="noopener"
>
  Open Example
</a>
```

- `target="_blank"` requests a new browsing context, commonly a new tab.
- `rel="noopener"` prevents the opened page from receiving a usable `window.opener` reference to the originating page.
- Modern browsers generally imply `noopener` for `target="_blank"`, but explicitly including it can communicate intent and support older environments.
- Add `noreferrer` only when suppressing the referrer is desired; it also implies `noopener` in modern behavior.

Do not open every link in a new tab. Unexpected context changes can disrupt navigation. Let users decide unless there is a clear product reason.

### 2.6 Link text and destination clarity

A link's text should communicate its destination or action.

Prefer:

```html
<a href="/pricing">View pricing plans</a>
```

Avoid vague labels such as “click here” when the destination is not clear from surrounding context. Link text should remain understandable when encountered out of context, such as in a screen reader's links list.

### 2.7 Images with the img element

The `img` element embeds an image.

```html
<img
  src="/images/team.jpg"
  alt="The product team collaborating around a table"
  width="1200"
  height="800"
/>
```

Important attributes:

- `src`: image resource URL.
- `alt`: text alternative for the image's purpose in context.
- `width` and `height`: intrinsic dimensions, which help the browser reserve layout space.
- `loading`: loading hint such as `lazy` for images that are not immediately needed.
- `decoding`: decoding hint such as `async`.

Alternative text is contextual:

- **Informative image:** describe the information the image contributes.
- **Decorative image:** use `alt=""` when it adds no meaningful information beyond nearby content.
- **Functional image:** describe the action or destination when the image is the content of a control.
- **Complex image:** provide a concise alternative and make the detailed information available in nearby text or another suitable format.

Do not use file names, generic text such as “image”, or keyword lists as alternative text. The right alternative is not necessarily a literal visual description; it should communicate the image's purpose in context.

### 2.8 Figure and figcaption

Use `figure` for self-contained content such as an image, diagram, code sample, or illustration that is referenced from the main content.

```html
<figure>
  <img
    src="/images/network-diagram.png"
    alt="A client connecting to a server through a network"
    width="900"
    height="500"
  />
  <figcaption>
    A simplified client-server communication diagram.
  </figcaption>
</figure>
```

A figure can contain more than an image. Its caption is optional, and the figure can be moved or referenced independently without changing the main flow's meaning.

## 3. Responsive Images and Native Media

### 3.1 Why responsive images matter

Images can account for a significant portion of a page's transferred bytes. Serving one large image to every device can waste bandwidth, while serving an image that is too small can reduce visual quality.

HTML provides responsive image features so the browser can select an appropriate resource.

### 3.2 Resolution switching with srcset and sizes

```html
<img
  src="/images/product-800.jpg"
  srcset="
    /images/product-400.jpg 400w,
    /images/product-800.jpg 800w,
    /images/product-1200.jpg 1200w
  "
  sizes="(max-width: 600px) 100vw, 50vw"
  alt="Blue travel backpack"
  width="1200"
  height="900"
/>
```

- `srcset` lists candidate image resources.
- A width descriptor such as `800w` tells the browser the resource's intrinsic width in CSS-independent pixels.
- `sizes` describes the expected rendered slot width under media conditions.
- The browser uses the available information, viewport, device characteristics, and other factors to choose a resource.

The browser is not required to choose the smallest candidate mechanically. It makes the final selection based on its resource selection algorithm and current conditions.

### 3.3 Art direction with picture

Use `picture` when different viewport conditions need different image crops or formats.

```html
<picture>
  <source
    media="(max-width: 600px)"
    srcset="/images/campaign-mobile.jpg"
  />
  <source
    type="image/avif"
    srcset="/images/campaign.avif"
  />
  <img
    src="/images/campaign.jpg"
    alt="A hiker looking across a mountain valley"
    width="1600"
    height="900"
  />
</picture>
```

The browser evaluates the `source` elements in order and uses a matching supported candidate, falling back to the `img` element. The `img` remains essential: it provides the displayed image element and its alternative text.

Use:

- `srcset` and `sizes` for resolution switching when the image content/crop is the same.
- `picture` for art direction or format selection.

### 3.4 Lazy loading and image dimensions

```html
<img
  src="/images/recommendation.jpg"
  alt="A recommended book on a desk"
  width="640"
  height="480"
  loading="lazy"
/>
```

- Use lazy loading for images that are initially outside or near the viewport and do not need to be fetched immediately.
- Do not blindly lazy-load the likely Largest Contentful Paint (LCP) image; delaying a critical above-the-fold image can hurt loading performance.
- Include dimensions or an aspect ratio so the browser can reserve space and reduce layout shifts.
- Browser loading hints are hints, not precise scheduling commands.

Detailed performance measurement and Core Web Vitals are covered in Web Optimization.

### 3.5 Audio

The `audio` element embeds sound content.

```html
<audio controls preload="metadata">
  <source src="/media/lesson.mp3" type="audio/mpeg" />
  <source src="/media/lesson.ogg" type="audio/ogg" />
  Your browser does not support the audio element.
</audio>
```

Common attributes:

- `controls`: asks the browser to display playback controls.
- `autoplay`: requests automatic playback, often restricted by browser policies.
- `loop`: repeats playback.
- `muted`: starts muted.
- `preload`: hints whether metadata or media data should be fetched before playback.

The browser chooses a supported source from the provided candidates. Do not assume every browser supports every codec or container.

### 3.6 Video

```html
<video
  controls
  width="960"
  poster="/images/lesson-poster.jpg"
  preload="metadata"
>
  <source src="/media/lesson.mp4" type="video/mp4" />
  <source src="/media/lesson.webm" type="video/webm" />
  Your browser does not support HTML video.
</video>
```

Important attributes:

- `controls`: native playback interface.
- `poster`: image shown before video playback.
- `width` and `height`: dimensions of the video display area.
- `muted`, `loop`, `autoplay`, and `preload`: playback and loading behavior.

Autoplay with sound is commonly blocked. Avoid autoplay unless there is a strong user-centered reason, and ensure users can control playback.

### 3.7 Captions and text tracks

Use `track` to associate timed text with audio or video.

```html
<video controls width="960">
  <source src="/media/tutorial.mp4" type="video/mp4" />
  <track
    kind="captions"
    src="/captions/tutorial-en.vtt"
    srclang="en"
    label="English"
    default
  />
</video>
```

Common track kinds include:

- `captions`: dialogue plus relevant non-speech audio information.
- `subtitles`: dialogue text, often translated or transcribed.
- `descriptions`: text descriptions of visual information.
- `chapters`: navigation chapter titles.
- `metadata`: data for scripts or other processing.

WebVTT is a common format for timed text tracks. Captions are important for people who are deaf or hard of hearing and can also help users watching in noisy or quiet environments.

### 3.8 Embedding external content with iframe

`iframe` embeds another browsing context, often used for maps, videos, or external applications.

```html
<iframe
  src="https://www.example.com/embed"
  title="Example embedded content"
  width="640"
  height="360"
  loading="lazy"
  referrerpolicy="strict-origin-when-cross-origin"
></iframe>
```

Considerations:

- Provide a descriptive `title` so the embedded context can be identified.
- Set dimensions to avoid unexpected layout changes.
- Use `loading="lazy"` when the embedded content is not immediately needed.
- Apply an appropriate `sandbox` policy when embedding content that should have restricted capabilities.
- Use a restrictive `allow` policy when granting features such as camera or microphone access.
- Embedding may be blocked by the remote site's framing policy.

An iframe is a separate browsing context with its own document and origin rules. Security details such as sandboxing, same-origin policy, and permissions policies are covered in Web Security.

### 3.9 Media element behavior at a high level

The browser handles media resource selection, fetching, decoding, and playback. HTML declares candidate sources and playback intent; it does not force the browser to support every format or to obey every loading hint.

```mermaid
flowchart TD
    A[HTML media element] --> B[Inspect source candidates]
    B --> C{Supported source available?}
    C -->|No| D[Fallback content]
    C -->|Yes| E[Fetch media resource]
    E --> F[Decode media]
    F --> G[Playback and controls]
    G --> H[Timed text tracks]
```

## 4. Semantic Decisions and Production Patterns

### 4.1 Semantic structure should survive visual redesign

A common mistake is to choose HTML elements based on their default appearance. Default browser styles are not the purpose of semantic elements.

For example, an `article` is not “a box with article styling.” It represents self-contained content. A `nav` is not “a horizontal row of links.” It represents a major navigation region.

A useful decision process:

1. Identify the purpose of the content.
2. Choose the native element that best represents that purpose.
3. Use generic containers only when no semantic element fits.
4. Apply visual presentation with CSS.
5. Test the resulting structure independently of its appearance.

### 4.2 Avoid semantic overuse

Semantic HTML is not a contest to use the largest number of semantic elements.

Examples of overuse:

- Wrapping every paragraph in a `section` without a thematic reason.
- Using `article` for every arbitrary card even when it is not independently meaningful.
- Using `nav` for a group of unrelated action buttons.
- Using `aside` just because an element is visually positioned at the side.
- Adding heading elements only to get large text.

Use `div` when a generic grouping is the correct choice. Correct semantics are more important than semantic element count.

### 4.3 Content models and valid nesting

HTML elements have content models that define what kinds of descendants they can contain. For example, an anchor can contain phrasing content and certain other flow content, but it must not contain another anchor or interactive descendants that create invalid nested interactions.

Avoid patterns such as:

```html
<!-- Invalid: nested interactive links -->
<a href="/article">
  Read article
  <a href="/author">Author</a>
</a>
```

Prefer separate interactive elements with clear boundaries:

```html
<article>
  <h2><a href="/article">Read article</a></h2>
  <p>Written by <a href="/author">Author</a>.</p>
</article>
```

When a whole card needs to be clickable, design its structure carefully so links and buttons do not become nested or ambiguous.

### 4.4 Accessible names and semantic controls

Native HTML elements provide built-in semantics, but authors still need to provide meaningful text and alternatives.

- A link should communicate its destination or action.
- An informative image needs an appropriate text alternative.
- A decorative image should generally have an empty `alt`.
- A media player should expose controls and provide captions or equivalent alternatives where appropriate.
- A navigation landmark should be identifiable when a page contains multiple navigation regions.

This chapter introduces semantic foundations. Detailed accessible names, keyboard behavior, ARIA, form accessibility, and WCAG conformance belong in the dedicated Web Accessibility track.

### 4.5 External content and trust boundaries

An iframe embeds content from another source; it does not make that source trusted. Treat embedded content as a separate security and privacy boundary.

For production use:

- Embed only providers and URLs that the application intends to trust.
- Use sandbox restrictions when compatible with the embedded feature.
- Grant only required capabilities.
- Avoid exposing sensitive information through URL parameters.
- Consider consent and privacy requirements before loading third-party media.
- Provide a useful fallback if the embed is unavailable.

### 4.6 Production review checklist

Before shipping a content-heavy page, review:

- Heading hierarchy communicates the page structure.
- Semantic regions describe their actual purpose.
- Links have clear destinations and meaningful text.
- Images have context-appropriate alternative text.
- Image dimensions or aspect ratios reserve layout space.
- Responsive image candidates are appropriate for their rendered sizes.
- Non-critical offscreen images and embeds are considered for lazy loading.
- Audio/video playback is user-controllable.
- Captions or equivalent media alternatives are provided where needed.
- Embedded content has an appropriate title and security policy.
- The page remains understandable when CSS is disabled.

## 5. Best Practices

- Choose HTML elements based on meaning, not their default visual appearance.
- Use headings to express a logical content hierarchy.
- Use `section` for thematic grouping, `article` for self-contained content, and `div` for generic grouping.
- Use `nav` for major navigation regions rather than every link collection.
- Give links clear, descriptive text.
- Avoid opening links in new tabs without a good reason.
- Use `rel="noopener"` when explicitly opening an untrusted destination with `target="_blank"`; consider `noreferrer` only when referrer suppression is intended.
- Write alternative text based on the image's purpose and context.
- Use empty `alt` for purely decorative images.
- Include image dimensions to help reserve layout space.
- Use `srcset` and `sizes` for resolution switching, and `picture` for art direction or format selection.
- Lazy-load non-critical offscreen media, not indiscriminately every image.
- Provide captions for video content when needed.
- Use iframe sandboxing and permissions deliberately.

## 6. Practical Examples

### Example 1: A semantic article page

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Building Better Interfaces</title>
  </head>
  <body>
    <header>
      <a href="/">Engineering Journal</a>
      <nav aria-label="Primary navigation">
        <a href="/articles">Articles</a>
        <a href="/topics">Topics</a>
      </nav>
    </header>

    <main>
      <article>
        <header>
          <h1>Building Better Interfaces</h1>
          <p>Practical principles for frontend developers.</p>
        </header>

        <figure>
          <img
            src="/images/interface-workspace.jpg"
            alt="A designer reviewing a web interface on a laptop"
            width="1200"
            height="675"
          />
          <figcaption>Interface design is an iterative process.</figcaption>
        </figure>

        <section>
          <h2>Start with structure</h2>
          <p>Choose elements based on the meaning of the content.</p>
        </section>

        <section>
          <h2>Explore further</h2>
          <ul>
            <li><a href="/html">HTML fundamentals</a></li>
            <li><a href="/css">CSS layout</a></li>
          </ul>
        </section>
      </article>
    </main>

    <footer>
      <p>© 2026 Engineering Journal</p>
    </footer>
  </body>
</html>
```

### Example 2: A responsive image with art direction

```html
<picture>
  <source
    media="(max-width: 640px)"
    srcset="/images/product-portrait.webp"
    type="image/webp"
  />
  <source
    srcset="/images/product-landscape.webp"
    type="image/webp"
  />
  <img
    src="/images/product-landscape.jpg"
    alt="A compact camera displayed on a wooden table"
    width="1200"
    height="800"
  />
</picture>
```

### Example 3: A video with captions

```html
<figure>
  <video controls width="960" poster="/images/course-poster.jpg">
    <source src="/media/course-intro.mp4" type="video/mp4" />
    <track
      kind="captions"
      src="/captions/course-intro-en.vtt"
      srclang="en"
      label="English"
      default
    />
    Your browser does not support embedded video.
  </video>
  <figcaption>Introduction to the course.</figcaption>
</figure>
```

## 7. Interview Questions and Answers

### Foundational questions
**1. What is semantic HTML?**

Semantic HTML uses elements according to the meaning and purpose of their content. Examples include `nav`, `main`, `article`, and `footer`. It makes document structure more understandable to developers, browsers, and assistive technologies.

**2. What is the difference between `strong` and `b`?**

`strong` indicates strong importance, seriousness, or urgency. `b` draws attention without adding that importance. Their default visual styles may be similar, but their meanings differ.

**3. What is the difference between `em` and `i`?**

`em` represents stress emphasis that can affect sentence meaning. `i` represents text in an alternate voice or mood, a technical term, or another idiomatic distinction without necessarily adding emphasis.

**4. What is the difference between `ul` and `ol`?**

`ul` represents a list where item order is not important. `ol` represents a list where sequence or ranking matters.

**5. What is the purpose of the `figure` and `figcaption` elements?**

`figure` represents self-contained content such as an image, diagram, or code example. `figcaption` provides its caption or legend.

### Applied understanding questions
**6. What is the difference between `section`, `article`, and `div`?**

A `section` groups thematically related content, an `article` represents self-contained content that can stand independently, and a `div` is a generic container without inherent semantic meaning.

**7. What is the purpose of the `main` element?**

It identifies the dominant content of the document, excluding repeated content such as site-wide navigation and footer regions. A typical page has one visible `main` element.

**8. Can a page have multiple `header` and `footer` elements?**

Yes. They can belong to the page or to individual sectioning content such as an article. Their meaning depends on their context.

**9. What is the difference between an absolute and a relative URL?**

An absolute URL identifies a resource with a full URL, including its scheme and host. A relative URL is resolved against the current document's base URL.

**10. What does `target="_blank"` do?**

It requests that the linked resource open in a new browsing context, commonly a new tab or window. Browser settings determine the exact behavior.

**11. Why use `rel="noopener"` with a new-tab link?**

It prevents the opened page from accessing the originating page through `window.opener`. Modern browsers generally apply noopener behavior to `target="_blank"` by default, but explicitly declaring it can make intent clear.

**12. What is the purpose of the `alt` attribute?**

It provides a text alternative for an image when the image cannot be perceived or is unavailable. Its content should communicate the image's purpose in context. Decorative images generally use an empty `alt`.

### Layout, rendering and debugging questions
**13. What is the difference between `srcset` and `picture`?**

`srcset` provides candidate image resources, commonly for resolution switching. `picture` allows the author to define different sources based on media conditions or supported formats, making it useful for art direction and format selection.

**14. What is the purpose of the `sizes` attribute?**

It tells the browser the expected rendered slot width for an image under specified media conditions. The browser combines this information with width-descriptor candidates in `srcset) to select a suitable resource.

**15. When should you use `loading="lazy"`?**

Use it for images or iframes that are not immediately needed, often those below the initial viewport. Avoid delaying critical above-the-fold images that may determine the page's LCP.

**16. What is the difference between captions and subtitles?**

Captions include dialogue and relevant non-speech audio information, such as sound effects or speaker identification. Subtitles generally represent dialogue, often as a transcription or translation. Exact usage can vary by context and platform.

**17. Why should a video include dimensions or a poster?**

Dimensions help establish the media display area and reduce unexpected layout shifts. A poster provides a representative preview before playback begins.

### Architecture and scenario questions
**18. When should you use a `div` instead of a semantic element?**

Use `div` when a generic grouping is needed for styling or scripting and no semantic element accurately represents the content. Semantic elements should express genuine meaning, not be used merely to avoid generic containers.

**19. A decorative icon is announced as an image by a screen reader. How would you fix it?**

If the icon adds no information and is not interactive, use an empty alternative such as `alt=""` for an image or an appropriate hidden-from-accessibility-tree treatment for an inline decorative graphic. If it communicates meaning or performs an action, provide an accessible name through the correct native control and labeling pattern.

**20. A page loads slowly because it contains many large images. What HTML-level improvements would you consider?**

Use appropriately sized image assets, responsive candidates with `srcset` and `sizes`, suitable modern formats, explicit dimensions, and lazy loading for non-critical offscreen images. Do not lazy-load the likely LCP image without measurement. Use performance tooling to verify the result.

**21. Why is wrapping an entire card in an anchor sometimes problematic?**

The anchor's content model does not allow nested interactive descendants such as another link or button. Nested interactions create invalid or confusing behavior. Structure the card so each interactive action has a distinct, valid boundary.

**22. Does semantic HTML guarantee accessibility?**

No. Semantic HTML provides native roles, relationships, and behavior, but the page can still have poor labels, missing alternatives, inaccessible interactions, contrast problems, or keyboard traps. Accessibility requires broader design, implementation, and testing.

## 8. Practical Exercises

1. Create a technical article page using `header`, `nav`, `main`, `article`, `section`, `aside`, and `footer` where each element has a genuine semantic purpose.
2. Add a heading hierarchy with at least three levels. Make sure the hierarchy reflects the content rather than visual size.
3. Write examples using `strong`, `em`, `code`, `blockquote`, `q`, `del`, and `ins`.
4. Build unordered, ordered, and description lists for a course outline.
5. Create links to another page, a section on the current page, an email address, and a downloadable PDF.
6. Add an informative image, a decorative image, and a figure with a caption. Explain the alternative text choice for each.
7. Create a responsive image example using `srcset` and `sizes`, then create an art-directed image using `picture`.
8. Embed an audio clip and a video with native controls, a poster, and a captions track. Add an iframe with a descriptive title and appropriate loading behavior.

## 9. Key Takeaways

- Semantic HTML expresses the meaning and purpose of content, not merely its appearance.
- Headings create a hierarchy; paragraphs, lists, emphasis, and quotations describe different kinds of text.
- Use structural elements such as `main`, `nav`, `article`, and `section` only when their meaning fits.
- Use anchors for navigation and provide clear link text.
- Alternative text depends on an image's purpose in context; decorative images generally use empty `alt`.
- Use `srcset` and `sizes` for resolution switching and `picture` for art direction or format selection.
- Native audio and video elements support browser playback controls and multiple source candidates.
- Captions and meaningful alternatives make media more usable.
- Semantic HTML is a foundation for accessibility, not a substitute for accessibility testing.

---

[← Previous: HTML Fundamentals and Document Structure](01-html-fundamentals-and-document-structure.md) · [Back to HTML & CSS](../README.md) · [Next: CSS Fundamentals, Selectors and Cascade](03-css-fundamentals-selectors-and-cascade.md)
