# Chapter 01: Introduction to Web Accessibility and WCAG

## Learning Objectives

By the end of this chapter, you should be able to:

- Explain web accessibility and why it is a core quality attribute of a web product.
- Describe how people with different permanent, temporary, and situational disabilities interact with websites.
- Distinguish accessibility, usability, and inclusive design.
- Explain the POUR principles: Perceivable, Operable, Understandable, and Robust.
- Navigate the structure of the Web Content Accessibility Guidelines (WCAG).
- Explain WCAG conformance levels A, AA, and AAA.
- Recognize common accessibility failures and connect them to relevant WCAG principles.
- Explain how semantic HTML is exposed through a browser's accessibility tree to assistive technology.
- Apply an accessibility-first approach when designing and reviewing a feature.
- Identify what automated accessibility tools can and cannot prove.

## 1. What Is Web Accessibility?

### 1.1 Definition

**Web accessibility is the practice of designing and developing websites and web applications so that people with disabilities can perceive, understand, navigate, interact with, and contribute to the web.**

A website is not accessible merely because it loads, looks correct, or works with a mouse. People use different ways to access digital content. Some use a screen reader to hear information, a keyboard or switch device instead of a mouse, magnification to inspect a small portion of a page, captions to understand video, or voice control to activate interface elements.

Accessibility means that information and functionality remain available through different interaction and presentation modes.

Consider a shopping application with a product image, price, color selector, quantity control, and Add to cart button. A sighted mouse user might complete the task by looking at the page and clicking controls. A keyboard user needs to reach every control, understand which control has focus, choose a value, and activate the action. A screen-reader user needs meaningful names and relationships for the controls, as well as useful feedback after adding the item.

The product's core task is the same. The interaction must not depend on one particular sensory ability or input device.

### 1.2 Accessibility is a product quality attribute

Accessibility is often incorrectly treated as a final visual polish task or a special requirement handled after implementation. In practice, it affects product architecture and everyday engineering decisions:

- **Content:** Is information available as text or an equivalent alternative?
- **Structure:** Can a user understand the page's sections and relationships?
- **Interaction:** Can every important operation be performed without a pointer?
- **Feedback:** Can users understand errors, loading states, and successful actions?
- **Compatibility:** Do browsers and assistive technologies receive the semantics they need?
- **Resilience:** Does the interface remain usable when users zoom, change contrast settings, or use alternative input methods?

Accessibility defects can block a user from completing a core workflow. A checkout that cannot be completed by keyboard is not merely inconvenient; it prevents a user from purchasing. A form whose errors are only indicated by red borders may leave some users unable to identify and correct the problem.

A useful engineering principle is:

> Accessibility is part of whether a feature works, not an optional enhancement to how it looks.

### 1.3 Accessibility, usability, and inclusive design

These ideas are related, but they are not interchangeable.

| Concept | Main concern | Example |
|---|---|---|
| Accessibility | Can people with disabilities perceive and operate the product? | A form can be completed using a keyboard and its labels and errors are exposed to assistive technology. |
| Usability | Can people use the product effectively and efficiently? | The form has clear instructions and a predictable sequence. |
| Inclusive design | Does the design account for a broad range of human needs and contexts? | The form supports different languages, input methods, reading abilities, and device constraints. |

A usable interface is not automatically accessible. For example, a drag-and-drop upload area may be easy for a mouse user but impossible for someone who cannot perform dragging movements. An accessible alternative such as a standard file picker can preserve the same task.

Accessibility often improves usability for everyone. Captions help people in noisy environments, keyboard shortcuts can help power users, and clear form errors reduce mistakes for all users. These broader benefits are valuable, but accessibility should not be justified only by benefits to non-disabled users. People with disabilities are users in their own right.

## 2. Understanding Disability and Different Ways of Interacting

### 2.1 Disability is not one condition

Disability includes a wide range of experiences. A developer should not assume that all users with the same disability interact with a product in the same way.

A useful way to reason about accessibility is to consider the interaction barrier rather than trying to guess a user's diagnosis.

| Broad area | Examples of barriers | Possible access needs |
|---|---|---|
| Visual | Cannot see content, low vision, limited color perception, sensitivity to glare | Screen readers, magnification, high contrast, text alternatives, scalable layouts |
| Auditory | Cannot hear audio or has difficulty hearing speech | Captions, transcripts, visual notifications, text alternatives |
| Motor / physical | Limited dexterity, tremor, paralysis, fatigue, difficulty with precise movement | Keyboard access, switch access, voice control, larger targets, alternatives to dragging |
| Cognitive / learning | Difficulty with memory, attention, language processing, or complex instructions | Clear language, predictable navigation, reduced cognitive load, consistent help |
| Neurological | Motion sensitivity, seizure triggers, migraines, sensory overload | Reduced motion, control over animation, avoidance of flashing content |
| Speech | Difficulty producing speech or using voice input | Non-voice interaction alternatives, text-based controls |

