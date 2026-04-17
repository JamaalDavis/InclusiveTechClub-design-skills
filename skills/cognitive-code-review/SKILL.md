---
name: cognitive-code-review
description: "Review UI code (HTML, CSS, JavaScript, React/Vue/Svelte components) for cognitive accessibility anti-patterns. Use when reviewing a PR, auditing a component, or checking code before merge. Triggers on: code review, component review, PR review, accessibility audit, HTML review, React component, form component, check my code."
---

# Cognitive Accessibility Code Review

Review UI code for cognitive accessibility issues that automated tools
miss. This skill checks for anti-patterns in HTML structure, interactive
behaviour, dynamic updates, and content patterns.

## Reading Order and Structure

### Check: DOM Order Matches Visual Order
The DOM reading order is what screen readers and keyboard users follow.
Visual reordering via CSS does not change the reading order.

```html
<!-- Bad: visual order faked with CSS order/flexbox — keyboard flow breaks -->
<div style="display: flex;">
  <button style="order: 2">Back</button>
  <button style="order: 1">Next</button>
</div>

<!-- Good: DOM order matches intended reading order -->
<div style="display: flex;">
  <button>Back</button>
  <button>Next</button>
</div>
```

### Check: Heading Hierarchy
Headings convey document structure. Skipping levels (h1 → h3) breaks the
mental model for users who navigate by headings.

- One `<h1>` per page, matching the page title
- Levels should not skip (h2 → h4 is wrong)
- Headings describe content — not just style large text

### Check: Landmark Regions
Verify the page has semantic structure: `<main>`, `<nav>`, `<header>`,
`<footer>`, `<aside>`. Do not substitute `<div>` with a role attribute
when the native element exists.

## Form Accessibility

### Check: Label Association
Every input must have an associated label. Placeholder text is not a label.

```html
<!-- Bad: placeholder is not a label -->
<input type="email" placeholder="Email address">

<!-- Bad: label not associated -->
<label>Email address</label>
<input type="email">

<!-- Good: explicit association -->
<label for="email">Email address</label>
<input type="email" id="email">

<!-- Also good: wrapping label -->
<label>
  Email address
  <input type="email">
</label>
```

### Check: Error Association
Error messages must be programmatically linked to the field they describe.

```html
<!-- Bad: visual proximity only, not programmatic -->
<input type="email" id="email">
<p class="error">Enter a valid email address</p>

<!-- Good: aria-describedby links the error to the field -->
<input type="email" id="email" aria-describedby="email-error" aria-invalid="true">
<p id="email-error" role="alert">Enter a valid email address</p>
```

### Check: Required Fields
- Mark required programmatically with `required` or `aria-required="true"`
- Do not rely solely on colour or an asterisk to convey required status
- If using an asterisk, provide a legend: "* Required fields"

### Check: Group Related Fields
Use `<fieldset>` and `<legend>` for grouped inputs (radio buttons,
checkboxes, related address fields).

```html
<!-- Bad: visually grouped but not semantically -->
<div>
  <label>Card type</label>
  <input type="radio" name="card" id="visa"> <label for="visa">Visa</label>
  <input type="radio" name="card" id="mc"> <label for="mc">Mastercard</label>
</div>

<!-- Good: fieldset groups the question and the options -->
<fieldset>
  <legend>Card type</legend>
  <input type="radio" name="card" id="visa"> <label for="visa">Visa</label>
  <input type="radio" name="card" id="mc"> <label for="mc">Mastercard</label>
</fieldset>
```

## Dynamic Content and State Changes

### Check: Live Regions
Dynamic content updates (errors appearing, status messages, loading
completion) must use `aria-live` so they're announced to screen readers.

```html
<!-- Bad: status update invisible to screen readers -->
<div id="status">Saving...</div>

<!-- Good: polite announces when the user is idle -->
<div id="status" aria-live="polite" role="status">Saving...</div>

<!-- For urgent errors: assertive interrupts immediately -->
<div id="error" aria-live="assertive" role="alert"></div>
```

### Check: Focus Management
When content opens (modals, drawers, inline alerts), focus must move to
the new context. When it closes, focus returns to the trigger.

```js
// Bad: modal opens but focus stays at the trigger
modal.style.display = 'block';

// Good: move focus to the modal heading or first interactive element
modal.style.display = 'block';
modal.querySelector('h2, [autofocus], button').focus();

// On close: return focus to the trigger
modal.style.display = 'none';
trigger.focus();
```

### Check: Keyboard Trap in Modals
When a modal is open, Tab must cycle through only the modal's interactive
elements. Keyboard users must not be able to interact with content behind
the modal.

### Check: No Timeout Without Warning
If a session or form can expire, the user must be warned with enough time
to extend. Verify that any auto-logout logic warns at least 20 seconds
before expiry with a one-click extension.

## Motion and Distraction

### Check: prefers-reduced-motion
Any CSS animation or JS-driven motion must respect the system preference.

```css
/* Bad: animation plays regardless of preference */
.card { transition: transform 0.3s ease; }

/* Good: respect the preference */
@media (prefers-reduced-motion: no-preference) {
  .card { transition: transform 0.3s ease; }
}
```

### Check: No Autoplay
Verify no `<video>` or `<audio>` elements have `autoplay` without `muted`,
and that muted autoplay video can be paused by the user.

### Check: No Layout Shift After Load
Content that shifts position after the initial render disrupts attention.
Check for images without explicit `width`/`height`, late-loading ads, or
content injected after page load that displaces existing elements.

## Link and Button Text

### Check: Descriptive Link Text
Link text must describe the destination, not the action of clicking.

```html
<!-- Bad: no context -->
<a href="/report">Read more</a>
<a href="/apply">Click here</a>

<!-- Good: self-describing -->
<a href="/report">Read the 2025 accessibility report</a>
<a href="/apply">Apply for a grant</a>
```

### Check: Button vs Link
- `<button>` for actions that do something (submit, open, toggle)
- `<a href>` for navigation to a URL
- Never use `<div>` or `<span>` as interactive elements

### Check: Icon-Only Buttons
Icon-only buttons must have an accessible name.

```html
<!-- Bad: no accessible name -->
<button><svg>...</svg></button>

<!-- Good: visually hidden text or aria-label -->
<button aria-label="Close"><svg aria-hidden="true">...</svg></button>
```

## Colour and Visual Information

### Check: Colour Not the Sole Indicator
Any information conveyed by colour must also be conveyed by text, icon,
pattern, or shape.

```html
<!-- Bad: required field signalled only by red label -->
<label style="color: red">Email</label>

<!-- Good: text indicator in addition to colour -->
<label>Email <span aria-hidden="true">*</span><span class="sr-only">(required)</span></label>
```

### Check: Contrast Ratios
- Normal text (< 18px regular, < 14px bold): 4.5:1 minimum
- Large text (≥ 18px regular, ≥ 14px bold): 3:1 minimum
- Interactive component boundaries and focus indicators: 3:1 against adjacent colours

## Output Format

Present findings grouped by category (Structure, Forms, Dynamic Content,
Motion, Links/Buttons, Colour). For each issue:

| File / Component | Line | Issue | WCAG SC | Fix |
|-----------------|------|-------|---------|-----|

Severity: **Critical** (blocks task completion), **Major** (significant
difficulty), **Minor** (friction, low impact). List Critical issues first.
