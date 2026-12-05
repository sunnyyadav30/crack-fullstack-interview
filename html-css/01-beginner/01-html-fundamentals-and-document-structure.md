# Chapter 01: HTML Fundamentals and Document Structure

## Introduction

HTML (HyperText Markup Language) is the standard markup language used to describe the structure and meaning of documents on the Web. A browser parses HTML to construct a document tree, which other browser subsystems use to render content and expose it to scripts and assistive technologies.

HTML is not a programming language: it does not provide general-purpose control flow or computation. Instead, it gives content a structured meaning through elements, attributes, and relationships.

This chapter establishes the foundation for every later HTML and CSS topic: how an HTML document is written, how elements are nested, what the browser does with the source, and how to create a valid, maintainable page skeleton.

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain what HTML is and how it differs from CSS and JavaScript.
- Distinguish tags, elements, attributes, and content.
- Understand parent-child and sibling relationships in markup.
- Explain the purpose of the doctype, `html`, `head`, and `body` elements.
- Build a well-formed HTML document using modern HTML syntax.
- Explain how the browser parses HTML and constructs the DOM.
- Recognize void elements, character references, and common markup errors.
- Inspect and validate an HTML document during development.

## 1. HTML Foundations

### 1.1 What is HTML?

HTML stands for **HyperText Markup Language**.

- **HyperText** refers to text that can link to other documents or resources.
- **Markup** means annotating content with elements that describe its structure and meaning.
- **Language** refers to a defined syntax and vocabulary understood by browsers and other tools.

HTML describes *what content is and how it is organized*. CSS describes how that content should look. JavaScript adds behavior and application logic.

| Technology | Primary responsibility | Example |
|---|---|---|
| HTML | Structure and meaning | A heading, navigation, form, article |
| CSS | Presentation and layout | Color, spacing, typography, responsive grid |
| JavaScript | Behavior and logic | Form interactions, fetching data, updating UI |

A useful mental model is:

```text
HTML        → Structure and meaning
CSS         → Presentation
JavaScript  → Behavior
```

The three technologies work together, but they have different responsibilities. Good frontend engineering starts with meaningful HTML rather than using generic elements for everything and trying to repair the structure with CSS or JavaScript.

### 1.2 What is an HTML tag?

A tag is the markup syntax that identifies the beginning or end of an element.

```html
<h1>Welcome to the Web</h1>
```

- `<h1>` is the start tag.
- `</h1>` is the end tag.
- `Welcome to the Web` is the text content.
- The complete construct is an HTML element.

### 1.3 Tag vs element vs attribute

These terms are related but not interchangeable.

```html
<a href="https://example.com" target="_blank">Visit Example</a>
```

- **Tag:** `<a>` or `</a>`.
- **Element:** the complete anchor element, including its content.
- **Attribute:** `href` and `target` provide additional information about the element.
- **Attribute value:** `https://example.com` and `_blank`.

Attributes are written in the start tag. In normal HTML authoring, use quoted values, lowercase element and attribute names for consistency, and avoid duplicate attributes.

### 1.4 Basic HTML document

A minimal modern HTML page looks like this:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Page</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <p>This is my first HTML document.</p>
  </body>
</html>
```

Important parts:

| Part | Purpose |
|---|---|
| `<!doctype html>` | Requests standards mode in modern browsers |
| `<html lang="en">` | Root element; declares the document language |
| `<head>` | Contains document metadata and resource references |
| `<meta charset="UTF-8">` | Declares the character encoding |
| Viewport meta | Helps the page use the device viewport appropriately |
| `<title>` | Names the document, commonly shown in the browser tab |
| `<body>` | Contains the document's rendered content |

The doctype is a declaration, not an HTML element. In modern HTML, the short form `<!doctype html>` is used.

### 1.5 The `html`, `head`, and `body` elements

The `html` element is the root of the document. It contains the `head` and `body` elements.

**The head**

The `head` contains metadata about the document and references to resources. Typical children include:

- `title`: document title.
- `meta`: metadata such as character encoding and description.
- `link`: relationships to external resources such as stylesheets and icons.
- `style`: embedded CSS.
- `script`: scripts, subject to loading and execution behavior.

The head is not a place for page content such as headings, paragraphs, or navigation.

**The body**

The `body` contains the document content: headings, paragraphs, links, images, forms, tables, and semantic page regions.

### 1.6 Elements and nesting

HTML elements form a hierarchy. An element inside another element is its descendant; an immediate nested element is its child.

```html
<main>
  <article>
    <h1>HTML Basics</h1>
    <p>HTML gives content structure.</p>
  </article>
