# Windsurf Website Toolkit

A curated collection of rules and workflows for AI-assisted website development. Works with Windsurf, GitHub Copilot, Claude Code, and BMAD.

---

## Quick Start

| I'm building...       | Start with                      |
| --------------------- | ------------------------------- |
| Internal vanilla site | `workflows/vanilla-internal.md` |
| Public vanilla site   | `workflows/vanilla-public.md`   |
| Business app          | `workflows/vanilla-business.md` |

## Structure

```
docs/
├── rules/       ← Knowledge (what to do)
└── workflows/   ← Entry points (which rules to apply)
```

- **`rules/`** — Patterns, best practices, deep dives
- **`workflows/`** — Project-type templates that compose rules

See each folder's README for details.

## Precedence

**Project rules win.** This toolkit fills gaps and provides defaults.

1. **Project-level** (`.windsurf/rules/`) — highest priority
2. **Workspace-level** (shared team configs)
3. **Toolkit-level** (this folder) — defaults

## License

MIT
