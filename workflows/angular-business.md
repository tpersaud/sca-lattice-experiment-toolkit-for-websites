# Angular Business Workflow

Enterprise Angular application with stage gates, QA requirements, and production readiness.

---

## Applies When

- Building internal or external business applications with Angular
- Need formal stage progression
- Have QA/compliance requirements
- Production reliability matters
- Angular CLI project (v15–19+)

## Extends

This workflow extends `angular-public.md` with stage gates, QA sign-off, and compliance requirements. All rules from the internal and public workflows apply.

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
  - discipline/web-ui/angular/* # Angular discipline (full load order)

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
  - tooling/linting/eslint/angular.md # angular-eslint configuration
  - tooling/bundlers/* # Build tools

git:
  - general/git/agentic-workflow.md # Full agentic git lifecycle

scaffolds:
  - tooling/scaffolds/frontend/angular.md # Angular scaffold
  - tooling/scaffolds/backend/{detected-backend}.md # Backend scaffold
```

---

## Frontend Detection

This workflow assumes Angular. If the prompt does not indicate Angular, redirect:

| Prompt signals                                | Frontend | Redirect to           |
| --------------------------------------------- | -------- | --------------------- |
| "vanilla", "plain HTML", "no framework"       | vanilla  | `vanilla-business.md` |
| "Angular", "ng" (or Angular project detected) | angular  | **This workflow**     |
| "React", "JSX", "TSX"                         | react    | `react-business.md`   |

## Backend Detection

Same as `angular-internal.md`.

---

## Stage Progression

```
00-sandbox → 01-mvp → 02-alpha → 03-beta → 04-prod → 05-legacy
     │                                                    │
     └──────────────── 06-migration ──────────────────────┘
```

### Stage Gate Reviews

Before advancing to the next stage:

1. **Self-Assessment** — Complete the stage checklist (Angular-specific items included)
2. **Peer Review** — Another developer verifies Angular patterns and architecture
3. **Stakeholder Sign-off** — Product/business approval
4. **Documentation** — Update project status

---

## By Stage

### Sandbox (Level 0)

**Purpose:** Learning, experimentation, Angular spikes

**Process:**

- No formal process
- No reviews required
- Disposable code — prototype Angular patterns

**Exit Criteria:**

- [ ] Learned what you needed
- [ ] Key Angular decisions validated (state management, UI library, SSR)
- [ ] Ready to start proper project

---

### MVP (Level 1)

**Purpose:** Prove core value proposition with Angular

**Process:**

```
1. Define scope (1 page max)
2. Scaffold with Angular CLI (ng new --routing --style=scss --strict --defaults --skip-git)
3. Build core feature module
4. Demo to stakeholders
5. Gather feedback
```

**Angular Requirements:**

- Core feature module with basic routing
- `OnPush` change detection on leaf components
- Basic `HttpClient` service for API communication
- At minimum one lazy-loaded feature module
- Folder structure follows `core/shared/features/` pattern

**Checklist:**

- [ ] Core user flow works
- [ ] Basic security (no obvious holes)
- [ ] Can be demonstrated
- [ ] Stakeholder approval
- [ ] Angular CLI project compiles without errors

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

**Angular Requirements:**

- All feature modules lazy-loaded
- HTTP interceptors for auth tokens and error handling
- Global error handler (`ErrorHandler`) implemented
- RxJS subscriptions properly managed (no leaks)
- `SharedModule` and `CoreModule` properly separated
- Environment-specific configuration in place

**Checklist:**

- [ ] All MVP features complete
- [ ] Error handling improved (global ErrorHandler, HTTP interceptor error handling)
- [ ] Authorization working (route guards, API auth)
- [ ] Security logging enabled
- [ ] Unit test coverage ≥ 70%
- [ ] All services tested with `HttpClientTestingModule`
- [ ] No RxJS subscription leaks (verified via debugging tools)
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

**Angular Requirements:**

- NgRx (or equivalent) for shared state if complexity warrants it
- SSR configured and tested (if public-facing)
- `NgOptimizedImage` for all images
- Bundle analysis performed and optimized
- E2E tests with Cypress or Playwright (not Protractor)
- Custom preloading strategy if many lazy routes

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
- [ ] NgRx store fully tested (reducers, selectors, effects) if used
- [ ] RxJS marble tests for complex streams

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
1. Final security audit (Angular-specific + general)
2. Performance audit (playbooks/performance.md)
3. Load testing (2x expected)
4. Disaster recovery drill
5. Launch communication
6. Monitor closely post-launch
```

**Angular Requirements:**

- Full architecture audit completed (`angular/playbooks/architecture.md`)
- Full performance audit completed (`angular/playbooks/performance.md`)
- SSR response time < 200ms for cached routes
- Source maps uploaded to error tracking service (not served publicly)
- Feature flags for rollback capability

**Checklist:**

- [ ] Security audit passed (Angular-specific: `bypassSecurityTrust*` usage audited, CSP tested)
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

### Test Requirements by Stage — Angular Specific

| Stage | Unit  | Integration   | E2E           | Performance        | Security               | Angular-Specific                     |
| ----- | ----- | ------------- | ------------- | ------------------ | ---------------------- | ------------------------------------ |
| MVP   | Smoke | Critical path | —             | —                  | Basic                  | CLI compiles clean                   |
| Alpha | 70%+  | All paths     | —             | —                  | Auth/AuthZ             | Services + interceptors tested       |
| Beta  | 80%+  | All paths     | User journeys | Basic (Lighthouse) | Headers, rate limiting | NgRx tested, marble tests            |
| Prod  | 85%+  | All paths     | Full suite    | Load test          | Full audit             | Architecture + performance playbooks |

### Angular Test Tooling by Stage

| Stage | Test Runner                       | Component Tests                     | E2E                   |
| ----- | --------------------------------- | ----------------------------------- | --------------------- |
| MVP   | Jasmine + Karma (v15 default)     | Basic fixture tests                 | —                     |
| Alpha | Migrate to Jest if starting fresh | Service + component tests           | —                     |
| Beta  | Jest or Vitest                    | Full integration tests with TestBed | Cypress or Playwright |
| Prod  | Jest or Vitest                    | All components, pipes, directives   | Full Playwright suite |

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
- [ ] Angular-specific checks:
  - [ ] No console warnings in production build
  - [ ] Bundle size within budget
  - [ ] No RxJS subscription leaks
  - [ ] Lazy loading working correctly
  - [ ] SSR rendering correctly (if public)

### Known Issues

- [List any accepted issues]

### Recommendation

- [ ] Approved for [Next Stage]
- [ ] Not approved: [Reason]

**Signature:** ****\_\_\_****
```

---

## Compliance Considerations

### Data Handling

- [ ] PII identified and protected (Angular forms, API payloads)
- [ ] Data retention policy defined
- [ ] User consent mechanisms (Angular service + UI component)
- [ ] Data export capability

### Accessibility

- [ ] WCAG 2.1 AA compliance
- [ ] Keyboard navigation across all routes and modals
- [ ] Screen reader tested (with Angular's `LiveAnnouncer` for dynamic content)
- [ ] Color contrast verified
- [ ] ARIA attributes on custom components

### Regulatory (If Applicable)

- [ ] GDPR compliance (consent, data export, right to deletion)
- [ ] SOC 2 requirements
- [ ] Industry-specific regulations

---

## Deployment Pipeline

```yaml
# CI/CD stages aligned with Angular workflow
stages:
  - lint # ng lint (angular-eslint)
  - test # ng test --watch=false --code-coverage
  - build # ng build --configuration production
  - bundle-check # Verify bundle size within budget
  - security-scan # npm audit + custom checks
  - deploy-staging
  - smoke-tests # E2E against staging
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

### Angular-Specific CI Steps

```bash
# Lint
ng lint

# Test with coverage
ng test --watch=false --code-coverage --browsers=ChromeHeadless

# Build production
ng build --configuration production

# Bundle size check (source-map-explorer)
npx source-map-explorer dist/<project>/browser/*.js --json | \
  node -e "const d=JSON.parse(require('fs').readFileSync('/dev/stdin','utf8')); \
  const total=d.results[0].totalBytes; \
  if(total > 500000) { console.error('Bundle too large:', total); process.exit(1); }"

# E2E (Playwright example)
npx playwright test
```

---

## Documentation Requirements

| Stage | Required Docs                                                        |
| ----- | -------------------------------------------------------------------- |
| MVP   | 1-page scope, Angular version + key dependencies                     |
| Alpha | Technical overview, folder structure, API contracts                  |
| Beta  | User guide, API docs, state management diagram                       |
| Prod  | Full docs, runbooks, architecture decision records, deployment guide |

---

## Difference from Other Tiers

| Aspect                | Angular Internal | Angular Public     | Angular Business           |
| --------------------- | ---------------- | ------------------ | -------------------------- |
| **Stage gates**       | No               | No                 | Yes (formal progression)   |
| **QA sign-off**       | Self-review      | Peer review        | Formal QA sign-off         |
| **Test coverage**     | Best effort      | 70%+               | 85%+ at prod               |
| **E2E tests**         | Optional         | Recommended        | Required (full suite)      |
| **Security**          | Standard         | Stricter           | Full audit + pen test      |
| **Monitoring**        | Basic            | Full observability | Full + alerting + runbooks |
| **Documentation**     | Minimal          | Standard           | Full (ADRs, runbooks)      |
| **Compliance**        | —                | —                  | Required                   |
| **Bundle regression** | —                | —                  | CI-enforced                |

---

## Quick Reference

| Task                  | Rule File                                             |
| --------------------- | ----------------------------------------------------- |
| Stage gate details    | `general/stage/`                                      |
| Architecture audit    | `discipline/web-ui/angular/playbooks/architecture.md` |
| Performance audit     | `discipline/web-ui/angular/playbooks/performance.md`  |
| Security deep dive    | `discipline/web-ui/angular/security.md`               |
| Testing patterns      | `discipline/web-ui/angular/testing.md`                |
| Linting configuration | `tooling/linting/eslint/angular.md`                   |
| NgRx state management | `discipline/web-ui/angular/ngrx.md`                   |
| Bundle analysis       | `discipline/web-ui/angular/performance.md`            |
| Error model           | `core/03-error-model.md`                              |
| Observability         | `core/05-observability-baseline.md`                   |

---

## See Also

- `angular-internal.md` — Base Angular workflow
- `angular-public.md` — Public Angular workflow (this extends it)
- `vanilla-business.md` — Vanilla equivalent with same stage gates
- `../rules/discipline/web-ui/angular/README.md` — Angular discipline overview
- `../rules/discipline/web-ui/angular/playbooks/` — Architecture and performance playbooks
- `../general/stage/` — Stage gate details
- `../README.md` — Workflow router
