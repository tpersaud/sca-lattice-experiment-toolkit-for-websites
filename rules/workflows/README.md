# Workflows

Entry points that **compose rules** for specific project types.

---

## Purpose

Workflows are the starting point for any project. They specify:

- Which `general/` rules to load
- Which `discipline/` rules to load
- Which `lang/` deep dives apply
- Project setup and checklists

## How to Use

1. Pick the workflow that matches your project
2. Follow the "Rules to Load" section
3. Use the checklist before deployment

## Current Workflows

| Workflow | Use Case | Key Rules |
|----------|----------|-----------|
| `vanilla-internal.md` | Internal tools, dashboards | Core + web-ui (no SEO) |
| `vanilla-public.md` | Public websites | Core + web-ui + SEO + stricter security |

## Future Workflows

- `vanilla-business.md` — Production apps with QA gates (Iteration 5)
- `react-web.md` — React web applications
- `react-native.md` — React Native mobile apps
- `api-prod.md` — Production APIs

## Workflow Structure

Every workflow follows this template:

```markdown
# [Project Type] Workflow

## When to Use
- [conditions]

## Rules to Load
### 1. General (Always)
...
### 2. Discipline
...

## Project Setup
...

## Checklist
...
```

## See Also

- `../general/` — Shared rules loaded by all workflows
- `../discipline/` — Platform-specific rules
- `../lang/` — Language deep dives
