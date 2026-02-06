# Tooling

Development tools organized by category, with language variants where applicable.

---

## Purpose

This folder contains configuration and best practices for development tools. Tools are organized by function, with language-specific variants nested under each tool when needed.

## Structure

```
tooling/
├── linting/              ← Code quality & formatting
│   ├── eslint/              JavaScript/TypeScript linting
│   ├── prettier/            Code formatting
│   └── stylelint/           CSS linting
├── bundlers/             ← Build tools
│   ├── vite/
│   ├── webpack/
│   └── rollup/
├── scaffolds/            ← Project scaffolds (composable)
│   ├── frontend/            Vanilla, Angular, React
│   └── backend/             Static, Node, Python, etc.
└── testing/              ← Test frameworks (future)
    ├── multi-language/      Playwright, Selenium
    ├── javascript/          Jest, Vitest, Cypress
    └── csharp/              xUnit, NUnit
```

## How Tools Are Organized

### Single-Language Tools

Tools that only support one language have a simple structure:

```
eslint/
├── core.md           ← Base configuration
└── typescript.md     ← TypeScript-specific rules
```

### Multi-Language Tools

Tools with multiple language bindings have language-specific files:

```
playwright/
├── core.md           ← Universal concepts (selectors, assertions)
├── javascript.md     ← JS/TS bindings
└── csharp.md         ← C# bindings
```

## Tool Categories

| Category     | Purpose            | Integration Point    |
| ------------ | ------------------ | -------------------- |
| **Linting**  | Code quality       | Pre-commit hooks, CI |
| **Bundlers** | Build optimization | Build stage          |
| **Testing**  | Verification       | Pre-push hooks, CI   |

## See Also

- `../general/git/local/hooks.md` — Pre-commit integration
- `../general/git/cicd/quality-gates.md` — CI integration
