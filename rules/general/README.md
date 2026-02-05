# General

Shared knowledge that applies across **all disciplines**.

---

## Purpose

This folder contains universal rules and patterns that every project should follow, regardless of platform (web, mobile, API, desktop).

## Structure

```
general/
└── core/           ← Universal invariants (always loaded first)
```

## Contents

### core/

Foundational rules that form the base of every workflow:

| File | Purpose |
|------|---------|
| `00-precedence.md` | Project rules win over toolkit defaults |
| `01-precision-contracts.md` | Explicit boundaries between components |
| `02-architecture-boundaries.md` | Dependency direction, layer separation |
| `03-error-model.md` | Error classification and recovery |
| `04-security-baseline.md` | CSP, XSS prevention, input validation |
| `05-observability-baseline.md` | Logging, metrics, error tracking |

## Future Additions

- `general/git/` — Git workflows, branching, CI/CD (Iteration 4)
- `general/cs/` — CS fundamentals, algorithms (Iteration 6)
- `general/testing/` — Testing strategies (Iteration 7)
- `general/i18n/` — Internationalization (Iteration 8)

## See Also

- `../discipline/` — Platform-specific rules
- `../lang/` — Language deep dives
- `../workflows/` — Entry points that compose these rules
