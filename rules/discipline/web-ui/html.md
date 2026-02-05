# HTML Rules

Document structure, forms, validation, and semantic markup for web UI.

---

## Applies When

- Building browser-based interfaces
- Creating forms and interactive elements
- Structuring page content

## Ignore When

- Building APIs (no HTML output)
- Server-side only processing

---

## Project Structure

```
project/
├── public/
│   └── index.html
├── src/
│   ├── css/
│   │   └── main.css
│   └── js/
│       ├── main.js
│       └── [feature]/
│           ├── index.js
│           └── [module].js
├── assets/
└── docs/
```

**Depth Limit:** Max 3 levels from `src/`.

**Barrel Files:** Every folder with 2+ exports gets an `index.js`.

---

## Document Foundation

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Page Title | Brand</title>
</head>
<body>
  <a href="#main" class="skip-link">Skip to content</a>
  <header role="banner">...</header>
  <main id="main" role="main">...</main>
  <footer role="contentinfo">...</footer>
</body>
</html>
```

---

## Form Structure

### Accessible Form Pattern

```html
<form id="contact-form" novalidate>
  <div class="form-group">
    <label for="name">Full Name <span aria-hidden="true">*</span></label>
    <input
      type="text"
      id="name"
      name="name"
      autocomplete="name"
      required
      aria-required="true"
      aria-describedby="name-error"
    >
    <span id="name-error" class="form-error" role="alert" hidden></span>
  </div>
  
  <button type="submit">Submit</button>
</form>
```

### Required Elements

| Element | Purpose |
|---------|---------|
| `<label>` with `for` | Links label to input (accessibility) |
| `aria-describedby` | Links error message to input |
| `role="alert"` | Announces errors to screen readers |
| `autocomplete` | Enables browser autofill |

---

## Input Types

### Use Correct Types

```html
<!-- Email: triggers email keyboard on mobile -->
<input type="email" inputmode="email" autocomplete="email">

<!-- Phone: triggers numeric keyboard -->
<input type="tel" inputmode="tel" autocomplete="tel">

<!-- Numbers: use inputmode, not type="number" for most cases -->
<input type="text" inputmode="numeric" pattern="[0-9]*">

<!-- Password -->
<input type="password" autocomplete="new-password" minlength="8">

<!-- Date -->
<input type="date" min="2024-01-01" max="2030-12-31">
```

### inputmode Values

| Value | Keyboard |
|-------|----------|
| `text` | Standard keyboard |
| `numeric` | Numbers only |
| `decimal` | Numbers with decimal |
| `tel` | Phone keypad |
| `email` | Email keyboard (@ visible) |
| `url` | URL keyboard (/ visible) |

---

## Validation

### Validate on Blur (Not Input)

```javascript
// ✅ Validates when user leaves field
input.addEventListener('blur', validate);

// ✅ Re-validate on input AFTER first error
input.addEventListener('blur', () => {
  validate(input);
  input.addEventListener('input', () => validate(input));
});
```

### Validation Function

```javascript
function validate(input) {
  const errorEl = document.getElementById(`${input.id}-error`);
  
  input.classList.remove('input--valid', 'input--invalid');
  
  if (input.validity.valid) {
    input.classList.add('input--valid');
    input.setAttribute('aria-invalid', 'false');
    errorEl.hidden = true;
    return true;
  }
  
  input.classList.add('input--invalid');
  input.setAttribute('aria-invalid', 'true');
  errorEl.textContent = getErrorMessage(input);
  errorEl.hidden = false;
  return false;
}
```

### User-Friendly Error Messages

```javascript
function getErrorMessage(input) {
  const { validity } = input;
  const label = input.labels?.[0]?.textContent || input.name;
  
  if (validity.valueMissing) return `Please enter your ${label.toLowerCase()}`;
  if (validity.typeMismatch && input.type === 'email') return 'Please enter a valid email address';
  if (validity.tooShort) return `Must be at least ${input.minLength} characters`;
  if (validity.patternMismatch) return input.title || 'Please match the requested format';
  
  return 'Invalid value';
}
```

---

## Form Submission

### Prevent Double Submit

```javascript
form.addEventListener('submit', async (e) => {
  e.preventDefault();
  
  const submitBtn = form.querySelector('[type="submit"]');
  if (submitBtn.disabled) return;
  
  submitBtn.disabled = true;
  submitBtn.setAttribute('aria-busy', 'true');
  submitBtn.textContent = 'Submitting...';
  
  try {
    await submitForm();
  } finally {
    submitBtn.disabled = false;
    submitBtn.setAttribute('aria-busy', 'false');
    submitBtn.textContent = 'Submit';
  }
});
```

---

## Security

### CSRF Protection

```html
<input type="hidden" name="_csrf" value="<%= csrfToken %>">
```

### Honeypot (Bot Protection)

```html
<input type="text" name="website" class="visually-hidden" tabindex="-1" autocomplete="off">
```

---

## Autocomplete Values

```html
<!-- Personal -->
<input autocomplete="name">
<input autocomplete="email">
<input autocomplete="tel">

<!-- Address -->
<input autocomplete="street-address">
<input autocomplete="city">
<input autocomplete="postal-code">
<input autocomplete="country">

<!-- Payment -->
<input autocomplete="cc-name">
<input autocomplete="cc-number">
<input autocomplete="cc-exp">
```

---

## Checklist

- [ ] All inputs have linked labels
- [ ] Correct input types and inputmode
- [ ] autocomplete attributes for common fields
- [ ] Client AND server validation
- [ ] User-friendly error messages
- [ ] Errors linked with aria-describedby
- [ ] Submit button disabled during submission
- [ ] CSRF token included
- [ ] Touch targets minimum 44x44px

---

## Depends On

- `../../general/core/01-precision-contracts.md` — Error handling

## See Also

- `css.md` — Form styling
- `accessibility.md` — ARIA patterns
