# ESLint: Angular Configuration

angular-eslint rules, template linting, and integration with the base TypeScript config.

---

## Overview

`@angular-eslint` is the official ESLint plugin for Angular projects, replacing the deprecated TSLint + Codelyzer combination. It provides rules for both TypeScript files (component classes) and HTML templates.

---

## Installation

```bash
# Recommended: via Angular schematic
ng add @angular-eslint/schematics

# Manual install
npm install --save-dev \
  @angular-eslint/builder \
  @angular-eslint/eslint-plugin \
  @angular-eslint/eslint-plugin-template \
  @angular-eslint/template-parser
```

---

## Configuration

### Extending Base Configs

```json
// .eslintrc.json
{
  "root": true,
  "overrides": [
    {
      "files": ["*.ts"],
      "extends": [
        "eslint:recommended",
        "plugin:@typescript-eslint/recommended",
        "plugin:@angular-eslint/recommended"
      ],
      "parserOptions": {
        "project": ["tsconfig.json"]
      }
    },
    {
      "files": ["*.html"],
      "extends": [
        "plugin:@angular-eslint/template/recommended",
        "plugin:@angular-eslint/template/accessibility"
      ]
    }
  ]
}
```

The `recommended` preset includes sensible defaults. Extend it with project-specific rules below.

---

## TypeScript Rules

### Selectors and Naming

```json
{
  "@angular-eslint/component-selector": [
    "error",
    {
      "type": "element",
      "prefix": "app",
      "style": "kebab-case"
    }
  ],
  "@angular-eslint/directive-selector": [
    "error",
    {
      "type": "attribute",
      "prefix": "app",
      "style": "camelCase"
    }
  ],
  "@angular-eslint/component-class-suffix": ["error", { "suffixes": ["Component"] }],
  "@angular-eslint/directive-class-suffix": ["error", { "suffixes": ["Directive"] }],
  "@angular-eslint/pipe-prefix": ["error", { "prefixes": ["app"] }]
}
```

For **Nx monorepos**, use workspace-specific prefixes:

```json
{
  "@angular-eslint/component-selector": [
    "error",
    { "type": "element", "prefix": ["app", "shared", "feature"], "style": "kebab-case" }
  ]
}
```

### Lifecycle and Architecture

```json
{
  "@angular-eslint/use-lifecycle-interface": "error",
  "@angular-eslint/no-empty-lifecycle-method": "error",
  "@angular-eslint/no-output-on-prefix": "error",
  "@angular-eslint/no-input-rename": "error",
  "@angular-eslint/no-output-rename": "error",
  "@angular-eslint/no-output-native": "error",
  "@angular-eslint/prefer-on-push-component-change-detection": "warn",
  "@angular-eslint/relative-url-prefix": "error",
  "@angular-eslint/use-component-view-encapsulation": "warn",
  "@angular-eslint/no-host-metadata-property": "error",
  "@angular-eslint/no-inputs-metadata-property": "error",
  "@angular-eslint/no-outputs-metadata-property": "error"
}
```

### Injectable Rules

```json
{
  "@angular-eslint/use-injectable-provided-in": "warn",
  "@angular-eslint/no-attribute-decorator": "error",
  "@angular-eslint/contextual-decorator": "error"
}
```

---

## Template Rules

### Correctness

```json
{
  "@angular-eslint/template/banana-in-box": "error",
  "@angular-eslint/template/no-negated-async": "error",
  "@angular-eslint/template/eqeqeq": ["error", { "allowNullOrUndefined": true }],
  "@angular-eslint/template/no-duplicate-attributes": "error",
  "@angular-eslint/template/no-interpolation-in-attributes": "warn"
}
```

### Performance

```json
{
  "@angular-eslint/template/no-call-expression": "warn",
  "@angular-eslint/template/conditional-complexity": ["warn", { "maxComplexity": 3 }],
  "@angular-eslint/template/cyclomatic-complexity": ["warn", { "maxComplexity": 5 }]
}
```

`no-call-expression` flags function calls in templates that re-execute on every change detection cycle. Replace with pure pipes or pre-computed properties.

### Accessibility

