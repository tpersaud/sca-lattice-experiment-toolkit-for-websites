# Docs Lattice Router

How to read and use this documentation lattice.

---

## Precedence

**Project rules win.** These docs fill gaps and provide defaults.

1. **Project-level** (`.windsurf/rules/`, inline comments) — highest priority
2. **Workspace-level** (shared team configs)
3. **Lattice-level** (this `docs/rules/` folder) — defaults

---

## Structure

```
docs/rules/
├─ 00-index.md          ← You are here
├─ general/             ← Shared knowledge (all disciplines use)
│  └─ core/                Universal invariants
├─ discipline/          ← Platform-specific
│  └─ web-ui/              Browser front-end
└─ workflows/           ← Entry points (compose general + discipline)
```

---

## How to Use

1. **Pick a workflow** (e.g., `workflows/vanilla-internal.md`)
2. **Follow linked rules** — workflow specifies which general + discipline files apply
3. **Override as needed** — project-level rules take precedence

---

## Quick Reference

| I'm building...       | Start with workflow         | Loads                                  |
|-----------------------|-----------------------------|----------------------------------------|
| Internal vanilla site | `vanilla-internal.md`       | `general/core/*` + `discipline/web-ui/*` |
| Public vanilla site   | `vanilla-public.md` (iter 2)| + SEO + stricter security              |
| Business app          | `vanilla-business.md` (iter 3) | + stage gates + QA                  |

---

## Roadmap

Future iterations will add:
- **Iteration 2:** Security baseline, observability
- **Iteration 3:** Stage gates (MVP/beta/prod)
- **Iteration 4:** Git workflows, CI/CD
- **Iteration 5:** Business workflows
- **Iteration 6:** CS fundamentals (architecture, algorithms)
- **Iteration 7:** Testing strategies
- **Iteration 8:** i18n
- **Iteration 9:** Language deep dives (JS, TS, CSS, HTML, SQL)
- **Iteration 10:** Platform disciplines (API, mobile, desktop)
