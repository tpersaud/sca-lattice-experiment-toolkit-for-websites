# Parallel Development

Feature freeze vs maintenance mode vs active-on-both; preventing divergence; feature flags; shared backlog strategy.

---

## The Core Problem

During migration, two systems exist simultaneously. What happens to the old system?

```
Old System (Angular)         New System (React)
┌──────────────┐            ┌──────────────┐
│ Features A-Z │            │ Features A-E │  ← Migrated so far
│ Bug fixes    │            │ New features │
│ Security     │            │              │
│ patches      │            │              │
└──────────────┘            └──────────────┘
       │                           │
       └─── Who maintains what? ───┘
```

If you develop features on both systems, you double the work. If you freeze the old system, users lose patience. This document covers the trade-offs.

---

## Development Modes

### Mode 1: Feature Freeze on Old System

Old system receives only critical bug fixes and security patches. All new features go to the new system.

| Aspect         | Details                                                         |
| -------------- | --------------------------------------------------------------- |
| **Old system** | Bug fixes, security patches only                                |
| **New system** | All new features + migrated features                            |
| **Risk**       | Users frustrated by lack of new features in old areas           |
| **Duration**   | Must be short (< 3-6 months) or users lose trust                |
| **Best for**   | Fast migrations, small apps, teams fully committed to migration |

```
Timeline:
Month 1-2: ──── Old: freeze ──── New: migrate core features
Month 3-4: ──── Old: patches ─── New: migrate remaining + new features
Month 5:   ──── Old: sunset ──── New: sole system
```

### Mode 2: Maintenance Mode

Old system receives bug fixes and minor enhancements. Major features go to new system only.

| Aspect         | Details                                                       |
| -------------- | ------------------------------------------------------------- |
| **Old system** | Bug fixes + minor enhancements (< 1 day effort)               |
| **New system** | All major features + migrated features                        |
| **Risk**       | "Minor" enhancements creep up; old system never truly freezes |
| **Duration**   | Can sustain for 6-12 months                                   |
| **Best for**   | Medium-pace migrations, teams that can't afford full freeze   |

### Mode 3: Active on Both

Features are developed in both systems simultaneously during migration.

| Aspect         | Details                                                  |
| -------------- | -------------------------------------------------------- |
| **Old system** | Full feature development continues                       |
| **New system** | Migration + new features                                 |
| **Risk**       | Divergence, double the effort, team burnout              |
| **Duration**   | Expensive — only sustainable if team is large enough     |
| **Best for**   | Large organizations with separate teams, long migrations |

> **Warning:** Active-on-both is the most expensive mode. Only choose it if: (1) the migration will take 12+ months, (2) the business cannot tolerate any feature slowdown, and (3) you have enough developers to staff both.

---

## Decision Matrix

```
Can features wait until migration is done?
│
├── Yes (internal tool, patient users) → Feature Freeze
│
└── No
    │
    ├── Migration < 6 months? → Maintenance Mode
    │
    └── Migration > 6 months?
        │
        ├── Large team (can split)? → Active on Both
        │
        └── Small team? → Maintenance Mode + prioritize migration speed
```

---

## Preventing Divergence

When both systems exist, they naturally drift apart. Prevent this with:

### 1. Shared Backlog

One backlog, two implementations. Every ticket is tagged:

