# Stage 5: Legacy

Maintenance mode — security patches only.

---

## Purpose

Legacy is **controlled decline**. The product still has users, but active development has stopped. Focus is on keeping it running safely.

## When You're at Legacy

- Replacement is available
- User base is declining
- Technology is outdated
- New features don't make business sense

## Legacy Characteristics

### What Changes

- ❌ No new features
- ❌ No major refactoring
- ✅ Security patches
- ✅ Critical bug fixes
- ✅ Infrastructure updates

### Team Allocation

- Minimal dedicated time
- Part of on-call rotation
- Documentation for handoff

---

## Legacy Checklist

### Security (Ongoing)

- [ ] Security patches applied promptly
- [ ] Dependencies updated for vulnerabilities
- [ ] Monitoring continues
- [ ] Access controls maintained

### Documentation

- [ ] Architecture documented
- [ ] Known issues documented
- [ ] Runbooks current
- [ ] Tribal knowledge captured

### Communication

- [ ] Users notified of status
- [ ] Sunset timeline communicated
- [ ] Migration path available

---

## Managing Legacy

### Minimal Viable Maintenance

```markdown
## Monthly Legacy Tasks

- [ ] Apply security patches
- [ ] Review dependency vulnerabilities
- [ ] Check monitoring/alerts
- [ ] Update SSL certificates (if expiring)
- [ ] Review access permissions
```

### Acceptable Changes

| Change Type | Allowed? |
|-------------|----------|
| Security patch | ✅ Yes |
| Critical bug fix | ✅ Yes |
| Minor bug fix | ⚠️ Case by case |
| New feature | ❌ No |
| UI refresh | ❌ No |
| Refactoring | ❌ No |

### Handling Feature Requests

```markdown
Standard response:

"Thank you for the feature request. [Product] is currently in 
maintenance mode and not accepting new features. 

We encourage you to try [New Product], which includes this 
functionality and is actively developed.

Migration guide: [link]"
```

---

## Sunset Planning

### Timeline

```markdown
## Sunset Schedule

- T-12 months: Announce sunset
- T-6 months: Reminder + migration help
- T-3 months: Final reminder
- T-1 month: Feature freeze
- T-0: Service shutdown
- T+1 month: Data deletion
```

### Communication

```markdown
## Sunset Announcement

Dear [Product] users,

After [X years] of service, we're retiring [Product] on [Date].

**What this means:**
- No new signups after [Date-3mo]
- Service shutdown on [Date]
- Data export available until [Date+1mo]

**Your options:**
1. Migrate to [New Product] — [Link]
2. Export your data — [Link]
3. Contact support — [Email]

Thank you for being part of our journey.
```

---

## Transitioning to Migration

When ready to modernize:

- [ ] New system designed
- [ ] Migration path clear
- [ ] Resources allocated
- [ ] See `../06-migration/`

---

## See Also

- `security.md` — Legacy security requirements
- `../06-migration/` — Modernization path
