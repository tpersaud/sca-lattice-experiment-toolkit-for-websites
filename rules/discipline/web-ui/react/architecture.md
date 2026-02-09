# React — Architecture

Project structure, feature-based organization, monorepos, and micro-frontends.

→ `cs/architecture/clean-architecture.md`

---

## Agentic Project Scaffolding

### Non-Interactive Setup

Vite's `create` command is interactive by default. Use `--template` to bypass all prompts:

```bash
# ✅ Fully non-interactive — no prompts
npm create vite@latest my-app -- --template react-ts

# With deferred install (modify package.json first, then install)
npm create vite@latest my-app -- --template react-ts
cd my-app
# ... edit package.json to add dependencies ...
npm install
```

> **Why `--template react-ts`?** Bypasses the framework and variant prompts. Use `react-ts` for TypeScript (recommended) or `react` for plain JavaScript. Other templates: `react-swc-ts` (SWC compiler, faster builds).

### Clean Up Default Scaffold

Vite scaffolds demo content that should be removed before real development:

```bash
# Files to delete
rm src/App.css              # Default component styles (replace with your styling approach)
rm src/index.css            # Default global styles (replace with your reset/global CSS)
rm src/assets/react.svg     # Default React logo
rm public/vite.svg          # Default Vite logo

# Files to replace (clear demo content, keep the file)
# src/App.tsx        → Replace with your root component
# src/main.tsx       → Keep, but remove default CSS import if replacing
```

**Replace `src/App.tsx`** with a clean starting point:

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

**Replace `src/main.tsx`** (remove default CSS import):

```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';
import './styles/global.css'; // Your global styles (create this)

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

> **Agentic rule:** Always clean up the default scaffold before creating feature code. Leftover demo files cause confusion and pollute the project.

---

## Project Structure

### Feature-Based (Recommended)

Organize by **feature**, not by type. Each feature folder is self-contained.

```
src/
├── app/                          ← App shell
│   ├── App.tsx                   ← Root component
│   ├── router.tsx                ← Route definitions
│   └── providers.tsx             ← Global providers (theme, auth, query)
├── features/                     ← Feature modules
│   ├── auth/
│   │   ├── components/
│   │   │   ├── LoginForm.tsx
│   │   │   └── LoginForm.test.tsx
│   │   ├── hooks/
│   │   │   └── useAuth.ts
│   │   ├── services/
│   │   │   └── authApi.ts
│   │   ├── types.ts
│   │   └── index.ts              ← Barrel export
│   ├── users/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types.ts
│   │   └── index.ts
│   └── dashboard/
│       ├── components/
│       ├── hooks/
│       └── index.ts
├── shared/                       ← Cross-feature utilities
│   ├── components/               ← Reusable UI (Button, Modal, etc.)
│   ├── hooks/                    ← Shared hooks (useDebounce, useLocalStorage)
│   ├── utils/                    ← Pure utility functions
│   ├── types/                    ← Shared TypeScript types
│   └── constants/                ← App-wide constants
├── assets/                       ← Static files (images, fonts)
└── styles/                       ← Global styles, theme, variables
```

### Why Feature-Based?

| Aspect              | Type-based (`components/`, `hooks/`, `services/`) | Feature-based           |
| ------------------- | ------------------------------------------------- | ----------------------- |
| **Locality**        | Related files scattered                           | Related files together  |
| **Discoverability** | "Where's the auth hook?"                          | `features/auth/hooks/`  |
| **Deletability**    | Remove feature = hunt across folders              | Delete one folder       |
| **Scale**           | Folders grow unbounded                            | Features stay contained |
| **Team ownership**  | Unclear boundaries                                | Feature = team boundary |

### Co-location Rule

Test, style, and story files live next to their component:

```
UserCard/
├── UserCard.tsx
├── UserCard.test.tsx
├── UserCard.module.css
└── UserCard.stories.tsx     ← Optional (Storybook)
```

---

## Barrel Exports

Each feature exposes a **public API** via `index.ts`:

```typescript
// features/users/index.ts
export { UserCard } from './components/UserCard';
export { UserList } from './components/UserList';
export { useUsers } from './hooks/useUsers';
export type { User, UserFilters } from './types';
```

### Rules

- **Only import from barrel** — `import { UserCard } from '@/features/users'`
- **Never reach into internals** — `import { UserCard } from '@/features/users/components/UserCard'` ❌
- **Barrel re-exports public API only** — internal helpers stay private

### Path Aliases

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@features/*": ["src/features/*"],
      "@shared/*": ["src/shared/*"]
    }
  }
}
```

---

## Layered Architecture

```
┌─────────────────────────────────┐
│           UI Layer              │  Components, pages, layouts
├─────────────────────────────────┤
│         Feature Layer           │  Feature-specific hooks, state
├─────────────────────────────────┤
│       Data Access Layer         │  API calls, TanStack Query, Redux
├─────────────────────────────────┤
│         Utility Layer           │  Pure functions, formatters, validators
└─────────────────────────────────┘
```

