# ESLint — React Configuration

Detailed ESLint setup for React projects with TypeScript, covering eslint-plugin-react, react-hooks, jsx-a11y, and React Refresh.

---

## Overview

| Plugin | npm Package | Purpose |
|--------|------------|---------|
| React | `eslint-plugin-react` | JSX rules, component patterns |
| React Hooks | `eslint-plugin-react-hooks` | Rules of hooks, dependency arrays |
| JSX A11y | `eslint-plugin-jsx-a11y` | Accessibility rules for JSX |
| React Refresh | `eslint-plugin-react-refresh` | Vite HMR compatibility |

---

## Installation

```bash
npm install -D eslint @eslint/js typescript-eslint \
  eslint-plugin-react eslint-plugin-react-hooks \
  eslint-plugin-jsx-a11y eslint-plugin-react-refresh \
  eslint-config-prettier prettier
```

---

## Full Configuration (Flat Config)

```javascript
// eslint.config.js
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import react from 'eslint-plugin-react';
import reactHooks from 'eslint-plugin-react-hooks';
import jsxA11y from 'eslint-plugin-jsx-a11y';
import reactRefresh from 'eslint-plugin-react-refresh';
import prettier from 'eslint-config-prettier';

export default tseslint.config(
  // Base
  js.configs.recommended,
  ...tseslint.configs.recommended,

  // React files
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
      // ─── React ─────────────────────────────────────────
      ...react.configs.recommended.rules,
      ...react.configs['jsx-runtime'].rules,

      // Disable prop-types (using TypeScript)
      'react/prop-types': 'off',

      // Correctness
      'react/jsx-no-target-blank': 'error',
      'react/jsx-no-duplicate-props': 'error',
      'react/jsx-key': ['error', { checkFragmentShorthand: true }],
      'react/no-children-prop': 'error',
      'react/no-danger-with-children': 'error',
      'react/no-deprecated': 'error',
      'react/no-direct-mutation-state': 'error',
      'react/no-unescaped-entities': 'error',
      'react/void-dom-elements-no-children': 'error',

      // Best practices
      'react/no-array-index-key': 'warn',
      'react/no-danger': 'warn',
      'react/no-unstable-nested-components': 'error',
      'react/self-closing-comp': 'error',
      'react/jsx-curly-brace-presence': ['error', { props: 'never', children: 'never' }],
      'react/jsx-boolean-value': ['error', 'never'],
      'react/jsx-no-useless-fragment': 'error',
      'react/jsx-fragments': ['error', 'syntax'],
      'react/hook-use-state': 'error',
      'react/jsx-no-constructed-context-values': 'error',

      // ─── React Hooks (CRITICAL) ────────────────────────
      ...reactHooks.configs.recommended.rules,
      // rules-of-hooks: error (default)
      // exhaustive-deps: warn (default)

      // ─── JSX Accessibility ─────────────────────────────
      ...jsxA11y.configs.recommended.rules,

      // Upgraded to error
      'jsx-a11y/alt-text': 'error',
      'jsx-a11y/anchor-is-valid': 'error',
      'jsx-a11y/click-events-have-key-events': 'error',
      'jsx-a11y/no-static-element-interactions': 'error',
      'jsx-a11y/label-has-associated-control': 'error',
      'jsx-a11y/heading-has-content': 'error',
      'jsx-a11y/html-has-lang': 'error',
      'jsx-a11y/no-redundant-roles': 'error',

      // ─── React Refresh (Vite HMR) ─────────────────────
      'react-refresh/only-export-components': [
        'warn',
        { allowConstantExport: true },
      ],

      // ─── TypeScript overrides for React ────────────────
      '@typescript-eslint/no-unused-vars': [
        'error',
        { argsIgnorePattern: '^_', varsIgnorePattern: '^_' },
      ],
    },
  },

  // Test files — relaxed rules
  {
    files: ['**/*.test.{ts,tsx}', '**/*.spec.{ts,tsx}', '**/test/**'],
    rules: {
      'react/no-danger': 'off',
      '@typescript-eslint/no-explicit-any': 'off',
      '@typescript-eslint/no-non-null-assertion': 'off',
    },
  },

  // Prettier — must be last
  prettier,
);
```