| Tag           | Meaning                                                           |
| ------------- | ----------------------------------------------------------------- |
| `old-only`    | Bug fix in old system (won't be migrated — area not yet migrated) |
| `new-only`    | New feature in new system (migrated area)                         |
| `both`        | Must be implemented in both (active-on-both mode)                 |
| `migration`   | Migration task (porting a feature)                                |
| `shared`      | Shared library change (affects both)                              |
| `qa-contract` | Gherkin scenario or acceptance test to write/update               |

### 2. Feature Parity Tracking

```markdown
## Feature Parity Dashboard

| Feature        | Old System | New System | Parity?           |
| -------------- | ---------- | ---------- | ----------------- |
| User CRUD      | ✅         | ✅         | ✅ Yes            |
| User export    | ✅         | ❌         | ❌ Planned Q2     |
| Dashboard      | ✅         | ✅         | ✅ Yes            |
| Reports        | ✅         | ❌         | ❌ Not started    |
| New: AI search | ❌         | ✅         | N/A (new feature) |
```

### 3. API Contract Lock

During migration, the API layer should be frozen or versioned:

- No breaking API changes
- Both systems consume the same API version
- New API features go behind feature flags or new endpoints
- Shared API contract package keeps both systems aligned

### 4. Design Token Sync

Both systems consume the same design tokens:

```css
/* packages/tokens/tokens.css */
:root {
  --color-primary: #2563eb;
  /* ... */
}
```

Any design change updates the shared tokens file, not individual framework styles.

---

## Feature Flags

Feature flags enable gradual rollout and instant rollback.

### Flag Types for Migration

| Flag               | Purpose                                   | Example                       |
| ------------------ | ----------------------------------------- | ----------------------------- |
| **Migration flag** | Toggle between old and new implementation | `use-react-dashboard: true`   |
| **Feature flag**   | Enable/disable a new feature              | `enable-ai-search: true`      |
| **Kill switch**    | Disable migrated feature and revert       | `react-users-rollback: false` |

### Implementation

```typescript
// packages/feature-flags/src/flags.ts — framework-agnostic
export interface FeatureFlags {
  'react-dashboard': boolean;
  'react-users': boolean;
  'react-reports': boolean;
  'enable-ai-search': boolean;
}

// Simple implementation (replace with LaunchDarkly, Unleash, etc.)
const flags: FeatureFlags = {
  'react-dashboard': true, // Migrated
  'react-users': true, // Migrated
  'react-reports': false, // Not yet migrated
  'enable-ai-search': false, // New feature in development
};

export function isEnabled(flag: keyof FeatureFlags): boolean {
  return flags[flag] ?? false;
}
```

### Routing with Feature Flags

```nginx
# nginx — route based on feature flag (via cookie or header)
location /dashboard {
    if ($cookie_react_dashboard = "true") {
        proxy_pass http://react-app:3000;
    }
    proxy_pass http://angular-app:4200;
}
```

Or at the application level:

```typescript
// Shell router — checks feature flag to decide which app to load
const routes = [
  {
    path: '/dashboard',
    component: isEnabled('react-dashboard') ? ReactDashboard : AngularDashboard,
  },
];
```

---

## Communication Patterns

### Internal Communication

| Audience               | Cadence       | Content                                              |
| ---------------------- | ------------- | ---------------------------------------------------- |
| Development team       | Daily standup | Migration tasks in progress, blockers                |
| QA team                | Daily standup | Scenarios passing/failing per build, sign-off status |
| BA / Product           | Bi-weekly     | Gherkin scenario review, feature parity status       |
| Engineering leadership | Weekly        | Migration progress %, velocity, risks                |
| Business stakeholders  | Monthly       | Migration dashboard, demos, QA sign-off summaries    |

### Migration Progress Report Template

```markdown
## Migration Progress — Week [N]

### Status: 🟡 On Track (with risks)

### Progress

- Features migrated: 12/20 (60%)
- E2E tests passing: 32/40 (80%)
- Bundle size: 180kb (within budget)

### Completed This Week

- [x] Users feature migrated and deployed
- [x] E2E tests updated for users feature

### In Progress

- [ ] Reports feature migration (70% done)
- [ ] Performance optimization for dashboard

### Risks

- Reports feature has complex chart library dependency
  - Mitigation: Evaluating recharts as replacement

### Next Week

- Complete reports migration
- Start settings feature
```

---

## Team Organization

### Dedicated Migration Team

```
Team A: Migration (2-3 devs + 1 QA)
  - Full-time on migration tasks
  - Own the migration playbook
  - QA maintains Gherkin scenarios and dual-build Page Objects
  - QA signs off each migrated feature before it ships

Team B: Feature Development (remaining devs)
  - New features in new system (for migrated areas)
  - Bug fixes in old system (for non-migrated areas)
  - No context switching between migration and features

BA Role (shared across teams):
  - Writes Gherkin feature files for features about to be migrated
  - Reviews migrated features for behavioral accuracy
  - Escalates behavioral differences to business for approval
```

### Rotating Migration Duty

```
Sprint 1: Alice + Bob on migration, Charlie + Dana on features
Sprint 2: Charlie + Dana on migration, Alice + Bob on features
Sprint 3: Alice + Bob on migration, Charlie + Dana on features
```

**Pros:** All developers gain experience with both systems.
**Cons:** Context switching overhead, slower migration.

---

## Sunset Plan

When will the old system be turned off?

### Criteria for Sunset

- [ ] All features migrated (or explicitly cut — see `fidelity.md`)
- [ ] All E2E tests pass against new system
- [ ] All Gherkin scenarios pass against new system only
- [ ] QA sign-off completed for all migrated features
- [ ] Performance equal or better
- [ ] 2+ weeks of production running (new system handling all traffic)
- [ ] No critical bugs in new system during monitoring period
- [ ] Business sign-off on behavioral parity
- [ ] Stakeholder sign-off
- [ ] User communication sent (if external users)
- [ ] Redirect rules in place (old URLs → new URLs)

### Sunset Sequence

```
1. All traffic to new system (feature flags fully on)
2. Monitor for 2 weeks
3. Remove feature flags (new system is the only system)
4. Archive old system repository
5. Remove old system infrastructure
6. Update documentation
7. Celebrate 🎉
```

---

## Checklist

- [ ] Development mode chosen (freeze / maintenance / active-on-both)
- [ ] Shared backlog configured with migration tags
- [ ] Feature parity dashboard created
- [ ] API contract locked or versioned
- [ ] Design tokens shared between systems
- [ ] Feature flag infrastructure in place
- [ ] Communication cadence established
- [ ] Team organization decided (dedicated vs rotating)
- [ ] Sunset criteria defined
- [ ] Rollback procedure documented and tested

---

## See Also

- `strategies.md` — Migration approaches
- `coexistence.md` — Running two frameworks simultaneously
- `testing.md` — Tests as migration acceptance gate
- `risk-assessment.md` — Cost of parallel development
- `fidelity.md` — What to migrate vs cut
