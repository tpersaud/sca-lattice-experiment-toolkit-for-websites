# Git — Quality Gates

Required checks before merge and release.

---

## Applies When

- Defining merge requirements
- Setting up branch protection
- Configuring CI thresholds

---

## Gate Overview

```
PR Created
    │
    ▼
┌─────────────────┐
│   Lint Gate     │ ── Zero errors
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Test Gate     │ ── All pass + coverage
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Build Gate    │ ── Successful build
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Security Gate  │ ── No critical vulns
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Review Gate    │ ── Approved by reviewer
└────────┬────────┘
         │
         ▼
    Merge Allowed
```

---

## Lint Gate

### Requirements

| Check | Threshold | Blocking |
|-------|-----------|----------|
| ESLint errors | 0 | Yes |
| ESLint warnings | Configurable | No |
| Prettier | All formatted | Yes |
| TypeScript | No errors | Yes |
| Stylelint | 0 errors | Yes |

### Configuration

```json
// package.json
{
  "scripts": {
    "lint": "eslint . --max-warnings 0",
    "lint:ci": "eslint . --format json --output-file eslint-report.json"
  }
}
```

### ESLint Strict Mode

```javascript
// eslint.config.js
export default [
  {
    rules: {
      // Errors (blocking)
      'no-unused-vars': 'error',
      'no-console': 'error',
      
      // Warnings (non-blocking, but tracked)
      'prefer-const': 'warn',
    },
  },
];
```

---

## Test Gate

### Requirements

| Check | Threshold | Blocking |
|-------|-----------|----------|
| Test pass rate | 100% | Yes |
| Line coverage | ≥80% | Yes |
| Branch coverage | ≥70% | Yes |
| Function coverage | ≥80% | Yes |

### Configuration

```json
// vitest.config.js or jest.config.js
{
  "coverageThreshold": {
    "global": {
      "branches": 70,
      "functions": 80,
      "lines": 80,
      "statements": 80
    }
  }
}
```

### Exemptions

```javascript
/* istanbul ignore next */
function debugOnly() {
  // Not counted in coverage
}
```

### Flaky Test Policy

- Flaky tests must be fixed or quarantined within 24 hours
- Quarantined tests don't block but are tracked
- No new flaky tests allowed

---

## Build Gate

### Requirements

| Check | Threshold | Blocking |
|-------|-----------|----------|
| Build success | Yes | Yes |
| Bundle size | < limit | Configurable |
| Build time | < limit | No |

### Bundle Size Limits

```javascript
// vite.config.js
import { visualizer } from 'rollup-plugin-visualizer';

export default {
  build: {
    rollupOptions: {
      plugins: [
        visualizer({
          filename: 'bundle-stats.html',
        }),
      ],
    },
  },
};
```

```yaml
# CI check
- name: Check bundle size
  run: |
    SIZE=$(du -sk dist | cut -f1)
    if [ $SIZE -gt 5000 ]; then
      echo "Bundle too large: ${SIZE}KB > 5000KB"
      exit 1
    fi
```

---

## Security Gate

### Requirements

| Check | Threshold | Blocking |
|-------|-----------|----------|
| Critical vulnerabilities | 0 | Yes |
| High vulnerabilities | 0 | Yes |
| Medium vulnerabilities | Review | No |
| Secret detection | 0 | Yes |

### Dependency Audit

```bash
# npm
npm audit --audit-level=high

# With Snyk
npx snyk test --severity-threshold=high
```

### Secret Detection

```yaml
# .github/workflows/security.yml
- name: Secret Scan
  uses: trufflesecurity/trufflehog@main
  with:
    path: ./
    base: ${{ github.event.pull_request.base.sha }}
    head: ${{ github.event.pull_request.head.sha }}
```

### SAST (Static Analysis)

```yaml
- name: CodeQL Analysis
  uses: github/codeql-action/analyze@v2
```

---

## Review Gate

### Requirements

| Check | Threshold | Blocking |
|-------|-----------|----------|
| Approvals | ≥1 | Yes |
| Code owner approval | Required | Yes |
| Stale review dismissal | Enabled | - |
| Conversations resolved | All | Yes |

### CODEOWNERS

```
# .github/CODEOWNERS
* @team-lead

/src/auth/ @security-team
/src/payments/ @payments-team @security-team
*.sql @dba-team
```

### Branch Protection (GitHub)

```yaml
# Settings → Branches → Branch protection rules
main:
  required_reviews: 1
  dismiss_stale_reviews: true
  require_code_owner_reviews: true
  required_status_checks:
    - lint
    - test
    - build
  require_branches_up_to_date: true
  restrict_pushes: true
```

---

## Gate Exceptions

### Emergency Bypass

For production emergencies only:

1. Create hotfix branch from main
2. Get verbal approval from lead
3. Merge with `--no-verify` flag
4. Document in incident report
5. Follow up with proper PR

### Temporary Exemptions

```yaml
# In PR description
## Quality Gate Exemptions

- [ ] Coverage below threshold
  - Reason: Legacy code migration
  - Tracking issue: #456
  - Deadline: 2026-03-01
```

---

## Metrics & Reporting

### Track Over Time

- Test coverage trend
- Lint error count
- Build time
- Security vulnerability count

### Dashboard

```yaml
# CI artifact for tracking
- name: Generate metrics
  run: |
    echo "coverage=$(npm run test:coverage --json | jq '.total.lines.pct')" >> metrics.txt
    echo "lint_errors=$(npm run lint:ci | jq '.errorCount')" >> metrics.txt
```

---

## Checklist

- [ ] Lint gate: zero errors policy
- [ ] Test gate: coverage thresholds set
- [ ] Build gate: successful build required
- [ ] Security gate: no critical/high vulns
- [ ] Review gate: approvals required
- [ ] Branch protection enabled
- [ ] CODEOWNERS configured

---

## See Also

- `pipeline-contract.md` — CI stage definitions
- `../local/hooks.md` — Pre-commit enforcement
- `../../tooling/linting/` — Linting configuration