---

## Rule Details by Category

### Hooks Rules

| Rule | Severity | Description |
|------|----------|-------------|
| `react-hooks/rules-of-hooks` | `error` | Hooks only at top level of components/hooks |
| `react-hooks/exhaustive-deps` | `warn` | All dependencies in useEffect/useMemo/useCallback |

These two rules are **non-negotiable**. Never disable them globally.

### Component Rules

| Rule | Severity | Rationale |
|------|----------|-----------|
| `react/no-unstable-nested-components` | `error` | Components defined inside render lose state on every render |
| `react/jsx-no-constructed-context-values` | `error` | Object literals in Provider value cause consumer re-renders |
| `react/hook-use-state` | `error` | Enforce `[value, setValue]` destructuring pattern |
| `react/no-array-index-key` | `warn` | Index keys cause bugs on reorder/delete |
| `react/no-danger` | `warn` | Flag `dangerouslySetInnerHTML` for review |

### JSX Style Rules

| Rule | Severity | Example |
|------|----------|---------|
| `react/self-closing-comp` | `error` | `<Component />` not `<Component></Component>` |
| `react/jsx-curly-brace-presence` | `error` | `text` not `{"text"}` |
| `react/jsx-boolean-value` | `error` | `<Input disabled />` not `<Input disabled={true} />` |
| `react/jsx-no-useless-fragment` | `error` | No empty `<></>` |
| `react/jsx-fragments` | `error` | `<>` not `<React.Fragment>` |

### Accessibility Rules

| Rule | Severity | What It Checks |
|------|----------|---------------|
| `jsx-a11y/alt-text` | `error` | `<img>` must have `alt` |
| `jsx-a11y/anchor-is-valid` | `error` | `<a>` must have valid `href` |
| `jsx-a11y/click-events-have-key-events` | `error` | Click handlers need keyboard equivalent |
| `jsx-a11y/no-static-element-interactions` | `error` | No handlers on `<div>`, `<span>` etc. |
| `jsx-a11y/label-has-associated-control` | `error` | `<label>` must be connected to input |

---

## Nx Module Boundaries

For Nx monorepos, enforce dependency constraints:

```javascript
// In Nx workspace eslint.config.js
import nxPlugin from '@nx/eslint-plugin';

{
  plugins: { '@nx': nxPlugin },
  rules: {
    '@nx/enforce-module-boundaries': ['error', {
      allow: [],
      depConstraints: [
        {
          sourceTag: 'type:feature',
          onlyDependOnLibsWithTags: ['type:feature', 'type:ui', 'type:data-access', 'type:util'],
        },
        {
          sourceTag: 'type:ui',
          onlyDependOnLibsWithTags: ['type:ui', 'type:util'],
        },
        {
          sourceTag: 'type:data-access',
          onlyDependOnLibsWithTags: ['type:data-access', 'type:util'],
        },
        {
          sourceTag: 'type:util',
          onlyDependOnLibsWithTags: ['type:util'],
        },
      ],
    }],
  },
}
```

---

## Running

```bash
# Lint
npx eslint .

# Lint with fix
npx eslint . --fix

# Check formatting
npx prettier --check .

# Fix formatting
npx prettier --write .
```

### CI

```yaml
- name: Lint
  run: npx eslint .
- name: Format check
  run: npx prettier --check .
```

---

## Suppressing Rules

When you must suppress a rule, document why:

```tsx
// eslint-disable-next-line react/no-danger -- Content sanitized by DOMPurify in SafeHtml component
<div dangerouslySetInnerHTML={{ __html: sanitizedHtml }} />
```

**Never** suppress `react-hooks/rules-of-hooks`. If it fires, your code has a structural problem.

---

## See Also

- `core.md` — Base ESLint configuration
- `typescript.md` — TypeScript ESLint rules
- `angular.md` — Angular ESLint configuration (comparison)
- `../../discipline/web-ui/react/linting.md` — React linting overview
- `../../discipline/web-ui/react/best-practices.md` — Conventions enforced by lint
