# React Discipline (React 19)

Rules for building React applications — hooks-first, grounded in CS theory.

---

## Philosophy

React is a **library** for building user interfaces. Unlike Angular (a full framework), React focuses on the view layer and relies on the ecosystem for routing, state management, and data fetching. This discipline covers both React core and its essential ecosystem.

**Hooks-first:** All new code uses functional components with hooks. Class components are legacy — understand them for migration, don't write new ones.

---

## Files

| File | Topic | CS Theory Connection |
|------|-------|---------------------|
| `best-practices.md` | Style guide, naming, anti-patterns, a11y, i18n | — |
| `architecture.md` | Project structure, feature folders, monorepos (Nx) | `cs/architecture/clean-architecture.md` |
| `hooks.md` | Built-in hooks, custom hooks, rules, composition | `cs/functional/higher-order-functions.md`, `cs/functional/composition.md` |
| `props-and-state.md` | Prop patterns, children, lifting, derived state | `cs/functional/pure-functions.md`, `patterns/structural/composite.md` |
| `state-management.md` | Context, Zustand, Jotai — when to use which | `cs/architecture/state-machines.md` |
| `redux.md` | Redux Toolkit, RTK Query, slices, middleware | `patterns/behavioral/command.md`, `cs/architecture/flux.md` |
| `mobx.md` | MobX observables, actions, computed, reactions | `patterns/behavioral/observer.md`, `cs/reactive/signals.md` |
| `data-fetching.md` | TanStack Query, SWR, Suspense, GraphQL | `cs/optimization/memoization.md` |
| `routing.md` | React Router v7, loaders, defer, preloading | `cs/optimization/lazy-evaluation.md` |
| `styling.md` | CSS Modules, Tailwind, CSS-in-JS, comparison | `cs/paradigms/declarative.md` |
| `performance.md` | React.memo, useMemo, Suspense, concurrent | `cs/optimization/memoization.md`, `cs/reactive/backpressure.md` |
| `security.md` | XSS, CSRF, auth patterns, CSP, route protection | `core/04-security-baseline.md` |
| `debugging.md` | React DevTools, profiler, common pitfalls | — |
| `testing.md` | Vitest, RTL, hook/component/integration testing | `cs/reactive/testing-streams.md` |
| `rxjs.md` | RxJS in React, rxjs-hooks, migration relevance | `cs/reactive/streams.md`, `cs/reactive/operators.md` |
| `linting.md` | eslint-plugin-react, react-hooks, jsx-a11y | `tooling/linting/eslint/react.md` |
| `playbooks/architecture.md` | End-to-end architecture guide | `cs/architecture/` |
| `playbooks/performance.md` | Step-by-step performance audit | `cs/optimization/` |

---

## Load Order

```
1. architecture.md          ← How React projects are structured
2. hooks.md                 ← Core React primitive
3. props-and-state.md       ← Data flow patterns
4. state-management.md      ← External state solutions
5. redux.md                 ← Redux Toolkit (if used)
6. mobx.md                  ← MobX (if used)
7. data-fetching.md         ← Server state
8. routing.md               ← Navigation, code splitting
9. styling.md               ← CSS approach
10. performance.md          ← Optimization
11. security.md             ← Protection
12. testing.md              ← Verification
13. rxjs.md                 ← RxJS integration (if used)
14. debugging.md            ← Troubleshooting
15. linting.md              ← Code quality
16. best-practices.md       ← Style guide (reference anytime)
17. playbooks/*             ← End-to-end guides
```

---

## React vs Angular at a Glance

| Concern | React | Angular |
|---------|-------|---------|
| **Type** | Library (view layer) | Framework (full platform) |
| **Language** | JavaScript/TypeScript + JSX | TypeScript (required) |
| **Components** | Functions + hooks | Classes or standalone components |
| **Templates** | JSX (JS expressions) | HTML templates (directives) |
| **Reactivity** | Re-render on state change | Zone.js / Signals [v16+] |
| **State** | useState, Context, Zustand, Redux | Services, NgRx, Signals |
| **DI** | Props, Context, composition | Built-in DI system |
| **Routing** | React Router (separate lib) | @angular/router (built-in) |
| **Styling** | CSS Modules, Tailwind, CSS-in-JS | Component-scoped SCSS |
| **Build** | Vite, webpack, Turbopack | Angular CLI (webpack/esbuild) |
| **Testing** | Vitest + RTL | Jasmine/Jest + TestBed |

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
- `../../../workflows/` — React-specific workflows (Iteration 7)
- `../angular/README.md` — Angular discipline (for comparison/migration)
