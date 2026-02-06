# Angular Discipline (v15–19+)

Rules for building enterprise Angular applications — grounded in CS theory, versioned for real-world codebases.

---

## Version Strategy

This discipline targets **Angular 15** as the primary version (the source codebase), with forward annotations for **16**, **17**, **18**, and **19+**:

- Unmarked content → applies to Angular 15 and all later versions
- `[v16+]` → introduced in Angular 16 (e.g., signals)
- `[v17+]` → introduced in Angular 17 (e.g., control flow, standalone default)
- `[v18+]` → introduced in Angular 18 (e.g., zoneless)
- `[v19+]` → introduced in Angular 19

This dual purpose: (1) analyze the existing v15 codebase, (2) understand what modern Angular offers if an upgrade is considered before migrating to React.

---

## Angular 15 vs 17+ at a Glance

| Feature | Angular 15 (source) | Angular 17+ (modern) |
|---------|---------------------|----------------------|
| **Organization** | NgModules (required) | Standalone components (default) |
| **Reactivity** | RxJS only | Signals + RxJS |
| **Templates** | `*ngIf`, `*ngFor`, `*ngSwitch` | `@if`, `@for`, `@switch`, `@defer` |
| **Lazy loading** | `loadChildren` with modules | `loadComponent` standalone |
| **Inputs/Outputs** | `@Input()`, `@Output()` decorators | Signal inputs, model inputs |
| **Change detection** | Zone.js only | Zone.js or zoneless |
| **HTTP interceptors** | Class-based | Functional (both supported) |
| **Guards/resolvers** | Class-based | Functional (both supported) |

---

## Files

| File | Topic | CS Theory Connection |
|------|-------|---------------------|
| `best-practices.md` | Style guide, naming, anti-patterns, a11y, i18n | — |
| `modules.md` | NgModules (v15), standalone migration [v16+] | `cs/architecture/clean-architecture.md` |
| `architecture.md` | Components, folder structure, monorepos (Nx) | `cs/architecture/` |
| `services.md` | Injectable services, HttpClient, interceptors | `cs/architecture/dependency-injection.md` |
| `dependency-injection.md` | DI tokens, hierarchical injectors, providers | `cs/architecture/dependency-injection.md` |
| `signals.md` | [v16+] Signals, computed, effects | `cs/reactive/signals.md`, `cs/paradigms/dataflow.md` |
| `rxjs.md` | RxJS patterns, operators, subscription mgmt | `cs/reactive/` |
| `ngrx.md` | Store, Effects, Selectors, SignalStore [v17+] | `cs/architecture/flux.md`, `cs/architecture/state-machines.md` |
| `templates.md` | Directives, pipes, content projection | `cs/paradigms/declarative.md` |
| `routing.md` | Router, lazy loading, preloading, guards | `cs/optimization/lazy-evaluation.md` |
| `performance.md` | Change detection, Zone.js, OnPush, bundles | `cs/optimization/`, `cs/memory/memory-leaks.md` |
| `security.md` | XSS, CSP, CSRF, DomSanitizer, auth guards | `core/04-security-baseline.md` |
| `debugging.md` | DevTools, profiler, common errors | — |
| `testing.md` | Jasmine, Karma, Jest, Vitest, TestBed, marble | `cs/reactive/testing-streams.md` |
| `third-party.md` | Vendor themes, jQuery deps, UI kit isolation | — |
| `linting.md` | angular-eslint, Prettier | `tooling/linting/eslint/angular.md` |
| `playbooks/architecture.md` | End-to-end architecture guide | `cs/architecture/` |
| `playbooks/performance.md` | Step-by-step performance audit | `cs/optimization/` |

---

## Load Order

```
1. modules.md              ← How Angular organizes code
2. architecture.md         ← Project structure, folder conventions
3. services.md             ← Injectable services, HttpClient
4. dependency-injection.md ← DI deep dive
5. rxjs.md                 ← Reactive patterns (v15 primary tool)
6. signals.md              ← [v16+] Modern reactivity
7. ngrx.md                 ← State management
8. templates.md            ← Template syntax, directives, pipes
9. routing.md              ← Navigation, lazy loading
10. performance.md         ← Optimization
11. security.md            ← Protection
12. testing.md             ← Verification
13. debugging.md           ← Troubleshooting
14. third-party.md         ← External dependencies
15. linting.md             ← Code quality
16. best-practices.md      ← Style guide (reference anytime)
17. playbooks/*            ← End-to-end guides
```

---

## Dependencies

This discipline requires:

- `core/*` — Universal invariants
- `discipline/web-ui/*` — Base web UI rules
- `cs/reactive/` — Reactive programming foundations
- `cs/architecture/` — Architecture patterns
- `cs/functional/` — Functional programming concepts
- `cs/paradigms/` — Programming paradigms

---

## See Also

- `../README.md` — Web UI discipline overview
- `../../cs/` — CS foundations these rules build on
- `../../../.windsurf/workflows/` — Angular-specific workflows (Iteration 6)
