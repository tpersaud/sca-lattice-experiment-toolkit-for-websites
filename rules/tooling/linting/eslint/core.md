# ESLint — Core Configuration

Base ESLint setup for JavaScript projects.

---

## Applies When

- Any JavaScript project
- TypeScript projects (with additional config)
- Node.js or browser environments

---

## Installation

```bash
npm install --save-dev eslint @eslint/js globals
```

---

## Flat Config (ESLint 9+)

### Basic Setup

```javascript
// eslint.config.js
import js from '@eslint/js';
import globals from 'globals';

export default [
  js.configs.recommended,
  {
    languageOptions: {
      ecmaVersion: 'latest',
      sourceType: 'module',
      globals: {
        ...globals.browser,
        ...globals.node,
      },
    },
  },
];
```

### With Custom Rules

```javascript
// eslint.config.js
import js from '@eslint/js';
import globals from 'globals';

export default [
  js.configs.recommended,
  {
    languageOptions: {
      ecmaVersion: 'latest',
      sourceType: 'module',
      globals: {
        ...globals.browser,
      },
    },
    rules: {
      // Errors (blocking)
      'no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      'no-console': 'error',
      'no-debugger': 'error',
      'no-alert': 'error',
      'no-var': 'error',
      'prefer-const': 'error',
      'eqeqeq': ['error', 'always'],
      
      // Warnings (non-blocking)
      'no-warning-comments': ['warn', { terms: ['todo', 'fixme'] }],
    },
  },
];
```

---

## Ignoring Files

```javascript
// eslint.config.js
export default [
  {
    ignores: [
      'dist/',
      'build/',
      'node_modules/',
      'coverage/',
      '*.config.js',
    ],
  },
  // ... rest of config
];
```

---

## Recommended Rules

### Must Have (Errors)

```javascript
rules: {
  // Prevent bugs
  'no-unused-vars': 'error',
  'no-undef': 'error',
  'no-unreachable': 'error',
  'no-duplicate-case': 'error',
  
  // Modern JS
  'no-var': 'error',
  'prefer-const': 'error',
  'prefer-arrow-callback': 'error',
  'prefer-template': 'error',
  
  // Best practices
  'eqeqeq': 'error',
  'no-eval': 'error',
  'no-implied-eval': 'error',
  'no-new-func': 'error',
  
  // Production
  'no-console': 'error',
  'no-debugger': 'error',
  'no-alert': 'error',
}
```

### Nice to Have (Warnings)

```javascript
rules: {
  'no-warning-comments': 'warn',
  'complexity': ['warn', 10],
  'max-depth': ['warn', 4],
  'max-lines-per-function': ['warn', 50],
}
```

---

## Scripts

```json
// package.json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "lint:ci": "eslint . --max-warnings 0"
  }
}
```

---

## Editor Integration

### VS Code

```json
// .vscode/settings.json
{
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ]
}
```

### Extensions

```json
// .vscode/extensions.json
{
  "recommendations": [
    "dbaeumer.vscode-eslint"
  ]
}
```

---

## Pre-Commit Integration

```bash
# .husky/pre-commit
npx lint-staged
```

```json
// package.json
{
  "lint-staged": {
    "*.{js,jsx}": "eslint --fix"
  }
}
```

---

## CI Integration

```yaml
# .github/workflows/ci.yml
- name: Lint
  run: npm run lint:ci
```

---

## Common Issues

### "Parsing error: Unexpected token"

ESLint can't parse modern syntax. Fix:

```javascript
// eslint.config.js
{
  languageOptions: {
    ecmaVersion: 'latest', // or specific: 2024
    sourceType: 'module',
  },
}
```

### Console Errors in Dev

Allow console in development:

```javascript
rules: {
  'no-console': process.env.NODE_ENV === 'production' ? 'error' : 'warn',
}
```

### Unused Variables in Destructuring

```javascript
rules: {
  'no-unused-vars': ['error', {
    argsIgnorePattern: '^_',
    destructuredArrayIgnorePattern: '^_',
  }],
}
```

---

## Checklist

- [ ] ESLint installed
- [ ] Flat config (eslint.config.js) created
- [ ] Rules appropriate for project
- [ ] Editor integration configured
- [ ] Pre-commit hook set up
- [ ] CI script added
- [ ] Prettier conflict resolved

---

## See Also

- `typescript.md` — TypeScript-specific rules
- `../prettier/core.md` — Formatting (complementary)
- `../../../general/git/local/hooks.md` — Pre-commit setup
