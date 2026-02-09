# Migration Strategies

Approaches for migrating between frameworks: strangler fig, big bang, incremental, and micro-frontend bridge.

→ `cs/architecture/clean-architecture.md`

---

## Strategy Overview

| Strategy                  | Risk       | Duration      | Team Impact        | Best For                           |
| ------------------------- | ---------- | ------------- | ------------------ | ---------------------------------- |
| **Strangler Fig**         | Low        | Long (months) | Minimal disruption | Large apps, risk-averse orgs       |
| **Incremental**           | Low-Medium | Medium-Long   | Moderate           | Medium apps, feature-by-feature    |
| **Micro-Frontend Bridge** | Medium     | Medium        | Moderate           | Multiple teams, independent deploy |
| **Big Bang Rewrite**      | High       | Variable      | Major disruption   | Small apps or complete redesigns   |

---

## Strangler Fig

Named after the strangler fig tree that grows around a host tree, eventually replacing it.

### How It Works

```
Phase 1: New features built in target framework
Phase 2: Shared shell routes traffic to old or new
Phase 3: Migrate existing features one by one
Phase 4: Remove old framework entirely
```

```
┌─────────────────────────────────┐
│          Shared Shell           │  (routing, auth, layout)
├────────────────┬────────────────┤
│  Old Framework │  New Framework │
│  (Angular)     │  (React)       │
│                │                │
│  /settings ──► │  /dashboard    │
│  /reports  ──► │  /users        │
│  /admin    ──► │  /analytics    │
└────────────────┴────────────────┘
         ▲                ▲
         │                │
    Shrinking         Growing
```

### Implementation

1. **Create shared shell** — Routing layer that can load either framework (see `coexistence.md`)
2. **Route-level handoff** — New routes go to target framework, old routes stay
3. **Extract shared auth package** — Before migrating any feature route, extract auth logic into `packages/auth/` so both frameworks share the same token storage, refresh, and permission checks. Auth is the first integration point — if it doesn't work across both apps, nothing else works. See `coexistence.md` → Shared Authentication and `shared-libraries.md` → `packages/auth/`.
4. **Shared design tokens** — CSS variables or design system shared across both
5. **Migrate route by route** — Each migrated route is a standalone deliverable
6. **Remove old routes** — When all routes are migrated, remove old framework

### Incremental Decoupling

A tightly-coupled codebase is a tangle of knots. Don't try to undo the whole thing at once — work the small, loose knots first. Each one you untie loosens the ones around it.

```
Before:                          After extracting types + validation:
┌──────────────────────┐         ┌──────────────────────┐
│  Framework App       │         │  Framework App       │
│  ┌────┬────┬──────┐  │         │  ┌────┬──────┐       │
│  │Auth│UI  │Logic │  │         │  │Auth│UI    │       │
│  │ ┌──┼────┼──┐   │  │         │  │    │      │       │
│  │ │Types│Val│   │  │  │   →    │  └────┴──────┘       │
│  │ └──┼────┼──┘   │  │         │         │             │
│  └────┴────┴──────┘  │         │    imports from       │
└──────────────────────┘         │         ▼             │
                                 │  ┌──────────────┐     │
 Everything entangled             │  │packages/types│     │
                                 │  │packages/valid│     │
                                 │  └──────────────┘     │
                                 └──────────────────────┘
                                  Types + validation untangled
                                  Auth is now easier to extract
```

**The principle:** Each extraction reduces the coupling surface of what remains. Extracting types makes extracting validation easier. Extracting validation makes extracting business logic easier. Extracting business logic makes extracting auth easier. By the time you reach the most coupled code (vendor integration, UI components), much of what it depends on is already in shared packages.

**Extraction order (loosest knots first):**

1. **Types / interfaces** — zero dependencies, pure data shapes
2. **Constants / enums** — zero dependencies
3. **Validation logic** — depends on types only
4. **Business logic / utilities** — depends on types + validation
5. **API contracts / endpoints** — depends on types
6. **Auth logic** — depends on types, may depend on API contracts
7. **State logic (reducers, selectors)** — depends on types + business logic
8. **UI components** — most coupled, last to migrate (framework-specific)

