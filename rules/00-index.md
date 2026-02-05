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
│  ├─ core/                Universal invariants
│  ├─ git/                 Version control + CI/CD
│  ├─ stage/               Production readiness gates
│  ├─ patterns/            Design patterns (GoF)
│  ├─ cs/                  CS fundamentals
│  ├─ i18n/                Internationalization
│  ├─ testing/             Testing strategies
│  └─ compliance/          Legal & regulatory
├─ discipline/          ← Platform-specific
│  ├─ web-ui/              Browser front-end
│  ├─ api/                 REST/GraphQL APIs
│  ├─ mobile/              iOS, Android, cross-platform
│  └─ desktop/             Electron, Tauri, native
├─ lang/                ← Language deep dives (cross-cutting)
│  ├─ javascript/          Runtime patterns
│  ├─ typescript/          Type system (extends JS)
│  ├─ css/                 Styling patterns
│  └─ html/                Markup patterns
├─ tooling/             ← Dev tools (linting, bundlers, testing)
│  ├─ linting/             ESLint, Prettier, Stylelint
│  └─ bundlers/            Vite, Webpack, esbuild, etc.
└─ workflows/           ← Entry points (compose all sections)
   ├─ vanilla-internal.md
   ├─ vanilla-public.md
   └─ vanilla-business.md
```

Each folder has a **README.md** explaining its purpose and contents.

---

## How to Use

1. **Pick a workflow** (e.g., `workflows/vanilla-internal.md`)
2. **Follow linked rules** — workflow specifies which general + discipline files apply
3. **Override as needed** — project-level rules take precedence

---

## Quick Reference

| I'm building...       | Start with workflow   | Loads                                    |
| --------------------- | --------------------- | ---------------------------------------- |
| Internal vanilla site | `vanilla-internal.md` | `general/core/*` + `discipline/web-ui/*` |
| Public vanilla site   | `vanilla-public.md`   | + SEO + stricter security                |
| Business app          | `vanilla-business.md` | + stage gates + QA                       |

---

## Roadmap

- **Iteration 1:** ✅ Foundation + Web-UI core
- **Iteration 2:** ✅ Core invariants (architecture, error model, security, observability)
- **Iteration 3:** ✅ Language deep dives + folder READMEs
- **Iteration 4:** ✅ Git workflows + CI/CD + linting/formatting
- **Iteration 5:** ✅ Build tools + stage gates + business workflow
- **Iteration 6:** ✅ Design patterns + CS fundamentals
- **Iteration 7:** ✅ CSS deep dive (flexbox, grid, Tailwind, CSS-in-JS)
- **Iteration 8:** ✅ Platform disciplines (API, mobile, desktop)
- **Iteration 9:** ✅ Internationalization (i18n)
- **Iteration 10:** ✅ Testing strategies
