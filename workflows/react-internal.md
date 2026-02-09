# React Internal Workflow

Workflow for building internal React applications — dashboards, admin tools, internal portals.

---

## When to Use

- Internal tools, dashboards, admin panels
- No public SEO requirements
- Known user base (employees, team members)
- Vite + React project (React 19)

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

### 4. React Discipline (Full Load Order)

```
discipline/web-ui/react/architecture.md       ← How React projects are structured
discipline/web-ui/react/hooks.md              ← Core React primitive
discipline/web-ui/react/props-and-state.md    ← Data flow patterns
discipline/web-ui/react/state-management.md   ← External state solutions
discipline/web-ui/react/redux.md              ← Redux Toolkit (if used)
discipline/web-ui/react/mobx.md               ← MobX (if used)
discipline/web-ui/react/data-fetching.md      ← Server state (Fetch/Axios + TanStack Query)
discipline/web-ui/react/routing.md            ← React Router v7
discipline/web-ui/react/styling.md            ← CSS approach
discipline/web-ui/react/performance.md        ← Optimization
discipline/web-ui/react/security.md           ← Protection
discipline/web-ui/react/testing.md            ← Verification
discipline/web-ui/react/rxjs.md               ← RxJS integration (if used)
discipline/web-ui/react/debugging.md          ← Troubleshooting
discipline/web-ui/react/linting.md            ← Code quality
discipline/web-ui/react/best-practices.md     ← Style guide (reference anytime)
discipline/web-ui/react/playbooks/*           ← End-to-end guides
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
tooling/linting/eslint/react.md    ← React ESLint configuration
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
tooling/scaffolds/frontend/react.md               ← React scaffold
tooling/scaffolds/backend/{detected-backend}.md    ← Backend scaffold
```

---

## Frontend Detection

This workflow assumes React. If the prompt does not indicate React, redirect:

| Prompt signals                                    | Frontend | Redirect to             |
| ------------------------------------------------- | -------- | ----------------------- |
| "vanilla", "plain HTML", "no framework"           | vanilla  | `vanilla-internal.md`   |
| "Angular", "ng" (or Angular project detected)     | angular  | `angular-internal.md`   |
| "React", "JSX", "TSX" (or React project detected) | react    | **This workflow**       |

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

### Vite + React (Non-Interactive)

```bash
# New project — fully non-interactive
npm create vite@latest <project-name> -- --template react-ts

# With deferred install (modify package.json first, then install)
npm create vite@latest <project-name> -- --template react-ts
cd <project-name>
# ... edit package.json to add dependencies ...
npm install
```

> **Why `--template react-ts`?** Bypasses all interactive prompts — required for agentic workflows. Use `react-ts` for TypeScript (recommended) or `react-swc-ts` for SWC compiler (faster builds).

### Clean Up Default Scaffold

Vite scaffolds demo content that must be removed before development:

```bash
# Delete default assets
rm src/App.css
rm src/index.css
rm src/assets/react.svg
rm public/vite.svg
```

Replace `src/App.tsx`:

```tsx
function App() {
  return (
    <div>
      <h1>App</h1>
    </div>
  );
}

export default App;
```

Replace `src/main.tsx`:

```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

### Install Core Dependencies

```bash
# Routing
npm install react-router-dom

# Data fetching
npm install @tanstack/react-query

# Testing
npm install -D vitest @testing-library/react @testing-library/jest-dom \
  @testing-library/user-event jsdom

# Linting (do NOT use npx eslint --init — it's interactive)
npm install -D eslint @eslint/js typescript-eslint \
  eslint-plugin-react eslint-plugin-react-hooks \
  eslint-plugin-jsx-a11y eslint-plugin-react-refresh \
  eslint-config-prettier prettier
```

### Vite Configuration

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@features': path.resolve(__dirname, './src/features'),
      '@shared': path.resolve(__dirname, './src/shared'),
    },
  },
});
```

### TypeScript Path Aliases

```json
// tsconfig.app.json — add to compilerOptions
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@features/*": ["./src/features/*"],
      "@shared/*": ["./src/shared/*"]
    }
  }
}
```

### Proxy Configuration (API Dev Server)

```typescript
// vite.config.ts — add to defineConfig
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:3000',
        changeOrigin: true,
      },
    },
  },
});
```

