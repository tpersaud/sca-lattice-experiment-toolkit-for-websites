# Angular Internal Workflow

Workflow for building internal Angular applications — dashboards, admin tools, internal portals.

---

## When to Use

- Internal tools, dashboards, admin panels
- No public SEO requirements
- Known user base (employees, team members)
- Angular CLI project (v15–19+)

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

The detected stage determines which `general/stage/{stage}/*` rules to load **in addition to** the base rules listed below.

---

## Rules to Load

Load these rules in order:

### 1. Core (Always)

```
core/00-precedence.md              ← Project rules win
core/01-precision-contracts.md     ← Error boundaries
```

### 2. Discipline (Web UI — Base)

```
discipline/web-ui/html.md          ← Document structure, forms
discipline/web-ui/css.md           ← BEM, responsive
discipline/web-ui/javascript.md    ← ES modules, DOM
discipline/web-ui/accessibility.md ← A11y (still important for internal!)
discipline/web-ui/performance.md   ← Core Web Vitals
```

### 3. Skip for Internal

```
discipline/web-ui/seo.md           ← Not needed (no public indexing)
```

### 4. Angular Discipline (Full Load Order)

```
discipline/web-ui/angular/modules.md              ← How Angular organizes code
discipline/web-ui/angular/architecture.md          ← Project structure, folder conventions
discipline/web-ui/angular/services.md              ← Injectable services, HttpClient
discipline/web-ui/angular/dependency-injection.md  ← DI deep dive
discipline/web-ui/angular/rxjs.md                  ← Reactive patterns (v15 primary tool)
discipline/web-ui/angular/signals.md               ← [v16+] Modern reactivity
discipline/web-ui/angular/ngrx.md                  ← State management
discipline/web-ui/angular/templates.md             ← Template syntax, directives, pipes
discipline/web-ui/angular/routing.md               ← Navigation, lazy loading
discipline/web-ui/angular/performance.md           ← Angular-specific optimization
discipline/web-ui/angular/security.md              ← Protection
discipline/web-ui/angular/testing.md               ← Verification
discipline/web-ui/angular/debugging.md             ← Troubleshooting
discipline/web-ui/angular/third-party.md           ← External dependencies
discipline/web-ui/angular/linting.md               ← Code quality
discipline/web-ui/angular/best-practices.md        ← Style guide (reference anytime)
```

### 5. CS Theory (Reference — loaded as needed)

```
cs/reactive/*                      ← Reactive programming foundations
cs/architecture/*                  ← Architecture patterns
cs/functional/*                    ← Functional programming concepts
cs/paradigms/*                     ← Programming paradigms
```

### 6. Testing (Always)

```
general/testing/README.md          ← Testing strategy
general/testing/unit.md            ← Unit test patterns (AAA)
general/testing/organization.md    ← File structure, naming, coverage
```

### 7. Tooling

```
tooling/linting/eslint/angular.md  ← angular-eslint configuration
```

### 8. Git (Agentic — Always)

```
general/git/agentic-workflow.md    ← Full agentic git lifecycle
```

### 9. Stage (Based on Detection)

```
general/stage/{detected-stage}/*   ← Requirements for target stage
```

### 10. Scaffold (Based on Detection)

```
tooling/scaffolds/frontend/angular.md              ← Angular scaffold
tooling/scaffolds/backend/{detected-backend}.md    ← Backend scaffold
```

---

## Frontend Detection

This workflow assumes Angular. If the prompt does not indicate Angular, redirect:

| Prompt signals                                | Frontend | Redirect to           |
| --------------------------------------------- | -------- | --------------------- |
| "vanilla", "plain HTML", "no framework"       | vanilla  | `vanilla-internal.md` |
| "Angular", "ng" (or Angular project detected) | angular  | **This workflow**     |
| "React", "JSX", "TSX"                         | react    | `react-internal.md`   |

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

### Angular CLI

```bash
# New project (fully non-interactive)
ng new <project-name> --routing --style=scss --strict --defaults --skip-git

# With deferred install (modify package.json first, then install)
ng new <project-name> --routing --style=scss --strict --defaults --skip-git --skip-install
npm install

# Existing project — verify CLI version
ng version
```

