# Production — Accessibility

WCAG 2.1 AA compliance requirements for Production.

---

## Philosophy

Production accessibility ensures **everyone can use your product**. It's not optional — it's a core quality requirement.

---

## Required: WCAG 2.1 AA

### Perceivable

#### Text Alternatives

- [ ] All images have `alt` text
- [ ] Decorative images have `alt=""`
- [ ] Complex images have long descriptions
- [ ] Icons have accessible names

```html
<!-- ✅ Informative image -->
<img src="chart.png" alt="Sales increased 25% in Q4">

<!-- ✅ Decorative image -->
<img src="decoration.png" alt="">

<!-- ✅ Icon button -->
<button aria-label="Close dialog">
  <svg>...</svg>
</button>
```

#### Color Contrast

| Element | Minimum Ratio |
|---------|---------------|
| Normal text | 4.5:1 |
| Large text (18px+) | 3:1 |
| UI components | 3:1 |

```css
/* ✅ Good contrast */
.text { color: #333; background: #fff; } /* 12.6:1 */

/* ❌ Poor contrast */
.text { color: #999; background: #fff; } /* 2.8:1 */
```

#### Don't Rely on Color Alone

```html
<!-- ❌ Color only -->
<span class="red">Error</span>

<!-- ✅ Color + icon + text -->
<span class="error">
  <svg aria-hidden="true">⚠</svg>
  Error: Invalid email
</span>
```

---

### Operable

#### Keyboard Navigation

- [ ] All interactive elements focusable
- [ ] Logical tab order
- [ ] No keyboard traps
- [ ] Skip links for main content

```html
<!-- Skip link -->
<a href="#main" class="skip-link">Skip to main content</a>

<!-- Logical structure -->
<nav>...</nav>
<main id="main">...</main>
```

#### Focus Indicators

```css
/* ✅ Visible focus */
:focus {
  outline: 2px solid #0066cc;
  outline-offset: 2px;
}

/* ❌ Never do this without replacement */
:focus { outline: none; }
```

#### Focus Management

```javascript
// After opening modal
modal.querySelector('[autofocus]')?.focus();

// After closing modal
previouslyFocusedElement.focus();

// After route change (SPA)
document.querySelector('h1')?.focus();
```

---

### Understandable

#### Labels and Instructions

```html
<!-- ✅ Labeled input -->
<label for="email">Email address</label>
<input type="email" id="email" aria-describedby="email-hint">
<span id="email-hint">We'll never share your email</span>

<!-- ✅ Error message -->
<input type="email" aria-invalid="true" aria-describedby="email-error">
<span id="email-error" role="alert">Please enter a valid email</span>
```

#### Error Identification

- [ ] Errors identified in text (not just color)
- [ ] Error messages near the field
- [ ] Suggestions for correction
- [ ] Focus moved to first error

---

### Robust

#### Valid HTML

```bash
# Validate HTML
npx html-validate src/**/*.html
```

#### ARIA Usage

```html
<!-- ✅ Landmark roles -->
<header role="banner">
<nav role="navigation">
<main role="main">
<footer role="contentinfo">

<!-- ✅ Live regions for dynamic content -->
<div role="status" aria-live="polite">
  3 items in cart
</div>

<div role="alert" aria-live="assertive">
  Error: Payment failed
</div>
```

---

## Testing

### Automated

```bash
# axe-core
npm install -D @axe-core/cli
npx axe https://yoursite.com

# Lighthouse
npx lighthouse https://yoursite.com --only-categories=accessibility

# Pa11y
npx pa11y https://yoursite.com
```

### Manual

- [ ] Keyboard-only navigation
- [ ] Screen reader testing (VoiceOver, NVDA)
- [ ] Zoom to 200%
- [ ] High contrast mode
- [ ] Reduced motion preference

### Screen Reader Testing

| Platform | Screen Reader |
|----------|---------------|
| macOS | VoiceOver (built-in) |
| Windows | NVDA (free), JAWS |
| Mobile iOS | VoiceOver |
| Mobile Android | TalkBack |

---

## Common Patterns

### Modal Dialog

```html
<div role="dialog" aria-modal="true" aria-labelledby="modal-title">
  <h2 id="modal-title">Confirm Action</h2>
  <p>Are you sure you want to proceed?</p>
  <button>Cancel</button>
  <button>Confirm</button>
</div>
```

### Tabs

```html
<div role="tablist">
  <button role="tab" aria-selected="true" aria-controls="panel1">Tab 1</button>
  <button role="tab" aria-selected="false" aria-controls="panel2">Tab 2</button>
</div>
<div role="tabpanel" id="panel1">Content 1</div>
<div role="tabpanel" id="panel2" hidden>Content 2</div>
```

### Form Validation

```html
<form aria-describedby="form-errors">
  <div id="form-errors" role="alert" aria-live="polite">
    Please fix 2 errors below
  </div>
  
  <label for="name">Name (required)</label>
  <input id="name" aria-required="true" aria-invalid="true" 
         aria-describedby="name-error">
  <span id="name-error">Name is required</span>
</form>
```

---

## Quick Checklist

- [ ] All images have alt text
- [ ] Color contrast meets minimums
- [ ] All interactive elements keyboard accessible
- [ ] Focus indicators visible
- [ ] Form inputs have labels
- [ ] Errors identified in text
- [ ] ARIA landmarks present
- [ ] Automated tests passing
- [ ] Manual screen reader test complete

---

## See Also

- `../../discipline/web-ui/` — HTML/CSS patterns
- `testing.md` — Accessibility in test suite