</main>
```

Relationships:

- `main` is the parent of `article`.
- `article` is a child of `main`.
- `h1` and `p` are siblings.
- `h1` is a descendant of both `article` and `main`.

Correct nesting is important because the browser constructs a tree from the markup. Misnested tags can trigger parser error recovery and produce a DOM different from what the author intended.

### 1.7 Void elements

Most HTML elements have a start tag and an end tag. **Void elements** cannot contain child content and do not have end tags.

Common examples:

```html
<img src="/images/logo.png" alt="Company logo" />
<br />
<hr />
<input type="email" name="email" />
<meta charset="UTF-8" />
<link rel="stylesheet" href="/styles.css" />
```

Common void elements include `area`, `base`, `br`, `col`, `embed`, `hr`, `img`, `input`, `link`, `meta`, `source`, `track`, and `wbr`.

The trailing slash is permitted in HTML syntax but does not make a void element more valid; it is not an XML-style self-closing mechanism for ordinary HTML elements. Do not write an end tag for a void element.

### 1.8 Text and character references

Some characters have special meaning in HTML syntax. Character references allow them to be represented as text.

| Character | Common reference |
|---|---|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |
| `"` | `&quot;` |
| Non-breaking space | `&nbsp;` |

Example:

```html
<p>Use &lt;section&gt; to represent a thematic section.</p>
```

Use character references when needed to avoid confusing text with markup. For ordinary Unicode text, UTF-8 is the recommended document encoding.

## 2. Authoring Reliable Documents

### 2.1 HTML is forgiving, but that does not make invalid markup a good practice

Browsers are designed to parse imperfect HTML and recover from many errors. This resilience is essential for the Web, where documents come from many sources.

However, parser recovery can create surprising structures. For example, a missing end tag or invalid nesting can cause elements to be implicitly closed or moved in the resulting DOM.

Therefore:

- Write explicit, correctly nested markup.
- Close non-void elements intentionally.
- Do not rely on browser error recovery as an authoring technique.
- Validate documents and inspect the DOM when behavior is unexpected.

### 2.2 HTML comments

Comments are ignored as rendered content and can help explain non-obvious markup.

```html
<!-- Primary page content begins here -->
<main>
  <h1>Product catalogue</h1>
</main>
```

Do not put secrets, credentials, private data, or security-sensitive implementation details in comments. The HTML source is delivered to the client and can be inspected.

### 2.3 Global attributes

Global attributes can be used on most HTML elements.

| Attribute | Purpose |
|---|---|
| `id` | Identifies an element uniquely within the document |
| `class` | Assigns one or more reusable class names |
| `title` | Provides advisory information |
| `lang` | Declares the language of an element's content |
| `dir` | Sets text direction |
| `hidden` | Indicates that an element is not currently relevant for rendering |
| `tabindex` | Influences focus navigation and programmatic focus |
| `data-*` | Stores custom data associated with an element |

Example:

```html
<article id="release-notes" class="content-card" lang="en">
  <h2>Release notes</h2>
  <p data-version="2.4">Version 2.4 is now available.</p>
</article>
```

Use `id` for a unique document identifier and `class` for reusable grouping and styling. Avoid using `tabindex` casually: changing the natural keyboard order can make navigation confusing. Accessibility patterns are covered in depth in the Web Accessibility section.

### 2.4 The role of the DOM

The **Document Object Model (DOM)** is a programming interface representing a document as a tree of nodes and objects. It is not simply the original HTML source copied into memory.

When a browser parses HTML, it creates and updates DOM nodes. Scripts can later inspect and modify that structure.

Example source:

```html
<body>
  <main>
    <h1>Welcome</h1>
    <p>Learn HTML.</p>
  </main>
</body>
```

Simplified tree:

```mermaid
flowchart TD
    D[Document]
    D --> H[html]
    H --> HD[head]
    H --> B[body]
    B --> M[main]
    M --> H1[h1: Welcome]
    M --> P[p: Learn HTML.]
```

Important distinctions:

- **HTML source** is the serialized markup delivered or authored.
- **DOM** is the parsed, in-memory document tree.
- **Elements** are one kind of DOM node; text and comments are nodes too.
- The DOM can change after parsing, so the live DOM may differ from the original response source.

### 2.5 HTML parsing at a high level

The HTML parser processes a stream of characters and builds a document tree. At a simplified level:

1. The browser receives HTML bytes.
2. Bytes are decoded using the document's character encoding.
3. The tokenizer identifies tokens such as start tags, end tags, comments, and text.
4. The tree builder processes tokens according to parsing rules and inserts or adjusts nodes.
5. The resulting DOM becomes available to browser features and scripts as parsing progresses.

