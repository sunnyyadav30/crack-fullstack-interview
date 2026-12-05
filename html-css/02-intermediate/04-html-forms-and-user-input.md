# Chapter 04 — HTML Forms and User Input

> **Level:** Intermediate  
> **Focus:** Form structure, controls, submission, native validation, file uploads, and secure handling of user input.

## Learning objectives

By the end of this chapter, you should be able to:

- Build forms with the correct semantic HTML elements and input types.
- Explain how names and values become submitted form data.
- Choose GET or POST and configure file uploads correctly.
- Use native browser constraint validation without treating it as a security boundary.
- Understand the form submission lifecycle and common JavaScript submission APIs.
- Design forms with clear labels, instructions, grouping, and error feedback.
- Identify common security and privacy risks when accepting user input.

---

## 1. Form fundamentals

### 1.1 What is an HTML form?

An HTML form is a collection of controls that lets a user provide data to a web application. A browser can validate some of that data, encode it, and send it to a server.

Typical uses include:

- Signing in or creating an account.
- Searching a catalogue.
- Submitting a contact request.
- Updating profile details.
- Uploading documents or images.
- Completing a checkout.

A useful mental model is:

1. The user edits form controls.
2. The browser identifies the controls that participate in submission.
3. The browser performs native constraint validation unless validation is disabled.
4. The browser constructs form data from successful controls.
5. The browser sends the request using the form's configured method and encoding.
6. The server validates, authorizes, processes, and responds.

The browser is a user-interface and convenience layer. It is not a trusted security boundary.

### 1.2 The form element

The `<form>` element establishes a submission boundary for its associated controls.

```html
<form action="/contact" method="post">
  <label for="email">Email address</label>
  <input id="email" name="email" type="email" required>

  <label for="message">Message</label>
  <textarea id="message" name="message" required></textarea>

  <button type="submit">Send message</button>
</form>
```

Important attributes:

| Attribute | Purpose |
|---|---|
| `action` | URL that receives the submission. If omitted, the form submits to the current document URL. |
| `method` | HTTP method, commonly `get` or `post`. |
| `enctype` | Encoding used for the request body, especially relevant to POST. |
| `target` | Browsing context where the response is displayed. |
| `autocomplete` | Hints whether the browser may autofill controls. |
| `novalidate` | Disables the browser's interactive constraint validation for that form. |

A form can also use submit-button attributes such as `formaction`, `formmethod`, and `formenctype` to override the corresponding form setting for one submission.

### 1.3 Labels, IDs, names, and values

These attributes have different jobs:

- **`id`** identifies an element in the document. A label's `for` value references the control's ID.
- **`name`** supplies the key used when the control contributes data to form submission.
- **`value`** supplies the value submitted for that key.
- **`label`** is not an HTML attribute for ordinary input controls; use the `<label>` element.

Explicit label association:

```html
<label for="full-name">Full name</label>
<input id="full-name" name="fullName" type="text">
```

Implicit association is also valid:

```html
<label>
  Full name
  <input name="fullName" type="text">
</label>
```

Prefer explicit association for predictable structure and easier maintenance. IDs must be unique within the document.

A placeholder is a short example or hint, not a replacement for a persistent label:

```html
<label for="city">City</label>
<input id="city" name="city" placeholder="e.g. Bengaluru">
```

### 1.4 Common form controls

#### Text-like inputs

```html
<input type="text" name="username">
<input type="email" name="email">
<input type="password" name="password">
<input type="search" name="query">
<input type="tel" name="phone">
<input type="url" name="website">
```

Choose a type based on the meaning of the data, not merely its visual appearance.

- `email` enables browser email-format checks and may provide a suitable mobile keyboard.
- `password` masks the displayed value; it does not encrypt the value.
- `tel` is useful for phone numbers, which are identifiers rather than quantities.
- `number` is for numeric quantities, not phone numbers, postal codes, or account IDs.

#### Choice controls

```html
<fieldset>
  <legend>Preferred contact method</legend>

  <label><input type="radio" name="contactMethod" value="email" checked> Email</label>
  <label><input type="radio" name="contactMethod" value="phone"> Phone</label>
</fieldset>

<label>
  <input type="checkbox" name="newsletter" value="yes">
  Send me product updates
</label>
```

