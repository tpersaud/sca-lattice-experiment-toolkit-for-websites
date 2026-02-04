# .gitignore Standards

## Core Principle

**Commit source, not artifacts.** Don't commit anything that can be:

- Generated from source (builds, compiled code)
- Downloaded (dependencies)
- Environment-specific (local config)
- Sensitive (credentials, keys)

---

## Standard Web Project Template

```gitignore
# ===================
# Dependencies
# ===================
node_modules/
bower_components/
vendor/
.pnpm-store/

# ===================
# Build Output
# ===================
dist/
build/
out/
.next/
.nuxt/
.output/
.cache/
*.min.js
*.min.css

# ===================
# Environment & Secrets
# ===================
.env
.env.local
.env.development.local
.env.test.local
.env.production.local
*.pem
*.key
*.cert
.secrets/

# ===================
# IDE & Editor
# ===================
.vscode/
.idea/
*.sublime-project
*.sublime-workspace
*.swp
*.swo
*~

# ===================
# Operating System
# ===================
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
Thumbs.db
ehthumbs.db
Desktop.ini

# ===================
# Logs & Debug
# ===================
*.log
logs/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*
lerna-debug.log*

# ===================
# Testing & Coverage
# ===================
coverage/
.nyc_output/
*.lcov
.coverage/
htmlcov/
test-results/
playwright-report/

# ===================
# Temporary Files
# ===================
*.tmp
*.temp
*.bak
*.backup
*.swp
tmp/
temp/

# ===================
# Package Locks (choose one)
# ===================
# If using npm, keep package-lock.json, ignore others
yarn.lock
pnpm-lock.yaml

# If using yarn, keep yarn.lock, ignore others
# package-lock.json
# pnpm-lock.yaml

# ===================
# Optional: Large Assets
# ===================
# *.mp4
# *.mov
# *.zip
# *.tar.gz
```

---

## By Project Type

### Static HTML/CSS/JS

```gitignore
node_modules/
dist/
.cache/
*.log
.DS_Store
.env
```

### Node.js Backend

```gitignore
node_modules/
dist/
.env
*.log
coverage/
.DS_Store
uploads/  # User uploaded files
```

### React/Vue/Svelte

```gitignore
node_modules/
dist/
build/
.cache/
.env
.env.local
*.log
coverage/
.DS_Store
```

### Python

```gitignore
__pycache__/
*.py[cod]
*$py.class
.env
.venv/
venv/
ENV/
*.egg-info/
dist/
build/
.coverage
htmlcov/
```

---

## What NOT to Ignore

### Always Commit

| File                | Why                                    |
| ------------------- | -------------------------------------- |
| `package.json`      | Dependency definitions                 |
| `package-lock.json` | Exact versions (pick one lock file)    |
| `.gitignore`        | Ignore rules                           |
| `README.md`         | Project documentation                  |
| `.env.example`      | Template for env vars (no real values) |
| Config files        | ESLint, Prettier, TS config            |

---

## .env.example Pattern

```bash
# .env.example (SAFE to commit - no real values)
API_URL=https://api.example.com
DATABASE_URL=postgres://user:pass@localhost:5432/db
ANALYTICS_ID=GA-XXXXXXX

# .env (NEVER commit - has real values)
API_URL=https://api.real-production.com
DATABASE_URL=postgres://admin:realpassword@prod-db:5432/prod
ANALYTICS_ID=GA-123456789
```

---

## Checking .gitignore

### Verify File is Ignored

```bash
git check-ignore -v path/to/file
# Shows which rule is ignoring it
```

### See All Ignored Files

```bash
git status --ignored
```

### Force Add Ignored File (Rare)

```bash
git add -f path/to/file
```

---

## Global .gitignore

### For OS/IDE Files (User-Level)

```bash
# Create global gitignore
git config --global core.excludesfile ~/.gitignore_global

# Add to ~/.gitignore_global
.DS_Store
Thumbs.db
.vscode/
.idea/
*.swp
```

This keeps project .gitignore clean — only project-specific ignores.

---

## Checklist

- [ ] .gitignore created before first commit
- [ ] node_modules/ ignored
- [ ] .env and secrets ignored
- [ ] Build output ignored
- [ ] IDE files ignored
- [ ] OS files ignored
- [ ] .env.example provided (no real values)
- [ ] Lock file strategy decided (npm OR yarn, not both)
