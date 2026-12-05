# Chapter 03: ARIA, Keyboard Navigation and Focus Management

## Learning Objectives

- Explain what ARIA changes in the accessibility tree and what it does not change.
- Apply accessible names, roles, states, and relationships without conflicting with native semantics.
- Implement keyboard interaction using native browser behavior and documented widget patterns.
- Understand Tab order, roving tabindex, and programmatic focus.
- Manage focus when opening dialogs, menus, and dynamically updated content.
- Diagnose keyboard traps, lost focus, and misleading ARIA state.

## 1. ARIA: Semantics, Not Behavior

Accessible Rich Internet Applications (WAI-ARIA) defines attributes that communicate roles, states, properties, and relationships to assistive technologies. ARIA is most useful when a web application implements a custom widget whose semantics are not adequately represented by native HTML.

ARIA does not automatically:
- Make an element focusable.
- Add Enter or Space activation behavior.
- Move focus.
- Implement arrow-key navigation.
- Keep state synchronized with application state.
- Make a poor interaction pattern usable.

A useful rule is: **use native HTML first; add ARIA only to fill a real semantic gap.**

### 1.1 The first rule of ARIA

If a native HTML element already provides the required role and behavior, do not replace it with a generic element plus ARIA.

```html
<!-- Prefer -->
<button type="button" disabled>Save</button>

<!-- Avoid recreating native behavior -->
<div role="button" aria-disabled="true" tabindex="0">Save</div>
```

The custom div still needs JavaScript for activation rules, focus behavior, disabled behavior, and prevention of activation. The native button already implements those platform conventions.

### 1.2 Roles, names, states, and properties

| ARIA concept | Purpose | Example |
|---|---|---|
| Role | Identifies widget or landmark type | `role="tab"` |
| Accessible name | Identifies purpose | `aria-label="Close dialog"` |
| State | Exposes current condition | `aria-expanded="true"` |
| Property | Exposes a characteristic or relationship | `aria-controls="panel-1"` |
| Live region | Announces dynamic updates | `aria-live="polite"` |

Do not use ARIA attributes as decoration. Every attribute should describe a real relationship or state that remains accurate as the interface changes.

## 2. Accessible Names and Descriptions

### 2.1 Naming precedence

Accessible-name computation follows defined rules and depends on the role and element. Common sources include:
- Visible text content.
- A native label association.
- `aria-labelledby`, referencing one or more elements.
- `aria-label`.
- Host-language alternatives such as `alt` for images.

Prefer visible labels and native associations. Use `aria-labelledby` when an existing visible string should name a control. Use `aria-describedby` for supplementary instructions, hints, or errors rather than the primary name.

```html
<p id="email-label">Work email</p>
<input
  type="email"
  id="email"
  aria-labelledby="email-label"
  aria-describedby="email-hint email-error"
  aria-invalid="true"
/>
<p id="email-hint">Use your company email address.</p>
<p id="email-error">Enter a valid email address.</p>
```

The input's name is "Work email"; the hint and error provide additional description. The invalid state is separately exposed.

### 2.2 Avoid conflicting names

Do not create a mismatch between visible text and accessible name. Voice-control users may rely on the visible phrase to identify a control. If visible text says "Search" but `aria-label` says "Find products in catalog", speech and voice-control behavior can become confusing.

Use concise names that include the visible label when one exists.

## 3. Keyboard Accessibility

### 3.1 Browser-native keyboard behavior

Interactive native elements participate in the browser's sequential focus navigation. Typical conventions:
- Tab moves forward through focusable elements.
- Shift+Tab moves backward.
- Enter activates links and buttons.
- Space activates buttons and toggles many native controls.
- Arrow keys operate some native controls and custom composite widgets.

Do not override familiar browser behavior without a strong reason. Keyboard conventions are part of the platform users already understand.

### 3.2 Tab order and DOM order

The normal Tab sequence follows document order for focusable elements, subject to browser rules. Keep DOM order aligned with the visual and logical reading order.

Avoid positive tabindex values such as `tabindex="1"`. They create a separate priority sequence that becomes fragile as components are inserted or reordered.

Use:
- No tabindex for naturally focusable native controls.
- `tabindex="0"` to include a custom element in normal Tab order when necessary.
- `tabindex="-1"` to allow programmatic focus without adding the element to sequential Tab navigation.

### 3.3 Roving tabindex

Composite widgets such as toolbars, tab lists, and some menus often use one Tab stop for the whole widget. Arrow keys move focus among items. This is commonly implemented with roving tabindex: the active item has tabindex 0 and other items have tabindex -1.