Radio buttons with the same `name` form a group; selecting one normally deselects another in that group. Checkboxes represent independently selectable options. An unchecked checkbox is not submitted.

#### Select and textarea

```html
<label for="country">Country</label>
<select id="country" name="country" required>
  <option value="">Choose a country</option>
  <optgroup label="Asia">
    <option value="in">India</option>
    <option value="jp">Japan</option>
  </optgroup>
</select>

<label for="bio">Short biography</label>
<textarea id="bio" name="bio" rows="4" maxlength="500"></textarea>
```

Use `<select>` for a constrained list of options and `<textarea>` for multi-line text. An option's submitted value comes from its `value` attribute; if omitted, the option's text is used.

#### Buttons

```html
<button type="submit">Save</button>
<button type="reset">Reset</button>
<button type="button">Open help</button>
```

Inside a form, a `<button>` defaults to submit behavior when no type is specified. Set `type="button"` for controls that should not submit the form. Reset buttons restore controls to their default values and are often unnecessary in modern interfaces.

### 1.5 Other useful elements

- `<fieldset>` groups related controls.
- `<legend>` gives a fieldset its group caption.
- `<datalist>` provides suggested values for a compatible input; it does not restrict users to those values.
- `<output>` represents the result of a calculation or user action.
- `<input type="hidden">` carries a value without displaying a control. Hidden does not mean secret or trustworthy.

Example using a datalist:

```html
<label for="framework">Framework</label>
<input id="framework" name="framework" list="framework-options">
<datalist id="framework-options">
  <option value="React">
  <option value="Vue">
  <option value="Angular">
</datalist>
```

### 1.6 GET and POST

GET and POST have different semantics and data placement.

| Aspect | GET | POST |
|---|---|---|
| Typical purpose | Retrieve or search for a resource | Submit data for processing or a state change |
| Form data | Encoded into the URL query component | Usually placed in the request body |
| Bookmark/share | Search and filter URLs can often be shared | Body data is not represented as a shareable query URL |
| Sensitive data | Usually unsuitable because data appears in the URL | Does not make data secret by itself |
| Typical use | Search, filtering, pagination | Registration, contact forms, updates |

Example GET search:

```html
<form action="/products" method="get">
  <label for="q">Search products</label>
  <input id="q" name="q" type="search">
  <button type="submit">Search</button>
</form>
```

A search for `keyboard` may produce a URL like `/products?q=keyboard`.

Example POST:

```html
<form action="/account/profile" method="post">
  <label for="display-name">Display name</label>
  <input id="display-name" name="displayName" required>
  <button type="submit">Save</button>
</form>
```

POST is not encryption. Use HTTPS to protect data in transit. The server must still authenticate the user, authorize the operation, validate input, and apply appropriate CSRF protections.

### 1.7 Which controls are submitted?

The browser submits name/value pairs from *successful controls*. In practical terms:

- A control generally needs a `name`.
- Disabled controls are not submitted.
- Readonly text controls can be submitted if they have a name.
- Unchecked checkboxes and unselected radio buttons do not contribute a value.
- Only the selected option(s) of a select control contribute values.
- A submit button contributes its name/value when it is the submitter.
- Hidden controls can be submitted, but their values are user-controlled and must not be trusted.

This explains why an input with an `id` but no `name` may look correct while contributing nothing to the request.

---

## 2. Validation and submission behavior

### 2.1 Native constraint validation

HTML provides declarative constraints that browsers can evaluate before submission.

| Attribute | What it checks or controls |
|---|---|
| `required` | A value or selection is required. |
| `type="email"` / `type="url"` | Applies type-specific format checks. |
| `minlength` / `maxlength` | Text length limits. |
| `min` / `max` | Numeric or date/time bounds where supported. |
| `step` | Allowed increments for applicable numeric/date controls. |
| `pattern` | Regular-expression constraint for supported text-like inputs. |
| `multiple` | Allows multiple values for supported controls, such as email or file. |
| `accept` | Hints which file types the file picker should show. It is not server-side validation. |

