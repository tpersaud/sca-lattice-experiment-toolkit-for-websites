# General

Shared knowledge that applies across **all disciplines**.

---

## Purpose

This folder contains universal rules and patterns that every project should follow, regardless of platform (web, mobile, API, desktop).

## Structure

```
general/
├── core/           ← Universal invariants (always loaded first)
├── git/            ← Version control, CI/CD
├── stage/          ← Production readiness gates
├── patterns/       ← Design patterns (GoF)
├── cs/             ← CS fundamentals
├── i18n/           ← Internationalization
├── testing/        ← Testing strategies
└── compliance/     ← Legal & regulatory
```

## Contents

### core/

Foundational rules that form the base of every workflow:

| File                            | Purpose                                 |
| ------------------------------- | --------------------------------------- |
| `00-precedence.md`              | Project rules win over toolkit defaults |
| `01-precision-contracts.md`     | Explicit boundaries between components  |
| `02-architecture-boundaries.md` | Dependency direction, layer separation  |
| `03-error-model.md`             | Error classification and recovery       |
| `04-security-baseline.md`       | CSP, XSS prevention, input validation   |
| `05-observability-baseline.md`  | Logging, metrics, error tracking        |

### i18n/

Internationalization patterns:

| File              | Purpose                                |
| ----------------- | -------------------------------------- |
| `README.md`       | Overview, when to implement i18n       |
| `translations.md` | Translation files, keys, pluralization |
| `formatting.md`   | Intl API — numbers, dates, currencies  |
| `rtl.md`          | Right-to-left layout support           |
| `frameworks.md`   | react-intl, vue-i18n, next-intl, etc.  |

### testing/

Testing strategies and patterns:

| File              | Purpose                              |
| ----------------- | ------------------------------------ |
| `README.md`       | Test pyramid, TDD vs BDD, philosophy |
| `unit.md`         | Unit testing with AAA pattern        |
| `integration.md`  | API and service testing              |
| `e2e.md`          | End-to-end testing with BDD style    |
| `mocking.md`      | Mocks, stubs, spies, MSW             |
| `organization.md` | File structure, naming, coverage     |

### compliance/

Legal and regulatory requirements:

| File           | Purpose                                         |
| -------------- | ----------------------------------------------- |
| `README.md`    | Overview, when compliance applies               |
| `legal.md`     | GDPR, CCPA, privacy policy, data rights         |
| `analytics.md` | Privacy-first analytics, consent-based tracking |

## See Also

- `../discipline/` — Platform-specific rules
- `../lang/` — Language deep dives
- `../workflows/` — Entry points that compose these rules
