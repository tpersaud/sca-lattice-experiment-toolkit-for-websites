# Security Baseline

Universal security rules for XSS prevention, CSP, input validation, and secure defaults.

---

## Applies When

- Any application that handles user input
- Any application exposed to the internet
- Any application that stores sensitive data

## Ignore When

- Never (security is always relevant)

---

## Content Security Policy (CSP)

### Strict CSP Header

```html
<meta http-equiv="Content-Security-Policy" content="
  default-src 'self';
  script-src 'self';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https:;
  font-src 'self';
  connect-src 'self';
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self';
">
```

### CSP Directives

| Directive | Purpose |
|-----------|---------|
| `default-src 'self'` | Only load from same origin |
| `script-src 'self'` | No inline scripts, no eval |
| `style-src 'self' 'unsafe-inline'` | Allow inline styles (framework needs) |
| `frame-ancestors 'none'` | Prevent clickjacking |
| `base-uri 'self'` | Prevent base tag hijacking |

---

## XSS Prevention

### Never Use innerHTML with User Data

```javascript
// ❌ DANGEROUS
element.innerHTML = userInput;

// ✅ SAFE
element.textContent = userInput;

// ✅ If HTML needed, sanitize first
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userInput);
```

### Trusted Types API

```javascript
if (window.trustedTypes) {
  const policy = trustedTypes.createPolicy('default', {
    createHTML: (input) => DOMPurify.sanitize(input),
  });
}
```

### Escape by Context

| Context | Method |
|---------|--------|
| HTML body | `textContent` or entity encode |
| HTML attribute | Attribute encode, quote values |
| JavaScript | `JSON.stringify()` |
| URL | `encodeURIComponent()` |
| CSS | CSS escape or whitelist values |

---

## Input Validation

### Server-Side Validation (Always Required)

```javascript
// Client validation = UX
// Server validation = Security

const schema = {
  email: (v) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v),
  age: (v) => Number.isInteger(v) && v > 0 && v < 150,
};

function validate(data, schema) {
  const errors = [];
  for (const [field, validator] of Object.entries(schema)) {
    if (!validator(data[field])) {
      errors.push({ field, message: `Invalid ${field}` });
    }
  }
  if (errors.length) throw new ValidationError(errors);
}
```

### Parameterized Queries (Always)

```javascript
// ❌ SQL Injection vulnerable
db.query(`SELECT * FROM users WHERE id = ${userId}`);

// ✅ Parameterized
db.query('SELECT * FROM users WHERE id = ?', [userId]);
```

---

## HTTPS Enforcement

### HSTS Header

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

### Redirect HTTP to HTTPS

```javascript
// Node.js
if (req.headers['x-forwarded-proto'] !== 'https') {
  return res.redirect(301, `https://${req.headers.host}${req.url}`);
}
```

### Secure Cookies

```javascript
res.cookie('session', token, {
  httpOnly: true,    // No JS access
  secure: true,      // HTTPS only
  sameSite: 'Strict', // CSRF protection
  maxAge: 3600000,   // 1 hour
});
```

---

## Security Headers (Complete Set)

```
Content-Security-Policy: default-src 'self'; script-src 'self'
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), camera=(), microphone=()
```

### Node.js (Helmet)

```javascript
import helmet from 'helmet';
app.use(helmet());
```

---

## Authentication Security

### Password Requirements (NIST 2024)

- Minimum 8 characters (no maximum)
- Check against breached password lists
- No complexity rules (they reduce security)
- Allow paste in password fields

### Session Management

```javascript
// Regenerate session ID after login
req.session.regenerate((err) => {
  req.session.userId = user.id;
});

// Set session timeout
req.session.cookie.maxAge = 30 * 60 * 1000; // 30 minutes
```

---

## Third-Party Scripts

### Subresource Integrity (SRI)

```html
<script
  src="https://cdn.example.com/lib.js"
  integrity="sha384-oqVuAfXRKap7fdgcCY5uykM6+R9GqQ8K/..."
  crossorigin="anonymous"
></script>
```

### Minimize Dependencies

- Each dependency is an attack surface
- Audit with `npm audit` regularly
- Pin versions, don't use `latest`

---

## Checklist

- [ ] CSP header configured
- [ ] HTTPS enforced with HSTS
- [ ] No innerHTML with user data
- [ ] All inputs validated server-side
- [ ] Parameterized queries for all database access
- [ ] Cookies are httpOnly, secure, sameSite
- [ ] Security headers set
- [ ] Third-party scripts use SRI
- [ ] Dependencies audited (`npm audit`)

---

## Depends On

- `00-precedence.md` — Project rules win
- `01-precision-contracts.md` — Input validation contracts

## See Also

- `../../discipline/web-ui/html.md` — Form security (CSRF, honeypot)