Example:

```html
<form action="/signup" method="post">
  <label for="username">Username</label>
  <input
    id="username"
    name="username"
    type="text"
    minlength="3"
    maxlength="24"
    pattern="[A-Za-z0-9_]+"
    required
    autocomplete="username"
  >

  <label for="age">Age</label>
  <input id="age" name="age" type="number" min="18" max="120" step="1" required>

  <button type="submit">Create account</button>
</form>
```

The browser may prevent submission and present a validation message when a constraint fails. Exact wording and presentation vary by browser and platform.

### 2.2 Validity states and validation APIs

A control exposes a `validity` object with flags such as:

- `valueMissing`: a required value is missing.
- `typeMismatch`: a value does not match the input type's expected format.
- `patternMismatch`: the value fails the pattern.
- `tooShort` / `tooLong`: text length is outside configured limits.
- `rangeUnderflow` / `rangeOverflow`: value is outside min/max.
- `stepMismatch`: value does not align with the allowed step.
- `customError`: application code set a custom validation message.
- `valid`: no constraint is currently violated.

Useful APIs:

```js
const form = document.querySelector("#signup-form");
const email = document.querySelector("#email");

console.log(email.validity.valid);
console.log(email.validationMessage);

if (!email.checkValidity()) {
  email.reportValidity();
}

email.setCustomValidity("Please enter a work email address.");
// Clear the custom error when the value becomes acceptable:
email.setCustomValidity("");
```

- `checkValidity()` checks constraints and fires invalid events on invalid controls.
- `reportValidity()` checks and asks the browser to present validation feedback.
- `setCustomValidity(message)` sets a custom error; pass an empty string to clear it.
- `willValidate` indicates whether a control participates in constraint validation.

Custom validation should be specific, actionable, and cleared when the user corrects the problem. Do not leave a stale custom error set.

### 2.3 Disabling validation

- Form-level `novalidate` disables interactive constraint validation on submission.
- Submitter-level `formnovalidate` bypasses it for that particular submit action.

These can be useful for specialized flows, such as a draft-save action, but should not be used to avoid implementing proper validation. Server validation remains mandatory regardless.

### 2.4 Form submission lifecycle

A simplified normal submission flow:

```mermaid
flowchart TD
  A[User activates submitter] --> B{Native constraints valid?}
  B -- No --> C[Browser reports invalid controls]
  C --> D[Submission is blocked]
  B -- Yes --> E[Submit event fires]
  E --> F{Application cancels event?}
  F -- Yes --> G[No browser navigation submission]
  F -- No --> H[Browser constructs form data]
  H --> I[Request sent to action URL]
  I --> J[Server validates and processes]
  J --> K[Response rendered or handled]
```

This is a conceptual flow. Exact event details and navigation behavior depend on the submission mechanism and browser context.

### 2.5 `submit()` vs `requestSubmit()`

These APIs are not interchangeable.

```js
const form = document.querySelector("#signup-form");

// Behaves like activating a submit button:
// runs constraint validation and dispatches the submit event.
form.requestSubmit();

// Directly submits the form:
// bypasses constraint validation and does not dispatch a submit event.
form.submit();
```

Prefer `requestSubmit()` when code intends to initiate a normal user-like form submission. Use `submit()` only when its bypass behavior is explicitly intended.

The `submit` event is dispatched on the form when a normal submission proceeds to the submit-event stage. The event's `submitter` property identifies the button that initiated submission where applicable.

### 2.6 Handling submission with JavaScript

A common pattern is to intercept the normal request and send form data with `fetch`. This example focuses on the browser side; the server still needs complete validation and authorization.

```html
<form id="feedback-form">
  <label for="feedback-email">Email</label>
  <input id="feedback-email" name="email" type="email" required>

  <label for="feedback-message">Feedback</label>
  <textarea id="feedback-message" name="message" required></textarea>

  <button type="submit">Send feedback</button>
</form>
```

