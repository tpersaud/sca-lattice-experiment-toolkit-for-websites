# Git Workflow Rules (2026 Standards)

## Branch Strategy

### Main Branches

| Branch    | Purpose            | Deploys To         |
| --------- | ------------------ | ------------------ |
| `main`    | Production code    | Production         |
| `develop` | Integration branch | Staging (optional) |

### Feature Branches

```bash
# Naming convention
feature/user-authentication
feature/payment-integration
bugfix/login-validation
hotfix/security-patch
chore/update-dependencies
docs/api-documentation
```

### Branch Lifecycle

```bash
# Create feature branch
git checkout -b feature/new-feature develop

# Work on feature
git add .
git commit -m "feat: add new feature"

# Push and create PR
git push -u origin feature/new-feature

# After merge, delete branch
git branch -d feature/new-feature
git push origin --delete feature/new-feature
```

---

## Commit Messages

### Conventional Commits Format

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Types

| Type       | When to Use                             |
| ---------- | --------------------------------------- |
| `feat`     | New feature                             |
| `fix`      | Bug fix                                 |
| `docs`     | Documentation only                      |
| `style`    | Formatting, no code change              |
| `refactor` | Code change that neither fixes nor adds |
| `perf`     | Performance improvement                 |
| `test`     | Adding or updating tests                |
| `chore`    | Build process, dependencies             |
| `ci`       | CI/CD changes                           |
| `revert`   | Reverting previous commit               |

### Examples

```bash
# Feature
feat(auth): add password reset functionality

# Bug fix
fix(forms): validate email before submission

# Breaking change
feat(api)!: change user endpoint response format

BREAKING CHANGE: User endpoint now returns `data` wrapper

# With scope and body
fix(cart): prevent duplicate items

Items were being added multiple times when clicking
rapidly. Added debounce to prevent this.

Closes #123
```

### Rules

- Use imperative mood ("add" not "added")
- First line max 72 characters
- Capitalize first letter
- No period at end of subject line
- Reference issues in footer

---

## Pull Request Process

### PR Template

```markdown
## Description

Brief description of changes.

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Checklist

- [ ] Tests pass locally
- [ ] Code follows style guidelines
- [ ] Self-reviewed code
- [ ] Added/updated documentation
- [ ] No console.log statements

## Screenshots (if UI changes)

## Related Issues

Closes #123
```

### PR Guidelines

- Keep PRs small (< 400 lines ideal)
- One feature/fix per PR
- Descriptive title using conventional commit format
- Link related issues
- Request specific reviewers
- Respond to feedback promptly

---

## Code Review

### Reviewer Checklist

- [ ] Code is readable and maintainable
- [ ] Logic is correct
- [ ] Edge cases handled
- [ ] Tests cover changes
- [ ] No security vulnerabilities
- [ ] Performance acceptable
- [ ] Follows project conventions

### Approval Requirements

- At least 1 approval for feature branches
- 2 approvals for main branch
- All CI checks passing
- No unresolved conversations

---

## Git Configuration

### Global Settings

```bash
# Identity
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Default branch
git config --global init.defaultBranch main

# Pull strategy
git config --global pull.rebase true

# Editor
git config --global core.editor "code --wait"
```

### Project .gitignore

```gitignore
# Dependencies
node_modules/

# Build output
dist/
build/

# Environment
.env
.env.local
.env.*.local

# IDE
.vscode/
.idea/
*.swp

# OS
.DS_Store
Thumbs.db

# Logs
*.log
npm-debug.log*

# Testing
coverage/

# Misc
*.bak
*.tmp
```

---

## Workflow Commands

### Daily Workflow

```bash
# Start of day: sync with remote
git checkout develop
git pull origin develop

# Create feature branch
git checkout -b feature/my-feature

# Make changes and commit frequently
git add .
git commit -m "feat: work in progress"

# Push at end of day
git push -u origin feature/my-feature
```

### Rebasing

```bash
# Update feature branch with latest develop
git checkout feature/my-feature
git fetch origin
git rebase origin/develop

# If conflicts, resolve and continue
git add .
git rebase --continue

# Force push (only on your own branch!)
git push --force-with-lease
```

### Interactive Rebase (Clean History)

```bash
# Squash last 3 commits
git rebase -i HEAD~3

# In editor:
pick abc1234 First commit
squash def5678 Second commit
squash ghi9012 Third commit
```

---

## Handling Conflicts

### Merge Conflicts

```bash
# When conflict occurs
git status  # See conflicted files

# Edit files to resolve (look for <<<<<<< markers)

# After resolving
git add <resolved-files>
git commit -m "fix: resolve merge conflicts"
```

### Prevention

- Pull frequently
- Keep PRs small
- Communicate with team
- Use feature flags for large changes

---

## Versioning

### Semantic Versioning (SemVer)

```
MAJOR.MINOR.PATCH
1.2.3
```

| Part  | When to Increment                  |
| ----- | ---------------------------------- |
| MAJOR | Breaking changes                   |
| MINOR | New features (backward compatible) |
| PATCH | Bug fixes (backward compatible)    |

### Tagging Releases

```bash
# Create tag
git tag -a v1.2.0 -m "Release version 1.2.0"

# Push tag
git push origin v1.2.0

# Push all tags
git push origin --tags
```

---

## Hotfix Process

```bash
# Create hotfix from main
git checkout main
git pull origin main
git checkout -b hotfix/critical-bug

# Fix and commit
git add .
git commit -m "fix: critical security patch"

# Merge to main (after PR approval)
git checkout main
git merge hotfix/critical-bug
git tag -a v1.2.1 -m "Hotfix: critical security patch"
git push origin main --tags

# Also merge to develop
git checkout develop
git merge hotfix/critical-bug
git push origin develop

# Cleanup
git branch -d hotfix/critical-bug
```

---

## Protected Branches

### Recommended Settings

```yaml
main:
  - Require pull request reviews: 2
  - Require status checks to pass
  - Require branches to be up to date
  - Include administrators
  - Restrict force pushes
  - Restrict deletions

develop:
  - Require pull request reviews: 1
  - Require status checks to pass
```

---

## Checklist

- [ ] Conventional commits used
- [ ] Branch naming follows convention
- [ ] PRs are small and focused
- [ ] All CI checks pass before merge
- [ ] Code reviewed by at least 1 person
- [ ] Branch deleted after merge
- [ ] Conflicts resolved properly
- [ ] Sensitive data not committed
