# Prettier — Core Configuration

Opinionated code formatting.

---

## Applies When

- Any project wanting consistent formatting
- Eliminating formatting debates
- Automating code style

---

## Philosophy

Prettier is **opinionated by design**. It has few options because:

- Debates about formatting waste time
- Consistency > personal preference
- Automation eliminates manual work

**Rule:** Accept Prettier's defaults unless you have a strong, documented reason.

---

## Installation

```bash
npm install --save-dev prettier
```

---

## Configuration

### Minimal (Recommended)

```json
// .prettierrc
{
  "singleQuote": true
}
```

### Standard Options

```json
// .prettierrc
{
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false,
  "semi": true,
  "singleQuote": true,
  "quoteProps": "as-needed",
  "jsxSingleQuote": false,
  "trailingComma": "es5",
  "bracketSpacing": true,
  "bracketSameLine": false,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

### Options Explained

| Option | Default | Recommendation |
|--------|---------|----------------|
| `printWidth` | 80 | Keep default (readable) |
| `tabWidth` | 2 | Keep default |
| `useTabs` | false | Keep default |
| `semi` | true | Keep default |
| `singleQuote` | false | **Change to true** (common in JS) |
| `trailingComma` | "all" | Keep default (cleaner diffs) |
| `bracketSpacing` | true | Keep default |
| `arrowParens` | "always" | Keep default |
| `endOfLine` | "lf" | Keep default |

---

## Ignore Files

```gitignore
# .prettierignore
dist/
build/
coverage/
node_modules/
*.min.js
*.min.css
package-lock.json
pnpm-lock.yaml
```

---

## Scripts

```json
// package.json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

---

## Editor Integration

### VS Code

```json
// .vscode/settings.json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[css]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[markdown]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

### Extensions

```json
// .vscode/extensions.json
{
  "recommendations": [
    "esbenp.prettier-vscode"
  ]
}
```

---

## ESLint Integration

Disable ESLint rules that conflict with Prettier:

```bash
npm install --save-dev eslint-config-prettier
```

```javascript
// eslint.config.js
import prettier from 'eslint-config-prettier';

export default [
  // ... your rules
  prettier, // Must be last
];
```

---

## Pre-Commit Integration

### With lint-staged

```json
// package.json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx,css,scss,json,md}": "prettier --write"
  }
}
```

### Hook

```bash
# .husky/pre-commit
npx lint-staged
```

---

## CI Integration

```yaml
# .github/workflows/ci.yml
- name: Check formatting
  run: npm run format:check
```

**Important:** Use `--check` in CI, not `--write`. CI should verify, not modify.

---

## Supported Languages

| Language | File Extensions |
|----------|-----------------|
| JavaScript | `.js`, `.jsx`, `.mjs` |
| TypeScript | `.ts`, `.tsx`, `.mts` |
| CSS | `.css`, `.scss`, `.less` |
| HTML | `.html`, `.vue` |
| JSON | `.json` |
| Markdown | `.md`, `.mdx` |
| YAML | `.yml`, `.yaml` |
| GraphQL | `.graphql`, `.gql` |

---

## Override Per File Type

```json
// .prettierrc
{
  "singleQuote": true,
  "overrides": [
    {
      "files": "*.json",
      "options": {
        "tabWidth": 4
      }
    },
    {
      "files": "*.md",
      "options": {
        "proseWrap": "always"
      }
    }
  ]
}
```

---

## Common Issues

### "Forgot to run Prettier"

Solution: Format on save + pre-commit hook

### Conflicts with ESLint

Solution: Install `eslint-config-prettier` and add last

### Different Results on Different Machines

Solution: Pin Prettier version, use `.prettierrc`

### Large Files Slow

```json
// .prettierignore
*.generated.js
large-data.json
```

---

## Checklist

- [ ] Prettier installed
- [ ] `.prettierrc` created (minimal config)
- [ ] `.prettierignore` created
- [ ] Editor format-on-save enabled
- [ ] ESLint conflict resolved
- [ ] Pre-commit hook configured
- [ ] CI check added

---

## See Also

- `../eslint/core.md` — Code quality (complementary)
- `../stylelint/core.md` — CSS-specific linting
- `../../../general/git/local/hooks.md` — Pre-commit setup
