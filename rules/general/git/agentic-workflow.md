# Agentic Git Workflow

Git workflow patterns for AI-assisted development sessions.

---

## Workflow Overview

```
┌─────────────────────────────────────────────────────────┐
│  1. INIT        Agent initializes repo at project start │
│  2. BRANCH      Create branch per iteration/task        │
│  3. COMMIT      Frequent commits tracking progress      │
│  4. REVIEW      User reviews work                       │
│  5. MERGE       Merge to main when accepted             │
│  6. TAG         Tag releases/milestones                 │
└─────────────────────────────────────────────────────────┘
```

---

## Phase 1: Project Initialization

### When to Initialize

- At the **start** of a new project
- Before any code is written
- After folder structure is created

### Where to Initialize

- **Only in the project root** — the directory containing `package.json` (or equivalent)
- Never init a repo in IDE config directories (`.windsurf/`, `.vscode/`, etc.)
- Never init a repo in the lattice/docs directory
- If the project is nested inside a workspace, init in the project folder, not the workspace root

### Init Sequence

```bash
# Agent performs:
git init
git add .
git commit -m "chore: initial project scaffold"
```

### Initial Commit Contains

- Folder structure
- README.md (basic)
- .gitignore
- package.json (if applicable)
- Rule files in docs/

---

## .gitignore (Required)

### Standard Web Project .gitignore

```gitignore
# Dependencies
node_modules/

# Build output
dist/
build/
.cache/

# Environment (NEVER COMMIT)
.env
.env.local
.env.*.local
*.pem
*.key

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Logs
*.log
npm-debug.log*
yarn-error.log*

# Testing
coverage/
.nyc_output/

# Misc
*.bak
*.tmp
*.temp
```

### Create Before First Commit

```bash
# Agent creates .gitignore FIRST
touch .gitignore
# Add contents above
git add .gitignore
git commit -m "chore: add .gitignore"
```

---

## Secrets Protection

### NEVER Commit

- API keys
- Database credentials
- JWT secrets
- Private keys (.pem, .key)
- .env files with real values

### Safe Patterns

```bash
# Provide example env file (safe to commit)
.env.example

# Actual env file (NEVER commit)
.env          # In .gitignore
.env.local    # In .gitignore
```

### If Secrets Accidentally Committed

```bash
# Remove from history (requires force push)
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch .env" \
  --prune-empty --tag-name-filter cat -- --all

# Then rotate ALL exposed credentials immediately
```

### Agent Rule

Before committing, verify no secrets in staged files:

```bash
git diff --cached | grep -E "(API_KEY|SECRET|PASSWORD|TOKEN)"
# If matches found, DO NOT COMMIT
```

---

## Stashing (Context Switching)

### When to Stash

- User requests different task mid-work
- Need to check something on main
- Experimental code not ready to commit

### Stash Workflow

```bash
# Save current work
git stash push -m "WIP: implementing sort animations"

# Do other work...
git checkout main
# ...

# Return and restore
git checkout iteration/02-animations
git stash pop
```

### List Stashes

```bash
git stash list
# stash@{0}: WIP: implementing sort animations
# stash@{1}: WIP: debugging highlight issue
```

### Apply Specific Stash

```bash
git stash apply stash@{1}
```

---

## Phase 2: Branch Strategy

### Branch Naming

```
iteration/<number>-<brief-description>
task/<ticket-or-description>
feature/<feature-name>
bugfix/<issue-description>
```

### Examples

```bash
git checkout -b iteration/01-initial-implementation
git checkout -b iteration/02-add-animations
git checkout -b task/refactor-css-to-flat-bem
git checkout -b feature/step-by-step-controls
```

### When to Create New Branch

- Start of each iteration
- Start of significant task
- Before major refactoring
- Before experimental changes

---

## Phase 3: Commit Strategy

### Philosophy: Tell a Story

**Branch commits = detailed narrative** of what you're doing and why.
**Squash commit = executive summary** of what the iteration accomplished.

### Commit Frequency

| Action              | Commit?         |
| ------------------- | --------------- |
| File created        | Yes             |
| Component completed | Yes             |
| Bug fixed           | Yes             |
| Refactor complete   | Yes             |
| Minor tweak         | Group with next |

### Branch Commit Format (Detailed)

```
<type>: <what you did>

<why you did it>
<any context that helps understand the change>
```

### Branch Commit Examples (Tell the Story)

```bash
git commit -m "feat: add bubble sort generator function

Implemented as a generator to yield animation steps.
Each yield returns indices being compared or swapped."

git commit -m "fix: array value highlights not appearing

CSS native nesting wasn't working in Safari.
Converted to flat BEM selectors for browser compatibility."

git commit -m "refactor: split algorithms.js into separate files

Single 415-line file was becoming unwieldy.
Each algorithm now in own file with barrel export."

git commit -m "style: add directional indicators for swaps

Blue border + left arrow for elements moving left.
Pink border + right arrow for elements moving right.
Makes swap direction visually obvious during step mode."
```

### Types for Agentic Development

| Type       | When                            |
| ---------- | ------------------------------- |
| `feat`     | New functionality added         |
| `fix`      | Bug fix                         |
| `refactor` | Code restructuring              |
| `style`    | CSS/formatting changes          |
| `chore`    | Config, dependencies            |
| `docs`     | Documentation                   |
| `wip`      | Work in progress (squash later) |

---

## Phase 4: Progress Tracking

### Commit as Checkpoints