The real HTML parsing algorithm has defined tokenizer states and tree-construction insertion modes. It includes error-recovery rules and special handling for elements such as tables and scripts.

```mermaid
flowchart TD
    A[HTML response bytes] --> B[Character decoding]
    B --> C[Tokenizer]
    C --> D[HTML tokens]
    D --> E[Tree builder]
    E --> F[DOM tree]
    F --> G[Style, layout and rendering pipeline]
```

This is a conceptual overview, not a strict timeline for every browser subsystem. Stylesheets and scripts can influence parsing and rendering behavior; those details are explored in later chapters.

### 2.6 Character encoding and language

Use UTF-8 and declare it early in the document head:

```html
<head>
  <meta charset="UTF-8" />
  <title>International Content</title>
</head>
```

The root language should describe the primary language of the document:

```html
<html lang="en">
```

For a page primarily written in Hindi, for example, use `lang="hi"`. Language metadata helps browsers and assistive technologies process text appropriately. A section written in another language can declare its own `lang` value.

### 2.7 A maintainable starter template

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta
      name="description"
      content="A practical introduction to HTML document structure."
    />
    <title>HTML Fundamentals</title>
    <link rel="icon" href="/favicon.ico" />
    <link rel="stylesheet" href="/styles.css" />
  </head>
  <body>
    <header>
      <a href="/">Learning Hub</a>
    </header>

    <main>
      <h1>HTML Fundamentals</h1>
      <p>Start with a meaningful document structure.</p>
    </main>

    <footer>
      <p>© 2026 Learning Hub</p>
    </footer>
  </body>
