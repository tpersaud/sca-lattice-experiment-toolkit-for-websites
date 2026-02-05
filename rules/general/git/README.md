# Git

Version control workflows and CI/CD patterns.

---

## Purpose

Git is the orchestrator of the development lifecycle. This folder covers local workflows, CI/CD pipelines, and how git drives the entire development process.

## Structure

```
git/
├── local/              ← Day-to-day git operations
│   ├── branching.md       Branch naming and strategies
│   ├── commit-messages.md Conventional commits
│   └── hooks.md           Pre-commit, pre-push hooks
├── cicd/               ← Continuous Integration/Deployment
│   ├── pipeline-contract.md  Required CI stages
│   ├── release-versioning.md SemVer, changelogs
│   └── quality-gates.md      Lint/test/build gates
└── glue/               ← Integration
    └── git-driven-workflow.md How git orchestrates everything
```

## Key Principles

- **Trunk-based development** — Short-lived branches, frequent integration
- **Conventional commits** — Structured messages for automation
- **Quality gates** — No merge without passing checks
- **Automation** — Hooks and CI enforce standards

## Workflow Overview

```
feature branch → pre-commit hooks → push → CI pipeline → PR review → merge → release
```

## See Also

- `../../tooling/linting/` — ESLint, Prettier configs for pre-commit
- `../core/` — Core invariants enforced by CI