### Environment Configuration

```bash
# .env (development — committed)
VITE_API_URL=http://localhost:3000/api

# .env.local (secrets — gitignored)
VITE_API_KEY=your-key-here
```

```typescript
// Usage in code
const apiUrl = import.meta.env.VITE_API_URL;
```

> **Note:** Only variables prefixed with `VITE_` are exposed to client code. Never put secrets in `VITE_` variables — they end up in the bundle.

---

## Folder Structure

```
src/
├── app/                          ← App shell
│   ├── App.tsx                   ← Root component
│   ├── providers.tsx             ← QueryClientProvider, RouterProvider, etc.
│   └── router.tsx                ← Route definitions
├── features/                     ← Feature modules (self-contained)
│   ├── dashboard/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types.ts
│   │   └── index.ts              ← Barrel export
│   ├── users/
│   └── settings/
├── shared/                       ← Cross-feature shared code
│   ├── components/               ← Reusable UI (Button, Modal, Input)
│   ├── hooks/                    ← Shared hooks (useDebounce, useMediaQuery)
│   ├── utils/                    ← Pure utilities (formatDate, validators)
│   ├── types/                    ← Shared TypeScript types
│   └── constants/                ← App-wide constants
├── services/                     ← API layer (fetch/Axios wrappers)
│   └── api.ts                    ← Typed API client
├── assets/                       ← Static files (images, fonts)
└── styles/                       ← Global styles, theme tokens
    └── global.css
```

---

## Build Order

React projects are **component-driven** — not HTML → CSS → JS like vanilla projects.

### Recommended Sequence

```
1. App shell             ← Providers, router, layout
2. Route configuration   ← Define routes with React Router
3. Feature folder        ← Create feature directory structure
4. Component scaffold    ← Build the UI (JSX + hooks)
5. Custom hooks          ← Extract reusable logic
6. API layer             ← Data access with TanStack Query
7. State (if needed)     ← Context, Zustand, or Redux (only when required)
8. Tests                 ← Unit + integration (alongside development)
```

### Anti-Patterns

- ❌ Building all hooks/services first, then all components
- ❌ Adding state management before you need it (start with `useState`)
- ❌ Writing tests after the entire feature is done
- ❌ Creating components without routes (orphan components)
- ❌ Prop drilling across 3+ levels (use Context or state management)

### Correct Pattern

- ✅ Build vertically: one feature slice at a time (route → component → hook → test)
- ✅ Lazy-load every route from the start (`React.lazy`)
- ✅ Write tests alongside component/hook creation
- ✅ Keep App.tsx lean — only providers and router
- ✅ Start with `useState`, upgrade to Context/Zustand only when needed

---

## Git Lifecycle (Required)

Follow `general/git/agentic-workflow.md` throughout the project:

### 1. Init (before any code)

Vite scaffold → clean up defaults → `git commit -m "chore: initial React scaffold"`

### 2. Branch per feature

`git checkout -b feature/<feature-name>`

- One branch per feature or significant task
- Agent commits freely on feature branches
- Never commit directly to main

### 3. Commit frequently

- Commit after each component, hook, or test
- Use conventional commit messages: `feat(dashboard): add summary widget`
- Detailed messages on branches — they tell the story

### 4. Squash merge to main

- After user review/approval only
- `git merge --squash feature/<feature-name>` → single summary commit on main
- Delete the feature branch after merge

### 5. Tag milestones

- Tag on main after significant features: `git tag -a v0.1.0 -m "Milestone: dashboard feature"`
- Tag before deployments
- Push tags: `git push origin --tags`

---

## Development Checklist

### Before Starting

- [ ] Vite + React project scaffolded (`--template react-ts`)
- [ ] Default scaffold cleaned up (demo files removed)
- [ ] Folder structure follows `app/features/shared/services` pattern
- [ ] Path aliases configured (`@/`, `@features/`, `@shared/`)
- [ ] Environment files configured (`.env`, `.env.local`)
- [ ] Dev server running (`npm run dev`)

### During Development — React Specific