> **Why `--defaults`?** Suppresses all interactive prompts — required for agentic workflows.
>
> **Why `--skip-git`?** We manage git via `general/git/agentic-workflow.md`, not Angular CLI's default init.
>
> **Why `--style=scss`?** Angular CLI defaults to plain CSS. We override to SCSS because:
>
> - BEM naming (`block__element--modifier`) benefits from SCSS nesting for readability
> - SCSS variables (`$color-primary`) align with design token patterns
> - Angular component styles are scoped by default — SCSS mixins and partials help share tokens across components without leaking scope
> - The `discipline/web-ui/css.md` BEM rules apply identically to `.scss` files

### Key `angular.json` Settings

```json
{
  "projects": {
    "<project-name>": {
      "architect": {
        "build": {
          "options": {
            "budgets": [
              {
                "type": "initial",
                "maximumWarning": "500kb",
                "maximumError": "1mb"
              },
              {
                "type": "anyComponentStyle",
                "maximumWarning": "4kb",
                "maximumError": "8kb"
              }
            ],
            "outputHashing": "all"
          }
        }
      }
    }
  }
}
```

### Folder Structure

```
src/
├── app/
│   ├── core/                  ← Singleton services, guards, interceptors
│   │   ├── services/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   └── core.module.ts
│   ├── shared/                ← Reusable components, pipes, directives
│   │   ├── components/
│   │   ├── pipes/
│   │   ├── directives/
│   │   └── shared.module.ts
│   ├── features/              ← Feature modules (lazy-loaded)
│   │   ├── dashboard/
│   │   ├── users/
│   │   └── settings/
│   ├── app-routing.module.ts
│   ├── app.component.ts
│   └── app.module.ts
├── assets/
├── environments/
│   ├── environment.ts
│   └── environment.prod.ts
└── styles/
    ├── _variables.scss
    └── styles.scss
```

### Proxy Configuration (API Dev Server)

```json
// proxy.conf.json
{
  "/api": {
    "target": "http://localhost:3000",
    "secure": false,
    "changeOrigin": true
  }
}
```

```bash
ng serve --proxy-config proxy.conf.json
```

### Environment Configuration

```typescript
// environment.ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
};

// environment.prod.ts
export const environment = {
  production: true,
  apiUrl: '/api',
};
```

---

## Build Order

Angular projects are **component-driven** — not HTML → CSS → JS like vanilla projects.

### Recommended Sequence

```
1. Feature module        ← Define the module boundary
2. Route configuration   ← Wire up lazy loading
3. Component scaffold    ← ng generate component
4. Template + styles     ← Build the UI
5. Service layer         ← Data access, business logic
6. State (if needed)     ← NgRx or service-based state
7. Tests                 ← Unit + integration
8. Wire up               ← Connect component ↔ service ↔ state
```

### Anti-Patterns

- ❌ Building all services first, then all components
- ❌ Skipping module boundaries ("just put it in AppModule")
- ❌ Writing tests after the entire feature is done
- ❌ Creating components without routes (orphan components)

### Correct Pattern

- ✅ Build vertically: one feature slice at a time (module → component → service → test)
- ✅ Lazy-load every feature module from the start
- ✅ Write tests alongside component/service creation
- ✅ Keep AppModule lean — only bootstrap component and CoreModule

---

## Git Lifecycle (Required)

Follow `general/git/agentic-workflow.md` throughout the project:

### 1. Init (before any code)

`ng new` → verify `.gitignore` → `git commit -m "chore: initial Angular scaffold"`

### 2. Branch per feature module

`git checkout -b feature/<module-name>`

- One branch per feature module or significant task
- Agent commits freely on feature branches
- Never commit directly to main

### 3. Commit frequently

- Commit after each component, service, or test
- Use conventional commit messages: `feat(dashboard): add summary widget`
- Detailed messages on branches — they tell the story

### 4. Squash merge to main

- After user review/approval only
- `git merge --squash feature/<module-name>` → single summary commit on main
- Delete the feature branch after merge

### 5. Tag milestones

- Tag on main after significant features: `git tag -a v0.1.0 -m "Milestone: dashboard module"`
- Tag before deployments
- Push tags: `git push origin --tags`

---

## Development Checklist

### Before Starting

- [ ] Angular CLI installed and project scaffolded
- [ ] Folder structure follows core/shared/features pattern
- [ ] Environment files configured
- [ ] Proxy config set up (if API backend)
- [ ] Dev server running (`ng serve`)

### During Development — Angular Specific