```js
const form = document.querySelector("#feedback-form");

form.addEventListener("submit", async (event) => {
  event.preventDefault();

  // Native validation has already run for a normal submit.
  const data = new FormData(form);

  try {
    const response = await fetch("/api/feedback", {
      method: "POST",
      body: data
    });

    if (!response.ok) {
      throw new Error("The request could not be completed.");
    }

    form.reset();
  } catch (error) {
    console.error(error);
    // Show an accessible, useful error message in the interface.
  }
});
```

When sending `FormData`, do not manually set the `Content-Type` header. The browser must add the multipart boundary. For JSON APIs, explicitly construct and serialize the intended data instead.

### 2.7 File uploads

A form that uploads files normally uses POST and `multipart/form-data`.

```html
<form action="/documents" method="post" enctype="multipart/form-data">
  <label for="resume">Resume (PDF)</label>
  <input
    id="resume"
    name="resume"
    type="file"
    accept=".pdf,application/pdf"
    required
  >
  <button type="submit">Upload</button>
</form>
```

Key details:

- `type="file"` exposes a file picker.
- `multiple` allows selecting more than one file.
- `accept` is a picker hint, not a security control.
- `multipart/form-data` is the standard form encoding for file uploads.
- The server must enforce size limits, inspect file content, validate allowed formats, generate safe storage names, and store files safely.
- Never trust the filename, extension, or browser-reported MIME type alone.

A file input's value is intentionally restricted by browsers. JavaScript can inspect selected `File` objects, but cannot arbitrarily set a user's local file selection.

### 2.8 Autocomplete and input modes

`autocomplete` communicates the semantic purpose of a field and can help browsers and password managers fill it accurately.

```html
<form autocomplete="on">
  <label for="given-name">First name</label>
  <input id="given-name" name="givenName" autocomplete="given-name">

  <label for="account-email">Email</label>
  <input id="account-email" name="email" type="email" autocomplete="email">

  <label for="new-password">New password</label>
  <input id="new-password" name="newPassword" type="password" autocomplete="new-password">
</form>
```

`inputmode` hints which virtual keyboard is useful, without changing the underlying input type:

```html
<label for="postal-code">Postal code</label>
<input id="postal-code" name="postalCode" inputmode="numeric">
```

Use semantic autocomplete tokens where appropriate. Avoid disabling autofill without a concrete reason; it can make forms harder to use.

---

## 3. Form behavior, data modeling, and robust UX

### 3.1 Form data as name/value pairs

The browser's form-data construction algorithm is not simply “serialize every input.” It considers control type, name, disabled state, selection state, and the submitter.

```html
<form id="preferences">
  <input name="displayName" value="Sam">
  <input name="newsletter" type="checkbox" value="yes" checked>
  <input name="newsletter" type="checkbox" value="events">
  <input name="internalNote" value="not submitted" disabled>
  <button name="intent" value="save" type="submit">Save</button>
</form>
```

A submission using the Save button contributes values conceptually similar to:

```text
displayName=Sam
newsletter=yes
intent=save
```

The unchecked checkbox and disabled input are omitted. Repeated names are valid and can represent multiple values. The server's framework determines how repeated keys are exposed to application code.

JavaScript can inspect data:

```js
const form = document.querySelector("#preferences");
const data = new FormData(form);

console.log(data.get("displayName"));
console.log(data.getAll("newsletter"));
```

To include a particular submit button in a manually constructed FormData object, pass it as the second argument where supported:

```js
const saveButton = form.querySelector('button[value="save"]');
const dataWithSubmitter = new FormData(form, saveButton);
```

### 3.2 Disabled vs readonly

| Behavior | Disabled | Readonly |
|---|---|---|
| User can edit | No | No |
| Normally focusable | No | Yes for applicable controls |
| Submitted with form | No | Yes, if named |
| Participates in constraint validation | No | Generally barred from constraint validation |

Readonly applies only to controls that support it, such as text-like inputs and textareas. It is not a substitute for server-side authorization. A user can modify client-side state or craft a request.

### 3.3 Radio groups and checkbox collections

A radio group is defined by a shared name and applicable form ownership. Give each choice a distinct value:

```html
<fieldset>
  <legend>Subscription plan</legend>
  <label><input type="radio" name="plan" value="basic" required> Basic</label>
  <label><input type="radio" name="plan" value="pro"> Pro</label>
  <label><input type="radio" name="plan" value="team"> Team</label>
</fieldset>
```

For multiple checkbox selections, repeated names are common:

```html
<fieldset>
  <legend>Topics of interest</legend>
  <label><input type="checkbox" name="topics" value="frontend"> Frontend</label>
  <label><input type="checkbox" name="topics" value="backend"> Backend</label>
  <label><input type="checkbox" name="topics" value="cloud"> Cloud</label>
</fieldset>
```

The server should treat the submitted values as untrusted input and validate them against the allowed set.

### 3.4 Validation strategy: client and server

A robust application uses layered validation:

1. **HTML constraints** provide immediate, consistent baseline feedback.
2. **Client-side application logic** can express cross-field rules and improve the interaction.
3. **Server-side validation** is authoritative because requests can bypass or manipulate the browser.
4. **Business-rule and authorization checks** confirm that the operation is allowed for this user and current application state.

Examples of server-side checks:

- A submitted account ID belongs to the authenticated user.
- A selected product is currently available.
- A requested quantity is within business limits.
- A file is within size limits and has an allowed, inspected content type.
- A username is unique at the time it is committed.

Client validation improves usability; it does not establish trust.

### 3.5 Cross-field validation

Some rules depend on more than one control, such as matching password fields or an end date after a start date.

```html
<label for="password">Password</label>
<input id="password" name="password" type="password" required>

<label for="confirm-password">Confirm password</label>
<input id="confirm-password" name="confirmPassword" type="password" required>
```

```js
const password = document.querySelector("#password");
const confirmation = document.querySelector("#confirm-password");

function validatePasswordMatch() {
  confirmation.setCustomValidity(
    confirmation.value === password.value
      ? ""
      : "The passwords do not match."
  );
}

password.addEventListener("input", validatePasswordMatch);
confirmation.addEventListener("input", validatePasswordMatch);
```

This gives immediate browser feedback. The server must independently enforce the same business rule.

### 3.6 Accessible form structure

Good form semantics reduce ambiguity for everyone, including people using assistive technology.

- Give every control a programmatically associated label.
- Group related controls with `fieldset` and `legend`.
- Put instructions near the relevant control.
- Explain required fields consistently.
- Identify errors in text; do not rely on color alone.
- Associate help and error text using `aria-describedby` when needed.
- Move focus thoughtfully after a failed submission, especially when presenting a summary of errors.
- Preserve entered values when validation fails.

Example of associating instructions:

```html
<label for="password-help">Password</label>
<input
  id="password-help"
  name="password"
  type="password"
  minlength="12"
  aria-describedby="password-hint"
  required
>
<p id="password-hint">Use at least 12 characters.</p>
```

This chapter covers semantic foundations. Detailed assistive-technology testing, WCAG conformance, and ARIA patterns belong in the dedicated Web Accessibility topic.

### 3.7 Security and privacy checklist

- Validate and normalize input on the server; use allowlists for constrained values.
- Encode output for its destination context to prevent injection vulnerabilities.
- Use parameterized database queries rather than building SQL by concatenating user input.
- Use HTTPS for credentials and personal data in transit.
- Protect state-changing requests against CSRF using the application's established defenses.
- Enforce authorization on every sensitive operation; hidden fields and disabled controls do not enforce permissions.
- Limit upload size and inspect uploaded content on the server.
- Avoid collecting data that the application does not need.
- Do not log passwords, authentication tokens, or unnecessary sensitive form values.

Detailed threat modeling and implementation-specific defenses belong in the Web Security topic.

---

## 4. Browser internals and production design

### 4.1 Form ownership and external controls

A form-associated control does not always need to be a descendant of its form. The `form` attribute can associate a control with a form elsewhere in the same document:

```html
<form id="profile-form" action="/profile" method="post">
  <label for="display">Display name</label>
  <input id="display" name="displayName">
</form>

<button type="submit" form="profile-form">Save profile</button>
```

This is useful when layout places actions outside the form element. The referenced form ID must identify the intended form.

