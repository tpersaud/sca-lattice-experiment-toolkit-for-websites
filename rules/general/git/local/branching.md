# Git — Branching

Branch naming conventions and strategies.

---

## Applies When

- Any project using Git
- Teams of any size
- Solo developers wanting consistency

---

## Branch Naming Convention

### Format

```
type/short-description
type/issue-number-short-description
```

### Types

| Prefix | Purpose | Example |
|--------|---------|---------|
| `feature/` | New functionality | `feature/user-authentication` |
| `fix/` | Bug fixes | `fix/login-redirect-loop` |
| `chore/` | Maintenance, deps | `chore/upgrade-dependencies` |
| `docs/` | Documentation | `docs/api-reference` |
| `refactor/` | Code restructure | `refactor/extract-auth-service` |
| `test/` | Test additions | `test/add-e2e-checkout` |
| `release/` | Release prep | `release/v2.1.0` |
| `hotfix/` | Production emergency | `hotfix/critical-security-patch` |

### Rules

```bash
# ✅ Good
feature/add-user-profile
fix/123-null-pointer-exception
chore/update-eslint-config

# ❌ Bad
AddUserProfile          # No prefix, wrong case
feature/Add_User_Profile # Underscores, mixed case
my-branch               # No prefix, unclear purpose
```

---

## Branching Strategies

### Trunk-Based (Recommended)

```
main ─────●─────●─────●─────●─────●─────
          │     │     │     │
          └─●───┘     └─●───┘
          feature     feature
          (1-2 days)  (1-2 days)
```

**Rules:**
- `main` is always deployable
- Feature branches live < 2 days
- Small, frequent merges
- Feature flags for incomplete work

**Best for:** Continuous deployment, experienced teams

### GitHub Flow

```
main ─────●─────●─────●─────●─────●─────
          │           │
          └───●───●───┘
              feature
              (days to week)
```

**Rules:**
- `main` is always deployable
- Feature branches via PR
- Deploy after merge

**Best for:** Most teams, SaaS products

### Gitflow (Complex Projects)

```
main     ─────●─────────────────●─────
              │                 │
develop  ─────●───●───●───●─────●─────
              │   │       │
              └───┘       └─ release/v1.0
              features
```

**Rules:**
- `main` = production releases only
- `develop` = integration branch
- `release/*` = release prep
- `hotfix/*` = emergency fixes

**Best for:** Scheduled releases, multiple versions

---

## Protected Branches

### main/master

```yaml
# GitHub branch protection
- Require pull request reviews: 1+
- Require status checks to pass
- Require branches to be up to date
- Include administrators: yes
- Allow force pushes: no
- Allow deletions: no
```

### develop (if using Gitflow)

```yaml
- Require pull request reviews: 1+
- Require status checks to pass
```

---

## Branch Lifecycle

### Create

```bash
# From main (or develop)
git checkout main
git pull
git checkout -b feature/add-user-profile
```

### Work

```bash
# Commit frequently
git add .
git commit -m "feat(user): add profile page skeleton"

# Stay up to date
git fetch origin
git rebase origin/main
```

### Merge

```bash
# Via PR (preferred)
# Or locally:
git checkout main
git merge --no-ff feature/add-user-profile
git push
```

### Cleanup

```bash
# Delete merged branch
git branch -d feature/add-user-profile
git push origin --delete feature/add-user-profile
```

---

## Checklist

- [ ] Branch name follows `type/description` convention
- [ ] Branch created from up-to-date main
- [ ] Commits are atomic and well-messaged
- [ ] Branch rebased before PR
- [ ] Branch deleted after merge

---

## See Also

- `commit-messages.md` — Commit message format
- `hooks.md` — Pre-commit validation
- `../cicd/quality-gates.md` — CI requirements
