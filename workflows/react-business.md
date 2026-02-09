# React Business Workflow

Enterprise React application with stage gates, QA requirements, and production readiness.

---

## Applies When

- Building internal or external business applications with React
- Need formal stage progression
- Have QA/compliance requirements
- Production reliability matters
- Vite + React or Next.js project

## Extends

This workflow extends `react-public.md` with stage gates, QA sign-off, and compliance requirements. All rules from the internal and public workflows apply.

---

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
  - discipline/web-ui/react/* # React discipline (full load order)

stage-specific:
  - general/stage/{detected-stage}/* # Requirements for detected stage

cs-theory:
  - cs/reactive/* # Reactive programming
  - cs/architecture/* # Architecture patterns
  - cs/functional/* # Functional programming
  - cs/paradigms/* # Programming paradigms

testing:
  - general/testing/README.md # Testing strategy
  - general/testing/unit.md # Unit test patterns (AAA)
  - general/testing/organization.md # File structure, naming, coverage

tooling:
  - tooling/linting/eslint/react.md # React ESLint configuration
  - tooling/bundlers/* # Build tools

git:
  - general/git/agentic-workflow.md # Full agentic git lifecycle

scaffolds:
  - tooling/scaffolds/frontend/react.md # React scaffold
  - tooling/scaffolds/backend/{detected-backend}.md # Backend scaffold
```

---

## Frontend Detection

This workflow assumes React. If the prompt does not indicate React, redirect:

| Prompt signals                                    | Frontend | Redirect to             |
| ------------------------------------------------- | -------- | ----------------------- |
| "vanilla", "plain HTML", "no framework"           | vanilla  | `vanilla-business.md`   |
| "Angular", "ng" (or Angular project detected)     | angular  | `angular-business.md`   |
| "React", "JSX", "TSX" (or React project detected) | react    | **This workflow**       |

## Backend Detection

Same as `react-internal.md`.

---

## Stage Progression

```
00-sandbox → 01-mvp → 02-alpha → 03-beta → 04-prod → 05-legacy
     │                                                    │
     └──────────────── 06-migration ──────────────────────┘
```

### Stage Gate Reviews

Before advancing to the next stage:

1. **Self-Assessment** — Complete the stage checklist (React-specific items included)
2. **Peer Review** — Another developer verifies React patterns and architecture
3. **Stakeholder Sign-off** — Product/business approval
4. **Documentation** — Update project status

---

## By Stage

### Sandbox (Level 0)

**Purpose:** Learning, experimentation, React spikes

**Process:**

- No formal process
- No reviews required
- Disposable code — prototype React patterns, evaluate libraries

**Exit Criteria:**

- [ ] Learned what you needed
- [ ] Key React decisions validated (state management, styling, SSR vs SPA, UI library)
- [ ] Ready to start proper project

---

### MVP (Level 1)

**Purpose:** Prove core value proposition with React

**Process:**

```
1. Define scope (1 page max)
2. Scaffold with Vite (npm create vite@latest -- --template react-ts)
3. Clean up default scaffold
4. Build core feature
5. Demo to stakeholders
6. Gather feedback
```

**React Requirements:**

- Core feature with basic routing (React Router)
- At least one lazy-loaded route (`React.lazy`)
- TanStack Query for any API calls (not manual `useEffect` + `fetch`)
- Folder structure follows `app/features/shared/services` pattern
- TypeScript strict mode enabled

**Checklist:**

- [ ] Core user flow works
- [ ] Basic security (no obvious holes)
- [ ] Can be demonstrated
- [ ] Stakeholder approval
- [ ] `npm run build` succeeds without errors

**Exit Criteria:**

- [ ] Value proposition validated
- [ ] Green light to continue

---

### Alpha (Level 2)

**Purpose:** Internal testing, stabilization

**Process:**

```
1. Team uses product daily (dogfooding)
2. Bug tracking active
3. Weekly bug triage
4. Iterate based on feedback
```

**React Requirements:**

- All routes lazy-loaded
- Error boundaries at route and section level
- Auth context/provider implemented (if auth required)
- `useEffect` cleanup verified (no leaks — timers, subscriptions, AbortController)
- API client layer abstracted (not fetch calls in components)
- Environment configuration in place (`.env` files)
- Path aliases configured (`@/`, `@features/`, `@shared/`)

**Checklist:**

- [ ] All MVP features complete
- [ ] Error handling improved (error boundaries, API error handling)
- [ ] Authorization working (auth context, protected routes)
- [ ] Security logging enabled
- [ ] Unit test coverage ≥ 70%
- [ ] Custom hooks tested with `renderHook`
- [ ] No `useEffect` leaks (verified via React StrictMode double-mount)
- [ ] Lazy loading verified (check network tab for chunked loading)

**Exit Criteria:**

- [ ] No critical bugs for 1 week
- [ ] Team confident in stability

---

### Beta (Level 3)

**Purpose:** External validation, polish

**Process:**

```
1. Recruit beta users
2. Collect feedback weekly
3. Track NPS and satisfaction
4. Fix issues rapidly
```

**React Requirements:**

- State management solution finalized (Context/Zustand/Redux — not mixed approaches)
- Bundle analysis performed and optimized (`vite-bundle-visualizer`)
- E2E tests with Playwright
- Performance profiled with React DevTools Profiler
- No unnecessary re-renders in critical paths (verified with Profiler)
- Custom hooks composition patterns established
- SSR configured and tested (if public-facing, per `react-public.md`)

**Checklist:**

- [ ] Feature complete
- [ ] E2E tests for critical user journeys
- [ ] Cross-browser tested (Chrome, Safari, Firefox, Edge)
- [ ] Performance acceptable (Lighthouse > 80 all categories)
- [ ] Bundle size within budget
- [ ] Rate limiting enabled on API
- [ ] Security headers configured
- [ ] Monitoring in place (error tracking, performance metrics)
- [ ] Basic alerting configured
- [ ] State management tested (store/context/hook tests)
- [ ] No stale closures or dependency array issues

**Exit Criteria:**

- [ ] No critical bugs for 2 weeks
- [ ] User satisfaction meets threshold
- [ ] Performance targets met
- [ ] Bundle size stable (no regressions)

---

### Production (Level 4)

**Purpose:** Serve all users reliably

**Process:**

```
1. Final security audit (React-specific + general)
2. Performance audit (react/playbooks/performance.md)
3. Load testing (2x expected)
4. Disaster recovery drill
5. Launch communication
6. Monitor closely post-launch
```

**React Requirements:**

- Full architecture audit completed (`react/playbooks/architecture.md`)
- Full performance audit completed (`react/playbooks/performance.md`)
- SSR response time < 200ms for cached routes (if SSR)
- Source maps uploaded to error tracking service (not served publicly)
- Feature flags for rollback capability

**Checklist:**

- [ ] Security audit passed (`dangerouslySetInnerHTML` usage audited, CSP tested)
- [ ] Penetration test passed (if required)
- [ ] Load tested at 2x expected capacity
- [ ] Disaster recovery tested
- [ ] Full observability (logs, metrics, traces)
- [ ] Alerting with runbooks
- [ ] On-call rotation established
- [ ] Documentation complete
- [ ] Unit test coverage ≥ 85%
- [ ] E2E test coverage for all user journeys
- [ ] Bundle size regression check in CI
- [ ] Lighthouse score > 90 all categories
- [ ] Accessibility audit passed (WCAG 2.1 AA)

**Exit Criteria:**

- [ ] SLOs being met
- [ ] Operations stable
- [ ] Team confident

---

## QA Integration

### Test Requirements by Stage — React Specific

| Stage | Unit  | Integration   | E2E           | Performance        | Security               | React-Specific                           |
| ----- | ----- | ------------- | ------------- | ------------------ | ---------------------- | ---------------------------------------- |
| MVP   | Smoke | Critical path | —             | —                  | Basic                  | Build succeeds, no TS errors             |
| Alpha | 70%+  | All paths     | —             | —                  | Auth/AuthZ             | Hooks + components tested                |
| Beta  | 80%+  | All paths     | User journeys | Basic (Lighthouse) | Headers, rate limiting | State management tested, no re-renders   |
| Prod  | 85%+  | All paths     | Full suite    | Load test          | Full audit             | Architecture + performance playbooks run |

### React Test Tooling by Stage

| Stage | Test Runner | Component Tests                   | E2E       |
| ----- | ----------- | --------------------------------- | --------- |
| MVP   | Vitest      | Basic RTL render tests            | —         |
| Alpha | Vitest      | Component + hook tests            | —         |
| Beta  | Vitest      | Full integration tests with MSW   | Playwright |
| Prod  | Vitest      | All components, hooks, utilities  | Full Playwright suite |

### QA Sign-off

Each stage advancement requires QA verification:

```markdown
## QA Sign-off: [Project] → [Next Stage]

**Date:** [Date]
**QA Lead:** [Name]

### Verification

- [ ] All tests passing (unit + integration + E2E)
- [ ] Coverage targets met
- [ ] Manual testing complete
- [ ] No blocking issues
- [ ] React-specific checks:
  - [ ] No console warnings in production build
  - [ ] Bundle size within budget
  - [ ] No stale closures or missing dependencies
  - [ ] Lazy loading working correctly
  - [ ] No unnecessary re-renders in critical paths
  - [ ] SSR rendering correctly (if public)
  - [ ] Error boundaries catching errors gracefully

### Known Issues

- [List any accepted issues]

### Recommendation

- [ ] Approved for [Next Stage]
- [ ] Not approved: [Reason]

**Signature:** ___________
```

---

## Compliance Considerations

### Data Handling

- [ ] PII identified and protected (React forms, API payloads)
- [ ] Data retention policy defined
- [ ] User consent mechanisms (React component + hook)
- [ ] Data export capability

### Accessibility

- [ ] WCAG 2.1 AA compliance
- [ ] Keyboard navigation across all routes and modals
- [ ] Screen reader tested (with `aria-live` regions for dynamic content)
- [ ] Color contrast verified
- [ ] ARIA attributes on custom components
- [ ] Focus management on route changes

### Regulatory (If Applicable)

- [ ] GDPR compliance (consent, data export, right to deletion)
- [ ] SOC 2 requirements
- [ ] Industry-specific regulations

---

## Deployment Pipeline

```yaml
# CI/CD stages aligned with React workflow
stages:
  - lint        # npx eslint .
  - typecheck   # npx tsc --noEmit
  - test        # npx vitest run --coverage
  - build       # npm run build (Vite or Next.js)
  - bundle-check # Verify bundle size within budget
  - security-scan # npm audit + custom checks
  - deploy-staging
  - smoke-tests  # E2E against staging
  - manual-qa    # Gate for beta/prod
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

### React-Specific CI Steps

```bash
# Lint
npx eslint .

# Type check
npx tsc --noEmit

# Test with coverage
npx vitest run --coverage

# Build production (Vite)
npm run build

# Build production (Next.js)
npm run build

# Bundle size check
BUNDLE_SIZE=$(du -sk dist/assets/*.js 2>/dev/null | awk '{sum += $1} END {print sum}')
if [ "$BUNDLE_SIZE" -gt 250 ]; then
  echo "Bundle size exceeded: ${BUNDLE_SIZE}kb"
  exit 1
fi

# E2E (Playwright)
npx playwright test
```

---

## Documentation Requirements

| Stage | Required Docs                                                        |
| ----- | -------------------------------------------------------------------- |
| MVP   | 1-page scope, React version + key dependencies                       |
| Alpha | Technical overview, folder structure, API contracts                   |
| Beta  | User guide, API docs, state management diagram                       |
| Prod  | Full docs, runbooks, architecture decision records, deployment guide |

---

## Difference from Other Tiers

| Aspect                | React Internal          | React Public           | React Business             |
| --------------------- | ----------------------- | ---------------------- | -------------------------- |
| **Stage gates**       | No                      | No                     | Yes (formal progression)   |
| **QA sign-off**       | Self-review             | Peer review            | Formal QA sign-off         |
| **Test coverage**     | Best effort             | 70%+                   | 85%+ at prod               |
| **E2E tests**         | Optional                | Recommended            | Required (full suite)      |
| **Security**          | Standard                | Stricter               | Full audit + pen test      |
| **Monitoring**        | Basic                   | Full observability     | Full + alerting + runbooks |
| **Documentation**     | Minimal                 | Standard               | Full (ADRs, runbooks)      |
| **Compliance**        | —                       | —                      | Required                   |
| **Bundle regression** | —                       | —                      | CI-enforced                |

---

## Quick Reference

| Task                   | Rule File                                           |
| ---------------------- | --------------------------------------------------- |
| Stage gate details     | `general/stage/`                                    |
| Architecture audit     | `discipline/web-ui/react/playbooks/architecture.md` |
| Performance audit      | `discipline/web-ui/react/playbooks/performance.md`  |
| Security deep dive     | `discipline/web-ui/react/security.md`               |
| Testing patterns       | `discipline/web-ui/react/testing.md`                |
| Linting configuration  | `tooling/linting/eslint/react.md`                   |
| State management       | `discipline/web-ui/react/state-management.md`       |
| Redux Toolkit          | `discipline/web-ui/react/redux.md`                  |
| Bundle analysis        | `discipline/web-ui/react/performance.md`            |
| Error model            | `core/03-error-model.md`                            |
| Observability          | `core/05-observability-baseline.md`                 |

---

## See Also

- `react-internal.md` — Base React workflow
- `react-public.md` — Public React workflow (this extends it)
- `vanilla-business.md` — Vanilla equivalent with same stage gates
- `angular-business.md` — Angular equivalent
- `../rules/discipline/web-ui/react/README.md` — React discipline overview
- `../rules/discipline/web-ui/react/playbooks/` — Architecture and performance playbooks
- `../general/stage/` — Stage gate details
- `../README.md` — Workflow router
