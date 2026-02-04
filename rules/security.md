# Security Rules (2026 Standards)

## Content Security Policy (CSP)

### Strict CSP Header

```html
<meta
  http-equiv="Content-Security-Policy"
  content="
  default-src 'self';
  script-src 'self';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https:;
  font-src 'self';
  connect-src 'self';
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self';
"
/>
```

### CSP Directives Explained

| Directive                          | Purpose                                          |
| ---------------------------------- | ------------------------------------------------ |
| `default-src 'self'`               | Only load from same origin                       |
| `script-src 'self'`                | No inline scripts, no eval                       |
| `style-src 'self' 'unsafe-inline'` | Allow inline styles (needed for many frameworks) |
| `frame-ancestors 'none'`           | Prevent clickjacking                             |
| `base-uri 'self'`                  | Prevent base tag hijacking                       |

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

### Trusted Types API (2026 Standard)

```javascript
// Enable Trusted Types enforcement
// CSP header: require-trusted-types-for 'script'

if (window.trustedTypes) {
  const policy = trustedTypes.createPolicy('default', {
    createHTML: (input) => DOMPurify.sanitize(input),
  });
}
```

### Escape Output by Context

| Context        | Escape Method                       |
| -------------- | ----------------------------------- |
| HTML body      | `textContent` or HTML entity encode |
| HTML attribute | Attribute encode, quote attributes  |
| JavaScript     | JSON.stringify()                    |
| URL            | encodeURIComponent()                |
| CSS            | CSS escape or whitelist values      |

---

## HTTPS Enforcement

### HSTS Header (Required)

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
  httpOnly: true, // No JS access
  secure: true, // HTTPS only
  sameSite: 'Strict', // CSRF protection
  maxAge: 3600000, // 1 hour
});
```

---

## Input Validation

### Validate on Server (Always)

```javascript
// Client validation is UX, server validation is security
const schema = {
  email: (v) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v),
  age: (v) => Number.isInteger(v) && v > 0 && v < 150,
};

function validate(data, schema) {
  for (const [field, validator] of Object.entries(schema)) {
    if (!validator(data[field])) {
      throw new Error(`Invalid ${field}`);
    }
  }
}
```

### Sanitize Before Database

```javascript
// Parameterized queries - NEVER concatenate
// ❌ `SELECT * FROM users WHERE id = ${userId}`
// ✅ Parameterized
db.query('SELECT * FROM users WHERE id = ?', [userId]);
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

## Security Headers (Complete Set)

```
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'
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

## Third-Party Scripts

### Subresource Integrity (SRI)

```html
<script
  src="https://cdn.example.com/lib.js"
  integrity="sha384-oqVuAfXRKap7fdgcCY5uykM6+R9GqQ8K/..."
  crossorigin="anonymous"
></script>
```

### Minimize Third-Party Dependencies

- Each dependency is an attack surface
- Audit with `npm audit` regularly
- Pin versions, don't use `latest`

---

## Checklist

- [ ] CSP header configured
- [ ] HTTPS enforced with HSTS
- [ ] No innerHTML with user data
- [ ] All inputs validated server-side
- [ ] Cookies are httpOnly, secure, sameSite
- [ ] Security headers set
- [ ] Third-party scripts use SRI
- [ ] npm audit clean
