# Git — Commit Messages

Conventional commits format for automation and clarity.

---

## Applies When

- Any project using Git
- Automated changelog generation needed
- Team collaboration

---

## Format

```
type(scope): description

[optional body]

[optional footer(s)]
```

### Examples

```bash
# Simple
feat(auth): add password reset flow

# With body
fix(cart): resolve quantity update race condition

The cart was allowing negative quantities when users
clicked rapidly. Added debounce and server-side validation.

# With footer
feat(api): add user preferences endpoint

BREAKING CHANGE: getUserPreferences now requires auth token
Closes #234
```

---

## Types

| Type | Description | Changelog Section |
|------|-------------|-------------------|
| `feat` | New feature | Features |
| `fix` | Bug fix | Bug Fixes |
| `docs` | Documentation only | Documentation |
| `style` | Formatting, no code change | (hidden) |
| `refactor` | Code change, no feature/fix | (hidden) |
| `perf` | Performance improvement | Performance |
| `test` | Adding/fixing tests | (hidden) |
| `chore` | Maintenance, deps, tooling | (hidden) |
| `ci` | CI/CD changes | (hidden) |
| `build` | Build system changes | (hidden) |
| `revert` | Revert previous commit | Reverts |

---

## Scopes

Scopes are project-specific. Common examples:

```bash
# By feature
feat(auth): ...
feat(cart): ...
feat(checkout): ...

# By layer
feat(api): ...
feat(ui): ...
feat(db): ...

# By component
fix(button): ...
fix(modal): ...
```

### No Scope (Global Changes)

```bash
chore: update dependencies
docs: add contributing guide
```

---

## Description Rules

### Do

```bash
# ✅ Imperative mood (like giving a command)
feat(user): add email verification

# ✅ Lowercase start
fix(auth): resolve token refresh issue

# ✅ No period at end
chore: update eslint config
```

### Don't

```bash
# ❌ Past tense
feat(user): added email verification

# ❌ Uppercase start
Fix(auth): Resolve token refresh issue

# ❌ Period at end
chore: update eslint config.

# ❌ Too vague
fix: bug fix
feat: updates
```

---

## Breaking Changes

### In Footer (Preferred)

```bash
feat(api): change user response format

BREAKING CHANGE: user.fullName is now user.name.full
```

### With Exclamation Mark

```bash
feat(api)!: change user response format
```

---

## Linking Issues

```bash
# Closes issue on merge
fix(cart): resolve negative quantity bug

Closes #123

# References without closing
feat(auth): add OAuth2 support

Refs #456, #457
```

---

## Multi-Line Body

```bash
fix(payment): handle declined card gracefully

Previously, a declined card would show a generic error.
Now we:
- Show specific decline reason
- Suggest alternative payment methods
- Log detailed error for support

Closes #789
```

---

## Commit Granularity

### Atomic Commits

Each commit should be:
- **Single purpose** — One logical change
- **Complete** — Doesn't break the build
- **Reversible** — Can be reverted independently

```bash
# ✅ Good: separate concerns
git commit -m "feat(user): add profile page component"
git commit -m "feat(user): add profile API endpoint"
git commit -m "test(user): add profile page tests"

# ❌ Bad: mixed concerns
git commit -m "feat(user): add profile page, fix login bug, update deps"
```

---

## Tools

### Commitlint

```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional
```

```javascript
// commitlint.config.js
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'scope-enum': [2, 'always', ['auth', 'cart', 'user', 'api', 'ui']],
  },
};
```

### Commitizen

```bash
npm install --save-dev commitizen cz-conventional-changelog
```

```json
// package.json
{
  "config": {
    "commitizen": {
      "path": "cz-conventional-changelog"
    }
  }
}
```

```bash
# Interactive commit
npx cz
```

---

## Checklist

- [ ] Commit type is appropriate
- [ ] Scope matches project convention
- [ ] Description is imperative mood
- [ ] Description is concise but clear
- [ ] Breaking changes noted in footer
- [ ] Related issues linked

---

## See Also

- `branching.md` — Branch naming
- `hooks.md` — Enforcing commit format
- `../cicd/release-versioning.md` — How commits drive releases