### 4.2 Submitter overrides

A form can expose multiple actions:

```html
<form action="/article/publish" method="post">
  <label for="title">Title</label>
  <input id="title" name="title" required>

  <button type="submit" name="intent" value="publish">Publish</button>
  <button
    type="submit"
    name="intent"
    value="draft"
    formaction="/article/draft"
    formnovalidate
  >Save draft</button>
</form>
```

The submitter can override the form's action, method, encoding, target, or validation behavior. Server-side code should use an explicit allowlist for supported intents and must not assume that a button value is trustworthy.

### 4.3 Encoding and request construction

For ordinary form submissions:

- `application/x-www-form-urlencoded` is the default encoding for common GET/POST form cases.
- `multipart/form-data` encodes fields as separate parts and supports file content.
- `text/plain` is available but uncommon for production application APIs.

GET form data is serialized into the URL query. For POST, the selected encoding determines how the body is represented. The server parses the request according to its method and content type.

Do not assume that all form controls map to a single scalar value. Multiple selections and repeated names can produce multiple values for the same key.

### 4.4 Browser validation is not the application contract

Native validation is a browser-level implementation of declared constraints. It can vary in message text and UI. It does not replace a server-defined validation contract.

A production application should define:

- Which fields are required and why.
- Allowed formats, lengths, and value ranges.
- Cross-field and business constraints.
- How errors are represented by the API.
- How errors map back to controls and a summary.
- Whether failed submissions preserve user input.
- How duplicate submissions and retries are handled.

Treat validation as both a user-experience concern and a domain-model concern. The server remains authoritative.

### 4.5 Progressive enhancement

A well-designed form can often submit through standard HTML first, then gain richer behavior through JavaScript.

Benefits:

- The semantic form structure remains understandable.
- Browser-native validation provides a baseline.
- A normal action and method provide a fallback navigation path.
- JavaScript can add inline feedback, asynchronous submission, and richer interactions.

If an application depends on JavaScript for submission, it should make loading, failure, retry, and success states explicit. Prevent accidental double submissions without making recovery impossible.

### 4.6 Performance and reliability considerations

- Keep forms focused; request only data necessary for the task.
- Use appropriate input types and autocomplete tokens to reduce effort and errors.
- Avoid expensive validation on every keystroke when it is not needed.
- Debounce remote checks such as username availability, and treat the final server response as authoritative.
- Make server-side operations safe against duplicate requests where appropriate, especially payments and other non-idempotent actions.
- Preserve entered data after recoverable errors.
- Do not rely on browser-specific validation wording for application logic.

---

## 5. Complete practical example — Account registration

This example combines labels, grouping, suitable input types, constraints, autocomplete, and a clear submit action.

```html
<form action="/accounts" method="post" autocomplete="on">
  <fieldset>
    <legend>Create your account</legend>

    <div>
      <label for="register-name">Full name</label>
      <input
        id="register-name"
        name="fullName"
        type="text"
        autocomplete="name"
        minlength="2"
        maxlength="80"
        required
      >
    </div>

    <div>
      <label for="register-email">Email address</label>
      <input
        id="register-email"
        name="email"
        type="email"
        autocomplete="email"
        required
      >
    </div>

    <div>
      <label for="register-password">Password</label>
      <input
        id="register-password"
        name="password"
        type="password"
        autocomplete="new-password"
        minlength="12"
        required
      >
      <p>Use at least 12 characters.</p>
    </div>

    <div>
      <label for="register-country">Country</label>
      <select id="register-country" name="country" autocomplete="country-name" required>
        <option value="">Choose a country</option>
        <option value="IN">India</option>
        <option value="US">United States</option>
        <option value="GB">United Kingdom</option>
      </select>
    </div>

    <label>
      <input type="checkbox" name="productUpdates" value="yes">
      Email me product updates
    </label>

    <button type="submit">Create account</button>
  </fieldset>
</form>
```

Production notes:

- Add server-side validation for every field.
- Hash passwords using a suitable password-hashing algorithm on the server; never store plaintext passwords.
- Add CSRF protection appropriate to the application's authentication architecture.
- Do not assume the country list or any submitted value is valid just because it came from a select element.
- Provide clear server error feedback and preserve safe, non-sensitive values when appropriate.

