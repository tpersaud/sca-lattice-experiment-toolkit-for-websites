# Stage 2: Alpha

Internal testing — stabilize and gather feedback.

---

## Purpose

Alpha is for **internal validation**. The core team uses the product daily, finding bugs and rough edges before external users see it.

## When You're at Alpha

- MVP is validated
- Building out features
- Internal team is using it
- Collecting feedback
- Stabilizing the codebase

## Alpha Characteristics

### Audience

- Internal team only
- Maybe friendly stakeholders
- NOT external users

### Expectations

- Will have bugs
- Features may change
- May lose data
- UX is rough

### Focus

- Stability over features
- Finding bugs early
- Validating assumptions
- Building confidence

---

## Alpha Checklist

### Functionality

- [ ] All planned MVP features complete
- [ ] Error states handled (not just happy path)
- [ ] Edge cases identified and documented
- [ ] Internal team can complete all workflows

### Quality

- [ ] No critical bugs
- [ ] Known bugs documented
- [ ] Performance is acceptable (not optimized)

### Process

- [ ] Bug tracking system in place
- [ ] Feedback collection process
- [ ] Regular internal testing sessions

---

## Alpha Activities

### Daily Dogfooding

Team uses the product for real work:

```markdown
## Daily Alpha Report

**Date:** 2026-02-04
**Tester:** Jane

### What I did
- Created 3 new projects
- Invited team member

### Issues Found
- [ ] Save button sometimes doesn't work (#123)
- [ ] Slow loading on dashboard (#124)

### Feedback
- Would be nice to have keyboard shortcuts
```

### Bug Triage

Weekly review of found issues:

| Priority | Fix When |
|----------|----------|
| Critical | Immediately |
| High | This sprint |
| Medium | Before Beta |
| Low | Backlog |

---

## Graduating from Alpha

Move to Beta when:

- [ ] No critical bugs for 1 week
- [ ] Core flows stable
- [ ] Team confidence is high
- [ ] Ready for external feedback

---

## See Also

- `security.md` — Alpha security requirements
- `testing.md` — Alpha testing requirements
- `../03-beta/` — Next stage
