# Chapter 04: Accessible Forms, Screen Readers and Visual Design

## Learning Objectives

- Associate labels, instructions, validation, and errors with form controls.
- Design accessible required, optional, grouped, and disabled fields.
- Explain how screen readers announce common controls and dynamic feedback.
- Apply contrast, zoom, reflow, text spacing, and target-size considerations.
- Design error recovery and asynchronous form submission for real product workflows.
- Test forms with keyboard, screen readers, and automated tools.

## 1. Forms Are End-to-End Interactions

A form is not accessible merely because each input has a label. Users must understand what information is required, enter it, discover errors, correct them, submit the form, and understand the result.

A robust form supports:
- Clear labels and instructions before entry.
- Appropriate input types and autocomplete tokens.
- Logical keyboard order.
- Grouping for related controls.
- Errors that identify the field and explain correction.
- Status feedback after submission.
- Preservation of valid input when validation fails.

## 2. Labels, Instructions, and Grouping

### 2.1 Explicit labels

Use a label associated through matching `for` and `id` attributes. Clicking the label also activates or focuses the control.

```html
<label for="email">Work email</label>
<input id="email" name="email" type="email" autocomplete="email" required />
```

Placeholder text is not a label. It disappears or becomes difficult to read during entry, often has insufficient contrast, and does not reliably communicate the field's purpose.

### 2.2 Instructions and descriptions

Put important instructions near the field and associate them programmatically.

```html
<label for="password">Password</label>
<p id="password-help">Use at least 12 characters.</p>
<input id="password" type="password" aria-describedby="password-help" />
```

Keep the label concise. Put format requirements, examples, and help in descriptive text rather than making the label excessively long.

### 2.3 Group related controls

Use `fieldset` and `legend` for related radio buttons or checkboxes.

```html
<fieldset>
  <legend>Preferred contact method</legend>
  <label><input type="radio" name="contact" value="email" /> Email</label>
  <label><input type="radio" name="contact" value="phone" /> Phone</label>
</fieldset>
```

The legend supplies context for the group. Do not use fieldsets as generic layout containers.

### 2.4 Required and optional fields

Indicate required fields in text and programmatic state. Native `required` communicates the requirement to browsers and assistive technology. Do not rely only on a red asterisk or color.

If most fields are required, say so once and clearly identify optional fields. If requirements vary, mark them consistently near each label.

## 3. Validation and Error Recovery

### 3.1 Validate without destroying user input

A useful validation system:
1. Preserves entered values.
2. Identifies invalid fields.
3. Explains what is wrong.
4. Suggests a correction when possible.
5. Exposes invalid state and error relationship programmatically.
6. Moves focus appropriately after failed submission.

Avoid validating so aggressively that users receive an error before they have had a reasonable opportunity to complete a field.

### 3.2 Inline error pattern

```html
<label for="email">Email address</label>
<input
  id="email"
  name="email"
  type="email"
  autocomplete="email"
  required
  aria-invalid="true"
  aria-describedby="email-hint email-error"
/>
<p id="email-hint">Use the address associated with your account.</p>
<p id="email-error">Enter an email address in the format name@example.com.</p>
```

Only set `aria-invalid="true"` when the field is actually invalid. Remove or update the state when the error is corrected. The error message must remain available and be associated with the relevant control.

### 3.3 Error summary

For a long form, provide an error summary near the beginning after submission. Each item should link to the invalid field. Focus the summary or an appropriate heading after failed submission so users discover that errors exist.

```html
<div role="alert" aria-labelledby="error-title">
  <h2 id="error-title">There are 2 errors in this form</h2>
  <ul>
    <li><a href="#email">Enter a valid email address</a></li>
    <li><a href="#postal-code">Enter a postal code</a></li>
  </ul>
</div>
```

Do not use an assertive alert for every keystroke. An error summary after a deliberate submit action is a meaningful event. For complex forms, focus the summary heading or container with tabindex -1 and preserve a predictable route back to fields.

### 3.4 Client-side and server-side validation

Client-side validation improves feedback speed, but it is not a security boundary. The server must validate all untrusted input. If server validation fails, return field-level errors in a structured format and associate them with the corresponding controls.

Do not assume that a client-side validation message will be announced automatically in every custom framework flow. Test the actual result.

## 4. Screen Reader Mental Model

Screen readers expose different navigation modes and commands. Users may move by:
- Reading linearly through content.
- Jumping by headings, landmarks, links, form controls, or tables.
- Navigating controls in forms mode.
- Inspecting lists of headings or links.
- Using browse and focus modes depending on the screen reader and control.