```json
{
  "@angular-eslint/template/alt-text": "error",
  "@angular-eslint/template/click-events-have-key-events": "warn",
  "@angular-eslint/template/mouse-events-have-key-events": "warn",
  "@angular-eslint/template/no-autofocus": "warn",
  "@angular-eslint/template/no-positive-tabindex": "error",
  "@angular-eslint/template/role-has-required-aria": "error",
  "@angular-eslint/template/valid-aria": "error",
  "@angular-eslint/template/elements-content": "error",
  "@angular-eslint/template/label-has-associated-control": "warn",
  "@angular-eslint/template/table-scope": "error"
}
```

---

## Recommended Severity Levels

| Severity | Use For |
|----------|---------|
| **error** | Rules that catch bugs or break conventions (selector format, banana-in-box) |
| **warn** | Rules that improve quality but may need gradual adoption (OnPush, no-call-expression) |
| **off** | Rules that conflict with project conventions or are too strict |

### Gradual Adoption Strategy

```json
// Phase 1: Errors only — catch real bugs
{
  "@angular-eslint/template/banana-in-box": "error",
  "@angular-eslint/template/no-negated-async": "error",
  "@angular-eslint/use-lifecycle-interface": "error"
}

// Phase 2: Add warnings — improve quality
{
  "@angular-eslint/prefer-on-push-component-change-detection": "warn",
  "@angular-eslint/template/no-call-expression": "warn"
}

// Phase 3: Promote warnings to errors — enforce quality
{
  "@angular-eslint/prefer-on-push-component-change-detection": "error",
  "@angular-eslint/template/no-call-expression": "error"
}
```

---

## Prettier Integration

```json
// .eslintrc.json — Prettier MUST be last in extends to override formatting rules
{
  "overrides": [
    {
      "files": ["*.ts"],
      "extends": [
        "plugin:@angular-eslint/recommended",
        "plugin:prettier/recommended"
      ]
    },
    {
      "files": ["*.html"],
      "extends": [
        "plugin:@angular-eslint/template/recommended",
        "plugin:prettier/recommended"
      ]
    }
  ]
}
```

```json
// .prettierrc — Angular-specific overrides
{
  "overrides": [
    {
      "files": "*.html",
      "options": {
        "parser": "angular"
      }
    },
    {
      "files": "*.component.html",
      "options": {
        "printWidth": 120
      }
    }
  ]
}
```

---

## Nx Module Boundary Enforcement

```json
// .eslintrc.json (Nx workspace root)
{
  "rules": {
    "@nx/enforce-module-boundaries": [
      "error",
      {
        "depConstraints": [
          { "sourceTag": "type:feature", "onlyDependOnLibsWithTags": ["type:data-access", "type:ui", "type:util", "type:shared"] },
          { "sourceTag": "type:data-access", "onlyDependOnLibsWithTags": ["type:util", "type:shared"] },
          { "sourceTag": "type:ui", "onlyDependOnLibsWithTags": ["type:util", "type:shared"] },
          { "sourceTag": "type:util", "onlyDependOnLibsWithTags": ["type:shared"] },
          { "sourceTag": "type:shared", "onlyDependOnLibsWithTags": [] }
        ]
      }
    ]
  }
}
```

---

## Running

```bash
# Lint project
ng lint

# Lint with auto-fix
ng lint --fix

# Lint specific directory
npx eslint "src/app/features/users/**/*.{ts,html}" --fix

# CI — fail on warnings too
npx eslint "src/**/*.{ts,html}" --max-warnings 0
```

---

## TSLint Migration

```bash
# Automatic conversion (if tslint.json still exists)
ng g @angular-eslint/schematics:convert-tslint-to-eslint

# Then clean up:
# 1. Remove tslint.json
# 2. npm uninstall tslint codelyzer
# 3. Remove tslint-related scripts from package.json
# 4. Update CI pipelines to use ng lint (ESLint) instead of tslint
```

---

## See Also

- `core.md` — Base ESLint configuration
- `typescript.md` — TypeScript-specific ESLint rules
- `../../../discipline/web-ui/angular/linting.md` — Angular linting practices
- `../../../discipline/web-ui/angular/best-practices.md` — Naming conventions enforced by linting
- `../../../discipline/web-ui/angular/performance.md` — OnPush and template expression rules