### Dependency Rule

Dependencies flow **downward only**:

- UI → Features → Data Access → Utilities ✅
- Utilities → Features ❌
- Data Access → UI ❌

```typescript
// ✅ Feature hook uses data access
function useUsers() {
  return useQuery({ queryKey: ['users'], queryFn: fetchUsers });
}

// ✅ UI component uses feature hook
function UserList() {
  const { data: users } = useUsers();
  return <ul>{users?.map(u => <UserCard key={u.id} user={u} />)}</ul>;
}

// ❌ Data access importing UI components
import { UserCard } from '../components/UserCard'; // WRONG
```

---

## Atomic Design (Optional)

For design-system-heavy projects:

```
src/shared/components/
├── atoms/          ← Button, Input, Label, Icon
├── molecules/      ← SearchInput (Label + Input + Button)
├── organisms/      ← Header (Logo + Nav + SearchInput + Avatar)
├── templates/      ← PageLayout (Header + Sidebar + Content)
└── pages/          ← DashboardPage (template + data)
```

Use when building a component library or design system. For typical feature work, feature-based is simpler.

---

## Monorepo

### Nx

```
my-org/
├── apps/
│   ├── web/                  ← Main React app
│   ├── admin/                ← Admin React app
│   └── api/                  ← Backend
├── libs/
│   ├── shared/ui/            ← Shared component library
│   ├── shared/utils/         ← Shared utilities
│   ├── feature/auth/         ← Shared auth feature
│   └── data-access/api/      ← Shared API client
├── nx.json
└── tsconfig.base.json
```

```bash
# Generate library
npx nx g @nx/react:library shared-ui --directory=libs/shared/ui

# Enforce module boundaries
// nx.json or .eslintrc — @nx/enforce-module-boundaries
```

### Turborepo

```
my-org/
├── apps/
│   ├── web/
│   └── admin/
├── packages/
│   ├── ui/                   ← Shared components
│   ├── config/               ← Shared tsconfig, eslint
│   └── utils/                ← Shared utilities
├── turbo.json
└── package.json
```

### When to Use Monorepo

| Scenario                           | Monorepo?                  |
| ---------------------------------- | -------------------------- |
| Single app, small team             | No — standard Vite project |
| Multiple apps sharing code         | Yes                        |
| Component library + consuming apps | Yes                        |
| Micro-frontends                    | Yes (Nx recommended)       |
| Large team with clear ownership    | Yes (enforce boundaries)   |

---

## Micro-Frontends

### Module Federation (webpack 5)

```javascript
// Host app — webpack.config.js
new ModuleFederationPlugin({
  name: 'host',
  remotes: {
    dashboard: 'dashboard@http://localhost:3001/remoteEntry.js',
    settings: 'settings@http://localhost:3002/remoteEntry.js',
  },
});

// Remote app — webpack.config.js
new ModuleFederationPlugin({
  name: 'dashboard',
  filename: 'remoteEntry.js',
  exposes: {
    './DashboardApp': './src/App',
  },
});
```

```tsx
// Host consuming remote
const DashboardApp = React.lazy(() => import('dashboard/DashboardApp'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <DashboardApp />
    </Suspense>
  );
}
```

### single-spa

Framework-agnostic micro-frontend orchestrator. Useful when mixing React + Angular during migration.

```javascript
// root-config.js
registerApplication({
  name: '@org/dashboard',
  app: () => System.import('@org/dashboard'),
  activeWhen: ['/dashboard'],
});
```

### When to Use Micro-Frontends

- **Multiple teams** owning different sections
- **Independent deployment** per feature
- **Technology diversity** (React + Angular coexistence during migration)
- **NOT** for small teams or single-product apps (overhead isn't worth it)

---

## Decision Matrix

| Question                     | If Yes                            | If No                 |
| ---------------------------- | --------------------------------- | --------------------- |
| Multiple apps sharing code?  | Monorepo (Nx/Turborepo)           | Standard Vite project |
| Need independent deployment? | Micro-frontends                   | Monorepo or monolith  |
| Design system?               | Atomic design + component library | Feature-based only    |
| Multiple teams?              | Enforce module boundaries         | Lighter structure OK  |
| Migration (Angular + React)? | single-spa or Module Federation   | Standard React        |

---

## Checklist

- [ ] Feature-based folder structure
- [ ] Barrel exports for each feature
- [ ] Path aliases configured
- [ ] Dependencies flow downward only
- [ ] No cross-feature direct imports (use shared/ or barrel)
- [ ] Co-located tests and styles
- [ ] Monorepo boundaries enforced (if applicable)

---

## See Also

- `hooks.md` — Custom hooks as feature boundary
- `routing.md` — Route-level code splitting
- `performance.md` — Bundle splitting strategies
- `../../cs/architecture/clean-architecture.md` — Dependency rule theory
- `../../cs/architecture/dependency-injection.md` — DI via Context/composition
- `playbooks/architecture.md` — End-to-end architecture guide