A developer should understand the output properties that matter:
- Role: button, checkbox, textbox, heading, link.
- Name: "Work email", "Submit order".
- State: checked, expanded, required, invalid, disabled.
- Value: selected or entered value.
- Context: group legend, description, position, and relationships.

Do not try to force a single exact spoken phrase across all screen readers. Output varies by browser, operating system, verbosity settings, and assistive technology. Test whether the information and operation are available, not whether a specific punctuation or word order is spoken.

## 5. Visual Accessibility

### 5.1 Color contrast

WCAG contrast requirements apply to text and non-text interface information. For WCAG 2.2 AA, normal text generally needs a contrast ratio of at least 4.5:1 and large text 3:1. User-interface components and meaningful graphical objects have a 3:1 requirement against adjacent colors under the relevant criterion.

Contrast ratio is calculated from relative luminance:

`(L1 + 0.05) / (L2 + 0.05)`

where L1 is the lighter relative luminance and L2 is the darker. Use a reliable contrast tool and test actual rendered colors, including hover, focus, disabled, and error states. Do not infer compliance from brand palette names.

### 5.2 Do not communicate by color alone

A chart should not distinguish series only by red and green. Pair color with labels, patterns, markers, or direct values. Form errors should include text and programmatic state, not only a red border.

### 5.3 Zoom and reflow

Users may enlarge content significantly. Test browser zoom and narrow viewports. Content should reflow without requiring two-dimensional scrolling for ordinary text and content, subject to WCAG exceptions such as content that inherently requires two-dimensional layout.

Use responsive layouts, flexible sizing, and avoid fixed-height containers that clip enlarged text.

### 5.4 Text spacing and readability

Users may override line height, paragraph spacing, letter spacing, and word spacing. Avoid fixed heights and overflow rules that hide content when spacing changes. Use readable line lengths, clear hierarchy, and sufficient spacing.

### 5.5 Target size and pointer alternatives

Small targets are difficult for users with limited dexterity and on touch devices. WCAG 2.2 includes a minimum target-size criterion with defined exceptions. Design comfortable hit areas and avoid tightly packed controls. Provide alternatives to dragging and complex pointer gestures.

## 6. Complete Example: Account Registration

```html
<form id="registration" novalidate>
  <h1>Create your account</h1>
  <p>Fields marked optional do not need to be completed.</p>

  <div id="errors" tabindex="-1" hidden>
    <h2>Check the following fields</h2>
    <ul id="error-list"></ul>
  </div>

  <div>
    <label for="name">Full name</label>
    <input id="name" name="name" autocomplete="name" required />
    <p id="name-error" hidden></p>
  </div>

  <div>
    <label for="email">Email address</label>
    <input id="email" name="email" type="email"
      autocomplete="email" required aria-describedby="email-help" />
    <p id="email-help">We will send an account verification link.</p>
    <p id="email-error" hidden></p>
  </div>

  <button type="submit">Create account</button>
  <p id="form-status" role="status" aria-live="polite"></p>
</form>
<script>
  const form = document.querySelector("#registration");
  const summary = document.querySelector("#errors");
  const list = document.querySelector("#error-list");

  form.addEventListener("submit", (event) => {
    event.preventDefault();
    const fields = [
      { id: "name", message: "Enter your full name." },
      { id: "email", message: "Enter a valid email address." }
    ];
    const errors = fields.filter(({ id }) => {
      const field = document.getElementById(id);
      return !field.value.trim() || (id === "email" && !field.validity.valid);
    });

    list.replaceChildren();
    for (const { id, message } of errors) {
      const field = document.getElementById(id);
      const error = document.getElementById(id + "-error");
      field.setAttribute("aria-invalid", "true");
      field.setAttribute("aria-describedby",
        id === "email" ? "email-help " + id + "-error" : id + "-error");
      error.textContent = message;
      error.hidden = false;

      const item = document.createElement("li");
      const link = document.createElement("a");
      link.href = "#" + id;
      link.textContent = message;
      item.append(link);
      list.append(item);
    }

    summary.hidden = errors.length === 0;
    if (errors.length) {
      summary.focus();
    } else {
      document.querySelector("#form-status").textContent =
        "Registration details are ready to submit.";
    }
  });
</script>
```

