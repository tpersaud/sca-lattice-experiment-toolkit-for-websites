# Workflows

Entry points that **compose rules** for specific project types.

---

## Purpose

Workflows are the starting point for any project. They specify:

- Which rules to load from `../rules/`
- Project setup steps
- Pre-deployment checklists

## How to Use

1. Pick the workflow that matches your project
2. Follow the "Rules to Load" section
3. Use the checklist before deployment

## Available Workflows

| Workflow              | Use Case                   | Key Rules                               |
| --------------------- | -------------------------- | --------------------------------------- |
| `vanilla-internal.md` | Internal tools, dashboards | Core + web-ui (no SEO)                  |
| `vanilla-public.md`   | Public websites            | Core + web-ui + SEO + stricter security |
| `vanilla-business.md` | Production apps            | + stage gates + QA                      |
| `angular-internal.md` | Internal Angular apps      | Core + web-ui + Angular discipline      |
| `angular-public.md`   | Public Angular apps        | + SSR + SEO + stricter security         |
| `angular-business.md` | Enterprise Angular apps    | + stage gates + QA + compliance         |
| `react-internal.md`   | Internal React apps        | Core + web-ui + React discipline        |
| `react-public.md`     | Public React apps          | + SSR/SSG + SEO + stricter security     |
| `react-business.md`   | Enterprise React apps      | + stage gates + QA + compliance         |
| `agentic.md`          | AI-assisted development    | Guidelines for AI coding tools          |

## Future Workflows

- `react-native.md` — React Native mobile apps
- `api-prod.md` — Production APIs

## Workflow Template

Every workflow follows this structure:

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

- `../rules/` — The knowledge base these workflows compose
- `../rules/general/` — Shared rules loaded by all workflows
- `../rules/discipline/` — Platform-specific rules