</html>
```

This example introduces some semantic elements that will be studied in the next chapter. The focus here is the document skeleton and separation of metadata from page content.

## 3. Browser Parsing and Document Behavior

### 3.1 The browser does not merely display HTML text

A browser interprets HTML according to a standardized parsing algorithm. The parser handles tokenization, tree construction, insertion modes, and error recovery.

Consider:

```html
<p>First paragraph
<p>Second paragraph
```

In HTML, a paragraph start tag can implicitly close an open paragraph in certain parsing contexts. The resulting DOM contains two paragraph elements, even though the source did not contain explicit closing tags.

This does not mean omitting end tags is always a good style. Explicit markup is easier to review, maintain, and reason about.

### 3.2 Source DOM versus live DOM

The browser's developer tools often provide two useful views:

- **View Page Source** shows the received HTML source (subject to how the browser exposes it).
- **Elements/Inspector panel** shows the current live DOM, which may have been changed by scripts and parser behavior.

This difference is useful when debugging:

- A server rendered an element but a script later removed it.
- Client-side code inserted additional nodes.
- Invalid source markup was repaired by the parser.
- The DOM differs from the original HTML response.

### 3.3 DOM tree and accessibility tree

The DOM represents document nodes and relationships. Browsers also expose an accessibility tree, which presents information to assistive technologies using platform accessibility APIs.

Semantic HTML generally gives browsers stronger information about the role and purpose of content than generic containers alone.

For example, a native `<button>` communicates button semantics and has built-in interaction behavior. A `<div>` styled to look like a button does not automatically gain those properties.

Detailed accessible names, roles, states, keyboard interaction, and ARIA usage are covered in the Web Accessibility section. The practical rule here is to prefer native HTML elements that already express the intended meaning.

### 3.4 HTML parsing and scripts: an initial mental model

Scripts can affect parsing depending on how they are included.

```html
<script src="/app.js"></script>
<script defer src="/deferred.js"></script>
<script async src="/analytics.js"></script>
```

At a high level:

- A classic script without `async` or `defer` can pause HTML parsing while it is fetched and executed.
- A classic `defer` script is fetched in parallel and executes after parsing has completed, before the `DOMContentLoaded` event.
- A classic `async` script is fetched in parallel and executes as soon as it is ready; execution order is not guaranteed relative to other async scripts.

Module scripts have their own loading and execution rules and are deferred by default. These are important browser behaviors, but JavaScript execution, modules, and event timing are explored in the JavaScript section.

### 3.5 Standards mode and quirks mode

The doctype tells the browser to use standards mode for modern HTML documents.

Without a proper doctype, browsers may enter quirks mode or limited-quirks mode for compatibility with old documents. These modes can change layout behavior, so modern documents should begin with:

```html
<!doctype html>
```

The doctype does not select an HTML version such as HTML5 in the way older doctypes did. It is the modern standards-mode declaration.

## 4. Engineering Quality and Debugging

### 4.1 HTML is a living standard

Modern HTML evolves as a living standard rather than as a sequence of isolated versions that developers must manually select with a version attribute.

Practical implications:

- Use current, interoperable HTML features.
- Check compatibility when adopting newer features.
- Prefer platform primitives over custom behavior when a native element fits.
- Validate markup and test behavior in supported browsers.
- Avoid obsolete presentational elements and attributes.

### 4.2 HTML correctness is more than syntax

A page can parse and render while still being poorly engineered.

Evaluate markup across several dimensions:

| Dimension | Engineering question |
|---|---|
| Syntax | Does the document parse as intended? |
| Semantics | Does each element express the correct meaning? |
| Structure | Is the hierarchy understandable and predictable? |
| Metadata | Are encoding, language, title, and viewport configured? |
| Maintainability | Can another developer understand and safely modify it? |
| Interoperability | Does it behave consistently in supported browsers? |
| Accessibility | Can users and assistive technologies understand and operate it? |

Validation can catch structural and conformance errors, but it cannot prove that a page is usable, accessible, secure, or visually correct.

### 4.3 Debugging workflow

When an HTML page behaves unexpectedly:

1. Inspect the network response to confirm the HTML actually delivered by the server.
2. Compare the response source with the live DOM.
3. Inspect the element hierarchy and computed properties in browser developer tools.
4. Check the console for parsing-related or script errors.
5. Validate the document to identify conformance issues.
6. Reduce the markup to a minimal reproduction.
7. Test in the browsers and assistive technologies relevant to the product.

Useful tools include browser Developer Tools, the Elements/Inspector panel, View Source, and the Nu HTML Checker.

### 4.4 Common mistakes

| Mistake | Why it is a problem | Better approach |
|---|---|---|
| Missing or incorrect doctype | Can trigger quirks behavior | Start with `<!doctype html>` |
| Missing `lang` | Language may be misidentified | Set an accurate language on `html` |
| Missing character encoding | Text may be decoded incorrectly | Declare UTF-8 early |
| Putting page content in `head` | Violates the intended document structure | Put visible content in `body` |
| Incorrect nesting | Parser recovery may change the DOM | Nest elements according to their content model |
| Closing void elements | Creates invalid or confusing markup | Do not write end tags for void elements |
| Using generic elements for everything | Loses native meaning and behavior | Choose elements based on purpose |
| Treating source and DOM as identical | Makes debugging harder | Inspect both when needed |
| Putting secrets in comments | Source is visible to clients | Keep secrets on trusted server-side systems |
| Using obsolete presentational markup | Mixes structure and presentation | Use semantic HTML and CSS |

## 5. Best Practices

- Begin every document with `<!doctype html>`.
- Set the document language with the `lang` attribute.
- Declare UTF-8 character encoding early in `head`.
- Give every page a useful, descriptive `title`.
- Keep metadata and resource references in `head`.
- Keep page content in `body`.
- Use lowercase names and consistent indentation.
- Quote attribute values consistently.
- Nest elements correctly and avoid duplicate attributes.
- Use native elements according to their intended meaning.
- Keep HTML responsible for content structure and CSS responsible for presentation.
- Validate markup during development, but also test actual browser behavior.

## 6. Practical Examples

### Example 1: A simple article document

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Why HTML Matters</title>
  </head>
  <body>
    <main>
      <article>
        <h1>Why HTML Matters</h1>
        <p>HTML gives web content a meaningful structure.</p>
      </article>
    </main>
  </body>
</html>
```

### Example 2: Inspecting the DOM with JavaScript

```html
<h1 id="page-title">Original title</h1>

<script>
  const heading = document.querySelector("#page-title");
  console.log(heading.textContent);

  heading.textContent = "Updated title";
</script>
```

The source contains “Original title”, while the live DOM displays “Updated title” after the script executes. This illustrates why the DOM is a mutable representation rather than a frozen copy of the source.

## 7. Interview Questions and Answers

### Foundational questions
**1. What is HTML?**

HTML is a markup language used to define the structure and meaning of web documents. Browsers parse HTML into a document tree that can be styled, rendered, and manipulated.

**2. Is HTML a programming language?**

No. HTML is a declarative markup language. It describes document structure and semantics but does not provide general-purpose computation, loops, or conditional execution.

**3. What is the difference between a tag and an element?**

A tag is the syntax such as `<p>` or `</p>`. An element is the complete construct, including its tags and content where applicable.

**4. What are HTML attributes?**

Attributes provide additional information or configuration for an element. They appear in the start tag, such as `href` on an anchor or `lang` on the root HTML element.

**5. What is the purpose of the doctype?**

The modern `<!doctype html>` declaration tells browsers to use standards mode. It is not an element and does not act as a conventional HTML version selector.