These categories overlap. A person may have multiple disabilities, and access needs can change over time.

### 2.2 Permanent, temporary, and situational limitations

Accessibility is not relevant only to a small, fixed group of people. The same barrier can affect people in different circumstances.

- **Permanent:** A person has a long-term disability, such as being blind or having a limb difference.
- **Temporary:** A person has a short-term limitation, such as a broken arm, an eye injury, or temporary hearing loss.
- **Situational:** The environment creates a limitation, such as bright sunlight on a phone screen, a noisy train, or holding a child while using a device.

For example, captions are essential for many Deaf and hard-of-hearing users. They are also useful when a person cannot play audio in a shared office or is watching a video in a noisy environment.

These situations are not identical experiences. They demonstrate why designing for varied interaction needs makes products more resilient.

### 2.3 Input and output modalities

A web interface commonly assumes visual output and pointer input. The web platform supports many alternatives.

**Input modalities** include:

- Mouse, trackpad, and touch.
- Keyboard.
- Switch devices that emulate keyboard actions.
- Voice control.
- Eye tracking and other assistive input systems.

**Output modalities** include:

- Visual presentation.
- Screen-reader speech.
- Braille displays.
- Captions and transcripts.
- Magnified or reflowed content.

A control should communicate its purpose and state independently of visual appearance. A button that looks blue is not necessarily exposed as a button. A visually highlighted field is not necessarily announced as invalid. The browser needs meaningful programmatic information, not just pixels.

### 2.4 Accessibility starts with user tasks

A practical way to discover accessibility requirements is to describe a user task and ask what could prevent its completion.

Example: "A user needs to find a product, choose a size, and add it to the cart."

Ask:

1. Can the user locate the product information without relying on an image alone?
2. Can the user navigate to the size selector without a mouse?
3. Can the user determine which size is selected?
4. Can the user understand whether a size is unavailable?
5. Can the user activate Add to cart?
6. Is the result announced or otherwise made available?
7. Can the user recover if the action fails?

This task-based approach is more useful than checking a page for a few isolated attributes and declaring it accessible.

## 3. The POUR Principles

The Web Content Accessibility Guidelines organize their requirements around four principles: **Perceivable, Operable, Understandable, and Robust**. Together they are commonly called POUR.

The four principles describe the qualities an accessible experience must support. They are not four independent testing tools or a substitute for reviewing individual success criteria.

### 3.1 Perceivable

Information and user-interface components must be presentable to users in ways they can perceive.

A user cannot use information that is available only through a sensory channel they cannot access.

Examples:

- Provide text alternatives for meaningful images.
- Provide captions for prerecorded video with audio.
- Do not communicate meaning through color alone.
- Ensure text has sufficient contrast against its background.
- Allow content to be resized and reflowed without losing information or functionality.

**Failure example:** A form displays a red border around an invalid field but provides no text or programmatic indication that the field is invalid. Some users may not perceive the color difference, and assistive technology may not expose the error.

**Better approach:** Display a clear error message, identify the affected field, and expose the invalid state and error relationship programmatically.

### 3.2 Operable

User-interface components and navigation must be operable.

A user must be able to interact with the interface through an available input method. Pointer-only interactions can exclude keyboard, switch, and voice-control users.

Examples:

- Make functionality available from a keyboard.
- Provide a visible indication of keyboard focus.
- Avoid keyboard traps.
- Give users enough time to read and interact where timing is not essential.
- Avoid interaction patterns that require dragging when a simpler alternative is possible.

**Failure example:** A menu opens only on mouse hover. A keyboard user cannot open it, and a touch user may not have a hover state.

**Better approach:** Provide a real button to open and close the menu, support keyboard activation, expose its expanded state, and manage focus according to the interaction pattern.

### 3.3 Understandable

Information and the operation of the user interface must be understandable.

Users should be able to identify the language and purpose of content, predict how controls behave, and recover from input errors.

Examples:

- Use clear labels and instructions.
- Keep navigation and repeated controls consistent.
- Identify input errors and explain how to correct them.
- Identify the primary language of a page.
- Avoid changing context unexpectedly when a control receives focus.

**Failure example:** Selecting a value in a form immediately submits it and navigates away without warning. A user may not expect that a selection alone changes the page.

**Better approach:** Make the action predictable. If changing a selection triggers navigation, explain that behavior and provide an appropriate interaction mechanism.

### 3.4 Robust

Content must be robust enough to be interpreted reliably by browsers and assistive technologies.

The browser and assistive technology need a programmatically determinable understanding of the content: what an element is, what it is called, what state it is in, and how it relates to other content.

Examples:

- Use native HTML elements for their intended purpose.
- Give controls accessible names.
- Keep markup valid and avoid conflicting semantics.
- Use ARIA only when native HTML does not provide the required semantics.
- Test important experiences with actual browser and assistive-technology combinations.

**Failure example:** A developer creates a clickable div and styles it to look like a button. It may look correct, but it does not automatically provide native button keyboard behavior or button semantics.

**Better approach:** Use a button. The browser already knows its role, focus behavior, activation behavior, and disabled state.

### 3.5 A single feature can fail multiple principles

Consider an icon-only button that opens a search panel.

- If the icon has no accessible name, the purpose may not be perceivable.
- If it cannot receive keyboard focus or be activated by keyboard, it is not operable.
- If opening the panel moves focus unexpectedly, the interaction may be difficult to understand.
- If it is implemented with conflicting roles and states, assistive technology may not interpret it robustly.

POUR is a way to reason about quality. A single implementation decision can affect several principles.

## 4. Introduction to WCAG

### 4.1 What is WCAG?

**The Web Content Accessibility Guidelines (WCAG) are internationally recognized technical guidelines for making web content more accessible to people with disabilities.** They are developed by the World Wide Web Consortium (W3C), through its Web Accessibility Initiative (WAI).

WCAG provides testable success criteria. These criteria help teams evaluate web content consistently and define accessibility requirements.

WCAG is not:

- A JavaScript library.
- A browser feature that automatically makes a website accessible.
- A checklist that can be completed only by running an automated scanner.
- A visual design system.
- A guarantee that every individual user will have a perfect experience.

It is a technical standard that guides design, development, testing, procurement, and conformance evaluation.

### 4.2 WCAG versions and which one to learn

WCAG 2.0, 2.1, and 2.2 are members of the WCAG 2 family. WCAG 2.2 extends WCAG 2.1; it does not replace the earlier success criteria.

For this learning track, use **WCAG 2.2** as the primary practical reference. Organizations, laws, contracts, and procurement requirements may refer to different editions or specific conformance requirements. Always verify the exact requirement that applies to a product and jurisdiction.

WCAG 3 is a separate developing W3C effort and should not be treated as a replacement for WCAG 2.2 conformance requirements unless the relevant standards and policies explicitly say so.

Official references:

- [WCAG 2.2 Recommendation](https://www.w3.org/TR/WCAG22/)
- [W3C Web Accessibility Initiative: WCAG overview](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [What's New in WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/)

### 4.3 How WCAG is organized

WCAG has a hierarchy:

1. **Principles:** The four POUR principles.
2. **Guidelines:** Broad goals organized under the principles.
3. **Success criteria:** Specific, testable requirements.
4. **Sufficient techniques and advisory techniques:** Documented approaches that can help satisfy criteria. These techniques are informative examples, not the only possible conforming implementations.

For example:

- Principle: Perceivable.
- Guideline: Make content distinguishable.
- Success criterion: 1.4.3 Contrast (Minimum).
- Requirement: Text and images of text generally need a contrast ratio of at least 4.5:1, with defined exceptions such as large-scale text.

A success criterion describes the required outcome. A technique describes one way to achieve it. A team can use a different implementation if it still satisfies the success criterion.

### 4.4 Conformance levels: A, AA, and AAA

WCAG success criteria are assigned one of three conformance levels.

| Level | Meaning | Practical interpretation |
|---|---|---|
| A | Minimum level | Addresses basic barriers that can make content unusable for some users. |
| AA | Common target for products and policies | Includes Level A and AA criteria and addresses a broader range of significant barriers. |
| AAA | Highest level | Adds more demanding criteria; it is not generally practical or possible to satisfy every AAA criterion for all content. |

A conformance claim at Level AA means the page or full process satisfies all applicable Level A and Level AA success criteria. It does not mean that the page passes "most" of them or achieves an average score.

Many organizational accessibility policies and legal requirements use WCAG Level AA, but the applicable standard depends on the jurisdiction, sector, contract, and policy. Do not assume that one conformance level automatically satisfies every legal obligation.

### 4.5 Examples of WCAG 2.2 success criteria

The following examples illustrate how a technical requirement connects to implementation.

| Success criterion | Level | What it addresses |
|---|---:|---|
| 1.1.1 Non-text Content | A | Text alternatives for non-text content, subject to defined exceptions |
| 1.3.1 Info and Relationships | A | Structure and relationships must be programmatically determinable or available in text |
| 1.4.3 Contrast (Minimum) | AA | Minimum contrast for normal text and large-scale text |
| 2.1.1 Keyboard | A | Functionality must be operable through a keyboard interface, subject to defined exceptions |
| 2.4.7 Focus Visible | AA | Keyboard focus must be visible |
| 2.4.11 Focus Not Obscured (Minimum) | AA | A focused component must not be entirely hidden by author-created content |
| 2.5.7 Dragging Movements | AA | Functionality using dragging must have a single-pointer alternative unless an exception applies |
| 2.5.8 Target Size (Minimum) | AA | Pointer targets generally meet a minimum size or spacing requirement, subject to exceptions |
| 3.3.8 Accessible Authentication (Minimum) | AA | Authentication must not require a cognitive function test unless an exception applies |

These are examples, not a complete WCAG checklist. Always consult the normative success criterion for its exact wording, exceptions, and applicability.

### 4.6 What does WCAG conformance mean?

Conformance is more precise than saying "the website is accessible."

A WCAG conformance claim has scope and conditions. Among other requirements, WCAG conformance considers:

- **Full pages:** Conformance applies to complete web pages, not an isolated fragment presented as if it represented the whole page.
- **Complete processes:** If a sequence of pages is needed to complete a task, all pages in that process must conform at the claimed level.
- **Accessibility-supported ways of using technologies:** Content must work with technologies and user agents that support accessibility and are relied upon by users.
- **Non-interference:** Content that does not meet the claimed level must not prevent access to the rest of the page or process under the conditions described by WCAG.

For example, a checkout flow might include a cart, address form, payment step, confirmation page, and an embedded payment experience. Testing only the cart page does not establish conformance for the entire checkout process.

A conformance claim should identify the standard version, conformance level, scope, and any required supporting information. It should not be based solely on a tool's score.

## 5. Why Semantic HTML Matters to Accessibility

### 5.1 Visual appearance is not the same as meaning

Browsers render a visual interface, but assistive technologies do not simply inspect pixels. They rely on programmatic information exposed by the browser.

Compare:

~~~html
<div class="button" onclick="saveProfile()">Save profile</div>
~~~

with:

~~~html
<button type="button" onclick="saveProfile()">
  Save profile
</button>
~~~

Both can be styled to look identical. Their browser behavior is not identical.

A native button provides built-in semantics and interaction behavior:

- It is exposed with a button role.
- It can be reached using normal keyboard navigation.
- It supports keyboard activation.
- Its accessible name can be derived from its text content.
- It supports native disabled behavior through the disabled attribute.

The clickable div does not automatically provide those properties. A developer would have to recreate and maintain much of the behavior manually.

This leads to one of the most important accessibility practices:

> Prefer native HTML elements because they provide semantics and behavior that browsers and assistive technologies already understand.

ARIA can supplement or refine semantics, but it should not be the first tool used to imitate a native element.

### 5.2 A simplified browser accessibility pipeline

A browser maintains a document structure and exposes accessibility information through an accessibility tree. The exact implementation differs between browsers and operating systems, but the conceptual flow is:

~~~mermaid
flowchart TD
    A[HTML and DOM] --> B[Browser semantic computation]
    C[CSS and rendered state] --> B
    B --> D[Accessibility tree]
    D --> E[Platform accessibility API]
    E --> F[Assistive technology]
    F --> G[Speech, Braille, magnification or other output]
    H[Keyboard, switch or voice input] --> I[Browser interaction]
    I --> A
~~~

At a high level:

1. The browser parses HTML and constructs the DOM.
2. It computes semantics and relevant states from native elements, attributes, and supported ARIA.
3. It exposes accessibility information through platform accessibility interfaces.
4. Assistive technologies consume that information and present it in a form suited to the user.
5. User actions through supported input mechanisms are translated into browser interactions.

The accessibility tree is related to the DOM, but it is not simply a copy of every DOM node. Some nodes are omitted from the accessibility representation, and some properties are computed from multiple sources.

### 5.3 What information does a control expose?

A user-interface control commonly needs information such as:

- **Role:** What kind of control is it? For example, button, checkbox, link, or textbox.
- **Name:** What is the control called? For example, "Save profile".
- **Value:** What value does it currently contain, where applicable?
- **State:** Is it checked, expanded, selected, disabled, or invalid?
- **Relationships:** Is it labelled by another element? Does it have help text or an error message?

For a native checkbox:

~~~html
<label>
  <input type="checkbox" name="newsletter">
  Receive product updates
</label>
~~~

The browser can determine that the control is a checkbox and associate its name with the label. Its checked state is also available programmatically.

A visually similar custom checkbox built from unrelated elements may not expose any of this unless it is deliberately implemented. That implementation must also recreate keyboard interaction, state updates, and focus behavior.

Detailed accessible-name computation, ARIA roles, and custom widget behavior are covered in later chapters.

## 6. A First Accessibility-Oriented HTML Example

This example is intentionally small. It demonstrates how a few semantic choices establish a stronger foundation before CSS or JavaScript is added.

### 6.1 Example page

~~~html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Account settings</title>
  </head>
  <body>
    <a href="#main-content">Skip to main content</a>

    <header>
      <a href="/" aria-label="Acme home">Acme</a>

      <nav aria-label="Primary">
        <ul>
          <li><a href="/dashboard">Dashboard</a></li>
          <li><a href="/settings" aria-current="page">Settings</a></li>
        </ul>
      </nav>
    </header>

    <main id="main-content">
      <h1>Account settings</h1>
      <p>Manage the information associated with your account.</p>

      <section aria-labelledby="profile-heading">
        <h2 id="profile-heading">Profile information</h2>

        <form action="/profile" method="post">
          <div>
            <label for="display-name">Display name</label>
            <input
              id="display-name"
              name="displayName"
              autocomplete="name"
              required
            >
          </div>

          <div>
            <label for="email">Email address</label>
            <input
              id="email"
              name="email"
              type="email"
              autocomplete="email"
              required
            >
          </div>

          <button type="submit">Save changes</button>
        </form>
      </section>
    </main>

    <footer>
      <p>Copyright Acme</p>
    </footer>
  </body>
</html>
~~~

### 6.2 Why these choices matter

- lang="en" identifies the primary language of the page, helping assistive technologies select appropriate language behavior.
- The page has a descriptive title, which helps users identify the page in browser tabs and other contexts.
- The skip link provides a way to bypass repeated navigation and move to the main content.
- header, nav, main, and footer communicate structural landmarks.
- The navigation has an accessible label because a page may contain multiple navigation regions.
- The current page link uses aria-current="page" to expose its current-page state.
- The heading hierarchy communicates the page and section structure.
- Each form control has a programmatically associated label.
- Appropriate autocomplete values help browsers and supported assistive technologies identify common fields.
- The submit action uses a native button.

This is a useful starting point, not proof of full WCAG conformance. The page still needs appropriate visual styling, keyboard and focus testing, error handling, responsive behavior, and evaluation against applicable success criteria.

### 6.3 A simple focus style

A visible focus indicator helps keyboard users understand where they are on the page. Do not remove the browser's outline without providing a sufficiently visible replacement.

~~~css
:focus-visible {
  outline: 3px solid #1457d9;
  outline-offset: 3px;
}

a,
button,
input {
  font: inherit;
}
~~~

The chosen color must have sufficient contrast against adjacent colors, and the indicator must remain visible in the actual component context. A global rule is a starting point; component-specific styling and browser states still need testing.

## 7. Accessibility as an Engineering Practice

### 7.1 Shift accessibility earlier in the development lifecycle

Fixing accessibility problems late can require changes to markup, component APIs, interaction design, automated tests, and sometimes the product workflow itself.

For example, a design system that provides only pointer-oriented dropdown components may force every product team to independently solve keyboard navigation and focus management. If the design system defines accessible interaction patterns at the beginning, teams can reuse them consistently.

A practical development lifecycle looks like this:

~~~mermaid
flowchart LR
    A[Requirements] --> B[Design]
    B --> C[Implementation]
    C --> D[Code review]
    D --> E[Testing]
    E --> F[Release]
    F --> G[Monitoring and feedback]
    G --> A
~~~

At each stage, ask accessibility questions:

| Stage | Engineering questions |
|---|---|
| Requirements | Which user tasks must be supported? Are keyboard, screen-reader, and non-visual requirements included in acceptance criteria? |
| Design | Are focus, error, loading, empty, and success states represented? Is meaning conveyed without color alone? |
| Implementation | Are semantic HTML elements used? Are names, states, and relationships exposed? |
| Code review | Does the component support keyboard interaction? Are custom controls justified? |
| Testing | Have automated checks, keyboard testing, and relevant assistive-technology checks been performed? |
| Release | Are known issues assessed and documented? Are critical workflows covered? |
| Monitoring | Can users report barriers? Are regressions tracked and prioritized? |

### 7.2 Accessibility testing is layered

No single test method finds every accessibility issue.

| Method | Useful for | Limitations |
|---|---|---|
| Automated scanning | Detecting some missing names, invalid ARIA usage, contrast problems, and other machine-detectable failures | Cannot reliably judge whether all content, workflows, and interactions are meaningful |
| Keyboard testing | Checking focus order, keyboard access, traps, and visible focus | Does not prove that screen-reader output is correct |
| Screen-reader testing | Evaluating names, roles, states, reading order, and announcements | Requires knowledge of the assistive technology and its interaction model |
| Visual review | Checking contrast, zoom, reflow, focus appearance, and visual clarity | Cannot establish programmatic semantics by sight alone |
| User testing | Discovering barriers in real tasks and workflows | Needs appropriate participants, scenarios, and a considered research approach |

Automated tools are valuable because they can run frequently and catch regressions. They should be treated as one layer in an accessibility testing strategy, not as an accessibility certificate.

### 7.3 Measure task completion, not only rule counts

A dashboard that reports "12 accessibility violations fixed" can be useful for tracking work. It does not necessarily tell a team whether a user can complete a critical task.

Pair technical checks with task-based questions:

- Can a keyboard user complete sign-up?
- Can a screen-reader user understand and correct a checkout error?
- Can a user at high zoom reach the primary action?
- Can a user who cannot drag files upload a document?
- Can a user identify the result of an asynchronous action?

This connects accessibility work to product outcomes.

### 7.4 Prioritize by user impact and workflow criticality

Not every issue has the same impact. A missing accessible name on the only payment button can block a critical task. A minor issue in a rarely used decorative region may have lower immediate impact.

A practical prioritization model considers:

1. **Severity:** Does the issue block a task, make it difficult, or create confusion?
2. **Reach:** How many pages, users, and workflows are affected?
3. **Criticality:** Is the affected workflow essential, such as authentication, payment, or account recovery?
4. **Frequency:** How often do users encounter the issue?
5. **Remediation scope:** Can it be fixed in a shared component or does it require product-flow changes?

Do not use a severity label to dismiss a barrier. Document the affected users and task, assign ownership, and define a remediation plan.

## 8. Common Misconceptions and Mistakes

### Misconception 1: "Accessibility means supporting screen readers."

**Correction:** Screen readers are important, but accessibility also includes keyboard access, captions, contrast, zoom, cognitive accessibility, motion sensitivity, and many other needs.

### Misconception 2: "If the page looks correct, it is accessible."

**Correction:** Visual appearance does not prove that controls have meaningful roles, names, states, relationships, or keyboard behavior.

### Misconception 3: "Adding ARIA makes any HTML accessible."

**Correction:** ARIA communicates semantics; it does not automatically create native keyboard behavior, focus management, or correct state updates. Native HTML is usually the better starting point.

### Misconception 4: "An automated scanner passed, so the page conforms to WCAG."

**Correction:** Automated tools can detect only a subset of issues. Manual evaluation and assistive-technology testing are necessary for many success criteria and user journeys.

### Misconception 5: "Accessibility is only the responsibility of designers."

**Correction:** Accessibility is shared across product, design, engineering, content, quality assurance, and leadership. Developers are responsible for semantic implementation, behavior, and testing of the code they ship.

### Misconception 6: "WCAG Level AAA is always the right target."

**Correction:** AAA includes criteria that may not be achievable for all content or all types of websites. Organizations should define a realistic target based on applicable requirements and user needs. Level AA is a common target, but the correct requirement must be verified.

### Common implementation mistakes

- Using a clickable div or span instead of a native button or link.
- Using placeholder text as the only form label.
- Communicating errors or status using color alone.
- Removing keyboard focus outlines without a replacement.
- Assuming a page title or heading alone makes the page structure accessible.
- Adding ARIA attributes without understanding their effect on the accessibility tree.
- Treating automated scan results as a complete audit.
- Testing only a page in isolation when the real task spans multiple pages or steps.
- Forgetting that dynamic updates need appropriate feedback and focus behavior.
- Treating accessibility as a one-time release checklist instead of an ongoing engineering practice.

## 9. Best Practices

- Start with user tasks and identify the barriers that could prevent completion.
- Use semantic HTML before considering custom ARIA-based controls.
- Make accessibility requirements part of feature acceptance criteria.
- Design and implement keyboard behavior alongside pointer behavior.
- Provide text alternatives for meaningful non-text content.
- Ensure instructions, labels, errors, and status messages are available programmatically.
- Test at realistic zoom levels and viewport sizes.
- Include automated accessibility checks in development and CI, while retaining manual testing.
- Test representative critical workflows with relevant assistive technologies.
- Reuse accessible components, but verify their behavior in the context where they are used.
- Track accessibility defects with ownership, user impact, and remediation plans.
- Refer to the normative WCAG success criteria when making conformance decisions.

## 10. Interview Questions and Detailed Answers

### Q1. What is web accessibility, and why is it important?

**Answer:**

Web accessibility is the practice of making websites and applications usable by people with disabilities. It ensures that content and functionality can be perceived, understood, navigated, and operated through different interaction methods and assistive technologies.

It matters because an inaccessible interface can prevent users from completing essential tasks such as signing in, purchasing a product, submitting a form, or accessing information. It is also a product quality, inclusion, risk-management, and often compliance concern.

From an engineering perspective, accessibility must be considered in markup, component behavior, content, visual design, testing, and architecture. It is not a separate layer that can be added only after the UI is finished.

### Q2. What are the POUR principles?

**Answer:**

POUR represents the four WCAG principles:

- **Perceivable:** Users must be able to perceive the information. Examples include text alternatives, captions, and sufficient contrast.
- **Operable:** Users must be able to operate controls and navigation. Examples include keyboard access, visible focus, and alternatives to dragging.
- **Understandable:** Content and behavior must be understandable. Examples include clear labels, predictable navigation, and useful error messages.
- **Robust:** Content must work with current and future user agents, including assistive technologies. Semantic HTML and correctly exposed roles, names, and states support robustness.

A feature can violate more than one principle. POUR is a framework for organizing accessibility requirements, while individual WCAG success criteria provide testable requirements.

### Q3. What is WCAG?

**Answer:**

WCAG stands for Web Content Accessibility Guidelines. It is a W3C technical standard that defines testable success criteria for making web content more accessible.

It is organized into four principles, guidelines under those principles, and success criteria at conformance levels A, AA, and AAA. WCAG also documents techniques that can help developers satisfy criteria.

For practical web development, WCAG 2.2 is an important current reference. Teams must still verify which WCAG version and conformance level are required by their organization, contract, or applicable law.

### Q4. What is the difference between WCAG Level A, AA, and AAA?

**Answer:**

They are conformance levels assigned to success criteria.

- Level A addresses a baseline set of accessibility requirements.
- Level AA includes all applicable Level A and AA success criteria and is a common target for web products and policies.
- Level AAA includes all applicable criteria at A, AA, and AAA. It is the most demanding level and is not always achievable for every type of content.

A Level AA conformance claim is not an average score. The applicable Level A and AA criteria must be satisfied within the claimed scope, including relevant complete pages and processes.

### Q5. What is the difference between accessibility and usability?

**Answer:**

Accessibility focuses on whether people with disabilities can access and operate a product. Usability focuses on whether people can use it effectively, efficiently, and satisfactorily.

They overlap but are not equivalent. A visually simple drag-and-drop interface may be easy for a mouse user but inaccessible to someone who cannot drag. Providing a keyboard-operable alternative addresses the accessibility barrier and may also improve overall usability.

A strong product team considers both rather than assuming that a generally easy-to-use interface is automatically accessible.

### Q6. Why should developers prefer semantic HTML over clickable div elements?

**Answer:**

Native HTML elements provide built-in semantics and behavior that browsers understand. A button exposes a button role, supports keyboard focus and activation, and has native disabled behavior. A clickable div provides none of those behaviors automatically.

Developers can attempt to recreate them with ARIA, tabindex, and JavaScript, but then they become responsible for implementing and maintaining the complete interaction model.

Using the correct native element reduces custom code, improves compatibility, and lowers the chance of accessibility defects.

### Q7. What is the browser accessibility tree?

**Answer:**

The accessibility tree is a browser-provided representation of the user interface that exposes accessibility-relevant information to assistive technologies.

It is derived from the DOM, native HTML semantics, ARIA, and relevant computed state. It exposes information such as roles, accessible names, values, states, and relationships. The browser maps this information to platform accessibility APIs, which assistive technologies consume.

It is not a literal copy of the DOM. Some nodes may be omitted, and accessible properties can be computed from multiple elements and attributes.

### Q8. Does adding ARIA guarantee that a component is accessible?

**Answer:**

No. ARIA supplies semantic information such as roles, names, states, and properties. It does not automatically implement keyboard interaction, focus movement, state synchronization, or user feedback.

For example, adding role="button" to a div does not automatically make Space and Enter activate it like a native button. It also does not automatically make it keyboard-focusable.

Prefer native HTML when it provides the required behavior. Use ARIA when additional semantics are needed, and implement and test the complete interaction pattern.

### Q9. Can automated tools prove that a website conforms to WCAG?

**Answer:**

No. Automated tools can identify many detectable problems, such as missing accessible names, some invalid ARIA usage, and certain contrast failures. However, many requirements depend on context and human judgment.

A tool cannot reliably determine whether alternative text conveys the correct meaning, whether instructions are understandable, whether a keyboard workflow is logical, or whether a screen-reader user can complete a complex task.

A reliable process combines automated checks, manual inspection, keyboard testing, assistive-technology testing, and evaluation of complete user workflows.

### Q10. How would you introduce accessibility into an existing product?

**Answer:**

I would begin by understanding the product's critical user journeys and identifying barriers that prevent users from completing them.

A practical approach is:

1. Inventory the main workflows and shared components.
2. Perform an initial evaluation using automated checks, keyboard navigation, and relevant assistive technologies.
3. Map findings to applicable WCAG success criteria and document the user impact.
4. Prioritize blockers in critical workflows and defects in shared components.
5. Define accessible component patterns and acceptance criteria.
6. Fix issues incrementally, beginning with high-impact reusable components.
7. Add automated regression checks to CI while retaining manual testing.
8. Re-test complete workflows and gather feedback from users with disabilities.

I would track remediation by severity, reach, workflow criticality, and ownership rather than relying only on a raw violation count.

### Q11. Is accessibility only relevant to people with permanent disabilities?

**Answer:**

No. Accessibility also supports people with temporary and situational limitations. A person with a broken arm may need keyboard access; a person watching a video in a noisy environment may need captions; and a person using a phone in bright sunlight may need stronger contrast.

These situations are not identical to living with a permanent disability, but they demonstrate why flexible interaction and presentation benefit a broad range of users.

### Q12. What does WCAG Level AA conformance actually mean?

**Answer:**

It means that the complete scope of the conformance claim satisfies all applicable Level A and Level AA success criteria, subject to WCAG's conformance requirements.

The scope matters. WCAG conformance applies to complete pages, and if a process requires multiple pages, all pages in that process must conform at the claimed level. The content must also meet WCAG's requirements for accessibility-supported use and non-interference.

A passing automated scan or a good Lighthouse score is not sufficient evidence by itself.

## 11. Practical Exercises

### Exercise 1: Identify accessibility barriers

Choose a website or application you use regularly. Review one important workflow, such as sign-in, search, checkout, or profile editing.

Document at least five possible barriers. For each one, record:

- The user task affected.
- The interaction or content barrier.
- Which POUR principle is involved.
- A possible implementation improvement.
- How you would verify the fix.

Do not assume that every visual difference is an accessibility failure. Describe the user impact and test the behavior.

### Exercise 2: Evaluate a page using POUR

Choose a page and evaluate it under each principle:

- Perceivable: Is meaningful content available in an appropriate form?
- Operable: Can all important interactions be completed without a mouse?
- Understandable: Are labels, instructions, and behavior predictable?
- Robust: Are native semantics and programmatic relationships exposed?

Write down evidence rather than giving the page a subjective score.

### Exercise 3: Inspect native and non-semantic controls

Create two controls:

1. A native button.
2. A clickable div styled to look like a button.

Compare their keyboard behavior, focus behavior, and accessibility information using browser developer tools. Then explain what additional implementation would be required to make the div behave like a button.

Finally, replace the custom div with a native button and explain why the simpler implementation is preferable.

### Exercise 4: Build the account settings page

Implement the HTML example from this chapter in a local project.

Then:

1. Navigate the page using only the keyboard.
2. Confirm that the skip link works.
3. Inspect the heading and landmark structure.
4. Check whether each input has a meaningful label.
5. Test at increased browser zoom.
6. Run an automated accessibility scanner.
7. Record issues that require manual evaluation.

Do not treat a clean scanner report as proof that the page is fully accessible.

### Exercise 5: Accessibility design review

A product team proposes a dashboard with:

- A chart that communicates values only through color.
- A menu that opens only on hover.
- A modal that does not manage focus.
- A form that displays errors only as red borders.
- A drag-only file upload interaction.

For each design decision:

1. Explain the likely user barrier.
2. Identify the relevant POUR principle.
3. Suggest a more accessible design.
4. Describe how you would test the improvement.
5. Identify any relevant WCAG success criteria to investigate.

## 12. Key Takeaways

- Web accessibility makes web content and functionality usable by people with different disabilities and interaction needs.
- Accessibility is a core product quality attribute, not a final styling task.
- Permanent, temporary, and situational limitations can create similar interaction barriers, though the experiences are not identical.
- WCAG organizes accessibility requirements around Perceivable, Operable, Understandable, and Robust.
- WCAG 2.2 provides testable success criteria at Levels A, AA, and AAA.
- Level AA is a common product target, but applicable legal and contractual requirements must be verified.
- Native semantic HTML gives browsers and assistive technologies meaningful roles, names, states, and behavior.
- The accessibility tree exposes accessibility information to assistive technologies through browser and platform interfaces.
- Automated scanners are useful but cannot prove that a complete workflow is accessible.
- Accessibility should be integrated into requirements, design, implementation, code review, testing, release, and ongoing maintenance.

## 13. Further Reading and Official References

Use normative W3C documents when interpreting conformance requirements. Tutorials and techniques are useful for learning implementation approaches, but they do not replace the normative standard.

### Standards and guidance

- [W3C: Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/)
- [W3C WAI: WCAG Overview](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [W3C WAI: What's New in WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/)
- [W3C WAI: Introduction to Web Accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/)
- [W3C WAI: Easy Checks — A First Review of Web Accessibility](https://www.w3.org/WAI/test-evaluate/preliminary/)

### Developer learning resources

- [MDN: Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [MDN: HTML Accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility)
- [web.dev: Learn Accessibility](https://web.dev/learn/accessibility/)
- [W3C WAI: ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)

### Browser and testing tools

- [Chrome DevTools: Accessibility reference](https://developer.chrome.com/docs/devtools/accessibility/reference/)
- [Deque: axe-core](https://github.com/dequelabs/axe-core)
- [Lighthouse: Accessibility audits](https://developer.chrome.com/docs/lighthouse/accessibility/)

---

**Next chapter:** Semantic HTML and Accessible Content — how document structure, native elements, headings, landmarks, links, buttons, images, and media provide meaningful information to browsers and assistive technologies.
