# React Playbook — Architecture

End-to-end guide for architecting large React applications.

→ `cs/architecture/`

---

## Step 1: Define Project Scope

| Question | If Yes | If No |
|----------|--------|-------|
| Multiple teams? | Monorepo with Nx/Turborepo | Standard Vite project |
| Shared component library? | Extract to `packages/ui` | Keep in `src/shared/` |
| Multiple apps? | Monorepo with shared libs | Single app |
| Micro-frontends needed? | Module Federation / single-spa | Monolith |

---

## Step 2: Choose Project Structure

### Standard App (Recommended Default)

```
src/
├── app/                    ← App shell (providers, router, root)
├── features/               ← Feature modules (self-contained)
│   ├── auth/
│   ├── dashboard/
│   ├── users/
│   └── settings/
├── shared/                 ← Cross-feature shared code
│   ├── components/         ← Reusable UI (Button, Modal, Input)
│   ├── hooks/              ← Shared hooks (useDebounce, useMediaQuery)
│   ├── utils/              ← Pure utilities (formatDate, validators)
│   ├── types/              ← Shared TypeScript types
│   └── constants/          ← App-wide constants
├── services/               ← API layer (fetch wrappers, API clients)
├── assets/                 ← Static files
└── styles/                 ← Global styles, theme tokens
```

### Nx Monorepo

```
my-org/
├── apps/
│   ├── web/                ← Main app
│   ├── admin/              ← Admin app
│   └── storybook/          ← Component showcase
├── libs/
│   ├── shared/
│   │   ├── ui/             ← Shared component library
│   │   ├── utils/          ← Shared utilities
│   │   └── types/          ← Shared types
│   ├── feature/
│   │   ├── auth/           ← Auth feature (used by web + admin)
│   │   └── users/          ← Users feature
│   └── data-access/
│       └── api/            ← Shared API client
├── nx.json
└── tsconfig.base.json
```

---

## Step 3: State Management Decision Tree

```
What kind of state?
│
├── Server data (API responses)?
│   └── TanStack Query
│
├── URL state (filters, pagination)?
│   └── React Router (useSearchParams)
│
├── Form state?
│   └── React Hook Form / Formik (complex) or useState (simple)
│
├── Used by 1-2 nearby components?
│   └── useState / useReducer (keep it local)
│
├── Used across distant components, changes infrequently?
│   └── React Context (theme, auth, locale)
│
├── Used across many components, changes frequently?
│   ├── Simple store → Zustand
│   ├── Derived-heavy → Jotai
│   └── Complex workflows → Redux Toolkit
│
└── Shared with non-React code?
    └── Zustand (works outside React)
```

### Implementation Order

1. Start with `useState` everywhere
2. Lift to parent when siblings need shared state
3. Add Context for infrequent global values (theme, auth)
4. Add TanStack Query when API calls appear
5. Add Zustand/Redux only when Context performance suffers or logic is complex

---

## Step 4: Feature Module Template

Each feature follows a consistent structure:

```
features/users/
├── components/
│   ├── UserCard.tsx
│   ├── UserCard.test.tsx
│   ├── UserCard.module.css
│   ├── UserList.tsx
│   ├── UserList.test.tsx
│   └── UserForm.tsx
├── hooks/
│   ├── useUsers.ts           ← Feature-specific hooks
│   ├── useUsers.test.ts
│   └── useUserFilters.ts
├── services/
│   └── usersApi.ts           ← API calls for this feature
├── types.ts                  ← Feature types
├── constants.ts              ← Feature constants
└── index.ts                  ← Public barrel export
```

### Barrel Export Rules

```typescript
// features/users/index.ts — PUBLIC API ONLY
export { UserCard } from './components/UserCard';
export { UserList } from './components/UserList';
export { useUsers } from './hooks/useUsers';
export type { User, UserFilters } from './types';

// Internal components/hooks NOT exported
// Other features import from barrel: import { UserCard } from '@/features/users'
```

---

## Step 5: API Layer

### Centralized API Client

