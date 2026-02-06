# Angular Linting

angular-eslint configuration, Prettier integration, and code quality enforcement.

---

## angular-eslint

The official ESLint plugin for Angular, replacing the deprecated TSLint (removed in Angular 12).

### Setup

```bash
# Add to existing Angular project
ng add @angular-eslint/schematics

# Or install manually
npm install --save-dev @angular-eslint/builder @angular-eslint/eslint-plugin \
  @angular-eslint/eslint-plugin-template @angular-eslint/template-parser \
  @typescript-eslint/eslint-plugin @typescript-eslint/parser eslint
```

### Configuration

```json
// .eslintrc.json
{
  "root": true,
  "ignorePatterns": ["projects/**/*"],
  "overrides": [
    {
      "files": ["*.ts"],
      "extends": [
        "eslint:recommended",
        "plugin:@typescript-eslint/recommended",
        "plugin:@angular-eslint/recommended"
      ],
      "rules": {
        "@angular-eslint/component-selector": [
          "error",
          { "type": "element", "prefix": "app", "style": "kebab-case" }
        ],
        "@angular-eslint/directive-selector": [
          "error",
          { "type": "attribute", "prefix": "app", "style": "camelCase" }
        ],
        "@angular-eslint/no-empty-lifecycle-method": "error",
        "@angular-eslint/use-lifecycle-interface": "error",
        "@angular-eslint/no-output-on-prefix": "error",
        "@angular-eslint/no-input-rename": "error",
        "@angular-eslint/prefer-on-push-component-change-detection": "warn"
      }
    },
    {
      "files": ["*.html"],
      "extends": [
        "plugin:@angular-eslint/template/recommended",
        "plugin:@angular-eslint/template/accessibility"
      ],
      "rules": {
        "@angular-eslint/template/no-negated-async": "error",
        "@angular-eslint/template/no-autofocus": "warn",
        "@angular-eslint/template/click-events-have-key-events": "warn",
        "@angular-eslint/template/mouse-events-have-key-events": "warn"
      }
    }
  ]
}
```

---

## Key Rules

### Component Rules

| Rule | Purpose | Level |
|------|---------|-------|
| `component-selector` | Enforce prefix and kebab-case | Error |
| `directive-selector` | Enforce prefix and camelCase | Error |
| `no-empty-lifecycle-method` | Flag empty `ngOnInit()` etc. | Error |
| `use-lifecycle-interface` | Require `implements OnInit` etc. | Error |
| `prefer-on-push-component-change-detection` | Encourage OnPush | Warn |
| `relative-url-prefix` | Enforce `./` in templateUrl/styleUrls | Error |
| `component-class-suffix` | Require `Component` suffix | Error |

### Template Rules

| Rule | Purpose | Level |
|------|---------|-------|
| `no-negated-async` | Flag `*ngIf="!(obs$ \| async)"` (confusing) | Error |
| `banana-in-box` | Enforce `[(ngModel)]` not `([ngModel])` | Error |
| `no-call-expression` | Flag function calls in templates | Warn |
| `eqeqeq` | Enforce `===` in templates | Error |
| `conditional-complexity` | Limit nested conditions | Warn |

### Accessibility Rules

| Rule | Purpose | Level |
|------|---------|-------|
| `click-events-have-key-events` | Require keyboard alternative | Warn |
| `mouse-events-have-key-events` | Require keyboard for hover/focus | Warn |
| `no-autofocus` | Discourage autofocus (a11y concern) | Warn |
| `alt-text` | Require alt on images | Error |
| `valid-aria` | Validate ARIA attributes | Error |
| `role-has-required-aria` | Require ARIA attrs for roles | Error |

---

## Prettier Integration

### Setup

```bash
npm install --save-dev prettier eslint-config-prettier eslint-plugin-prettier
```

```json
// .prettierrc
{
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "semi": true,
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "lf",
  "htmlWhitespaceSensitivity": "ignore",
  "overrides": [
    {
      "files": "*.html",
      "options": {
        "parser": "angular"
      }
    }
  ]
}
```

```json
// .eslintrc.json — add Prettier as last extends to disable conflicting rules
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

### Prettier Ignore

```
// .prettierignore
dist/
coverage/
node_modules/
*.min.js
*.min.css
src/assets/vendor/
```

---

## Running Linting

```bash
# Lint entire project
ng lint

# Lint with auto-fix
ng lint --fix

# Lint specific files
npx eslint src/app/features/users/ --ext .ts,.html

# Format with Prettier
npx prettier --write "src/**/*.{ts,html,scss,json}"

# Check formatting (CI)
npx prettier --check "src/**/*.{ts,html,scss,json}"
```

---

## Pre-Commit Integration

```json
// package.json
{
  "lint-staged": {
    "*.{ts,html}": ["eslint --fix"],
    "*.{ts,html,scss,json,md}": ["prettier --write"]
  }
}
```

```bash
# With husky
npx husky add .husky/pre-commit "npx lint-staged"
```

---

## Custom Rules

```typescript
// For project-specific conventions, create custom ESLint rules
// or use eslint-plugin-local-rules

// Example: ban direct store.dispatch in components (use facade instead)
// This would be a custom rule or enforced via code review
// "@local/no-direct-dispatch": "error"
```

---

## TSLint Migration (Legacy)

```bash
# If the project still has tslint.json:
ng add @angular-eslint/schematics
ng g @angular-eslint/schematics:convert-tslint-to-eslint

# Then remove:
# - tslint.json
# - npm uninstall tslint codelyzer
```

---

## See Also

- `best-practices.md` — Naming conventions enforced by linting
- `testing.md` — Lint tests to ensure code quality
- `performance.md` — `prefer-on-push` rule for performance
- `../../../tooling/linting/eslint/angular.md` — ESLint Angular config details
