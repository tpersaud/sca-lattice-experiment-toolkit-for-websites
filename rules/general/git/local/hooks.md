# Git — Hooks

Pre-commit and pre-push automation.

---

## Applies When

- Enforcing code quality before commit
- Running checks before push
- Automating repetitive tasks

---

## Hook Types

| Hook | When | Use For |
|------|------|---------|
| `pre-commit` | Before commit is created | Lint, format, type-check |
| `commit-msg` | After message written | Validate commit message |
| `pre-push` | Before push to remote | Run tests, build check |
| `post-merge` | After merge completes | Install deps, notify |

---

## Husky Setup (Recommended)

### Install

```bash
npm install --save-dev husky
npx husky init
```

### Pre-Commit Hook

```bash
# .husky/pre-commit
npm run lint
npm run format:check
npm run typecheck
```

### Commit-Msg Hook

```bash
# .husky/commit-msg
npx --no -- commitlint --edit $1
```

### Pre-Push Hook

```bash
# .husky/pre-push
npm run test
npm run build
```

---

## lint-staged (Recommended)

Only lint changed files for speed.

### Install

```bash
npm install --save-dev lint-staged
```

### Configure

```json
// package.json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{css,scss}": [
      "stylelint --fix",
      "prettier --write"
    ],
    "*.{json,md}": [
      "prettier --write"
    ]
  }
}
```

### Hook

```bash
# .husky/pre-commit
npx lint-staged
```

---

## Native Bash Hooks

For projects without Node.js.

### Pre-Commit

```bash
#!/bin/bash
# .git/hooks/pre-commit

set -e

echo "Running pre-commit checks..."

# Check for console.log
if git diff --cached --name-only | xargs grep -l 'console\.log' 2>/dev/null; then
  echo "❌ Found console.log statements"
  exit 1
fi

# Run linter
npm run lint --silent

# Run formatter check
npm run format:check --silent

echo "✅ Pre-commit checks passed"
```

### Make Executable

```bash
chmod +x .git/hooks/pre-commit
```

---

## Bypassing Hooks

### When Appropriate

```bash
# Emergency hotfix (rare)
git commit --no-verify -m "hotfix: critical security patch"

# WIP commit on feature branch
git commit --no-verify -m "wip: partial implementation"
```

### When NOT to Bypass

- Before merging to main
- For "it takes too long" reasons
- To hide failing tests

---

## Common Hook Tasks

### Type Checking (TypeScript)

```bash
# Fast check (recommended)
npx tsc --noEmit

# With project references
npx tsc --build --noEmit
```

### Secret Detection

```bash
# Using gitleaks
gitleaks detect --source . --verbose

# Simple pattern check
if git diff --cached | grep -E '(api_key|secret|password)\s*=' ; then
  echo "❌ Potential secret detected"
  exit 1
fi
```

### Large File Check

```bash
# Reject files over 5MB
large_files=$(git diff --cached --name-only | xargs -I{} find {} -size +5M 2>/dev/null)
if [ -n "$large_files" ]; then
  echo "❌ Large files detected:"
  echo "$large_files"
  exit 1
fi
```

---

## Project Setup

### package.json Scripts

```json
{
  "scripts": {
    "lint": "eslint src --ext .js,.jsx,.ts,.tsx",
    "lint:fix": "eslint src --ext .js,.jsx,.ts,.tsx --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "prepare": "husky"
  }
}
```

### CI Alignment

Hooks should run the same checks as CI:

```yaml
# .github/workflows/ci.yml
jobs:
  quality:
    steps:
      - run: npm run lint
      - run: npm run format:check
      - run: npm run typecheck
      - run: npm run test
```

---

## Troubleshooting

### Hook Not Running

```bash
# Check hook is executable
ls -la .husky/pre-commit

# Make executable
chmod +x .husky/pre-commit

# Check husky is installed
cat .husky/_/husky.sh
```

### Hook Too Slow

```bash
# Use lint-staged (only changed files)
npx lint-staged

# Skip tests in pre-commit, run in pre-push
# .husky/pre-commit → lint only
# .husky/pre-push → test
```

### Windows Issues

```bash
# Use cross-platform scripts
npm install --save-dev cross-env

# Or use npm scripts instead of bash
```

---

## Checklist

- [ ] Husky installed and initialized
- [ ] Pre-commit runs lint + format
- [ ] Commit-msg validates conventional commits
- [ ] Pre-push runs tests
- [ ] lint-staged configured for speed
- [ ] Hooks match CI checks

---

## See Also

- `commit-messages.md` — Commit message format
- `../cicd/quality-gates.md` — CI quality gates
- `../../tooling/linting/` — ESLint, Prettier configs
