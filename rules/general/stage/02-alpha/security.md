# Alpha — Security

Security requirements for Alpha stage.

---

## Philosophy

Alpha security builds on MVP. Add **authentication hardening** and **authorization basics**.

---

## Required (MVP +)

### Everything from MVP

- [ ] No hardcoded secrets
- [ ] Input validation
- [ ] Password hashing
- [ ] HTTPS

### Authorization

- [ ] Users can only access their own data
- [ ] Admin routes protected
- [ ] Role checks where needed

```javascript
// Basic authorization
app.get('/projects/:id', async (req, res) => {
  const project = await db.getProject(req.params.id);
  
  // Check ownership
  if (project.ownerId !== req.user.id) {
    return res.status(403).json({ error: 'Forbidden' });
  }
  
  res.json(project);
});
```

### Session Security

- [ ] Sessions expire appropriately
- [ ] Session invalidated on password change
- [ ] Secure cookie flags set

```javascript
app.use(session({
  secret: process.env.SESSION_SECRET,
  cookie: {
    secure: true,      // HTTPS only
    httpOnly: true,    // No JS access
    sameSite: 'lax',   // CSRF protection
    maxAge: 24 * 60 * 60 * 1000, // 24 hours
  },
}));
```

### Logging

- [ ] Authentication failures logged
- [ ] Authorization failures logged
- [ ] No sensitive data in logs

```javascript
// Log security events
logger.warn('Auth failure', {
  ip: req.ip,
  email: req.body.email, // Don't log passwords
  reason: 'invalid_password',
});
```

---

## Not Required (Yet)

These can wait for Beta:

- Rate limiting
- Full CSRF protection
- Security headers (CSP, etc.)
- Vulnerability scanning

---

## Quick Checklist

- [ ] All MVP security ✓
- [ ] Authorization checks on all routes
- [ ] Session security configured
- [ ] Security events logged
- [ ] Admin functions protected

---

## See Also

- `../01-mvp/security.md` — MVP security
- `../03-beta/security.md` — Beta security