This is a teaching example, not a complete production registration flow. A production implementation should clear stale errors as users correct fields, handle server responses, protect against duplicate submissions, and ensure that the summary and field descriptions stay synchronized.

## 7. Testing Checklist

- Every field has a persistent, programmatic label.
- Instructions are available before users need them.
- Related controls are grouped and named.
- Required and invalid states are exposed correctly.
- Errors identify the field and explain correction.
- Error summary links work and focus behavior is predictable.
- Keyboard users can reach and operate all controls.
- Screen-reader users can identify name, role, state, value, and context.
- Text and non-text contrast are checked.
- Content remains available at zoom and narrow viewport sizes.
- Touch targets are comfortable and alternatives exist for dragging.
- Automated checks are combined with manual testing.

## 8. Common Mistakes and Best Practices

**Mistakes:** placeholder-only labels; errors indicated only by color; clearing the form after failed validation; announcing every keystroke; relying on client validation for security; fixed-height fields that clip zoomed text; custom controls without keyboard support; focusing an error summary that is not programmatically focusable.

**Best practices:** validate at an appropriate point; preserve user input; associate hints and errors; use native input types and autocomplete; provide a linked error summary for long forms; use status regions sparingly; test zoom and reflow; verify the complete form with keyboard and screen reader.

## 9. Interview Questions and Answers

### Q1. Why is placeholder text not a label?
Placeholder text disappears or becomes less useful after entry and may have poor contrast. It is not a reliable persistent name. Use a real label associated with the control.

### Q2. How should field errors be exposed?
Show clear text, set `aria-invalid` when invalid, and associate the error using `aria-describedby` or an equivalent supported pattern. For long forms, provide an error summary with links to fields.

### Q3. Should every validation error use role=alert?
No. Assertive alerts can interrupt users. Use them for important urgent feedback only. A summary after submission or a polite status update may be more appropriate. Test announcement behavior.

### Q4. What information should a screen reader user receive for a form control?
The user needs its role, accessible name, current value, relevant state such as required or invalid, and useful instructions or error relationships.

### Q5. What is the WCAG AA contrast requirement for normal text?
Generally 4.5:1. Large text generally requires 3:1. Some content and criteria have exceptions, so verify the applicable normative criterion and actual rendered colors.

### Q6. Why is client-side validation insufficient?
Users can bypass or manipulate client code, and requests can be sent directly to the server. Server-side validation is mandatory for data integrity and security. Client validation is a usability enhancement.

### Q7. How do you design an accessible error summary?
Display it after failed submission, identify the number and nature of errors, provide links to affected fields, and move focus to the summary or heading. Preserve entered values and keep inline errors synchronized.

### Q8. What is reflow?
Reflow is the ability of content to adapt to a constrained viewport or high zoom without unnecessary two-dimensional scrolling for ordinary content. It supports users with low vision and users on small screens.

### Q9. Why should a developer test with actual screen readers?
Accessibility APIs and announcement behavior vary across browser and assistive-technology combinations. A DOM inspection or automated scan cannot prove that a real user can complete the workflow.

### Q10. How would you make a checkout form more accessible?
Use persistent labels, appropriate input types and autocomplete, clear required indicators, grouped payment choices, understandable errors, preserved values, logical focus, status feedback, and end-to-end keyboard and screen-reader testing.

## 10. Practical Exercises

1. Build a multi-section registration form with grouped choices, required fields, help text, and inline validation.
2. Add an error summary that links to invalid fields and verify focus after submission.
3. Test a form using keyboard only and at 200% and 400% zoom.
4. Compare screen-reader output for a placeholder-only input and a properly labeled input.
5. Audit a chart or dashboard for contrast, color-only communication, text spacing, and reflow.

## Key Takeaways

- Form accessibility is an end-to-end task, not a label-only checklist.
- Error feedback must be understandable, associated, and recoverable.
- Screen readers expose roles, names, states, values, and relationships.
- Contrast, zoom, reflow, text spacing, and target size affect visual and pointer accessibility.
- Client-side validation improves usability but never replaces server validation.
- Automated tests complement, rather than replace, manual assistive-technology testing.

## Further Reading

- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [W3C WAI: Forms Tutorial](https://www.w3.org/WAI/tutorials/forms/)
- [W3C WAI: Form Notifications](https://www.w3.org/WAI/tutorials/forms/notifications/)
- [MDN: Constraint Validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Constraint_validation)
- [W3C WAI: Understanding Contrast Minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

---
**Next chapter:** Accessible Interactive Components and React.
