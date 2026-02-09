# Migration Risk Assessment

Cost/benefit analysis, team readiness audit, timeline estimation, go/no-go decision framework, and rollback planning.

---

## Should We Migrate?

Migration is not always the right answer. Before committing, answer these questions honestly.

### Go/No-Go Decision Framework

```
Is the current framework actively maintained?
│
├── No (EOL, security risks) → Strong case for migration
│
└── Yes
    │
    ├── Are we blocked from hiring/retaining talent?
    │   ├── Yes → Moderate case for migration
    │   └── No
    │       │
    │       ├── Are we blocked from adopting needed features?
    │       │   ├── Yes → Evaluate migration vs workaround
    │       │   └── No → Migration is likely premature
    │       │
    │       └── Is there a business mandate (acquisition, consolidation)?
    │           ├── Yes → Migration required regardless
    │           └── No → Do NOT migrate
```

### Red Flags (Don't Migrate)

| Signal                                   | Why Not                                                |
| ---------------------------------------- | ------------------------------------------------------ |
| "Everyone is using React now"            | Trend is not a business case                           |
| "Angular is old"                         | Angular 19 is actively maintained with modern features |
| "Our developers want to learn React"     | Training is cheaper than migration                     |
| "The new CTO prefers React"              | Personal preference is not a business case             |
| "We'll improve performance by migrating" | Optimize first — framework is rarely the bottleneck    |
| Current system works and is maintainable | If it's not broken, don't rewrite it                   |

### Green Flags (Consider Migration)

| Signal                                           | Why                                          |
| ------------------------------------------------ | -------------------------------------------- |
| Framework is EOL or approaching EOL              | Security and compatibility risks             |
| Can't hire developers for current framework      | Talent pool is a real constraint             |
| Need features only available in target framework | e.g., React Server Components for SEO        |
| Organizational consolidation (M&A)               | Multiple teams on different frameworks       |
| Current codebase is unmaintainable               | But verify: is it the framework or the code? |
| Strategic platform shift                         | e.g., moving to Next.js for full-stack React |

---

## Cost Analysis

### Direct Costs

