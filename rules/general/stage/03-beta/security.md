# Beta — Security

Security requirements for Beta stage.

---

## Philosophy

Beta security adds **defense in depth**. External users mean external threats.

---

## Required (Alpha +)

### Everything from Alpha

- [ ] All MVP security
- [ ] Authorization
- [ ] Session security
- [ ] Security logging

### Rate Limiting

```javascript
import rateLimit from 'express-rate-limit';

// General API limit
app.use('/api/', rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per window
}));

// Stricter for auth
app.use('/api/auth/', rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5, // 5 attempts per window
}));
```

### Security Headers

```javascript
import helmet from 'helmet';

app.use(helmet());

// Or configure individually
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'"],
    styleSrc: ["'self'", "'unsafe-inline'"],
  },
}));
```

### CSRF Protection

```javascript
import csrf from 'csurf';

app.use(csrf({ cookie: true }));

// Include token in forms
app.get('/form', (req, res) => {
  res.render('form', { csrfToken: req.csrfToken() });
});
```

### Input Sanitization

```javascript
import DOMPurify from 'isomorphic-dompurify';

// Sanitize user-generated HTML
const cleanHtml = DOMPurify.sanitize(userInput);
```

### Dependency Audit

```bash
# Run regularly
npm audit

# Fix automatically where possible
npm audit fix
```

---

## Security Checklist

- [ ] All Alpha security ✓
- [ ] Rate limiting on all endpoints
- [ ] Security headers (Helmet)
- [ ] CSRF protection
- [ ] Input sanitization
- [ ] Dependencies audited
- [ ] No known vulnerabilities

---

## Recommended Scans

### Automated

```bash
# OWASP ZAP (free)
docker run -t owasp/zap2docker-stable zap-baseline.py -t https://myapp.com

# Snyk
npx snyk test
```

### Manual Review

- [ ] Authentication flows
- [ ] Authorization logic
- [ ] File uploads
- [ ] API endpoints

---

## See Also

- `../02-alpha/security.md` — Alpha security
- `../04-prod/security.md` — Production security