```bash
# After completing a component
git add src/js/algorithms/bubble-sort.js
git commit -m "feat: implement bubble sort algorithm"

# After completing related work
git add src/js/algorithms/
git commit -m "feat: add all sorting algorithms"

# After refactoring
git add src/css/main.css
git commit -m "refactor: flatten all CSS to BEM selectors"
```

### WIP Commits (Work in Progress)

```bash
# When pausing work or ending session
git add .
git commit -m "wip: sorting animations in progress"

# Later, squash before merge
git rebase -i HEAD~3
```

---

## Phase 5: User Review

### Before Requesting Review

```bash
# Ensure clean state
git status  # Should show clean working directory

# Push branch
git push -u origin iteration/02-add-animations
```

### Review Presentation

```markdown
## Iteration 2 Complete

**Branch:** iteration/02-add-animations

**Changes:**

- Added step-by-step animation controls
- Implemented swap direction indicators
- Refactored CSS to flat BEM

**Commits:** 8
**Files changed:** 5

**To test:** Run `npm run dev` and click Step button
```

---

## Phase 6: Squash Merge to Main

### Why Squash Merge

| Branch Commits               | Squash Commit            |
| ---------------------------- | ------------------------ |
| Detailed story of how        | Summary of what          |
| 8 commits explaining journey | 1 commit stating outcome |
| Useful during development    | Clean history on main    |

### When User Accepts

```bash
# Switch to main
git checkout main
git pull origin main

# Squash merge (combines all branch commits into one)
git merge --squash iteration/02-add-animations

# Write summary commit message
git commit -m "feat(iteration-02): add step-by-step animations

- Add Step button for manual iteration control
- Implement swap direction indicators (blue=left, pink=right)
- Refactor CSS to flat BEM for browser compatibility
- Split algorithms into modular file structure"

# Push
git push origin main

# Delete branch
git branch -d iteration/02-add-animations
git push origin --delete iteration/02-add-animations
```

### Squash Commit Message Format

```
<type>(iteration-XX): <summary of what was accomplished>

## What Changed
- Key change 1
- Key change 2
- Key change 3

## Why
Brief explanation of the goal or problem being solved.

## Files Modified
- path/to/file1.js - description
- path/to/file2.css - description

## Notes
Any gotchas, decisions made, or context for future reference.
```

### Squash Commit Example

```
feat(iteration-02): add step-by-step animations and visual feedback

## What Changed
- Added Step button for manual iteration control
- Implemented swap direction indicators (blue=left, pink=right)
- Refactored CSS from native nesting to flat BEM selectors
- Split algorithms.js into modular file structure with barrel exports
- Created separate JSON files for algorithm descriptions

## Why
User requested ability to step through sorting one operation at a time.
Native CSS nesting wasn't working in Safari, causing highlights to not appear.

## Files Modified
- src/css/main.css - converted to flat BEM (~900 lines rewritten)
- src/js/main.js - added step mode state and controls
- src/js/algorithms/ - new folder with split modules
- public/index.html - added Step button, original array display

## Notes
- Flat BEM required due to Safari nesting support issues
- JSON descriptions enable future localization
- Step mode pauses auto-run, requires manual advancement
```

### Result on Main

```
main:
├── abc1234 feat(iteration-02): add step-by-step animations
├── def5678 feat(iteration-01): initial sorting visualizer
└── ghi9012 chore: initial project scaffold
```

Each iteration = one atomic, revertable commit with clear summary.

### When User Requests Changes

```bash
# Stay on branch, make changes
git add .
git commit -m "fix: address review feedback"

# Push and notify
git push origin iteration/02-add-animations
```

---

## Phase 7: Tagging Milestones

### When to Tag

- End of major iteration
- Before deployment
- Release versions

### Tag Format

```bash
# Semantic version
git tag -a v1.0.0 -m "Release: Initial production version"

# Iteration milestone
git tag -a iteration-02 -m "Milestone: Animation system complete"

# Push tags
git push origin --tags
```

---

## Branch Protection Rules

### Main Branch

- Never commit directly
- Always merge from iteration/feature branches
- Require user approval before merge

### Iteration Branches

- Agent can commit freely
- Agent can push freely
- Merge only after user approval

---

## Recovery Patterns

### Undo Last Commit (Keep Changes)

```bash
git reset --soft HEAD~1
```

### Discard All Changes

```bash
git checkout -- .
git clean -fd
```

### Return to Known Good State

```bash
git checkout main
git branch -D iteration/broken-attempt
git checkout -b iteration/fresh-start
```

---

## Session Workflow

### Start of Session

```bash
# Check current state
git status
git branch

# If continuing work
git checkout iteration/current-work
git pull origin iteration/current-work

# If starting new iteration
git checkout main
git pull origin main
git checkout -b iteration/03-new-feature
```

### End of Session

```bash
# Commit current state
git add .
git commit -m "wip: end of session checkpoint"
git push origin <current-branch>
```

### Resume Session

```bash
git checkout iteration/current-work
git log --oneline -5  # Review recent commits
# Continue working
```

---

## Checklist for Agent

### Before First Code

- [ ] Git repo is in the project root (not in .windsurf/ or other config dirs)
- [ ] Initialize git repo
- [ ] Create .gitignore
- [ ] Initial commit with scaffold

### During Development

- [ ] Create branch for iteration/task
- [ ] Commit after each significant change
- [ ] Use conventional commit messages
- [ ] Push regularly

### Before User Review

- [ ] All changes committed
- [ ] Branch pushed to origin
- [ ] Summary of changes prepared

### After User Approval

- [ ] Merge to main
- [ ] Tag if milestone
- [ ] Delete feature branch
- [ ] Ready for next iteration
