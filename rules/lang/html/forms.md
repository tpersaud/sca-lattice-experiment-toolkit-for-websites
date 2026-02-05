# HTML — Forms

Input types, validation attributes, and autocomplete.

---

## Applies When

- Creating user input interfaces
- Building forms for data collection
- Implementing client-side validation

---

## Form Structure

### Accessible Form Pattern

```html
<form id="contact-form" novalidate>
  <div class="form-group">
    <label for="name">
      Full Name <span aria-hidden="true">*</span>
    </label>
    <input
      type="text"
      id="name"
      name="name"
      autocomplete="name"
      required
      aria-required="true"
      aria-describedby="name-hint name-error"
    >
    <span id="name-hint" class="form-hint">As it appears on your ID</span>
    <span id="name-error" class="form-error" role="alert" hidden></span>
  </div>
  
  <button type="submit">Submit</button>
</form>
```

### Required Elements

| Element | Purpose |
|---------|---------|
| `<label for="">` | Links label to input |
| `aria-describedby` | Links hints and errors |
| `role="alert"` | Announces errors to screen readers |
| `novalidate` | Disable browser validation (use JS) |

---

## Input Types

### Text Inputs

```html
<!-- Standard text -->
<input type="text" name="username">

<!-- Email (validates format, email keyboard) -->
<input type="email" name="email" inputmode="email">

<!-- Password -->
<input type="password" name="password" minlength="8">

<!-- URL -->
<input type="url" name="website">

<!-- Phone (phone keypad) -->
<input type="tel" name="phone" inputmode="tel">

<!-- Search -->
<input type="search" name="q">
```

### Numeric Inputs

```html
<!-- Number with constraints -->
<input type="number" name="quantity" min="1" max="100" step="1">

<!-- Numeric keyboard (no spinner) -->
<input type="text" name="zipcode" inputmode="numeric" pattern="[0-9]*">

<!-- Currency -->
<input type="text" name="price" inputmode="decimal">
```

### Date/Time Inputs

```html
<!-- Date picker -->
<input type="date" name="birthdate" min="1900-01-01" max="2026-12-31">

<!-- Time picker -->
<input type="time" name="meeting-time">

<!-- Date and time -->
<input type="datetime-local" name="appointment">

<!-- Month -->
<input type="month" name="card-expiry">
```

### Other Inputs

```html
<!-- Color picker -->
<input type="color" name="theme-color" value="#3b82f6">

<!-- File upload -->
<input type="file" name="document" accept=".pdf,.doc,.docx">

<!-- Multiple files -->
<input type="file" name="photos" accept="image/*" multiple>

<!-- Hidden data -->
<input type="hidden" name="csrf" value="token123">
```

---

## inputmode Attribute

Suggests keyboard type on mobile.

| Value | Keyboard |
|-------|----------|
| `text` | Standard |
| `numeric` | Numbers only |
| `decimal` | Numbers with decimal |
| `tel` | Phone keypad |
| `email` | Email keyboard (@ visible) |
| `url` | URL keyboard (/ visible) |
| `search` | Search keyboard |

```html
<!-- Credit card: numbers only, no spinner -->
<input type="text" inputmode="numeric" pattern="[0-9 ]*">
```

---

## Validation Attributes

### Built-in Validation

```html
<!-- Required field -->
<input required aria-required="true">

<!-- Length constraints -->
<input minlength="8" maxlength="100">

<!-- Numeric constraints -->
<input type="number" min="0" max="100">

<!-- Pattern matching -->
<input pattern="[A-Za-z]{3}" title="Three letters">
```

### Custom Validation Message

```javascript
input.setCustomValidity('Please enter a valid value');
input.reportValidity();

// Clear custom error
input.setCustomValidity('');
```

---

## Autocomplete Values

### Personal Information

```html
<input autocomplete="name">           <!-- Full name -->
<input autocomplete="given-name">     <!-- First name -->
<input autocomplete="family-name">    <!-- Last name -->
<input autocomplete="email">
<input autocomplete="tel">
<input autocomplete="bday">           <!-- Birthday -->
```

### Address

```html
<input autocomplete="street-address">
<input autocomplete="address-line1">
<input autocomplete="address-line2">
<input autocomplete="address-level2"> <!-- City -->
<input autocomplete="address-level1"> <!-- State/Province -->
<input autocomplete="postal-code">
<input autocomplete="country">
<input autocomplete="country-name">
```

### Payment

```html
<input autocomplete="cc-name">        <!-- Cardholder name -->
<input autocomplete="cc-number">      <!-- Card number -->
<input autocomplete="cc-exp">         <!-- Expiry (MM/YY) -->
<input autocomplete="cc-exp-month">
<input autocomplete="cc-exp-year">
<input autocomplete="cc-csc">         <!-- Security code -->
```

### Credentials

```html
<input autocomplete="username">
<input autocomplete="current-password">
<input autocomplete="new-password">
<input autocomplete="one-time-code">  <!-- 2FA code -->
```

---

## Select and Option

```html
<label for="country">Country</label>
<select id="country" name="country" required>
  <option value="">Select a country</option>
  <optgroup label="North America">
    <option value="us">United States</option>
    <option value="ca">Canada</option>
  </optgroup>
  <optgroup label="Europe">
    <option value="uk">United Kingdom</option>
    <option value="de">Germany</option>
  </optgroup>
</select>
```

---

## Radio and Checkbox

### Radio Group

```html
<fieldset>
  <legend>Shipping Method</legend>
  
  <input type="radio" id="standard" name="shipping" value="standard" checked>
  <label for="standard">Standard (5-7 days)</label>
  
  <input type="radio" id="express" name="shipping" value="express">
  <label for="express">Express (2-3 days)</label>
</fieldset>
```

### Checkboxes

```html
<fieldset>
  <legend>Preferences</legend>
  
  <input type="checkbox" id="newsletter" name="newsletter" value="yes">
  <label for="newsletter">Subscribe to newsletter</label>
  
  <input type="checkbox" id="terms" name="terms" value="accepted" required>
  <label for="terms">I accept the terms <span aria-hidden="true">*</span></label>
</fieldset>
```

---

## Textarea

```html
<label for="message">Message</label>
<textarea
  id="message"
  name="message"
  rows="5"
  maxlength="1000"
  placeholder="Enter your message..."
  required
></textarea>
```

---

## Checklist

- [ ] All inputs have linked labels
- [ ] `autocomplete` on common fields
- [ ] `inputmode` for mobile keyboards
- [ ] Validation attributes match requirements
- [ ] Error messages linked with `aria-describedby`
- [ ] Fieldsets group related inputs
- [ ] Required fields marked visually and with `aria-required`

---

## See Also

- `semantic.md` — Document structure
- `../../discipline/web-ui/html.md` — Form validation patterns
- `../../discipline/web-ui/accessibility.md` — ARIA for forms