```typescript
// services/api.ts
const BASE_URL = import.meta.env.VITE_API_URL;

class ApiError extends Error {
  constructor(public status: number, message: string) {
    super(message);
    this.name = 'ApiError';
  }
}

async function request<T>(path: string, options?: RequestInit): Promise<T> {
  const response = await fetch(`${BASE_URL}${path}`, {
    headers: {
      'Content-Type': 'application/json',
      ...getAuthHeaders(),
      ...options?.headers,
    },
    ...options,
  });

  if (!response.ok) {
    throw new ApiError(response.status, await response.text());
  }

  return response.json();
}

export const api = {
  get: <T>(path: string) => request<T>(path),
  post: <T>(path: string, data: unknown) =>
    request<T>(path, { method: 'POST', body: JSON.stringify(data) }),
  put: <T>(path: string, data: unknown) =>
    request<T>(path, { method: 'PUT', body: JSON.stringify(data) }),
  patch: <T>(path: string, data: unknown) =>
    request<T>(path, { method: 'PATCH', body: JSON.stringify(data) }),
  delete: <T>(path: string) =>
    request<T>(path, { method: 'DELETE' }),
};
```

### Feature API Modules

```typescript
// features/users/services/usersApi.ts
import { api } from '@/services/api';
import type { User, CreateUserDto } from '../types';

export const usersApi = {
  getAll: () => api.get<User[]>('/users'),
  getById: (id: string) => api.get<User>(`/users/${id}`),
  create: (data: CreateUserDto) => api.post<User>('/users', data),
  update: (id: string, data: Partial<User>) => api.patch<User>(`/users/${id}`, data),
  delete: (id: string) => api.delete<void>(`/users/${id}`),
};
```

---

## Step 6: Auth Architecture

```
┌─────────────────────────────────┐
│         AuthProvider            │  Context: user, token, login, logout
├─────────────────────────────────┤
│         AuthGuard               │  Layout route: redirects if !user
├─────────────────────────────────┤
│         API Client              │  Attaches Bearer token to requests
├─────────────────────────────────┤
│         Token Refresh           │  Auto-refresh before expiry
└─────────────────────────────────┘
```

### Implementation Order

1. `AuthProvider` with `useAuth()` hook
2. `AuthGuard` layout route
3. API client reads token from auth context
4. Token refresh logic in AuthProvider useEffect
5. Role-based guards (RequireRole component)

---

## Step 7: When to Extract Libraries

| Signal | Action |
|--------|--------|
| 3+ features use the same component | Move to `shared/components/` |
| 2+ apps use the same code | Extract to monorepo lib |
| Component is design-system quality | Extract to `packages/ui` |
| Utility is framework-agnostic | Extract to `packages/utils` |
| Logic could be used in non-React | Extract to plain TypeScript package |

---

## Step 8: Real-Time Data Patterns

| Pattern | Tool | When |
|---------|------|------|
| Polling | TanStack Query `refetchInterval` | Low-frequency updates (30s+) |
| WebSocket | Custom hook + RxJS or native | Live data (chat, prices) |
| Server-Sent Events | Custom hook + EventSource | Server push, no client messages |
| Optimistic updates | TanStack Query `onMutate` | Instant UI feedback |

---

## Step 9: Micro-Frontend Checklist

Only pursue if: multiple teams, independent deploy, or tech diversity.

- [ ] Shared shell app (routing, auth, layout)
- [ ] Module Federation or single-spa configured
- [ ] Shared dependencies deduplicated (React, React DOM)
- [ ] Consistent design tokens across micro-frontends
- [ ] Shared auth (SSO / shared cookie / token)
- [ ] Error boundaries per micro-frontend
- [ ] Independent CI/CD per micro-frontend
- [ ] E2E tests spanning micro-frontends
- [ ] Performance budget per micro-frontend

---

## Architecture Checklist

- [ ] Feature-based folder structure
- [ ] Barrel exports for each feature
- [ ] Path aliases configured (`@/`, `@features/`, `@shared/`)
- [ ] State management chosen per category (server, client, URL, form)
- [ ] API layer centralized with typed client
- [ ] Auth architecture defined (provider → guard → API)
- [ ] Dependency flow: UI → Features → Data Access → Utils
- [ ] No cross-feature direct imports
- [ ] Monorepo boundaries enforced (if applicable)
- [ ] Error boundaries at route and section level

---

## See Also

- `../architecture.md` — Project structure details
- `../state-management.md` — State solution comparison
- `../routing.md` — Route architecture
- `../security.md` — Auth patterns
- `../data-fetching.md` — API layer patterns
- `../rxjs.md` — Real-time data with RxJS
- `../../../cs/architecture/clean-architecture.md` — Dependency rule