| Cost Category          | Estimation Method                                                        |
| ---------------------- | ------------------------------------------------------------------------ |
| **Developer time**     | (# of components + services + tests) × avg hours per item × hourly rate  |
| **QA time**            | 30-50% of dev time (higher for pixel-perfect fidelity)                   |
| **Architecture/setup** | 2-4 weeks for monorepo, CI/CD, shared libraries                          |
| **Training**           | 1-2 weeks per developer for framework basics, 1-2 months for proficiency |
| **Lost velocity**      | Feature development slows 20-40% during migration                        |
| **Infrastructure**     | Dual hosting during coexistence (if applicable)                          |

### Hidden Costs

| Cost                                | Often Missed Because                             |
| ----------------------------------- | ------------------------------------------------ |
| **Third-party library replacement** | Each Angular library needs a React equivalent    |
| **Theme/UI kit migration**          | Vendor themes (ThemeForest, etc.) don't transfer |
| **E2E test rewrite**                | Selectors change, test infrastructure changes    |
| **Documentation rewrite**           | Internal docs, onboarding guides, ADRs           |
| **Monitoring reconfiguration**      | Error tracking, performance monitoring, alerts   |
| **Team context switching**          | Developers lose focus maintaining two systems    |
| **User retraining**                 | If UI changes significantly (Level 3-4 fidelity) |
| **Rollback infrastructure**         | Feature flags, dual routing, monitoring for both |

### Estimation Formula

```
Rough migration effort =
  (Component count × 2-4 hours) +
  (Service count × 4-8 hours) +
  (Test count × 1-2 hours to port) +
  (Setup: 80-160 hours) +
  (QA: 30-50% of above) +
  (Buffer: 50-100% of above)

Total × (1.5 if team is new to target framework)
Total × (1.3 if pixel-perfect fidelity)
```

> **Reality check:** If the estimate exceeds 6 months, consider strangler fig over big bang.

---

## Benefit Analysis

| Benefit                    | Measurable? | How to Measure                                           |
| -------------------------- | ----------- | -------------------------------------------------------- |
| Faster feature development | Yes         | Velocity before vs after (wait 3+ months post-migration) |
| Easier hiring              | Yes         | Time to fill positions, candidate pipeline size          |
| Better performance         | Maybe       | Core Web Vitals before vs after                          |
| Smaller bundle             | Yes         | Bundle size comparison                                   |
| Better DX                  | Subjective  | Developer survey                                         |
| Modern tooling             | Yes         | Build times, HMR speed                                   |
| Unified platform           | Yes         | Number of frameworks in org                              |
| Reduced maintenance        | Yes         | Bug count, time spent on framework issues                |

### Benefit Timeline

```
Month 0-3:  Net negative (setup, learning, dual maintenance)
Month 3-6:  Break-even (some features migrated, team gaining speed)
Month 6-12: Net positive (migration momentum, team proficient)
Month 12+:  Full benefit (migration complete, single framework)
```

---

## Team Readiness Audit

### Skills Assessment

| Skill                     | Required Level  | Assessment Method                          |
| ------------------------- | --------------- | ------------------------------------------ |
| Target framework basics   | All developers  | Quiz or pair programming exercise          |
| Target framework patterns | Lead developers | Architecture review exercise               |
| TypeScript                | All developers  | Should already have this (Angular devs do) |
| Testing in target         | All developers  | Write a test for sample component          |
| Build tooling             | 1-2 developers  | Configure Vite/Next.js from scratch        |
| CI/CD                     | 1-2 developers  | Set up pipeline for target framework       |

### Readiness Levels

| Level         | Description                                      | Action                                         |
| ------------- | ------------------------------------------------ | ---------------------------------------------- |
| **Ready**     | 2+ developers proficient in target framework     | Proceed with migration                         |
| **Almost**    | Developers have basics, no production experience | Run a pilot project first                      |
| **Not ready** | No experience with target framework              | Training program (4-8 weeks) before migration  |
| **Resistant** | Team opposes migration                           | Address concerns, ensure buy-in, or reconsider |

### Pilot Project

Before committing to full migration, build a non-critical feature in the target framework:

1. **Scope:** 1-2 week project (internal tool, admin page, dashboard widget)
2. **Team:** 2-3 developers who will lead the migration
3. **Goal:** Validate architecture decisions, identify unknowns, build confidence
4. **Output:** Working feature + lessons learned document + revised estimates

---

## Coupling Depth Audit

Before estimating effort, categorize every dependency by how tightly it couples the old codebase to its framework. This determines what can be reused, what needs a target-framework equivalent, and what must be hand-built from scratch.

### Severity Classification

| Severity        | Definition                                                               | Impact on Migration                                               |
| --------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| 🔴 **Critical** | No equivalent exists in target framework; must be hand-built or replaced | Blocks migration until resolved; high effort, high risk           |
| 🟠 **Major**    | Equivalent exists but requires significant rewrite across many files     | Highest volume of work; schedule as bulk of migration timeline    |
| 🟡 **Moderate** | Paradigm shift required but patterns are well-documented                 | Manageable with training; map patterns using `concept-mapping.md` |
| 🟢 **Low**      | Portable with minimal changes — pure TypeScript, framework-agnostic      | Extract to shared packages; reuse directly                        |

### Audit Template

For every significant dependency in the old codebase, fill in this row:

| Dependency                  | Coupling Type      | File Count  | Target Equivalent                | Effort       | Severity    |
| --------------------------- | ------------------ | ----------- | -------------------------------- | ------------ | ----------- |
| _e.g., PrimeNG p-table_     | _UI component_     | _307 files_ | _TanStack Table / AG Grid_       | _6-10 weeks_ | 🟠 Major    |
| _e.g., vendor auth package_ | _Framework-locked_ | _12 files_  | _Hand-build packages/auth/_      | _2-3 weeks_  | 🔴 Critical |
| _e.g., ngx-editor_          | _Rich text editor_ | _21 files_  | _TipTap (same ProseMirror core)_ | _2-3 weeks_  | 🟠 Major    |

### Common Coupling Patterns

#### 🔴 Global Runtime Bootstrap

The vendor loads session, auth, config, localization, and permissions into a global JavaScript namespace at startup. The entire app references this global (e.g., `abp.*`, `window.__CONFIG__`, `Liferay.ThemeDisplay`).

**Migration impact:** The target framework has no equivalent global. You must replicate the bootstrap via API calls and store the result in a framework-appropriate mechanism (React Context, Angular service, Zustand store).

**Effort:** 1-3 weeks depending on how many global properties are referenced.

#### 🔴 Framework-Locked Vendor Packages

The vendor provides an Angular-specific or React-specific integration package (HTTP interceptor, token service, session service, permission checker, localization pipe/hook). There is **no official port** for the target framework.

**Migration impact:** Hand-build the equivalent functionality in `packages/auth/` as framework-agnostic TypeScript. Each framework wraps the shared logic in its own thin adapter (Angular interceptor, React Axios interceptor).

**Effort:** 200-800 lines of integration code depending on vendor complexity.

#### 🔴 Auto-Generated API Clients

A codegen tool (NSwag, OpenAPI Generator, GraphQL Codegen) outputs API client code tied to a specific HTTP client (Angular `HttpClient` + `Observable` vs Axios + `Promise`).

**Migration impact:** Re-run the same codegen tool targeting the new framework's HTTP library. This is a one-time automated effort, but every consumer file must update from the old return type pattern (e.g., `Observable` → `Promise` or TanStack Query).

**Effort:** ~1 week (codegen is automated; updating consumers is the work).

#### 🟠 UI Component Monoculture

A single component library (data table, form controls, modals, date pickers) is used across the majority of views. Every CRUD screen, every list page, every form uses it.

**Migration impact:** This is typically the **highest-volume work** — not the hardest, but the most repetitive. Each screen must be rebuilt with the target framework's equivalent library.

**Effort:** Proportional to file count. Estimate 2-4 hours per screen for simple CRUD, more for complex views.

#### 🟡 Commercial Theme System

The app uses a vendor theme (Metronic, CoreUI, AdminLTE) that is sold per-framework. The Angular version ≠ the React version.

**Migration options:**

| Option                                          | Effort      | Quality                             |
| ----------------------------------------------- | ----------- | ----------------------------------- |
| Buy the target framework's version of the theme | Low         | Good — but may differ in details    |
| Replace with utility CSS (Tailwind, etc.)       | Medium-High | Modern — but requires redesign      |
| Keep existing CSS, build framework wrappers     | Low-Medium  | Fragile — breaks when theme updates |

#### 🟡 Data Format Lock-In

The app uses a rich text editor or document processor with a proprietary JSON schema. The data is deeply integrated into storage, transformation, and export pipelines.

**Migration impact:** Check if the target framework has a library built on the same underlying engine. Example: ngx-editor and TipTap are both built on ProseMirror — their JSON schemas are compatible. If the engine differs, you need a data migration layer.

### Effort Estimation by Category

| Category                        | Typical Effort       | Key Factor                       |
| ------------------------------- | -------------------- | -------------------------------- |
| Auth/session integration layer  | 2-3 weeks            | Vendor complexity                |
| API client regeneration         | ~1 week              | Mostly automated                 |
| UI component screens            | 2-4 hours per screen | File count is the multiplier     |
| Layout/theme system             | 2-3 weeks            | Depends on theme approach        |
| Feature modules                 | 1-2 weeks per module | Size and coupling of each module |
| Rich text / document processing | 2-3 weeks            | Schema compatibility             |
| Testing (unit + integration)    | 30-50% of dev time   | Fidelity level affects QA effort |

> **Total estimate formula:** Sum the category efforts, then apply the multipliers from the Cost Analysis section above (1.5× if team is new to target, 1.3× if pixel-perfect). If total exceeds 6 months, Strangler Fig is strongly recommended over Big Bang.

---

## Risk Register

| Risk                                  | Likelihood | Impact   | Mitigation                                                  |
| ------------------------------------- | ---------- | -------- | ----------------------------------------------------------- |
| Timeline exceeds estimate             | High       | High     | Strangler fig (incremental delivery), regular scope reviews |
| Team burns out on dual maintenance    | Medium     | High     | Limit coexistence period, dedicate migration sprints        |
| Quality drops during migration        | Medium     | High     | E2E tests as acceptance gate, automated quality checks      |
| Stakeholders lose patience            | Medium     | High     | Regular demos of migrated features, visible progress        |
| Third-party library has no equivalent | Medium     | Medium   | Audit all dependencies before starting                      |
| Performance regression                | Low-Medium | High     | Performance budget in CI, before/after benchmarks           |
| Data loss during cutover              | Low        | Critical | Parallel running period, automated data verification        |
| Rollback needed after cutover         | Low        | High     | Feature flags, dual routing, practiced rollback procedure   |

---

## Rollback Planning

### Route-Level Rollback (Strangler Fig)

```
If migrated route has issues:
1. Update routing config to point back to old framework
2. Deploy routing change
3. Old route is still running and maintained
4. Fix issue in new implementation
5. Re-route when fixed
```

### Feature Flag Rollback (Incremental)

```
If migrated feature has issues:
1. Toggle feature flag to old implementation
2. Old implementation still in codebase
3. Fix issue in new implementation
4. Toggle back when fixed
5. Remove old implementation after confidence period
```

### Full Rollback (Big Bang)

```
If new system has critical issues:
1. Revert DNS/routing to old system
2. Old system must still be running and maintained
3. This is why big bang is high risk — old system often degraded
```

---

## Migration Charter Template

Before starting, document and get sign-off on:

```markdown
# Migration Charter: [Project Name]

## Business Case

- Why are we migrating?
- What business outcome do we expect?
- What happens if we don't migrate?

## Scope

- Source: [Angular 15 / React 18 / etc.]
- Target: [React 19 / Angular 19 / etc.]
- Fidelity level: [Pixel-perfect / Functional parity / Selective / Redesign]
- Features in scope: [list]
- Features deferred: [list]

## Strategy

- Approach: [Strangler fig / Incremental / Big bang / Micro-frontend]
- Coexistence plan: [Reverse proxy / Module Federation / etc.]

## QA Automation Strategy

- Gherkin feature files: [BA writes, business approves before migration starts]
- Acceptance tests: [Cucumber + Playwright against both builds]
- Page Object strategy: [Single POM (role-based selectors) / Dual POM (different UI)]
- QA sign-off: [Per feature, using sign-off template in testing.md]
- Behavioral differences: [Must be documented and approved by business]

## Timeline

- Estimated duration: [X months]
- Phase 1 (pilot): [dates]
- Phase 2 (core features): [dates]
- Phase 3 (remaining features): [dates]
- Phase 4 (cleanup): [dates]

## Team

- Migration lead: [name]
- Developers: [names]
- QA lead: [name] — owns Gherkin automation, dual-build Page Objects, sign-off
- BA: [name] — writes Gherkin scenarios, reviews behavioral parity
- Product owner: [name]
- Business stakeholder: [name] — approves Gherkin specs and behavioral differences

## Success Criteria

- All E2E tests pass against new system
- All Gherkin scenarios pass against new system
- QA sign-off completed for every migrated feature
- Business approved all documented behavioral differences
- Performance equal or better (Core Web Vitals)
- Bundle size within budget
- Zero data loss
- User satisfaction maintained

## Risks

- [Top 3-5 risks with mitigations]

## Rollback Plan

- [How to roll back if critical issues arise]

## Approval

- [ ] Engineering lead
- [ ] Product owner
- [ ] QA lead
- [ ] Stakeholder
```

---

## See Also

- `strategies.md` — Migration approaches
- `fidelity.md` — Fidelity levels
- `testing.md` — Testing as acceptance gate
- `parallel-development.md` — Managing dual development
- `../../cs/architecture/state-machines.md` — Modeling migration states
