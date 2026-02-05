# Git — Git-Driven Workflow

How git orchestrates the entire development lifecycle.

---

## Applies When

- Establishing team workflow
- Automating development processes
- Connecting local work to deployment

---

## The Big Picture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Git-Driven Workflow                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Developer                     CI/CD                      Production        │
│  ─────────                     ─────                      ──────────        │
│                                                                              │
│  ┌─────────┐                                                                │
│  │  Code   │                                                                │
│  └────┬────┘                                                                │
│       │                                                                      │
│       ▼                                                                      │
│  ┌─────────┐    pre-commit                                                  │
│  │  Stage  │ ──────────────► Lint + Format                                  │
│  └────┬────┘                                                                │
│       │                                                                      │
│       ▼                                                                      │
│  ┌─────────┐    commit-msg                                                  │
│  │ Commit  │ ──────────────► Validate message                               │
│  └────┬────┘                                                                │
│       │                                                                      │
│       ▼                                                                      │
│  ┌─────────┐    pre-push                                                    │
│  │  Push   │ ──────────────► Run tests                                      │
│  └────┬────┘                                                                │
│       │                                                                      │
│       ▼                                                                      │
│  ┌─────────┐                 ┌─────────┐                                    │
│  │   PR    │ ───────────────►│   CI    │                                    │
│  └────┬────┘                 └────┬────┘                                    │
│       │                           │                                          │
│       │                           ▼                                          │
│       │                      ┌─────────┐                                    │
│       │                      │  Lint   │                                    │
│       │                      │  Test   │                                    │
│       │                      │  Build  │                                    │
│       │                      │ Security│                                    │
│       │                      └────┬────┘                                    │
│       │                           │                                          │
│       ▼                           ▼                                          │
│  ┌─────────┐              ┌─────────────┐                                   │
│  │ Review  │◄─────────────│ Status Check│                                   │
│  └────┬────┘              └─────────────┘                                   │
│       │                                                                      │
│       ▼                                                                      │
│  ┌─────────┐                 ┌─────────┐         ┌─────────┐               │
│  │  Merge  │ ───────────────►│ Deploy  │────────►│ Staging │               │
│  └────┬────┘                 └────┬────┘         └─────────┘               │
│       │                           │                                          │
│       ▼                           ▼                                          │
│  ┌─────────┐                 ┌─────────┐         ┌─────────┐               │
│  │   Tag   │ ───────────────►│ Release │────────►│  Prod   │               │
│  └─────────┘                 └─────────┘         └─────────┘               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Workflow Stages

### 1. Local Development

```bash
# Start feature
git checkout main
git pull
git checkout -b feature/add-user-profile

# Work (commit frequently)
git add .
git commit -m "feat(user): add profile page skeleton"
```

**Automation:**
- Pre-commit: lint, format
- Commit-msg: validate format

### 2. Push & PR

```bash
# Push and create PR
git push -u origin feature/add-user-profile
gh pr create --fill
```

**Automation:**
- Pre-push: run tests
- CI triggers on PR

### 3. CI Pipeline

Runs automatically on PR:

```yaml
stages:
  - lint      # Code quality
  - test      # Functionality
  - build     # Production build
  - security  # Vulnerability scan
```

### 4. Review

- CI status displayed on PR
- Reviewer checks code
- Conversations resolved
- Approval granted

### 5. Merge

```bash
# Squash merge (clean history)
gh pr merge --squash

# Or merge commit (preserve history)
gh pr merge --merge
```

**Automation:**
- Branch deleted after merge
- Deploy to staging triggered

### 6. Release

```bash
# Create release
npm run release  # Bumps version, updates changelog
git push --follow-tags
```

**Automation:**
- Tag triggers production deploy
- GitHub release created
- Changelog published

---

## Automation Matrix

| Event | Trigger | Automation |
|-------|---------|------------|
| `git commit` | Pre-commit hook | Lint, format |
| `git commit` | Commit-msg hook | Validate message |
| `git push` | Pre-push hook | Run tests |
| PR created | CI webhook | Full pipeline |
| PR merged | CI webhook | Deploy staging |
| Tag pushed | CI webhook | Deploy production |

---

## Branch → Environment Mapping

| Branch/Tag | Environment | Deploy |
|------------|-------------|--------|
| Feature branches | None | - |
| `main` | Staging | Automatic |
| `v*` tags | Production | Manual trigger |

---

## Commit → Release Flow

```
feat(user): add profile page     ──► Minor bump (1.1.0)
fix(auth): resolve login bug     ──► Patch bump (1.1.1)
feat(api)!: change response      ──► Major bump (2.0.0)
docs: update readme              ──► No bump
```

---

## Integration Points

### Git ↔ Issue Tracker

```bash
# Closes issue on merge
fix(cart): resolve quantity bug

Closes #123
```

### Git ↔ Project Board

```yaml
# Auto-move cards on PR events
on:
  pull_request:
    types: [opened, closed]

jobs:
  update-project:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/add-to-project@v0.5.0
        with:
          project-url: https://github.com/orgs/org/projects/1
```

### Git ↔ Notifications

```yaml
# Slack notification on deploy
- name: Notify Slack
  uses: slackapi/slack-github-action@v1
  with:
    payload: |
      {
        "text": "Deployed ${{ github.ref_name }} to production"
      }
```

---

## Rollback Strategy

### Quick Rollback

```bash
# Revert last merge
git revert -m 1 HEAD
git push
```

### Deploy Previous Version

```bash
# Redeploy previous tag
git checkout v1.2.0
# Trigger deploy manually
```

### Feature Flag Disable

```javascript
// Instant disable without deploy
if (!featureFlags.isEnabled('new-feature')) {
  return oldImplementation();
}
```

---

## Metrics to Track

| Metric | Target | Why |
|--------|--------|-----|
| PR cycle time | < 24h | Fast feedback |
| Deploy frequency | Daily | Continuous delivery |
| Change failure rate | < 5% | Quality |
| MTTR (recovery time) | < 1h | Reliability |

---

## Checklist

- [ ] Local hooks enforce quality
- [ ] CI runs on every PR
- [ ] Merge requires CI pass + approval
- [ ] Main branch auto-deploys to staging
- [ ] Tags trigger production deploy
- [ ] Commits link to issues
- [ ] Rollback process documented

---

## See Also

- `../local/` — Local git workflows
- `../cicd/` — CI/CD configuration
- `../../core/05-observability-baseline.md` — Monitoring deploys
