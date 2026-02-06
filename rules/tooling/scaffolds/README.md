# Scaffolds

Composable project scaffolds for AI-assisted development.

---

## Purpose

Scaffolds define **how to initialize a project** — the package.json, folder structure, starter files, and stage-aware dependencies. They are composed by workflows, not used directly.

## Philosophy

1. **Official tools preferred** — Use the framework's CLI if one exists (e.g., Angular CLI). Fall back to manual package.json when no official CLI is available.
2. **Turbo-safe** — All scaffolds must work non-interactively. No prompts, no user selection required.
3. **Stage-aware** — Dependencies scale with the project stage. Sandbox/MVP get minimal deps; beta/prod get full testing and coverage tooling.
4. **Composable** — Frontend and backend scaffolds are independent. A workflow composes one frontend + one backend scaffold.

## Structure

```
scaffolds/
├── README.md              ← This file
├── frontend/
│   ├── vanilla.md         ← HTML/CSS/JS + Vite (no framework)
│   ├── angular.md         ← Angular CLI (official tool)
│   └── react.md           ← React + Vite (no official CLI)
└── backend/
    └── static.md          ← No backend (static hosting)
```

## How Agents Use Scaffolds

1. **Workflow detects frontend** from the prompt (vanilla, Angular, React)
2. **Workflow detects backend** from the prompt (static, Node, Python, etc.)
3. **Workflow detects stage** from the prompt (sandbox → prod)
4. Agent loads the matching scaffold rules and follows them to create the project

## What Each Scaffold Defines

- Base dependencies (package.json or equivalent)
- Folder structure
- Starter files / boilerplate
- Dev server command
- Build command
- Stage-aware dependency additions
- Official CLI tool and turbo-safe flags (if applicable)

## Frontend Scaffold Summary

| Frontend | Official CLI | Bundler | Test Framework |
|----------|-------------|---------|----------------|
| Vanilla | None | Vite | Vitest |
| Angular | `@angular/cli` (`ng new`) | Angular CLI (Vite + esbuild internally) | Karma + Jasmine |
| React | None (CRA deprecated) | Vite + `@vitejs/plugin-react` | Vitest + React Testing Library |

## See Also

- `../../bundlers/vite/` — Vite configuration details
- `../../bundlers/vite/frameworks.md` — Framework-specific Vite setup
- `../../../general/stage/` — Stage gate requirements
- `../../../../workflows/` — Workflows that compose these scaffolds
