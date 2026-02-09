# Migration Fidelity

Fidelity levels: pixel-perfect clone, functional parity, selective migration, and full redesign.

---

## Why Fidelity Matters

Before migrating, the team must agree on **how close** the new implementation needs to be to the old one. Misaligned expectations cause scope creep, delayed timelines, and stakeholder frustration.

---

## Fidelity Levels

### Level 1: Pixel-Perfect Clone

The new implementation looks and behaves identically to the old one.

| Aspect | Requirement |
|--------|-------------|
| **Visual** | Identical layouts, spacing, colors, typography |
| **Behavior** | Same interactions, animations, transitions |
| **Data** | Same API calls, same data displayed |
| **URLs** | Same URL structure (no broken links) |
| **Accessibility** | Same or better WCAG compliance |

**When to use:**
- Regulatory requirement (UI must not change without approval)
- Users are sensitive to change (internal tools with trained workflows)
- No UX budget approved
- Phase 1 of migration (clone first, improve later)

**Effort:** Highest — every pixel must match.

**Acceptance criteria:**
- [ ] Visual regression tests pass (screenshot comparison)
- [ ] All E2E tests from old system pass against new system
- [ ] URL structure preserved (301 redirects for any changes)
- [ ] Same API contracts (no backend changes)
- [ ] Stakeholder side-by-side comparison approved

---

### Level 2: Functional Parity

Same features and workflows, but visual differences are acceptable.

| Aspect | Requirement |
|--------|-------------|
| **Visual** | Similar but not identical — new design system OK |
| **Behavior** | All user workflows preserved |
| **Data** | Same data, possibly different presentation |
| **URLs** | Same structure preferred, redirects acceptable |
| **Accessibility** | Same or better |

**When to use:**
- Adopting a new design system (e.g., from custom CSS to Tailwind/MUI)
- Design team wants minor improvements
- Users accept visual changes if workflows are preserved
- Most common fidelity level

**Effort:** Medium-High — workflows must match, visuals can differ.

**Acceptance criteria:**
- [ ] All user workflows documented and verified
- [ ] E2E tests pass for all user journeys (may need updated selectors)
- [ ] No missing features
- [ ] Data accuracy verified
- [ ] Stakeholder workflow walkthrough approved

---

### Level 3: Selective Migration

Only high-value features are migrated. Low-value or rarely-used features are dropped, simplified, or deferred.

| Aspect | Requirement |
|--------|-------------|
| **Visual** | New design, may differ significantly |
| **Behavior** | Core workflows preserved, edge cases may change |
| **Data** | Same core data, some reports/views may be deferred |
| **URLs** | New URL structure acceptable |
| **Accessibility** | Same or better |

**When to use:**
- Product wants to simplify (feature bloat in old system)
- Analytics show many features are unused
- Budget constrains full migration
- Opportunity to cut technical debt

**Effort:** Medium — scope is smaller, but requires feature prioritization.

**Acceptance criteria:**
- [ ] Feature inventory completed (used vs unused vs rarely used)
- [ ] Stakeholder approval on feature cuts
- [ ] Core workflows verified via E2E tests
- [ ] Deferred features documented with timeline
- [ ] Communication to users about changes

---

### Level 4: Full Redesign

New UX, new workflows, new information architecture. Migration is primarily data and API, not UI.

| Aspect | Requirement |
|--------|-------------|
| **Visual** | Completely new design |
| **Behavior** | New workflows (may improve on old) |
| **Data** | Same underlying data, new presentation |
| **URLs** | New structure |
| **Accessibility** | Must meet current standards |

**When to use:**
- UX research identified major usability problems
- Business model changed (new user types, new workflows)
- Old system was poorly designed
- Brand refresh happening simultaneously

**Effort:** Highest total effort, but less constrained by old system.

**Acceptance criteria:**
- [ ] New UX designs approved by stakeholders
- [ ] User research validates new workflows
- [ ] Data migration verified
- [ ] New E2E tests written for new workflows
- [ ] Beta testing with real users
- [ ] Training materials for new workflows

---

## Decision Matrix

```
Can the UI change?
│
├── No → Level 1 (Pixel-Perfect Clone)
│
└── Yes
    │
    ├── Must all features be preserved?
    │   │
    │   ├── Yes → Level 2 (Functional Parity)
    │   │
    │   └── No
    │       │
    │       ├── Core features only? → Level 3 (Selective)
    │       │
    │       └── Complete rethink? → Level 4 (Full Redesign)
```

### Factors Influencing Fidelity

| Factor | Favors Higher Fidelity | Favors Lower Fidelity |
|--------|----------------------|----------------------|
| Regulatory requirements | ✅ | |
| Trained user base | ✅ | |
| No UX budget | ✅ | |
| Feature bloat | | ✅ |
| Brand refresh | | ✅ |
| UX research available | | ✅ |
| Tight timeline | | ✅ |
| Analytics showing unused features | | ✅ |

---

## Fidelity and Testing

| Level | Visual Tests | E2E Tests | Unit Tests |
|-------|-------------|-----------|------------|
| **Pixel-Perfect** | Screenshot comparison (BackstopJS, Percy) | Old tests run against new system | Port all existing tests |
| **Functional Parity** | Manual review sufficient | Old tests adapted (selectors may change) | Rewrite for new architecture |
| **Selective** | New design review | New tests for migrated features only | New tests only |
| **Full Redesign** | New design review | Entirely new test suite | Entirely new test suite |

---

## Common Mistakes

| Mistake | Consequence | Prevention |
|---------|-------------|------------|
| Not agreeing on fidelity upfront | Scope creep, "but the old system did X" | Document fidelity level in migration charter |
| Pixel-perfect when functional parity suffices | 2-3x longer timeline | Challenge requirement — is pixel-perfect truly needed? |
| Selective migration without stakeholder buy-in | "Where did my feature go?" complaints | Get written approval on feature cuts |
| Full redesign disguised as migration | Budget overrun, timeline slip | Separate the migration budget from the redesign budget |
| Changing fidelity mid-migration | Rework, confusion, wasted effort | Lock fidelity level per phase; allow changes between phases |

---

## Phased Fidelity

For large migrations, use different fidelity levels per phase:

```
Phase 1: Functional Parity (prove we can migrate)
    └── Migrate 1-2 features at Level 2
    └── Validate approach, refine estimates

Phase 2: Selective Migration (high-value features)
    └── Migrate remaining features at Level 3
    └── Cut low-value features (with approval)

Phase 3: Enhancement (post-migration)
    └── Apply new designs to migrated features
    └── Add new features only possible in target framework
```

This approach delivers value incrementally and avoids the "we'll improve it during migration" trap.

---

## See Also

- `strategies.md` — Migration approaches
- `risk-assessment.md` — Cost/benefit analysis
- `testing.md` — Testing by fidelity level
- `concept-mapping.md` — What maps between frameworks
- `playbooks/angular-to-react.md` — Step-by-step guide
