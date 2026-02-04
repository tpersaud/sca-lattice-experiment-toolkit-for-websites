# Forms & Validation Rules (2026 Standards)

## HTML Form Structure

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
    />
    <span id="name-error" class="form-error" role="alert" hidden></span>
  </div>

  <button type="submit">Submit</button>
</form>
```

### Required Elements

| Element              | Purpose                              |
| -------------------- | ------------------------------------ |
| `<label>` with `for` | Links label to input (accessibility) |
| `aria-describedby`   | Links error message to input         |
| `role="alert"`       | Announces errors to screen readers   |
| `autocomplete`       | Enables browser autofill             |

---

## Input Types

### Use Correct Types

```html
<!-- Email: triggers email keyboard on mobile -->
<input type="email" inputmode="email" autocomplete="email" />

<!-- Phone: triggers numeric keyboard -->
<input type="tel" inputmode="tel" autocomplete="tel" />

<!-- Numbers: use inputmode, not type="number" for most cases -->
<input type="text" inputmode="numeric" pattern="[0-9]*" />

<!-- Credit Card -->
<input type="text" inputmode="numeric" autocomplete="cc-number" />

<!-- Password -->
<input type="password" autocomplete="new-password" minlength="8" />

<!-- Date -->
<input type="date" min="2024-01-01" max="2030-12-31" />

<!-- Search -->
<input type="search" autocomplete="off" />
```

### inputmode Values

| Value     | Keyboard                   |
| --------- | -------------------------- |
| `text`    | Standard keyboard          |
| `numeric` | Numbers only               |
| `decimal` | Numbers with decimal       |
| `tel`     | Phone keypad               |
| `email`   | Email keyboard (@ visible) |
| `url`     | URL keyboard (/ visible)   |
| `search`  | Search keyboard            |

---

## Validation Strategy

### Client + Server Validation

```javascript
// Client: UX improvement (immediate feedback)
// Server: Security (NEVER trust client)

form.addEventListener('submit', async (e) => {
  e.preventDefault();

  // Client validation first
  if (!validateForm(form)) {
    return;
  }

  // Server validation
  try {
    const response = await fetch('/api/submit', {
      method: 'POST',
      body: new FormData(form),
    });

    const result = await response.json();

    if (!response.ok) {
      // Show server validation errors
      showServerErrors(result.errors);
      return;
    }

    showSuccess();
  } catch (error) {
    showError('Connection failed. Please try again.');
  }
});
```

---

## Real-Time Validation

### Validate on Blur (Not Input)

```javascript
// ❌ Too aggressive (validates while typing)
input.addEventListener('input', validate);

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

  // Clear previous state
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

---

## Error Messages

### User-Friendly Messages

```javascript
function getErrorMessage(input) {
  const { validity } = input;
  const label = input.labels?.[0]?.textContent || input.name;

  if (validity.valueMissing) {
    return `Please enter your ${label.toLowerCase()}`;
  }
  if (validity.typeMismatch) {
    if (input.type === 'email') return 'Please enter a valid email address';
    if (input.type === 'url') return 'Please enter a valid URL';
  }
  if (validity.tooShort) {
    return `Must be at least ${input.minLength} characters`;
  }
  if (validity.tooLong) {
    return `Must be no more than ${input.maxLength} characters`;
  }
  if (validity.rangeUnderflow) {
    return `Must be at least ${input.min}`;
  }
  if (validity.rangeOverflow) {
    return `Must be no more than ${input.max}`;
  }
  if (validity.patternMismatch) {
    return input.title || 'Please match the requested format';
  }

  return 'Invalid value';
}
```

### Error Styling

```css
.form-error {
  color: #dc2626;
  font-size: 0.875rem;
  margin-top: 0.25rem;
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.form-error::before {
  content: '⚠';
}

.input--invalid {
  border-color: #dc2626;
  box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.2);
}

.input--valid {
  border-color: #10b981;
}
```

---

## Form Patterns

### Password with Show/Hide

```html
<div class="form-group">
  <label for="password">Password</label>
  <div class="input-wrapper">
    <input type="password" id="password" autocomplete="new-password" />
    <button type="button" class="toggle-password" aria-label="Show password">
      <span class="icon-eye"></span>
    </button>
  </div>
</div>
```

```javascript
toggleBtn.addEventListener('click', () => {
  const isPassword = input.type === 'password';
  input.type = isPassword ? 'text' : 'password';
  toggleBtn.setAttribute(
    'aria-label',
    isPassword ? 'Hide password' : 'Show password'
  );
});
```

### Multi-Step Form

```javascript
const steps = document.querySelectorAll('.form-step');
let currentStep = 0;

function showStep(index) {
  steps.forEach((step, i) => {
    step.hidden = i !== index;
    step.setAttribute('aria-hidden', i !== index);
  });

  // Focus first input in new step
  steps[index].querySelector('input, select, textarea')?.focus();

  // Update progress indicator
  updateProgress(index);
}

function nextStep() {
  if (validateStep(currentStep)) {
    currentStep++;
    showStep(currentStep);
  }
}
```

---

## Autocomplete Values

### Common Values

```html
<!-- Personal -->
<input autocomplete="name" />
<input autocomplete="given-name" />
<input autocomplete="family-name" />
<input autocomplete="email" />
<input autocomplete="tel" />
<input autocomplete="bday" />

<!-- Address -->
<input autocomplete="street-address" />
<input autocomplete="address-line1" />
<input autocomplete="city" />
<input autocomplete="state" />
<input autocomplete="postal-code" />
<input autocomplete="country" />

<!-- Payment -->
<input autocomplete="cc-name" />
<input autocomplete="cc-number" />
<input autocomplete="cc-exp" />
<input autocomplete="cc-csc" />
```

---

## Form Submission

### Prevent Double Submit

```javascript
form.addEventListener('submit', async (e) => {
  e.preventDefault();

  const submitBtn = form.querySelector('[type="submit"]');

  // Prevent double submit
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

### Success State

```javascript
function showSuccess() {
  form.innerHTML = `
    <div class="form-success" role="status" aria-live="polite">
      <h2>Thank you!</h2>
      <p>Your submission was received.</p>
    </div>
  `;
}
```

---

## Security

### CSRF Protection

```html
<input type="hidden" name="_csrf" value="<%= csrfToken %>" />
```

### Honeypot (Bot Protection)

```html
<!-- Hidden from users, bots fill it -->
<input
  type="text"
  name="website"
  class="visually-hidden"
  tabindex="-1"
  autocomplete="off"
/>
```

```javascript
// Server: reject if honeypot is filled
if (formData.website) {
  return res.status(400).json({ error: 'Bot detected' });
}
```

---

## Checklist

- [ ] All inputs have linked labels
- [ ] Correct input types and inputmode
- [ ] autocomplete attributes for common fields
- [ ] Client AND server validation
- [ ] User-friendly error messages
- [ ] Errors linked with aria-describedby
- [ ] Focus moves to first error on submit
- [ ] Submit button disabled during submission
- [ ] CSRF token included
- [ ] Touch targets minimum 44x44px
