# ESLint — TypeScript Configuration

TypeScript-specific ESLint rules and setup.

---

## Applies When

- TypeScript projects
- Mixed JS/TS codebases
- Projects with strict type requirements

---

## Installation

```bash
npm install --save-dev eslint typescript-eslint typescript
```

---

## Configuration

### Basic TypeScript Setup

```javascript
// eslint.config.js
import js from '@eslint/js';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  js.configs.recommended,
  ...tseslint.configs.recommended,
  {
    languageOptions: {
      parserOptions: {
        project: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
  }
);
```

### Strict TypeScript Setup

```javascript
// eslint.config.js
import js from '@eslint/js';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  js.configs.recommended,
  ...tseslint.configs.strictTypeChecked,
  ...tseslint.configs.stylisticTypeChecked,
  {
    languageOptions: {
      parserOptions: {
        project: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
  }
);
```

---

## Recommended Rules

### Type Safety

```javascript
rules: {
  // Require explicit return types
  '@typescript-eslint/explicit-function-return-type': 'error',
  
  // No any
  '@typescript-eslint/no-explicit-any': 'error',
  '@typescript-eslint/no-unsafe-assignment': 'error',
  '@typescript-eslint/no-unsafe-member-access': 'error',
  '@typescript-eslint/no-unsafe-call': 'error',
  '@typescript-eslint/no-unsafe-return': 'error',
  
  // Strict null checks
  '@typescript-eslint/strict-boolean-expressions': 'error',
  '@typescript-eslint/no-non-null-assertion': 'error',
}
```

### Best Practices

```javascript
rules: {
  // Prefer modern syntax
  '@typescript-eslint/prefer-nullish-coalescing': 'error',
  '@typescript-eslint/prefer-optional-chain': 'error',
  '@typescript-eslint/prefer-readonly': 'error',
  
  // Async consistency
  '@typescript-eslint/require-await': 'error',
  '@typescript-eslint/no-floating-promises': 'error',
  '@typescript-eslint/no-misused-promises': 'error',
  
  // Naming conventions
  '@typescript-eslint/naming-convention': [
    'error',
    { selector: 'interface', format: ['PascalCase'] },
    { selector: 'typeAlias', format: ['PascalCase'] },
    { selector: 'enum', format: ['PascalCase'] },
    { selector: 'enumMember', format: ['UPPER_CASE'] },
  ],
}
```

### Override JS Rules

TypeScript handles some checks better than ESLint:

```javascript
rules: {
  // Use TypeScript versions instead
  'no-unused-vars': 'off',
  '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
  
  'no-shadow': 'off',
  '@typescript-eslint/no-shadow': 'error',
  
  'no-use-before-define': 'off',
  '@typescript-eslint/no-use-before-define': 'error',
}
```

---

## Mixed JS/TS Projects

```javascript
// eslint.config.js
import js from '@eslint/js';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  js.configs.recommended,
  
  // TypeScript files
  {
    files: ['**/*.ts', '**/*.tsx'],
    extends: [
      ...tseslint.configs.strictTypeChecked,
    ],
    languageOptions: {
      parserOptions: {
        project: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
  },
  
  // JavaScript files (no type checking)
  {
    files: ['**/*.js', '**/*.jsx'],
    extends: [tseslint.configs.disableTypeChecked],
  },
);
```

---

## React + TypeScript

```bash
npm install --save-dev eslint-plugin-react eslint-plugin-react-hooks
```

```javascript
// eslint.config.js
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import react from 'eslint-plugin-react';
import reactHooks from 'eslint-plugin-react-hooks';

export default tseslint.config(
  js.configs.recommended,
  ...tseslint.configs.strictTypeChecked,
  {
    files: ['**/*.tsx'],
    plugins: {
      react,
      'react-hooks': reactHooks,
    },
    rules: {
      ...react.configs.recommended.rules,
      ...reactHooks.configs.recommended.rules,
      'react/react-in-jsx-scope': 'off', // Not needed with modern React
    },
    settings: {
      react: {
        version: 'detect',
      },
    },
  }
);
```

---

## Performance

Type-aware rules are slower. For large projects:

### Option 1: Separate Configs

```javascript
// eslint.config.js - fast (no type checking)
// eslint.config.typecheck.js - slow (with type checking)
```

```json
// package.json
{
  "scripts": {
    "lint": "eslint .",
    "lint:typecheck": "eslint . --config eslint.config.typecheck.js"
  }
}
```

### Option 2: CI-Only Type Checking

```bash
# Pre-commit: fast lint
npx eslint .

# CI: full type-aware lint
npx eslint . --config eslint.config.typecheck.js
```

---

## Common Issues

### "Parsing error: Cannot read tsconfig"

```javascript
languageOptions: {
  parserOptions: {
    project: './tsconfig.json', // Explicit path
    tsconfigRootDir: import.meta.dirname,
  },
}
```

### Slow Linting

```javascript
// Exclude type checking from certain files
{
  files: ['**/*.test.ts', '**/*.spec.ts'],
  extends: [tseslint.configs.disableTypeChecked],
}
```

### "any" in Third-Party Types

```javascript
rules: {
  '@typescript-eslint/no-unsafe-assignment': ['error', {
    // Allow any from specific modules
  }],
}
```

---

## Checklist

- [ ] typescript-eslint installed
- [ ] tsconfig.json path configured
- [ ] Type-aware rules enabled
- [ ] JS rules overridden with TS versions
- [ ] Performance optimized for CI
- [ ] React plugins added (if applicable)

---

## See Also

- `core.md` — Base ESLint setup
- `../../../lang/typescript/strictness.md` — tsconfig strict options
- `../prettier/core.md` — Formatting
