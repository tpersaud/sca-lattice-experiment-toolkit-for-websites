# General

Lifecycle and cross-cutting concerns that apply across **all disciplines**.

---

## Purpose

This folder contains lifecycle rules (git, testing, deployment) and cross-cutting concerns (i18n, compliance) that every project may need.

**Note:** Core invariants, CS fundamentals, and design patterns have been promoted to top-level folders (`../core/`, `../cs/`, `../patterns/`).

## Structure

```
general/
├── git/            ← Version control, CI/CD
├── stage/          ← Production readiness gates
├── i18n/           ← Internationalization
├── testing/        ← Testing strategies
└── compliance/     ← Legal & regulatory
```

## Contents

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