```html
<div role="toolbar" aria-label="Text formatting">
  <button type="button" tabindex="0">Bold</button>
  <button type="button" tabindex="-1">Italic</button>
  <button type="button" tabindex="-1">Underline</button>
</div>
```

JavaScript must update tabindex and move focus when arrow keys are pressed. Do not use this pattern for an ordinary group of unrelated buttons where normal Tab navigation is expected.

## 4. Focus Management

### 4.1 Focus is both visual and programmatic

Keyboard focus identifies the element that receives keyboard input. It must be visibly indicated and remain in a logical place as the interface changes.

A common failure occurs when an application removes a focused element from the DOM. Focus may fall back to the document body, leaving users unsure where they are. When removing or replacing content, deliberately place focus on a logical destination.

### 4.2 Focus versus selection

Focus and selection are different:
- Focus identifies the element currently receiving keyboard input.
- Selection identifies an item or value chosen within a widget.

A tab can be focused without being selected. A list option can be selected while the listbox container retains DOM focus. Use the appropriate ARIA state and keep it synchronized.

### 4.3 Dialog focus lifecycle

A modal dialog should:
1. Move focus into the dialog when opened.
2. Keep keyboard interaction within the modal while it is modal.
3. Provide a visible close or completion action.
4. Close on Escape when appropriate to the design.
5. Restore focus to the invoking control when closed, if that control still exists.
6. If the invoking control was removed, move focus to a logical successor.

The native `dialog` element and `showModal()` provide useful platform behavior, but the application still needs to choose initial focus, handle close lifecycle, and test browser/assistive-technology combinations.

```html
<button id="open" type="button">Delete account</button>
<dialog id="confirm">
  <h2>Delete account?</h2>
  <p>This action cannot be undone.</p>
  <form method="dialog">
    <button value="cancel">Cancel</button>
    <button value="confirm">Delete account</button>
  </form>
</dialog>
<script>
  const dialog = document.querySelector("#confirm");
  const trigger = document.querySelector("#open");

  trigger.addEventListener("click", () => {
    dialog.showModal();
  });

  dialog.addEventListener("close", () => {
    if (trigger.isConnected) trigger.focus();
  });
</script>
```

For production use, define initial focus deliberately, ensure the heading and content are understandable, and test Escape and focus restoration. A destructive confirmation may initially focus the least destructive action.

### 4.4 Focus indicators

Do not remove outlines without providing an equally visible alternative. Focus must be distinguishable from hover and selected states.

```css
:focus-visible {
  outline: 3px solid currentColor;
  outline-offset: 3px;
}
```

Use design tokens and contrast checks to ensure focus remains visible against adjacent colors and component boundaries.

## 5. ARIA Patterns and Keyboard Contracts

The WAI-ARIA Authoring Practices Guide (APG) documents recommended interaction patterns. A role alone does not implement the pattern.

Examples:
- **Tabs:** Tab moves into the tab list; arrow keys move among tabs; selection and associated panel state stay synchronized. Automatic versus manual activation depends on panel loading and interaction design.
- **Disclosure:** A button exposes expanded/collapsed state and controls a panel. Enter and Space activate it.
- **Menu button:** A button opens a menu and exposes expanded state; menu items follow the menu keyboard pattern.
- **Combobox:** Input, popup, active option, selected value, and keyboard behavior must remain coherent.
- **Tree view:** Hierarchical items need explicit focus and expansion behavior.

Do not mix patterns casually. For example, a navigation list of ordinary links is often better represented as a `nav` with links than as an ARIA application menu. The menu role implies a specialized keyboard model that users may not expect for site navigation.

## 6. Live Regions and Dynamic Updates

Asynchronous interfaces update without full-page navigation. Users who cannot see the screen may not know that a result, error, or status has appeared.

Use a live region for concise status messages where appropriate:

```html
<p role="status" aria-live="polite" id="save-status"></p>
<p role="alert" id="urgent-error"></p>
```

- `status` is generally polite and should not interrupt the current task.
- `alert` is assertive and should be reserved for important, time-sensitive information.
- `aria-live` announces changes in a region; it does not move focus.

Avoid announcing every keystroke or large content subtree. Excessive announcements overwhelm users. Update the smallest region that communicates the meaningful change.

## 7. Implementation and Testing Strategy