---

## 6. Best practices

1. Use the most meaningful input type for each piece of data.
2. Give every control a persistent, associated label.
3. Use `name` for submitted data and unique `id` values for associations.
4. Use `fieldset` and `legend` for logically related controls.
5. Choose GET for retrieval/search and POST for submissions that process or change state.
6. Use HTTPS for sensitive data; POST alone is not protection.
7. Use native constraints for baseline feedback and validate again on the server.
8. Treat `accept` as a file-picker hint, not upload security.
9. Use `requestSubmit()` when code should follow normal submit behavior.
10. Make errors actionable and associated with the relevant controls.
11. Preserve user-entered values after recoverable failures.
12. Keep data collection minimal and avoid logging secrets.

## 7. Common mistakes

| Mistake | Why it is a problem | Better approach |
|---|---|---|
| Omitting `name` | The control generally contributes no submitted key/value pair. | Give submitted controls meaningful names. |
| Using placeholder as label | The hint disappears and does not provide a persistent label. | Add a real `<label>`. |
| Using GET for passwords | Sensitive values can appear in URLs, history, logs, and referrers. | Use POST over HTTPS and appropriate security controls. |
| Assuming POST is encrypted | HTTP method does not provide encryption. | Use HTTPS. |
| Trusting client validation | Requests can bypass browser checks. | Validate on the server. |
| Trusting hidden inputs | Users can alter submitted values. | Re-check sensitive values and permissions server-side. |
| Forgetting file upload encoding | File content will not be sent as expected. | Use POST with `multipart/form-data`. |
| Trusting `accept` | Users and clients can submit unexpected file content. | Inspect and validate uploads on the server. |
| Forgetting button type | A helper button may submit the form unexpectedly. | Use `type="button"` for non-submit actions. |
| Using `form.submit()` casually | It bypasses validation and the submit event. | Prefer `requestSubmit()` for normal behavior. |
| Disabling controls to make them read-only | Disabled values are omitted from submission. | Use readonly where supported, while still validating on the server. |
| Using `number` for phone/postal values | Leading zeros and formatting may be lost; values are not quantities. | Use text or tel with suitable input hints. |

---

## 8. Interview questions and answers

### Foundational questions
**1. What is the purpose of the HTML `form` element?**  
It groups form-associated controls and defines how their data is submitted, including the destination, method, and encoding.

**2. What is the difference between `id` and `name` on an input?**  
`id` identifies the element in the document and supports label association. `name` supplies the key used in form data.

**3. Why is a label important?**  
It provides a persistent description and creates a programmatic association with the control. Activating the label can also focus or toggle its control.

**4. What is the difference between GET and POST in forms?**  
GET places form data in the URL query and is commonly used for retrieval. POST sends data in the request body and is commonly used for processing or state changes. POST is not encryption.

**5. What happens when a checkbox is unchecked?**  
It normally contributes no name/value pair to form submission.

**6. What is the difference between radio buttons and checkboxes?**  
Radio buttons with the same name represent mutually exclusive choices. Checkboxes represent independently selectable choices.

**7. Why should a button inside a form declare its type?**  
A button defaults to submit behavior in a form. Explicit types prevent accidental submissions and clarify intent.

### Applied understanding questions
**8. What is native constraint validation?**  
It is the browser's built-in validation based on constraints such as `required`, `type`, `pattern`, `min`, and `max`.

**9. What is the difference between `checkValidity()` and `reportValidity()`?**  
Both check constraints. `reportValidity()` additionally asks the browser to present validation feedback.

**10. What does `setCustomValidity()` do?**  
It sets a custom validation error message. Passing an empty string clears the custom error.

**11. Why is client-side validation insufficient?**  
A client can disable JavaScript, alter the page, or send requests directly. The server must independently validate and authorize every operation.

**12. What does `enctype="multipart/form-data"` do?**  
It encodes form fields as multipart sections, allowing file content to be included in a form request.

