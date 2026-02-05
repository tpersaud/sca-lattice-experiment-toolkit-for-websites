# Linting

Code quality and formatting tools.

---

## Purpose

Linting tools enforce code quality and consistency automatically. They integrate with:
- Editor (real-time feedback)
- Pre-commit hooks (local enforcement)
- CI pipeline (final verification)

## Tools

| Tool | Purpose | Languages |
|------|---------|-----------|
| **ESLint** | Code quality, best practices | JavaScript, TypeScript |
| **Prettier** | Code formatting | JS, TS, CSS, HTML, JSON, MD |
| **Stylelint** | CSS quality | CSS, SCSS, Less |

## Files

```
linting/
├── eslint/
│   ├── core.md           ← Base ESLint configuration
│   └── typescript.md     ← TypeScript-specific rules
├── prettier/
│   └── core.md           ← Prettier configuration
└── stylelint/
    └── core.md           ← Stylelint configuration
```

## Integration Order

```
Editor → Pre-commit → CI
   │         │         │
   └─────────┴─────────┴── Same rules everywhere
```

## Conflict Resolution

Prettier and ESLint can conflict. Resolution:

```bash
npm install --save-dev eslint-config-prettier
```

```javascript
// eslint.config.js
import prettier from 'eslint-config-prettier';

export default [
  // ... your rules
  prettier, // Must be last to disable conflicting rules
];
```

## See Also

- `../../general/git/local/hooks.md` — Pre-commit setup
- `../../general/git/cicd/quality-gates.md` — CI requirements
