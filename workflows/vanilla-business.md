# Vanilla Business Workflow

Web application with stage gates, QA requirements, and production readiness.

---

## Applies When

- Building internal or external business applications
- Need formal stage progression
- Have QA/compliance requirements
- Production reliability matters

## Stage Detection

Identify the target stage from the prompt. If not stated, default to **MVP (01)**.

| Prompt signals                                      | Stage      | Load                       |
| --------------------------------------------------- | ---------- | -------------------------- |
| "prototype", "experiment", "spike"                  | 00-sandbox | No stage rules             |
| "MVP", "prove concept", "demo" (or no signal)       | 01-mvp     | `general/stage/01-mvp/*`   |
| "internal testing", "dogfood", "alpha"              | 02-alpha   | `general/stage/02-alpha/*` |
| "beta", "limited users", "release candidate"        | 03-beta    | `general/stage/03-beta/*`  |
| "production", "production-ready", "GA", "all users" | 04-prod    | `general/stage/04-prod/*`  |

The detected stage determines which `general/stage/{stage}/*` rules to load. Use this table to resolve `{current}` in the Loads section below.

---

## Loads

```yaml
base:
  - core/* # Universal invariants
  - discipline/web-ui/* # Web fundamentals

stage-specific:
  - general/stage/{detected-stage}/* # Requirements for detected stage

testing:
  - general/testing/README.md # Testing strategy, Vitest quick-start
  - general/testing/unit.md # Unit test patterns (AAA)
  - general/testing/organization.md # File structure, naming, coverage

tooling:
  - tooling/linting/* # Code quality
  - tooling/bundlers/* # Build tools

git:
  - general/git/agentic-workflow.md # Full agentic git lifecycle

scaffolds:
  - tooling/scaffolds/frontend/{detected-frontend}.md # Frontend scaffold
  - tooling/scaffolds/backend/{detected-backend}.md # Backend scaffold
```

---

## Frontend Detection

Identify the frontend approach from the prompt. If not stated, default to **vanilla**.

| Prompt signals                                    | Frontend | Load                                    |
| ------------------------------------------------- | -------- | --------------------------------------- |
| "vanilla", "plain HTML", "no framework" (or none) | vanilla  | `tooling/scaffolds/frontend/vanilla.md` |
| "Angular", "ng"                                   | angular  | `tooling/scaffolds/frontend/angular.md` |
| "React", "JSX", "TSX"                             | react    | `tooling/scaffolds/frontend/react.md`   |

> **Framework redirect:** If the project uses Angular, switch to `angular-business.md`. If it uses React, switch to `react-business.md`. Those workflows load framework-specific discipline rules, stage gates, and QA checklists.

## Backend Detection

Identify the backend from the prompt. If not stated, default to **static** (no backend).

| Prompt signals                                           | Backend | Load                                  |
| -------------------------------------------------------- | ------- | ------------------------------------- |
| "frontend only", "static site", "GitHub Pages" (or none) | static  | `tooling/scaffolds/backend/static.md` |
| "Express", "Node", "Fastify", "server-side JS"           | node    | `tooling/scaffolds/backend/node.md`   |
| "Flask", "Django", "FastAPI", "Python backend"           | python  | `tooling/scaffolds/backend/python.md` |
| "Actix", "Axum", "Rust backend"                          | rust    | `tooling/scaffolds/backend/rust.md`   |
| "ASP.NET", ".NET", "C# backend"                          | dotnet  | `tooling/scaffolds/backend/dotnet.md` |

---

## Project Setup

Follow the detected **frontend scaffold** (`tooling/scaffolds/frontend/{detected}.md`) for:

- Creating `package.json` (or using the official CLI)
- Stage-aware dependency additions
- Running `npm install`

Then follow the detected **backend scaffold** (`tooling/scaffolds/backend/{detected}.md`) for any additional server-side setup.

---

## Git Lifecycle (Required)

Follow `general/git/agentic-workflow.md` throughout the project:

### 1. Init (before any code)

`git init` → `.gitignore` → `git commit -m "chore: initial project scaffold"`

### 2. Branch per iteration

`git checkout -b iteration/01-<description>`

- One branch per iteration or significant task
- Agent commits freely on iteration branches
- Never commit directly to main

### 3. Commit frequently

- Commit after each component, fix, or refactor
- Use conventional commit messages (feat, fix, refactor, style, chore, docs)
- Detailed messages on branches — they tell the story

### 4. Squash merge to main

- After user review/approval only
- `git merge --squash iteration/XX-...` → single summary commit on main
- Delete the iteration branch after merge

### 5. Tag milestones

- Tag on main after significant iterations: `git tag -a v0.1.0 -m "Milestone: ..."`
- Tag before deployments
- Push tags: `git push origin --tags`

---

## Build Order (Vanilla Projects Only)

When building a **vanilla** (no-framework) website, build in this sequence — do NOT skip ahead:

1. **HTML first** — Semantic document structure, all content in markup
2. **CSS second** — Layout, typography, responsive design via classes
3. **JavaScript last** — Progressive enhancement for interactivity only

### Vanilla anti-patterns

- ❌ Generating all page content via `document.createElement` chains
- ❌ Empty `<body>` with a single `<div id="app">` and JS rendering the whole page
- ❌ Using JS for layout or styling that CSS can handle

### Vanilla correct pattern

- ✅ Full page readable with JS disabled (content lives in HTML)
- ✅ CSS handles all visual presentation via class toggling
- ✅ JS enhances — sort, filter, animate — but doesn't create the document structure

> **Scope note:** These rules apply to vanilla HTML/CSS/JS projects only.
> Framework-based projects (React, Vue, Svelte, etc.) use JS/TS-driven
> rendering by design — that is correct for those workflows. See
> `react-business.md` and `angular-business.md` for framework-specific build-order rules.