Each step is a small, safe commit. Each step makes the next step easier. See `shared-libraries.md` → Extraction Process for the detailed workflow.

### Migration Order Heuristics

Not all routes are equal. The order you migrate them matters:

```
High value, low coupling ──── Migrate first (quick wins, prove the pattern)
        │
High value, high coupling ─── Migrate mid (core features, careful planning)
        │
Low value, high coupling ──── Migrate last or skip (admin CRUD, login page)
```

| Priority   | What to Migrate                                   | Why                                                                                   |
| ---------- | ------------------------------------------------- | ------------------------------------------------------------------------------------- |
| **First**  | Leaf features — self-contained, few dependencies  | Low risk, builds team confidence, validates architecture                              |
| **Second** | High-traffic features — most-used screens         | Proves migration works at scale, delivers visible value                               |
| **Third**  | Complex features — many dependencies, large state | Requires mature shared libraries and team experience                                  |
| **Last**   | Login/auth UI, admin CRUD, layout shell           | Deeply coupled to vendor bootstrap; both apps need their own shell until the very end |

> **Auth package vs login page:** The shared auth _package_ (`packages/auth/`) is extracted early (step 3 above). The login _page_ is migrated last — it's typically deeply coupled to vendor bootstrap, external identity providers, impersonation, and multi-tenant initialization. See `playbooks/angular-to-react.md` → Step 11.

### Pros

- Feature development never stops
- Rollback is route-level (low risk)
- Gradual team learning curve
- Production-validated incrementally

### Cons

- Two frameworks in production simultaneously (bundle size, complexity)
- Shared shell adds architectural overhead
- Can drag on indefinitely without discipline
- Cross-framework state sharing is complex

### When to Use

- Large application (50+ routes)
- Can't afford feature freeze
- Team is learning the target framework
- Risk tolerance is low

---

## Incremental (Feature-by-Feature)

Similar to strangler fig but without a shared shell. Features are migrated as self-contained units, often behind feature flags.

### How It Works

```
Phase 1: Identify feature boundaries
Phase 2: Migrate one feature completely (UI + logic + tests)
Phase 3: Feature flag toggle: old → new
Phase 4: Remove old feature code
Phase 5: Repeat for next feature
```

### Implementation

1. **Map feature boundaries** — Identify which routes/components belong to each feature
2. **Extract shared logic** — Move business logic to framework-agnostic packages
3. **Migrate feature** — Rebuild in target framework with same API contracts
4. **Test in parallel** — Run E2E tests against both implementations
5. **Feature flag switch** — Toggle traffic to new implementation
6. **Monitor and validate** — Verify metrics match
7. **Remove old code** — Clean up after validation period

### Pros

- Clear deliverables per feature
- Feature flags enable instant rollback
- Easier to estimate effort
- No shared shell complexity

### Cons

- Feature boundaries may not be clean
- Requires feature flag infrastructure
- Two implementations exist temporarily
- Cross-feature dependencies complicate ordering

### When to Use

- Medium application (10-50 routes)
- Features are relatively independent
- Feature flag infrastructure exists
- Team has experience with both frameworks

---

## Micro-Frontend Bridge

Use micro-frontend architecture to run both frameworks in separate containers within a shared shell.

### How It Works

```
┌───────────────────────────────────────────┐
│              Shell Application             │
│  (React, Angular, or framework-agnostic)  │
├──────────┬──────────┬─────────────────────┤
│ MFE: Auth│ MFE: Dash│ MFE: Settings       │
│ (React)  │ (React)  │ (Angular — legacy)  │
│          │          │                     │
│ Webpack  │ Webpack  │ Webpack             │
│ Module   │ Module   │ Module              │
│ Fed.     │ Fed.     │ Fed.                │
└──────────┴──────────┴─────────────────────┘
```

