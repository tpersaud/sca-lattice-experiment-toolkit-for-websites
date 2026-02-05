# Production — Security

Full security requirements for Production.

---

## Philosophy

Production security is **comprehensive**. Assume attackers are actively trying to compromise your system.

---

## Required (Beta +)

### Everything from Beta

- [ ] All previous security
- [ ] Rate limiting
- [ ] Security headers
- [ ] CSRF protection
- [ ] Dependency audit

### Security Audit

Professional review of:

- [ ] Authentication system
- [ ] Authorization logic
- [ ] Data handling
- [ ] API security
- [ ] Infrastructure

### Penetration Testing

```markdown
## Pentest Scope

- External network penetration
- Web application testing
- API security testing
- Social engineering (optional)

## Findings Resolution

- Critical: Fix before launch
- High: Fix within 7 days
- Medium: Fix within 30 days
- Low: Track in backlog
```

### Compliance (As Required)

| Compliance | When Required |
|------------|---------------|
| GDPR | EU user data |
| SOC 2 | Enterprise customers |
| HIPAA | Health data |
| PCI DSS | Payment processing |

### Advanced Protections

#### WAF (Web Application Firewall)

```yaml
# Cloudflare, AWS WAF, etc.
rules:
  - block_sql_injection
  - block_xss
  - rate_limit_by_ip
  - geo_blocking (if needed)
```

#### DDoS Protection

- [ ] CDN with DDoS mitigation
- [ ] Rate limiting at edge
- [ ] Auto-scaling

#### Secret Management

```javascript
// Use a secrets manager
const secretManager = require('@aws-sdk/client-secrets-manager');

// NOT environment variables for sensitive secrets
const dbPassword = await secretManager.getSecretValue('db/password');
```

---

## Security Monitoring

### Real-Time

- [ ] Failed login attempts
- [ ] Privilege escalation attempts
- [ ] Unusual access patterns
- [ ] API abuse

### Alerting

```yaml
alerts:
  - name: Brute Force Attack
    condition: failed_logins > 100/minute
    action: block_ip, alert_security

  - name: Data Exfiltration
    condition: data_export > 10GB/hour
    action: alert_security, investigate
```

---

## Incident Response

### Plan

```markdown
## Security Incident Response

1. **Detect** — Monitoring alerts
2. **Contain** — Isolate affected systems
3. **Investigate** — Determine scope
4. **Remediate** — Fix vulnerability
5. **Recover** — Restore service
6. **Review** — Post-mortem
```

### Communication

- [ ] Internal escalation path
- [ ] Customer communication plan
- [ ] Regulatory notification (if required)
- [ ] Public disclosure policy

---

## Security Checklist

- [ ] All Beta security ✓
- [ ] Security audit complete
- [ ] Penetration test passed
- [ ] Compliance requirements met
- [ ] WAF configured
- [ ] DDoS protection enabled
- [ ] Secrets in secret manager
- [ ] Security monitoring active
- [ ] Incident response plan ready

---

## See Also

- `../03-beta/security.md` — Beta security
- `../../core/04-security-baseline.md` — Security fundamentals
