# Stage Gates

Production readiness levels for software projects.

---

## Purpose

Stage gates define the requirements and expectations at each phase of a project's lifecycle. They help teams understand what's expected and when to advance to the next level.

## Lifecycle

```
00-sandbox → 01-mvp → 02-alpha → 03-beta → 04-prod → 05-legacy
     ↑                                                    ↓
     └──────────────── 06-migration ──────────────────────┘
```

## Stages Overview

| Level | Stage | Audience | Focus |
|-------|-------|----------|-------|
| 0 | **sandbox** | Self | Learning, experimentation |
| 1 | **mvp** | Stakeholders | Core value proposition |
| 2 | **alpha** | Internal team | Stability, feedback |
| 3 | **beta** | Limited users | Polish, edge cases |
| 4 | **prod** | Everyone | Scale, reliability |
| 5 | **legacy** | Existing users | Maintenance only |
| 6 | **migration** | — | Upgrade path |

## Synonyms

| Stage | Also Known As |
|-------|---------------|
| beta | RC (Release Candidate) |
| prod | GA (General Availability) |

## Stage Requirements Matrix

| Aspect | sandbox | mvp | alpha | beta | prod |
|--------|---------|-----|-------|------|------|
| Security | — | ✓ | ✓ | ✓✓ | ✓✓✓ |
| Testing | — | ✓ | ✓ | ✓✓ | ✓✓✓ |
| Observability | — | — | ✓ | ✓✓ | ✓✓✓ |
| Performance | — | — | — | ✓ | ✓✓✓ |
| Documentation | — | ✓ | ✓ | ✓✓ | ✓✓✓ |

## How to Use

1. **Identify current stage** — Where is your project now?
2. **Review requirements** — What does the next stage require?
3. **Create checklist** — What's missing?
4. **Execute** — Complete requirements
5. **Advance** — Move to next stage

## Folder Structure

```
stage/
├── 00-sandbox/      ← No rules
├── 01-mvp/          ← security, testing
├── 02-alpha/        ← security, testing
├── 03-beta/         ← security, testing, observability
├── 04-prod/         ← security, testing, observability, performance
├── 05-legacy/       ← security
└── 06-migration/    ← strategies
```

## See Also

- `../core/` — Universal invariants (apply to all stages ≥ MVP)
- `../../workflows/vanilla-business.md` — Business workflow using stages