### Implementation

1. **Configure Module Federation** — Each micro-frontend exposes its routes
2. **Shell app handles routing** — Routes to appropriate micro-frontend
3. **Shared dependencies** — React, React DOM deduplicated across MFEs
4. **New MFEs in target framework** — All new development uses target
5. **Migrate MFEs one by one** — Rebuild old MFEs in target framework
6. **Consolidate** — When all MFEs use same framework, optionally merge back

### Pros

- Independent deployment per MFE
- Framework-agnostic by design
- Multiple teams can work in parallel
- Each MFE can be migrated independently

### Cons

- Highest architectural complexity
- Bundle duplication (shared deps must be managed carefully)
- Cross-MFE communication adds overhead
- Overkill for single-team projects

### When to Use

- Multiple teams own different features
- Independent deployment is required
- Already considering micro-frontends
- Large application with clear domain boundaries

---

## Big Bang Rewrite

Rebuild the entire application from scratch in the target framework.

### How It Works

```
Phase 1: Analyze existing application thoroughly
Phase 2: Build new application in target framework
Phase 3: Test new application against old (parallel running)
Phase 4: Cut over (single switch from old to new)
```

### Pros

- Clean architecture from day one
- No legacy compromises
- Opportunity to redesign UX

### Cons

- **Extremely high risk** — months of work with no production validation
- Feature freeze on old system (or divergence)
- "Second system effect" — tendency to over-engineer
- Estimated timelines almost always wrong
- Business loses patience

### When to Use (Rarely)

- Small application (< 10 routes)
- Complete UX redesign anyway
- Old system is truly unmaintainable
- Short timeline possible (< 2 months)

> **Warning:** Big bang rewrites fail more often than they succeed. The larger the application, the higher the risk. Always consider strangler fig or incremental first.

---

## Decision Framework

```
How large is the application?
│
├── Small (< 10 routes)?
│   ├── Complete redesign? → Big Bang (acceptable risk)
│   └── Keep same UX? → Incremental
│
├── Medium (10-50 routes)?
│   ├── Features are independent? → Incremental
│   └── Features are coupled? → Strangler Fig
│
└── Large (50+ routes)?
    ├── Multiple teams? → Micro-Frontend Bridge
    └── Single team? → Strangler Fig
```

### Additional Factors

| Factor                              | Favors                                           |
| ----------------------------------- | ------------------------------------------------ |
| Feature freeze acceptable           | Big Bang or Incremental                          |
| Must ship features during migration | Strangler Fig                                    |
| Multiple teams                      | Micro-Frontend Bridge                            |
| Need quick wins                     | Incremental (migrate smallest feature first)     |
| Regulatory/compliance               | Strangler Fig (continuous validation)            |
| Legacy code is well-tested          | Incremental (tests guide migration)              |
| Legacy code has no tests            | Strangler Fig (add E2E tests as acceptance gate) |

---

## Migration Timeline Estimation

| Strategy       | Small App  | Medium App  | Large App                |
| -------------- | ---------- | ----------- | ------------------------ |
| Big Bang       | 1-2 months | 3-6 months  | 6-12+ months (high risk) |
| Incremental    | 2-4 months | 4-8 months  | 8-18 months              |
| Strangler Fig  | 2-4 months | 6-12 months | 12-24 months             |
| Micro-Frontend | 3-6 months | 6-12 months | 12-24 months             |

> These are rough estimates. Multiply by 1.5-2x for teams new to the target framework.

---

## See Also

- `coexistence.md` — Running two frameworks simultaneously
- `risk-assessment.md` — Should we migrate at all?
- `shared-libraries.md` — Extracting framework-agnostic code
- `parallel-development.md` — Managing development during migration
- `playbooks/angular-to-react.md` — Step-by-step Angular → React
- `../../cs/architecture/clean-architecture.md` — Dependency boundaries
- `../../cs/architecture/state-machines.md` — Modeling migration states
