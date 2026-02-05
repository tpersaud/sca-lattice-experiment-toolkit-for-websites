# Windsurf Website Toolkit

A curated collection of rules and workflows for AI-assisted website development. Designed to work across multiple AI coding tools including Windsurf, GitHub Copilot, Claude Code, and BMAD.

## Precedence

**Project rules win.** This toolkit fills gaps and provides defaults.

1. **Project-level** (`.windsurf/rules/`, inline comments) — highest priority
2. **Workspace-level** (shared team configs)
3. **Toolkit-level** (this `docs/` folder) — defaults

## Structure

```
docs/
├── rules/                    ← Structured lattice
│   ├── 00-index.md              Router (start here)
│   ├── general/                 Shared knowledge
│   │   ├── core/                Universal invariants
│   │   ├── git/                 Version control + CI/CD
│   │   ├── stage/               Production readiness gates
│   │   ├── patterns/            Design patterns (GoF)
│   │   ├── cs/                  CS fundamentals
│   │   ├── i18n/                Internationalization
│   │   ├── testing/             Testing strategies
│   │   └── compliance/          Legal & regulatory
│   ├── discipline/              Platform-specific
│   │   ├── web-ui/              Browser front-end
│   │   ├── api/                 REST/GraphQL APIs
│   │   ├── mobile/              iOS, Android, cross-platform
│   │   └── desktop/             Electron, Tauri, native
│   ├── lang/                    Language deep dives
│   │   ├── javascript/          Runtime patterns
│   │   ├── typescript/          Type system
│   │   ├── css/                 Styling patterns
│   │   └── html/                Markup patterns
│   ├── tooling/                 Dev tools
│   │   ├── linting/             ESLint, Prettier, Stylelint
│   │   └── bundlers/            Vite, Webpack, esbuild
│   └── workflows/               Entry points
│
├── rules/                    ← LEGACY: Flat files (being migrated)
│   └── [22 files]
│
└── workflows/                ← LEGACY: Existing workflows
    └── [5 files]
```

Each folder has a **README.md** explaining its purpose.

## How to Use

1. **Pick a workflow** (e.g., `rules/workflows/vanilla-internal.md`)
2. **Follow linked rules** — workflow specifies which files apply
3. **Override as needed** — project-level rules take precedence

## Quick Start

| I'm building...       | Start with                            |
| --------------------- | ------------------------------------- |
| Internal vanilla site | `rules/workflows/vanilla-internal.md` |
| Public vanilla site   | `rules/workflows/vanilla-public.md`   |
| Business app          | `rules/workflows/vanilla-business.md` |

## Roadmap

This toolkit is being restructured across 10 iterations:

- **Iteration 1** ✅ Foundation + Web-UI core
- **Iteration 2** ✅ Core invariants (architecture, error model, security, observability)
- **Iteration 3** ✅ Language deep dives + folder READMEs
- **Iteration 4** ✅ Git workflows + CI/CD + linting/formatting
- **Iteration 5** ✅ Build tools + stage gates + business workflow
- **Iteration 6** ✅ Design patterns + CS fundamentals
- **Iteration 7** ✅ CSS deep dive (flexbox, grid, Tailwind, CSS-in-JS)
- **Iteration 8** ✅ Platform disciplines (API, mobile, desktop)
- **Iteration 9** ✅ Internationalization (i18n)
- **Iteration 10** ✅ Testing strategies

## Legacy Files

The flat `rules/*.md` files are being consolidated into the new structure. They remain available during migration but will be deprecated.

## License

MIT