---

## Stage Progression

```
00-sandbox → 01-mvp → 02-alpha → 03-beta → 04-prod → 05-legacy
     │                                                    │
     └──────────────── 06-migration ──────────────────────┘
```

### Stage Gate Reviews

Before advancing to next stage:

1. **Self-Assessment** — Complete stage checklist
2. **Peer Review** — Another developer verifies
3. **Stakeholder Sign-off** — Product/business approval
4. **Documentation** — Update project status

---

## By Stage

### Sandbox (Level 0)

**Purpose:** Learning, experimentation

**Process:**

- No formal process
- No reviews required
- Disposable code

**Exit Criteria:**

- [ ] Learned what you needed
- [ ] Ready to start proper project

---

### MVP (Level 1)

**Purpose:** Prove core value proposition

**Process:**

```markdown
1. Define scope (1 page max)
2. Build core feature
3. Demo to stakeholders
4. Gather feedback
```

**Checklist:**

- [ ] Core user flow works
- [ ] Basic security (no obvious holes)
- [ ] Can be demonstrated
- [ ] Stakeholder approval

**Exit Criteria:**

- [ ] Value proposition validated
- [ ] Green light to continue

---

### Alpha (Level 2)

**Purpose:** Internal testing, stabilization

**Process:**

```markdown
1. Team uses product daily (dogfooding)
2. Bug tracking active
3. Weekly bug triage
4. Iterate based on feedback
```

**Checklist:**

- [ ] All MVP features complete
- [ ] Error handling improved
- [ ] Authorization working
- [ ] Security logging enabled
- [ ] Unit test coverage 70%+

**Exit Criteria:**

- [ ] No critical bugs for 1 week
- [ ] Team confident in stability

---

### Beta (Level 3)

**Purpose:** External validation, polish

**Process:**

```markdown
1. Recruit beta users
2. Collect feedback weekly
3. Track NPS and satisfaction
4. Fix issues rapidly
```

**Checklist:**

- [ ] Feature complete
- [ ] E2E tests for user journeys
- [ ] Cross-browser tested
- [ ] Performance acceptable
- [ ] Rate limiting enabled
- [ ] Security headers configured
- [ ] Monitoring in place
- [ ] Basic alerting configured

**Exit Criteria:**

- [ ] No critical bugs for 2 weeks
- [ ] User satisfaction meets threshold
- [ ] Performance targets met

---

### Production (Level 4)

**Purpose:** Serve all users reliably

**Process:**

```markdown
1. Final security audit
2. Load testing (2x expected)
3. Disaster recovery drill
4. Launch communication
5. Monitor closely post-launch
```

**Checklist:**

- [ ] Security audit passed
- [ ] Penetration test passed (if required)
- [ ] Load tested at 2x capacity
- [ ] Disaster recovery tested
- [ ] Full observability (logs, metrics, traces)
- [ ] Alerting with runbooks
- [ ] On-call rotation established
- [ ] Documentation complete

**Exit Criteria:**

- [ ] SLOs being met
- [ ] Operations stable
- [ ] Team confident

---

## QA Integration

### Test Requirements by Stage

| Stage | Unit  | Integration   | E2E           | Performance | Security               |
| ----- | ----- | ------------- | ------------- | ----------- | ---------------------- |
| MVP   | Smoke | Critical path | -             | -           | Basic                  |
| Alpha | 70%+  | All paths     | -             | -           | Auth/AuthZ             |
| Beta  | 80%+  | All paths     | User journeys | Basic       | Headers, rate limiting |
| Prod  | 85%+  | All paths     | Full suite    | Load test   | Full audit             |

### QA Sign-off

Each stage advancement requires QA verification:

```markdown
## QA Sign-off: [Project] → [Next Stage]

**Date:** [Date]
**QA Lead:** [Name]

### Verification

- [ ] All tests passing
- [ ] Coverage targets met
- [ ] Manual testing complete
- [ ] No blocking issues

### Known Issues

- [List any accepted issues]

### Recommendation

- [ ] Approved for [Next Stage]
- [ ] Not approved: [Reason]

**Signature:** **\*\***\_\_\_**\*\***
```

---

## Compliance Considerations

### Data Handling

- [ ] PII identified and protected
- [ ] Data retention policy defined
- [ ] User consent mechanisms
- [ ] Data export capability

### Accessibility

- [ ] WCAG 2.1 AA compliance
- [ ] Keyboard navigation
- [ ] Screen reader tested
- [ ] Color contrast verified

### Regulatory (If Applicable)

- [ ] GDPR compliance
- [ ] SOC 2 requirements
- [ ] Industry-specific regulations

---

## Deployment Pipeline

```yaml
# CI/CD stages aligned with workflow
stages:
  - lint
  - test
  - build
  - security-scan
  - deploy-staging
  - smoke-tests
  - manual-qa # Gate for beta/prod
  - deploy-production
  - post-deploy-verify
```

### Environment Mapping

| Stage | Environment | Deploy Method   |
| ----- | ----------- | --------------- |
| MVP   | Dev/Staging | Auto            |
| Alpha | Staging     | Auto            |
| Beta  | Staging     | Auto            |
| Prod  | Production  | Manual approval |

---

## Documentation Requirements

| Stage | Required Docs                     |
| ----- | --------------------------------- |
| MVP   | 1-page scope                      |
| Alpha | Technical overview                |
| Beta  | User guide, API docs              |
| Prod  | Full docs, runbooks, architecture |

---

## See Also

- `vanilla-internal.md` — Simpler workflow without stage gates
- `vanilla-public.md` — Public-facing without full business process
- `../general/stage/` — Stage gate details
