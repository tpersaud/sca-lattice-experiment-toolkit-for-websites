# Stage 1: MVP

Minimum Viable Product — prove the core value proposition.

---

## Purpose

MVP is about **validation**. Build the smallest thing that proves your idea works and delivers value.

## When You're at MVP

- Building a new product/feature
- Proving a concept to stakeholders
- Testing market fit
- Getting first user feedback

## MVP Principles

### Do

- ✅ Core functionality only
- ✅ One user flow, done well
- ✅ Basic security (no obvious holes)
- ✅ Works on happy path
- ✅ Can be demoed

### Skip (For Now)

- ❌ Polish and aesthetics
- ❌ Edge cases
- ❌ Scale optimizations
- ❌ Full test coverage
- ❌ Comprehensive error handling

---

## MVP Definition

An MVP must be:

| Criteria | Meaning |
|----------|---------|
| **Minimum** | Smallest scope that delivers value |
| **Viable** | Actually works, not vaporware |
| **Product** | Delivers real value to someone |

### Not an MVP

- A mockup or design
- A technical spike
- A list of features
- Something that doesn't work

---

## MVP Checklist

### Functionality

- [ ] Core user flow works end-to-end
- [ ] Happy path is complete
- [ ] Can be demonstrated to stakeholders

### Quality

- [ ] No critical bugs in happy path
- [ ] Basic input validation
- [ ] Reasonable error messages (not stack traces)

### Security (Minimum)

- [ ] No hardcoded secrets
- [ ] Basic input sanitization
- [ ] Authentication works (if applicable)

### Testing (Minimum)

- [ ] Manual testing of happy path
- [ ] Critical path has some automated tests

---

## What MVP is NOT

### Not a Throwaway

MVP code should be **buildable**. Unlike sandbox, you're creating foundations.

### Not Feature-Complete

If you're debating features, it's probably not MVP anymore.

### Not Perfect

"Perfect is the enemy of good." Ship it.

---

## Graduating from MVP

Move to Alpha when:

- [ ] Core value is validated
- [ ] Stakeholders approve direction
- [ ] Ready for internal testing
- [ ] Team is ready to iterate

---

## Timeline Guidance

| Project Size | MVP Duration |
|--------------|--------------|
| Small feature | 1-2 days |
| New feature | 1-2 weeks |
| New product | 2-4 weeks |
| Platform | 4-8 weeks |

If MVP takes longer, scope is probably too big.

---

## See Also

- `security.md` — MVP security requirements
- `testing.md` — MVP testing requirements
- `../02-alpha/` — Next stage
