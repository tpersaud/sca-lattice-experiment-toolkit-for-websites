# Core Invariants

Universal rules that **never change** regardless of project, language, or platform.

---

## Purpose

These are the foundational invariants that every workflow loads first. They establish:

- How rules compose and override each other
- How components communicate across boundaries
- How errors are classified and handled
- Security and observability baselines

## Load Order

Files are numbered for deterministic load order:

1. `00-precedence.md` — Project rules win
2. `01-precision-contracts.md` — Boundary contracts
3. `02-architecture-boundaries.md` — Dependency direction
4. `03-error-model.md` — Error classification
5. `04-security-baseline.md` — Security defaults
6. `05-observability-baseline.md` — Monitoring defaults

## Usage

Every workflow should start with:

```markdown
## Rules to Load

### 1. General Core (Always)
general/core/00-precedence.md
general/core/01-precision-contracts.md
...
```

## Key Principles

- **Project rules win** — These are defaults, not mandates
- **Explicit over implicit** — Contracts are documented
- **Fail fast** — Validate at boundaries
- **Observable** — If it's not logged, it didn't happen

## See Also

- `../../workflows/` — How these rules are composed
- `../../discipline/` — Platform-specific additions
