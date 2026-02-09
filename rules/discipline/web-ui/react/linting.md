# React — Linting

eslint-plugin-react, eslint-plugin-react-hooks, eslint-plugin-jsx-a11y, and Prettier integration.

→ `tooling/linting/eslint/react.md`

---

## Overview

React linting uses three key ESLint plugins:

| Plugin                      | Purpose                                       |
| --------------------------- | --------------------------------------------- |
| `eslint-plugin-react`       | React-specific rules (JSX, components, props) |
| `eslint-plugin-react-hooks` | Enforce rules of hooks and dependency arrays  |
| `eslint-plugin-jsx-a11y`    | Accessibility rules for JSX                   |

---

## Installation

```bash
# ✅ Non-interactive — install all plugins directly
npm install -D eslint @eslint/js typescript-eslint \
  eslint-plugin-react eslint-plugin-react-hooks \
  eslint-plugin-jsx-a11y eslint-plugin-react-refresh \
  eslint-config-prettier prettier
```

> **Agentic note:** Do **NOT** use `npx eslint --init` — it launches an interactive wizard that blocks agentic workflows. Instead, install packages directly (above) and write the `eslint.config.js` file manually (below).

---

## Configuration (Flat Config)

```javascript
// eslint.config.js
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import react from 'eslint-plugin-react';
import reactHooks from 'eslint-plugin-react-hooks';
import jsxA11y from 'eslint-plugin-jsx-a11y';
import reactRefresh from 'eslint-plugin-react-refresh';

export default tseslint.config(
  js.configs.recommended,
  ...tseslint.configs.recommended,
  {
    files: ['**/*.{ts,tsx}'],
    plugins: {
      react,
      'react-hooks': reactHooks,
      'jsx-a11y': jsxA11y,
      'react-refresh': reactRefresh,
    },
    languageOptions: {
      parserOptions: {
        ecmaFeatures: { jsx: true },
      },
    },
    settings: {
      react: { version: 'detect' },
    },
    rules: {
      // React rules
      ...react.configs.recommended.rules,
      ...react.configs['jsx-runtime'].rules, // For React 17+ JSX transform
      'react/prop-types': 'off', // Using TypeScript
      'react/jsx-no-target-blank': 'error',
      'react/no-array-index-key': 'warn',
      'react/no-danger': 'warn',
      'react/self-closing-comp': 'error',
      'react/jsx-curly-brace-presence': [
        'error',
        { props: 'never', children: 'never' },
      ],
      'react/jsx-boolean-value': ['error', 'never'],
      'react/jsx-no-useless-fragment': 'error',
      'react/hook-use-state': 'error',

      // Hooks rules (CRITICAL)
      ...reactHooks.configs.recommended.rules,

      // Accessibility rules
      ...jsxA11y.configs.recommended.rules,

      // React Refresh (Vite HMR)
      'react-refresh/only-export-components': [
        'warn',
        { allowConstantExport: true },
      ],
    },
  },
);
```

---

## Key Rules

### react-hooks (Critical)

These two rules are **non-negotiable**:

| Rule                          | Severity | What It Catches                                                   |
| ----------------------------- | -------- | ----------------------------------------------------------------- |
| `react-hooks/rules-of-hooks`  | `error`  | Hooks called conditionally, in loops, or in non-React functions   |
| `react-hooks/exhaustive-deps` | `warn`   | Missing or unnecessary useEffect/useMemo/useCallback dependencies |

```tsx
// ❌ rules-of-hooks violation
function Component({ show }) {
  if (show) {
    const [val, setVal] = useState(0); // Hook in condition!
  }
}

// ❌ exhaustive-deps violation
useEffect(() => {
  fetchUser(userId); // userId missing from deps
}, []); // Warning: React Hook useEffect has a missing dependency: 'userId'
```

### react (Component Quality)