**13. Is the `accept` attribute enough to secure file uploads?**  
No. It only guides the file picker. The server must enforce size and type rules and inspect uploaded content.

**14. What is the difference between disabled and readonly?**  
Disabled controls are generally not focusable, do not participate in validation, and are omitted from submission. Readonly controls cannot be edited but are generally focusable and submitted if named.

**15. What is the purpose of `autocomplete`?**  
It describes the semantic purpose of a field so browsers and password managers can offer appropriate autofill.

### Deeper implementation and engineering scenario questions
**16. What are successful controls?**  
They are form-associated controls whose values participate in form-data construction. Names, disabled state, checked/selected state, and submitter behavior affect inclusion.

**17. What is the difference between `form.submit()` and `form.requestSubmit()`?**  
`submit()` directly submits while bypassing constraint validation and the submit event. `requestSubmit()` follows normal submit-button behavior, including validation and the submit event.

**18. How can a form control be associated with a form when it is outside the form element?**  
Use the control's `form` attribute with the ID of the form it belongs to.

**19. How do multiple controls with the same name appear in submitted data?**  
They can produce repeated keys or multiple values. Use APIs such as `FormData.getAll()` to read all values in browser code.

**20. Why should a file upload endpoint not trust the filename or MIME type?**  
Both can be supplied or manipulated by the client. The server should inspect content, enforce limits, generate safe storage names, and store files safely.

**21. What is the purpose of the submit event's `submitter` property?**  
It identifies the submit button that initiated the submission, allowing code to distinguish actions when a form has multiple submit buttons.

**22. When should GET be preferred for a form?**  
When the form retrieves or filters information and its state is useful in a URL, such as search or catalogue filters. Avoid GET for sensitive values or state-changing operations.

**23. How should cross-field validation be implemented?**  
Use client-side logic for immediate feedback and set custom validity where useful, then repeat the rule on the server because client logic is bypassable.

**24. What is progressive enhancement for forms?**  
Start with semantic HTML and a meaningful action/method, then add JavaScript for richer interactions without losing the baseline form behavior unnecessarily.

**25. Why is a hidden input not a secure place to store trusted data?**  
Its value is part of client-controlled markup and can be modified before submission. The server must derive or verify trusted state independently.

---

## 9. Practical exercises

1. **Contact form:** Build a contact form with name, email, topic, and message. Associate every label and use suitable required constraints.
2. **Search form:** Create a GET search form with a search input and category select. Submit it and inspect the resulting URL.
3. **Account form:** Build a registration form using email, password, date, and checkbox controls. Add useful autocomplete tokens and constraints.
4. **Radio and checkbox groups:** Create a required single-choice plan group and a multi-select interests group. Inspect the resulting form data.
5. **Validation lab:** Use `checkValidity()`, `reportValidity()`, and `setCustomValidity()` to implement a matching-confirmation rule.
6. **Disabled vs readonly:** Create two named controls, one disabled and one readonly. Submit the form and compare which values are included.
7. **File upload:** Build a POST form with `multipart/form-data`, a file input, `accept`, and `multiple`. Document the server checks required before storing files.
8. **Submitter behavior:** Create two submit buttons with different values and one with `formaction`. Inspect which action was selected.
9. **JavaScript enhancement:** Intercept a form's submit event, build a `FormData` object, send it with `fetch`, and show success and failure feedback.
10. **Production review:** Review a real form and identify missing labels, missing names, inappropriate methods, weak validation, and unsafe assumptions.

---

## 10. Key takeaways

- Forms collect user input and serialize successful controls into name/value data.
- `id`, `name`, and `value` serve distinct purposes.
- GET is suited to retrieval; POST is suited to processing or state changes, but neither replaces transport security.
- Native validation improves user experience but cannot replace server-side validation.
- File uploads require correct encoding and strict server-side checks.
- `requestSubmit()` follows normal submission behavior; `submit()` bypasses validation and the submit event.
- Accessible labels, grouping, instructions, and useful errors are core form design requirements.
- Never trust client-provided values, including hidden fields, selected options, filenames, or disabled/readonly state.

**Next chapter:** Chapter 05 — CSS Box Model, Display and Positioning.