**6. What is the difference between `head` and `body`?**

The `head` contains document metadata and resource references. The `body` contains the document's page content.

### Applied understanding questions
**7. What is a void element? Give examples.**

A void element cannot contain child content and has no end tag. Examples include `img`, `input`, `br`, `hr`, `meta`, and `link`.

**8. What is the difference between an element's parent, child, and sibling?**

A parent directly contains another element. A child is directly contained by a parent. Siblings share the same immediate parent.

**9. What is the purpose of the `lang` attribute?**

It declares the language of an element's content. Setting it on `html` establishes the default language for the document and helps browsers and assistive technologies process content appropriately.

**10. What is the DOM?**

The DOM is the browser's object-based representation of a document. It models the document as nodes in a tree and provides APIs through which scripts and browser features can inspect or modify it.

**11. Why should UTF-8 be declared in an HTML document?**

The browser needs to decode document bytes into characters. Declaring UTF-8 ensures the document is interpreted using the intended encoding and supports a broad range of writing systems and symbols.

**12. Does the browser display invalid HTML exactly as written?**

Not necessarily. Browsers follow defined parsing and error-recovery rules. Invalid or misnested markup can result in a DOM structure different from the source.

### Layout, rendering and debugging questions
**13. How does a browser convert HTML into the DOM?**

The browser decodes the response bytes, tokenizes the character stream into HTML tokens, and processes those tokens through the tree builder to construct a document tree. The parser applies defined insertion modes and recovery rules.

**14. What is the difference between HTML source and the live DOM?**

The source is the markup received or authored. The live DOM is the current in-memory document representation. Parsing recovery and script-driven mutations can make the live DOM differ from the original source.

**15. Why can a classic script block HTML parsing?**

A classic script may need to execute at a point where the document is still being parsed. The parser can pause while the script is fetched and executed because the script may inspect or modify the document. `defer` and `async` change the loading and execution behavior.

**16. What is quirks mode?**

Quirks mode is a legacy browser compatibility mode that emulates certain historical layout behaviors. A modern doctype declaration helps ensure the document uses standards mode.

### Architecture and scenario questions
**17. A heading appears in the browser but is missing from View Page Source. What might explain this?**

Client-side JavaScript may have inserted the heading after the initial HTML was loaded. View Page Source generally reflects the response source, while the Elements panel displays the current DOM. Inspect the network response and live DOM to confirm.

**18. The browser displays unexpected nesting even though the source looks correct. How would you debug it?**

Inspect the live DOM, validate the source, and check for invalid nesting or elements whose parsing rules trigger implicit closure or special tree construction. Reduce the markup to a minimal example and compare the source with the parsed tree.

**19. Why is semantic HTML valuable even before adding CSS?**

Semantic elements express purpose and relationships independently of visual styling. This improves document structure, gives browsers and assistive technologies useful information, and makes code easier to maintain.

**20. Can HTML validation guarantee that a page is correct?**

No. Validation checks conformance to HTML rules, but it cannot guarantee good semantics, accessibility, security, usability, browser compatibility, or correct application behavior. Validation is one part of a broader testing process.

## 8. Practical Exercises

1. Create a valid HTML document with a doctype, language, UTF-8 declaration, viewport metadata, title, and body.
2. Build a simple profile page using headings, paragraphs, and a list. Do not add CSS.
3. Add a link and an image. Use appropriate attribute values and meaningful alternative text for the image.
4. Create a nested structure with `main`, `article`, a heading, and paragraphs. Draw its DOM tree.
5. Add a comment and demonstrate character references for `<`, `>`, and `&`.
6. Inspect your page in browser Developer Tools. Compare View Page Source with the live DOM.
7. Deliberately introduce a nesting error, observe the resulting DOM, and then fix the markup.
8. Validate your document with the Nu HTML Checker and resolve the reported errors.

## 9. Key Takeaways

- HTML describes document structure and semantics; CSS handles presentation and JavaScript handles behavior.
- Tags are markup syntax; elements are the complete document constructs; attributes configure elements.
- A modern HTML document uses a doctype, a root `html` element, metadata in `head`, and content in `body`.
- Correct nesting matters because browsers construct a tree from the markup.
- Void elements do not have end tags.
- The DOM is a parsed, mutable representation of the document, not simply the original source.
- Browsers recover from many markup errors, but relying on recovery makes applications harder to reason about.
- Good HTML is valid, semantic, maintainable, and tested in real browser environments.

---

[← Back to HTML & CSS](../README.md) · [Next: Semantic HTML, Text, Links and Media](02-semantic-html-text-links-and-media.md)