For every custom widget, document:
- Role and accessible name.
- Supported states and their source of truth.
- Tab entry and exit behavior.
- Arrow-key, Enter, Space, Escape, and Home/End behavior where relevant.
- Focus movement and restoration.
- Disabled and unavailable behavior.
- Announcement strategy for asynchronous changes.

Test with keyboard alone before adding a screen reader. Then inspect names, roles, states, and announcements with representative assistive technology. Automated tools cannot verify the complete interaction contract.

## 8. Common Mistakes and Best Practices

**Mistakes**
- Adding `role="button"` without implementing keyboard activation.
- Using `aria-expanded` but never updating it.
- Using `aria-describedby` as the only accessible name.
- Adding positive tabindex values.
- Moving focus unexpectedly after every update.
- Using live regions for large, noisy updates.
- Trapping focus in a non-modal component.
- Failing to restore focus after closing a dialog.
- Treating a navigation list as an application menu without need.

**Best practices**
- Start from native controls and native interaction patterns.
- Follow APG patterns when building custom widgets.
- Keep focus, selection, and ARIA state distinct.
- Keep DOM order and visual order consistent.
- Make focus visible and predictable.
- Keep live announcements concise and purposeful.
- Write keyboard behavior down as a component contract and test it.

## 9. Interview Questions and Answers

### Q1. What is ARIA and when should you use it?
ARIA communicates accessibility semantics such as roles, names, states, properties, and relationships. Use it when native HTML does not adequately express a custom widget or relationship. It does not create keyboard behavior or focus management.

### Q2. What is the first rule of ARIA?
If a native HTML element already provides the semantics and behavior needed, use it instead of recreating it with ARIA. Native elements are generally more robust and require less custom code.

### Q3. What is the difference between aria-label and aria-labelledby?
Both can provide an accessible name. `aria-label` supplies a string directly; `aria-labelledby` references one or more elements whose text supplies the name. Prefer referencing visible text when it already exists.

### Q4. What is aria-describedby used for?
It associates an element with supplementary descriptive text such as instructions, hints, or error details. It is not normally a replacement for the element's accessible name.

### Q5. Why should positive tabindex values be avoided?
They create a priority order separate from DOM order. Insertions and layout changes can make focus order confusing and difficult to maintain. Use natural order, tabindex 0, and tabindex -1 only when needed.

### Q6. Explain roving tabindex.
It is a composite-widget technique in which one item is in the sequential Tab order and arrow keys move focus among sibling items. The focused item gets tabindex 0 while others receive -1. It is appropriate only for patterns whose keyboard model expects one Tab stop.

### Q7. How should focus behave in a modal dialog?
Move focus into the dialog on open, keep interaction within the modal while it is modal, provide a close path, and restore focus to the invoker or a logical successor on close. Test the complete lifecycle.

### Q8. What is the difference between aria-live and moving focus?
A live region announces changed content without changing the user's current focus. Moving focus changes where keyboard input goes. Use a live region for status feedback; move focus only when the interaction requires a new point of attention.

### Q9. What is a keyboard trap?
A condition where a keyboard user can move focus into a component but cannot move out using expected keyboard mechanisms. Modal dialogs intentionally constrain focus while open, but must provide a reliable way to close or leave the modal.

### Q10. How would you review a custom dropdown?
Verify its semantic pattern, accessible name, expanded state, selected value, keyboard contract, focus behavior, popup relationship, and announcements. Compare its behavior to a suitable APG pattern and test with keyboard and screen reader.

## 10. Practical Exercises

1. Build a disclosure widget with a native button, expanded state, and controlled panel. Test keyboard activation.
2. Implement a tab interface using roving tabindex and arrow-key navigation. Document automatic or manual activation and why.
3. Add a modal confirmation dialog. Test initial focus, Escape, focus containment, and restoration.
4. Create a search results status region that announces result counts without moving focus.
5. Audit a custom menu or dropdown against its chosen APG pattern and record missing keyboard behaviors.

## Key Takeaways

- ARIA changes exposed semantics; it does not supply interaction behavior.
- Native HTML should be the default.
- Focus, selection, and state are distinct concepts.
- DOM order should normally define the keyboard sequence.
- Custom widgets need a documented keyboard and focus contract.
- Dialogs require deliberate focus entry and restoration.
- Live regions should announce meaningful updates without unnecessary interruption.

## Further Reading

- [W3C WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/)
- [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [Accessible Name and Description Computation](https://www.w3.org/TR/accname-1.2/)
- [MDN: ARIA](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA)
- [MDN: tabindex](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex)

---
**Next chapter:** Accessible Forms, Screen Readers and Visual Design.