- [ ] All components are functional (no class components)
- [ ] Hooks follow rules of hooks (top-level only, React functions only)
- [ ] State is colocated (local first, lift only when needed)
- [ ] Server state managed with TanStack Query (not `useState` + `useEffect`)
- [ ] `useEffect` cleanup functions handle subscriptions and timers
- [ ] No stale closures (dependencies array correct)
- [ ] No unnecessary re-renders (verified with React Profiler when needed)
- [ ] Props are typed with TypeScript interfaces
- [ ] No prop drilling past 2 levels — use Context or state management
- [ ] Components are small and focused (< 150 lines as guideline)
- [ ] Custom hooks extract reusable logic
- [ ] Error boundaries wrap route-level and section-level components
- [ ] Loading states handled (Suspense fallbacks or conditional rendering)

### During Development — General

- [ ] Using consistent CSS approach (CSS Modules, Tailwind, or CSS-in-JS)
- [ ] Forms have proper labels and ARIA attributes
- [ ] Interactive elements are keyboard accessible
- [ ] Error states have visual + text indicators

### Before Deployment

- [ ] `npm run build` succeeds with no errors
- [ ] No TypeScript errors (`npx tsc --noEmit`)
- [ ] ESLint passes (`npx eslint .`)
- [ ] Bundle size reasonable (check with `npx vite-bundle-visualizer`)
- [ ] No console errors in production build
- [ ] Keyboard navigation works across all routes
- [ ] Tested in Chrome, Safari, Firefox

---

## Quick Reference

| Task                      | Rule File                                           |
| ------------------------- | --------------------------------------------------- |
| Project structure         | `discipline/web-ui/react/architecture.md`           |
| Hook patterns             | `discipline/web-ui/react/hooks.md`                  |
| Props and data flow       | `discipline/web-ui/react/props-and-state.md`        |
| State management          | `discipline/web-ui/react/state-management.md`       |
| Redux Toolkit             | `discipline/web-ui/react/redux.md`                  |
| MobX                      | `discipline/web-ui/react/mobx.md`                   |
| Data fetching             | `discipline/web-ui/react/data-fetching.md`          |
| Routing & lazy loading    | `discipline/web-ui/react/routing.md`                |
| Styling approach          | `discipline/web-ui/react/styling.md`                |
| Performance optimization  | `discipline/web-ui/react/performance.md`            |
| Security                  | `discipline/web-ui/react/security.md`               |
| Testing                   | `discipline/web-ui/react/testing.md`                |
| Debugging                 | `discipline/web-ui/react/debugging.md`              |
| RxJS integration          | `discipline/web-ui/react/rxjs.md`                   |
| Linting                   | `discipline/web-ui/react/linting.md`                |
| Architecture playbook     | `discipline/web-ui/react/playbooks/architecture.md` |
| Performance playbook      | `discipline/web-ui/react/playbooks/performance.md`  |
| Async error handling      | `core/01-precision-contracts.md`                    |
| Accessibility             | `discipline/web-ui/accessibility.md`                |

---

## Difference from Vanilla Internal

| Aspect               | Vanilla Internal             | React Internal                                    |
| -------------------- | ---------------------------- | ------------------------------------------------- |
| **Build order**      | HTML → CSS → JS              | Component-driven (JSX + hooks + style per component) |
| **Project setup**    | Manual `package.json` + Vite | Vite scaffold (`--template react-ts`)             |
| **Folder structure** | `public/src/css/js`          | Feature-based (`app/features/shared/services/`)   |
| **Testing**          | Vitest                       | Vitest + React Testing Library                    |
| **Linting**          | ESLint core                  | ESLint + react/react-hooks/jsx-a11y plugins       |
| **State management** | Plain JS                     | useState, Context, Zustand, Redux, TanStack Query |
| **Routing**          | Manual (hash/history)        | React Router v7 with lazy loading                 |
| **Checklist**        | HTML/CSS/JS checks           | Hook, state, render, performance checks           |

---

## See Also

- `react-public.md` — For public React sites (adds SSR, SEO, stricter security)
- `react-business.md` — For enterprise React (adds stage gates, QA)
- `vanilla-internal.md` — Vanilla equivalent
- `angular-internal.md` — Angular equivalent
- `../rules/discipline/web-ui/react/README.md` — React discipline overview
- `../rules/discipline/web-ui/react/playbooks/architecture.md` — Architecture decisions
- `../README.md` — Workflow router
