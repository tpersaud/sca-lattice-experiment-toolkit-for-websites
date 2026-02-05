# Legacy — Security

Security requirements for Legacy systems.

---

## Philosophy

Legacy security is about **not getting worse**. You won't add new security features, but you must maintain what exists.

---

## Required (Ongoing)

### Security Patches

Apply within:

| Severity | Timeframe |
|----------|-----------|
| Critical | 24 hours |
| High | 7 days |
| Medium | 30 days |
| Low | Next maintenance window |

### Dependency Updates

```bash
# Regular vulnerability check
npm audit

# Update only security-related
npm audit fix

# Don't update for new features
# npm update ← Avoid this
```

### Certificate Management

- [ ] SSL certificates auto-renewed
- [ ] API keys rotated annually
- [ ] Service accounts audited

### Access Control

- [ ] Remove departed employees immediately
- [ ] Audit access quarterly
- [ ] Principle of least privilege

---

## What NOT to Do

### Don't Ignore Vulnerabilities

```markdown
❌ "It's legacy, we'll fix it when we migrate"
✅ "It's legacy, so we only patch critical issues"
```

### Don't Expand Attack Surface

```markdown
❌ Add new API endpoints
❌ Integrate new third-party services
❌ Enable new authentication methods
```

### Don't Let Monitoring Lapse

```markdown
✅ Keep security monitoring active
✅ Keep alerting configured
✅ Keep logs retained
```

---

## Reduced Scope

These can be descoped in legacy:

- [ ] Penetration testing (annual → biannual)
- [ ] Security audits (annual → as-needed)
- [ ] Compliance recertification (evaluate necessity)

But maintain:

- [ ] Vulnerability scanning
- [ ] Dependency monitoring
- [ ] Incident response capability

---

## Quick Checklist

- [ ] Security patches applied promptly
- [ ] Dependencies checked weekly
- [ ] Certificates valid
- [ ] Access controls current
- [ ] Monitoring active
- [ ] Incident response ready

---

## See Also

- `../04-prod/security.md` — Production security
- `../06-migration/` — Modernization path