- [ ] Components use `OnPush` change detection strategy
- [ ] Services use `providedIn: 'root'` unless component-scoped
- [ ] Subscriptions cleaned up (`takeUntilDestroyed`, `async` pipe, or explicit unsubscribe)
- [ ] Feature modules are lazy-loaded via `loadChildren`
- [ ] No direct DOM manipulation — use Angular APIs
- [ ] Complex forms use Reactive Forms (`FormBuilder`, `FormGroup`)
- [ ] `HttpClient` used for all HTTP requests (not `fetch`/`XMLHttpRequest`)
- [ ] HTTP interceptors handle auth tokens and error responses
- [ ] `trackBy` used with `*ngFor` (or `@for` `track` expression [v17+])
- [ ] No logic in templates — use pipes, computed signals [v16+], or component methods sparingly
- [ ] Shared components live in `SharedModule` (not feature modules)
- [ ] `CoreModule` imported only in `AppModule`

### During Development — General

- [ ] Using flat BEM for CSS (SCSS)
- [ ] Forms have proper labels and ARIA attributes
- [ ] Interactive elements are keyboard accessible
- [ ] Error states have visual + text indicators

### Before Deployment

- [ ] `ng build --configuration production` succeeds
- [ ] No compiler warnings or errors
- [ ] Bundle size within budget (check `angular.json` budgets)
- [ ] No console errors in production build
- [ ] Keyboard navigation works across all routes
- [ ] Tested in Chrome, Safari, Firefox

---

## Quick Reference

| Task                     | Rule File                                             |
| ------------------------ | ----------------------------------------------------- |
| Module organization      | `discipline/web-ui/angular/modules.md`                |
| Project structure        | `discipline/web-ui/angular/architecture.md`           |
| Service patterns         | `discipline/web-ui/angular/services.md`               |
| DI configuration         | `discipline/web-ui/angular/dependency-injection.md`   |
| RxJS patterns            | `discipline/web-ui/angular/rxjs.md`                   |
| Signals [v16+]           | `discipline/web-ui/angular/signals.md`                |
| State management         | `discipline/web-ui/angular/ngrx.md`                   |
| Template syntax          | `discipline/web-ui/angular/templates.md`              |
| Routing & lazy loading   | `discipline/web-ui/angular/routing.md`                |
| Performance optimization | `discipline/web-ui/angular/performance.md`            |
| Security                 | `discipline/web-ui/angular/security.md`               |
| Testing                  | `discipline/web-ui/angular/testing.md`                |
| Debugging                | `discipline/web-ui/angular/debugging.md`              |
| Third-party integrations | `discipline/web-ui/angular/third-party.md`            |
| Linting                  | `discipline/web-ui/angular/linting.md`                |
| Architecture playbook    | `discipline/web-ui/angular/playbooks/architecture.md` |
| Performance playbook     | `discipline/web-ui/angular/playbooks/performance.md`  |
| Async error handling     | `core/01-precision-contracts.md`                      |
| Accessibility            | `discipline/web-ui/accessibility.md`                  |

---

## Difference from Vanilla Internal

| Aspect               | Vanilla Internal             | Angular Internal                                          |
| -------------------- | ---------------------------- | --------------------------------------------------------- |
| **Build order**      | HTML → CSS → JS              | Component-driven (template + logic + style per component) |
| **Project setup**    | Manual `package.json` + Vite | Angular CLI (`ng new`)                                    |
| **Folder structure** | `public/src/css/js`          | Feature-based (`core/shared/features/`)                   |
| **Testing**          | Vitest                       | Jasmine + Karma (v15) or Jest/Vitest                      |
| **Linting**          | ESLint core                  | ESLint + angular-eslint                                   |
| **State management** | Plain JS                     | Services, NgRx, or Signals [v16+]                         |
| **Routing**          | Manual (hash/history)        | Angular Router with lazy loading                          |
| **Checklist**        | HTML/CSS/JS checks           | Component, DI, RxJS, subscription, perf checks            |

---

## See Also

- `angular-public.md` — For public Angular sites (adds SSR, SEO, stricter security)
- `angular-business.md` — For enterprise Angular (adds stage gates, QA)
- `vanilla-internal.md` — Vanilla equivalent
- `../rules/discipline/web-ui/angular/README.md` — Angular discipline overview
- `../rules/discipline/web-ui/angular/playbooks/architecture.md` — Architecture decisions
- `../README.md` — Workflow router
