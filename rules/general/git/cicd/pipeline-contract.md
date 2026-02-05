# Git — Pipeline Contract

Required CI stages and responsibilities.

---

## Applies When

- Setting up CI/CD for any project
- Defining what must pass before merge
- Standardizing pipeline behavior

---

## Pipeline Stages

```
┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
│  Lint   │ → │  Test   │ → │  Build  │ → │ Security│ → │ Deploy  │
└─────────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘
     │             │             │             │             │
   Fail fast    Fail fast    Fail fast    Warn/Fail    Env-specific
```

---

## Stage 1: Lint

**Purpose:** Code quality and formatting

```yaml
lint:
  script:
    - npm run lint
    - npm run format:check
    - npm run typecheck
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

**Must Pass:**
- ESLint: zero errors
- Prettier: all files formatted
- TypeScript: no type errors

**Fail Behavior:** Block merge

---

## Stage 2: Test

**Purpose:** Verify functionality

```yaml
test:
  script:
    - npm run test -- --coverage
  coverage: '/All files[^|]*\|[^|]*\s+([\d\.]+)/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml
      junit: coverage/junit.xml
```

**Must Pass:**
- All tests pass
- Coverage meets threshold (e.g., 80%)

**Fail Behavior:** Block merge

---

## Stage 3: Build

**Purpose:** Verify production build works

```yaml
build:
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 1 week
```

**Must Pass:**
- Build completes without errors
- Output artifacts created

**Fail Behavior:** Block merge

---

## Stage 4: Security

**Purpose:** Dependency and code security

```yaml
security:
  script:
    - npm audit --audit-level=high
    - npx snyk test
  allow_failure: true  # Or false for strict
```

**Checks:**
- Dependency vulnerabilities
- Secret detection
- SAST (Static Application Security Testing)

**Fail Behavior:** Configurable (warn or block)

---

## Stage 5: Deploy

**Purpose:** Deploy to environment

```yaml
deploy_staging:
  script:
    - npm run deploy:staging
  environment:
    name: staging
    url: https://staging.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

deploy_production:
  script:
    - npm run deploy:production
  environment:
    name: production
    url: https://example.com
  rules:
    - if: $CI_COMMIT_TAG
  when: manual
```

---

## Pipeline Rules

### Fail Fast

```yaml
# Stop pipeline on first failure
stages:
  - lint
  - test
  - build
  - deploy

# Each stage depends on previous
test:
  needs: [lint]

build:
  needs: [test]
```

### Branch Rules

| Branch | Stages | Deploy Target |
|--------|--------|---------------|
| Feature branch | Lint, Test | None |
| `main` | Lint, Test, Build | Staging (auto) |
| Tag `v*` | Lint, Test, Build | Production (manual) |

---

## Environment Variables

### Required

```yaml
variables:
  NODE_ENV: production
  CI: "true"
```

### Secrets (via CI settings)

```
NPM_TOKEN          # For private packages
DEPLOY_KEY         # For deployment
SENTRY_AUTH_TOKEN  # For error tracking
```

**Never in code:**
- API keys
- Passwords
- Tokens

---

## Artifacts

### Build Output

```yaml
artifacts:
  paths:
    - dist/
    - build/
  expire_in: 1 week
```

### Test Reports

```yaml
artifacts:
  reports:
    junit: junit.xml
    coverage_report:
      coverage_format: cobertura
      path: coverage.xml
```

### Cache

```yaml
cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - node_modules/
    - .npm/
```

---

## GitHub Actions Example

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run format:check
      - run: npm run typecheck

  test:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm test -- --coverage

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build
```

---

## Checklist

- [ ] Lint stage includes ESLint + Prettier + TypeScript
- [ ] Test stage includes coverage reporting
- [ ] Build stage produces artifacts
- [ ] Security scanning enabled
- [ ] Secrets stored in CI settings, not code
- [ ] Fail fast on errors
- [ ] Cache configured for dependencies

---

## See Also

- `quality-gates.md` — Detailed gate requirements
- `release-versioning.md` — Release process
- `../local/hooks.md` — Pre-push alignment
