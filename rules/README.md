# Rules

The knowledge base for AI-assisted development.

---

## Purpose

This folder contains **what to do** — the rules, patterns, and best practices. Workflows (in `../workflows/`) specify **which rules to apply** for a given project type.

## Structure

```
rules/
├── core/                ← Invariants (always loaded first)
├── cs/                  ← CS fundamentals (reference material)
├── patterns/            ← Design patterns (GoF)
├── general/             ← Lifecycle (git, stage, i18n, testing, compliance)
│   ├── git/                Version control + CI/CD
│   ├── stage/              Production readiness gates
│   ├── i18n/               Internationalization
│   ├── testing/            Testing strategies
│   └── compliance/         Legal & regulatory
├── discipline/          ← Platform-specific
│   ├── web-ui/             Browser front-end
│   ├── api/                REST/GraphQL APIs
│   ├── mobile/             iOS, Android, cross-platform
│   └── desktop/            Electron, Tauri, native
├── lang/                ← Language deep dives
│   ├── javascript/         Runtime patterns
│   ├── typescript/         Type system
│   ├── css/                Styling patterns
│   └── html/               Markup patterns
└── tooling/             ← Dev tools
    ├── linting/            ESLint, Prettier, Stylelint
    └── bundlers/           Vite, Webpack, esbuild
```

Each folder has a **README.md** explaining its purpose.

---

## How to Navigate

1. **Start with a workflow** — See `../workflows/` to pick your project type
2. **Workflow specifies rules** — It tells you which folders apply
3. **Drill into folders** — Each has a README and specific files

## Folder Types

| Type          | Purpose                   | Example                      |
| ------------- | ------------------------- | ---------------------------- |
| `core/`       | Invariants (always first) | Precedence, security, errors |
| `cs/`         | Reference material        | Algorithms, data structures  |
| `patterns/`   | Design patterns           | GoF, architectural           |
| `general/`    | Lifecycle concerns        | Git, testing, i18n           |
| `discipline/` | Platform-specific         | Web vs mobile vs API         |
| `lang/`       | Language patterns         | JS quirks, TS types, CSS     |
| `tooling/`    | Dev environment           | Linting, bundlers            |

---

## Precedence

**Project rules win.** These docs fill gaps and provide defaults.

1. **Project-level** (`.windsurf/rules/`, inline comments) — highest priority
2. **Workspace-level** (shared team configs)
3. **Toolkit-level** (this folder) — defaults

---

## See Also

- `../workflows/` — Entry points that compose these rules
- `../README.md` — Project overview
