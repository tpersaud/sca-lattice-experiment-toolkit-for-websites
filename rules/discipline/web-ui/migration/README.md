# Migration Discipline

Framework migration as a first-class discipline — theory, coexistence, shared code, testing, and directional playbooks.

---

## Philosophy

Migration is not a weekend task. It's a **sustained engineering program** that runs alongside feature development, often for months. This discipline treats migration with the same rigor as building a new system.

**Core principles:**

- **Incremental over big-bang** — Strangler fig pattern: new features in the target framework, old features migrated over time
- **Coexistence is normal** — Two frameworks running simultaneously is expected, not a failure
- **Shared code first** — Extract framework-agnostic logic before migrating UI
- **Test as acceptance gate** — Automation tests prove migration fidelity
- **Business continuity** — The old system must keep working until the new one is proven

---

## Files

| File | Topic | Key Questions |
|------|-------|---------------|
| `strategies.md` | Migration approaches | Which strategy fits your situation? |
| `coexistence.md` | Running two frameworks | How do Angular and React coexist? |
| `shared-libraries.md` | Extracting shared code | What can be reused across frameworks? |
| `concept-mapping.md` | Angular ↔ React equivalence | What's the React equivalent of X? |
| `fidelity.md` | Migration fidelity levels | Pixel-perfect clone or functional parity? |
| `risk-assessment.md` | Cost/benefit analysis | Should we migrate at all? |
| `testing.md` | Migration testing strategy | How do we prove the migration works? |
| `parallel-development.md` | Managing two codebases | Feature freeze or active-on-both? |
| `playbooks/angular-to-react.md` | Angular → React step-by-step | How to execute the migration? |
| `playbooks/react-to-angular.md` | React → Angular step-by-step | How to execute the reverse? |

---

## Load Order

```
1. risk-assessment.md         ← Should we migrate? (go/no-go)
2. strategies.md              ← Which approach?
3. fidelity.md                ← How close does it need to be?
4. concept-mapping.md         ← What maps to what?
5. shared-libraries.md        ← Extract reusable code first
6. coexistence.md             ← Run both frameworks
7. parallel-development.md    ← Manage the transition period
8. testing.md                 ← Prove it works
9. playbooks/*                ← Execute the migration
```

---

## When to Use This Discipline

| Signal | Action |
|--------|--------|
| "Migrate from Angular to React" | Load full migration discipline |
| "Migrate from React to Angular" | Load full migration discipline |
| "Rewrite the frontend" | Load `risk-assessment.md` first — rewrite is rarely the answer |
| "We have Angular 15 and want modern React" | Load full discipline + Angular 15 rules + React rules |
| "Can we run Angular and React together?" | Load `coexistence.md` + `strategies.md` |
| "What's the React equivalent of NgRx?" | Load `concept-mapping.md` |

---

## Dependencies

This discipline requires:

- `core/*` — Universal invariants
- `discipline/web-ui/*` — Base web UI rules
- `discipline/web-ui/angular/*` — Source or target framework rules
- `discipline/web-ui/react/*` — Source or target framework rules
- `cs/architecture/*` — Architecture patterns (state machines for migration states)
- `cs/reactive/*` — Reactive patterns (relevant for RxJS → hooks mapping)
- `patterns/*` — Design patterns (pub/sub for coexistence messaging)

---

## See Also

- `../angular/README.md` — Angular discipline
- `../react/README.md` — React discipline
- `../../../workflows/` — Framework-specific workflows
- `../../cs/architecture/state-machines.md` — Migration state modeling
- `../../patterns/functional/pub-sub.md` — Cross-framework communication
