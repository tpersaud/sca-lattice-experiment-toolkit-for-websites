# Git — Release Versioning

Semantic versioning and changelog automation.

---

## Applies When

- Publishing packages or applications
- Communicating changes to users
- Automating release process

---

## Semantic Versioning (SemVer)

### Format

```
MAJOR.MINOR.PATCH
  │     │     │
  │     │     └─ Bug fixes (backward compatible)
  │     └─────── Features (backward compatible)
  └───────────── Breaking changes
```

### Examples

| Version | Change Type |
|---------|-------------|
| `1.0.0` → `1.0.1` | Bug fix |
| `1.0.1` → `1.1.0` | New feature |
| `1.1.0` → `2.0.0` | Breaking change |

### Pre-release

```
1.0.0-alpha.1    # Alpha release
1.0.0-beta.1     # Beta release
1.0.0-rc.1       # Release candidate
```

---

## Commit → Version Mapping

With conventional commits, version bumps are automatic:

| Commit Type | Version Bump |
|-------------|--------------|
| `fix:` | Patch (0.0.X) |
| `feat:` | Minor (0.X.0) |
| `feat!:` or `BREAKING CHANGE:` | Major (X.0.0) |
| `docs:`, `chore:`, `refactor:` | No bump |

---

## Changelog Generation

### Format (CHANGELOG.md)

```markdown
# Changelog

## [2.1.0] - 2026-02-04

### Added
- User profile page (#123)
- Dark mode support (#145)

### Fixed
- Login redirect loop (#156)

### Changed
- Updated dependencies

## [2.0.0] - 2026-01-15

### Breaking Changes
- Renamed `getUserData` to `getUser`

### Added
- New API endpoints
```

### Automated with standard-version

```bash
npm install --save-dev standard-version
```

```json
// package.json
{
  "scripts": {
    "release": "standard-version",
    "release:minor": "standard-version --release-as minor",
    "release:major": "standard-version --release-as major"
  }
}
```

```bash
# Auto-determine version from commits
npm run release

# Force specific version
npm run release:major
```

### Automated with semantic-release

```bash
npm install --save-dev semantic-release
```

```json
// package.json
{
  "release": {
    "branches": ["main"],
    "plugins": [
      "@semantic-release/commit-analyzer",
      "@semantic-release/release-notes-generator",
      "@semantic-release/changelog",
      "@semantic-release/npm",
      "@semantic-release/git",
      "@semantic-release/github"
    ]
  }
}
```

---

## Git Tags

### Creating Tags

```bash
# Annotated tag (recommended)
git tag -a v1.2.0 -m "Release v1.2.0"

# Push tag
git push origin v1.2.0

# Push all tags
git push origin --tags
```

### Tag Naming

```bash
# ✅ Good
v1.0.0
v1.2.3-beta.1

# ❌ Bad
1.0.0          # Missing v prefix
release-1.0.0  # Non-standard prefix
```

---

## Release Workflow

### Manual Release

```bash
# 1. Ensure main is up to date
git checkout main
git pull

# 2. Run release script
npm run release

# 3. Push changes and tags
git push --follow-tags origin main

# 4. Create GitHub release (optional)
gh release create v1.2.0 --generate-notes
```

### Automated Release (CI)

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    branches: [main]

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          persist-credentials: false
      
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - run: npm ci
      
      - name: Release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
        run: npx semantic-release
```

---

## Version in Code

### package.json (Source of Truth)

```json
{
  "name": "my-package",
  "version": "1.2.0"
}
```

### Accessing Version

```javascript
// Node.js
import { version } from './package.json' assert { type: 'json' };

// Or via environment variable set during build
const version = process.env.APP_VERSION;
```

### Build-Time Injection

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import pkg from './package.json';

export default defineConfig({
  define: {
    __APP_VERSION__: JSON.stringify(pkg.version),
  },
});
```

---

## Breaking Change Process

### 1. Document in Commit

```bash
feat(api)!: rename getUserData to getUser

BREAKING CHANGE: The function `getUserData` has been renamed to `getUser`.
Migration: Replace all calls to `getUserData()` with `getUser()`.
```

### 2. Update Changelog

```markdown
## [2.0.0] - 2026-02-04

### Breaking Changes
- **api:** Renamed `getUserData` to `getUser`
  - Migration: Replace all calls to `getUserData()` with `getUser()`
```

### 3. Migration Guide (for major versions)

```markdown
# Migrating to v2.0.0

## Breaking Changes

### `getUserData` renamed to `getUser`

Before:
const user = await getUserData(id);

After:
const user = await getUser(id);
```

---

## Checklist

- [ ] Using semantic versioning
- [ ] Conventional commits for automation
- [ ] CHANGELOG.md maintained
- [ ] Git tags match versions
- [ ] Breaking changes documented
- [ ] Release process automated

---

## See Also

- `../local/commit-messages.md` — Commit format
- `quality-gates.md` — Release quality requirements
- `pipeline-contract.md` — CI/CD stages
