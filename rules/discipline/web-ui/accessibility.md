# Accessibility Rules

WCAG 2.2 AA compliance, ARIA patterns, and assistive technology support.

---

## Applies When

- Building any user-facing web interface
- Creating interactive components
- Handling dynamic content updates

## Ignore When

- Internal tooling with known user base (but still recommended)

---

## Screen Reader Support

### ARIA Landmarks

```html
<header role="banner">
  <nav role="navigation" aria-label="Main">...</nav>
</header>
<main role="main">...</main>
<aside role="complementary">...</aside>
<footer role="contentinfo">...</footer>
```

### Live Regions (Dynamic Content)

```html
<!-- Polite: waits for user to finish current task -->
<div aria-live="polite" aria-atomic="true">Status updated</div>

<!-- Assertive: interrupts immediately (use sparingly) -->
<div aria-live="assertive">Error: form submission failed</div>
```

### Interactive Elements

```html
<!-- Buttons must have accessible names -->
<button aria-label="Close dialog">×</button>

<!-- Icon-only buttons need labels -->
<button aria-label="Play video">
  <svg aria-hidden="true">...</svg>
</button>

<!-- Loading states -->
<button aria-busy="true" aria-disabled="true">Loading...</button>
```

### Hiding Content

```html
<!-- Hide from screen readers (decorative) -->
<img src="decoration.svg" alt="" aria-hidden="true">

<!-- Hide visually but keep for screen readers -->
<span class="visually-hidden">Additional context</span>
```

```css
.visually-hidden {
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
```

---

## Focus Management

```javascript
// When opening modal, move focus to it
dialog.showModal();
dialog.querySelector('[autofocus]')?.focus();

// When closing, return focus to trigger
dialog.close();
triggerButton.focus();
```

### Focus Visible Styles

```css
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

/* Remove default outline only when :focus-visible is supported */
:focus:not(:focus-visible) {
  outline: none;
}
```

---

## Audio/Video Alternatives

### Video Content

```html
<video controls>
  <source src="video.mp4" type="video/mp4">
  <track kind="captions" src="captions.vtt" srclang="en" label="English" default>
  <track kind="descriptions" src="descriptions.vtt" srclang="en" label="Audio Descriptions">
</video>
```

### Audio Content

- Provide full transcript below or linked
- Use `aria-describedby` to link transcript

### Visual Indicators for Audio Events

```css
/* Don't rely on audio alone - provide visual feedback */
.notification--success {
  border-left: 4px solid green;
  background: rgba(0, 255, 0, 0.1);
}

.notification--error {
  border-left: 4px solid red;
  background: rgba(255, 0, 0, 0.1);
}
```

---

## Form Accessibility

### Labels and Descriptions

```html
<label for="email">Email Address</label>
<input
  type="email"
  id="email"
  name="email"
  aria-describedby="email-hint email-error"
  aria-invalid="false"
  required
>
<span id="email-hint">We'll never share your email</span>
<span id="email-error" role="alert" hidden>Please enter a valid email</span>
```

### Error Handling

```javascript
// Announce errors to screen readers
input.setAttribute('aria-invalid', 'true');
errorSpan.hidden = false;
errorSpan.textContent = 'Error message';
// role="alert" will announce automatically
```

---

## Dynamic Content Updates

### Sorting Visualizer Example

```html
<!-- Announce step changes -->
<div aria-live="polite" class="visually-hidden">
  Step 5: Comparing values 42 and 17
</div>

<!-- Announce completion -->
<div aria-live="assertive" class="visually-hidden">
  Sorting complete. Array is now sorted.
</div>
```

---

## Server-Side Considerations

### Content-Language Header

Screen readers use this to select correct pronunciation.

```javascript
// Node.js
res.setHeader('Content-Language', 'en');
```

```apache
# Apache .htaccess
Header set Content-Language "en"
```

### Accessible Error Pages

404/500 pages must have:
- Proper `<title>`
- Skip link
- ARIA landmarks
- Clear error message
- Navigation back to home

### UTF-8 Everywhere

Special characters and screen reader pronunciation depend on proper encoding.

---

## Testing Checklist

- [ ] Navigate entire page with keyboard only (Tab, Shift+Tab, Enter, Escape)
- [ ] Test with screen reader (VoiceOver on Mac, NVDA on Windows)
- [ ] Verify all images have appropriate alt text
- [ ] Verify all form inputs have labels
- [ ] Verify color is not the only indicator of state
- [ ] Verify focus is visible on all interactive elements
- [ ] Verify videos have captions
- [ ] Verify dynamic content updates are announced
- [ ] Run Lighthouse accessibility audit (score 100)
- [ ] Run axe DevTools extension

---

## Depends On

- `../../general/core/00-precedence.md` — Override rules

## See Also

- `html.md` — Form structure
- `css.md` — Focus styles, contrast