| Rule                             | Severity | Purpose                                              |
| -------------------------------- | -------- | ---------------------------------------------------- |
| `react/jsx-no-target-blank`      | `error`  | Prevent `target="_blank"` without `rel="noreferrer"` |
| `react/no-array-index-key`       | `warn`   | Discourage index as key in lists                     |
| `react/no-danger`                | `warn`   | Flag `dangerouslySetInnerHTML` usage                 |
| `react/self-closing-comp`        | `error`  | `<Component />` not `<Component></Component>`        |
| `react/jsx-curly-brace-presence` | `error`  | No unnecessary `{"string"}` — use `string`           |
| `react/jsx-boolean-value`        | `error`  | `<Input disabled />` not `<Input disabled={true} />` |
| `react/jsx-no-useless-fragment`  | `error`  | No empty `<></>` fragments                           |
| `react/hook-use-state`           | `error`  | Enforce `[value, setValue]` naming for useState      |

### jsx-a11y (Accessibility)

| Rule                                      | Severity | Purpose                                        |
| ----------------------------------------- | -------- | ---------------------------------------------- |
| `jsx-a11y/alt-text`                       | `error`  | Images must have alt text                      |
| `jsx-a11y/anchor-is-valid`                | `error`  | `<a>` must have valid href                     |
| `jsx-a11y/click-events-have-key-events`   | `error`  | Click handlers need keyboard equivalent        |
| `jsx-a11y/no-static-element-interactions` | `error`  | Don't add handlers to non-interactive elements |
| `jsx-a11y/label-has-associated-control`   | `error`  | Labels must be connected to inputs             |
| `jsx-a11y/no-autofocus`                   | `warn`   | Autofocus can disorient screen readers         |
| `jsx-a11y/heading-has-content`            | `error`  | Headings must have content                     |

---

## Prettier Integration

```bash
npm install -D prettier eslint-config-prettier
```

```javascript
// eslint.config.js — add as last config to disable conflicting rules
import prettier from 'eslint-config-prettier';

export default tseslint.config(
  // ... other configs
  prettier, // Must be last
);
```

```json
// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "jsxSingleQuote": false
}
```

---

## Running Lint

```bash
# Lint all files
npx eslint .

# Lint with auto-fix
npx eslint . --fix

# Lint specific directory
npx eslint src/features/

# Format with Prettier
npx prettier --write .
```

### npm Scripts

```json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

---

## Pre-Commit Hooks

```bash
npm install -D husky lint-staged
npx husky init
```

```json
// package.json
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md,css}": ["prettier --write"]
  }
}
```

```bash
# .husky/pre-commit
npx lint-staged
```

---

## Custom Rules

### Enforce Feature Boundaries (Nx)

```javascript
// In Nx monorepo
rules: {
  '@nx/enforce-module-boundaries': ['error', {
    depConstraints: [
      { sourceTag: 'scope:feature', onlyDependOnLibsWithTags: ['scope:shared', 'scope:data-access'] },
      { sourceTag: 'scope:shared', onlyDependOnLibsWithTags: ['scope:shared'] },
    ],
  }],
}
```

### Project-Specific Rules

```javascript
// Enforce naming conventions
rules: {
  '@typescript-eslint/naming-convention': [
    'error',
    { selector: 'interface', format: ['PascalCase'] },
    { selector: 'typeAlias', format: ['PascalCase'] },
    { selector: 'enum', format: ['PascalCase'] },
    { selector: 'function', format: ['camelCase', 'PascalCase'] }, // PascalCase for components
  ],
}
```

---

## Checklist

- [ ] `eslint-plugin-react` configured
- [ ] `eslint-plugin-react-hooks` rules enabled (both `error`)
- [ ] `eslint-plugin-jsx-a11y` enabled
- [ ] `react/prop-types` disabled (using TypeScript)
- [ ] Prettier integrated (eslint-config-prettier last)
- [ ] Pre-commit hooks running lint + format
- [ ] CI runs `eslint .` and `prettier --check .`
- [ ] No ESLint warnings suppressed without documented reason

---

## See Also

- `best-practices.md` — Naming conventions enforced by lint
- `testing.md` — Test file linting
- `../../tooling/linting/eslint/react.md` — Detailed ESLint React configuration
- `../../tooling/linting/eslint/core.md` — Base ESLint configuration
- `../../tooling/linting/eslint/typescript.md` — TypeScript ESLint rules
