# Shared Libraries

Extracting framework-agnostic code: models, business logic, utilities, validation, and monorepo strategies.

→ `cs/architecture/clean-architecture.md`, `cs/architecture/hexagonal.md`

---

## Why Extract Shared Code?

Before migrating UI, extract everything that **doesn't depend on a framework**. This code:

- Works in both Angular and React without changes
- Reduces migration scope (less to rewrite)
- Prevents divergence (single source of truth)
- Proves clean architecture boundaries exist

---

## What to Extract

| Layer                | Examples                                         | Framework Dependency?    | Extract?  |
| -------------------- | ------------------------------------------------ | ------------------------ | --------- |
| **Types / Models**   | User, Order, Product interfaces                  | No                       | ✅ Always |
| **Validation**       | Email format, password rules, form schemas       | No                       | ✅ Always |
| **Business Logic**   | Price calculation, eligibility rules, transforms | No                       | ✅ Always |
| **API Contracts**    | Request/response types, endpoint definitions     | No                       | ✅ Always |
| **Utilities**        | formatDate, debounce, deepClone, slugify         | No                       | ✅ Always |
| **Constants**        | Enums, config values, error codes                | No                       | ✅ Always |
| **Auth Logic**       | Token parsing, role checks, permission logic     | No                       | ✅ Yes    |
| **State Logic**      | Reducers (pure functions), selectors             | Minimal                  | ⚠️ Maybe  |
| **API Client**       | Fetch/Axios wrapper, interceptors                | Minimal                  | ⚠️ Maybe  |
| **UI Components**    | Buttons, forms, modals                           | Yes (framework-specific) | ❌ No     |
| **Hooks / Services** | useAuth, AuthService                             | Yes (framework-specific) | ❌ No     |

---

## Package Structure

### Monorepo with Shared Packages

```
my-org/
├── apps/
│   ├── angular-app/           ← Legacy Angular application
│   └── react-app/             ← New React application
├── packages/
│   ├── types/                 ← Shared TypeScript types
│   │   ├── src/
│   │   │   ├── user.ts
│   │   │   ├── order.ts
│   │   │   └── index.ts
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── validation/            ← Shared validation rules
│   │   ├── src/
│   │   │   ├── schemas.ts
│   │   │   ├── validators.ts
│   │   │   └── index.ts
│   │   └── package.json
│   ├── utils/                 ← Shared utilities
│   │   ├── src/
│   │   │   ├── date.ts
│   │   │   ├── string.ts
│   │   │   ├── array.ts
│   │   │   └── index.ts
│   │   └── package.json
│   ├── api-contracts/         ← API types and endpoint definitions
│   │   ├── src/
│   │   │   ├── endpoints.ts
│   │   │   ├── requests.ts
│   │   │   ├── responses.ts
│   │   │   └── index.ts
│   │   └── package.json
│   └── auth/                  ← Shared auth logic
│       ├── src/
│       │   ├── token.ts        ← Parse JWT, check expiry, extract claims
│       │   ├── storage.ts      ← Read/write tokens (cookies + localStorage)
│       │   ├── refresh.ts      ← Token refresh on 401
│       │   ├── permissions.ts  ← isGranted(), hasAny(), hasAll()
│       │   ├── session.ts      ← Session bootstrap (user, tenant, settings)
│       │   └── index.ts
│       └── package.json
├── nx.json                    ← or turborepo.json
├── package.json
└── tsconfig.base.json
```

### Package Rules

1. **No framework imports** — Shared packages must not import from `@angular/*`, `react`, or `react-dom`
2. **Pure TypeScript** — Compiled to ESM, consumed by both apps
3. **Tested independently** — Each package has its own test suite
4. **Versioned or workspace-linked** — Use workspace protocol (`workspace:*`) or publish to private registry

### Auth Package — Service Equivalence

The `packages/auth/` package replaces framework-specific auth services with framework-agnostic functions. Each framework wraps them in its own thin adapter.

| Old Framework Service                             | Shared Package Function                                                | New Framework Consumer                        |
| ------------------------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------- |
| Angular `HttpInterceptor` (attaches Bearer token) | `getAccessToken()`, `isTokenExpired()`                                 | React Axios interceptor                       |
| Token service (cookie/localStorage read/write)    | `storage.ts` — `getAccessToken()`, `setAccessToken()`, `clearTokens()` | Same functions, called from React             |
| Refresh token service (calls `/api/auth/refresh`) | `refresh.ts` — `refreshAccessToken()`                                  | Same function, called from Axios 401 handler  |
| Permission checker (`isGranted()`)                | `permissions.ts` — `isGranted()`, `hasAny()`, `hasAll()`               | React `usePermission()` hook wraps these      |
| Session bootstrap (app initializer)               | `session.ts` — `initializeSession()`                                   | React root-level `await` before render        |
| Logout (clear tokens + redirect)                  | `storage.ts` — `clearTokens()`, `onTokenCleared()`                     | Same + `StorageEvent` for cross-app detection |

> **Full code examples** for each file are in `coexistence.md` → Shared Authentication → Framework-Agnostic Auth Package.

### Auto-Generated API Clients

If the old framework uses a codegen tool (NSwag, OpenAPI Generator, GraphQL Codegen) that outputs clients tied to a specific HTTP library, re-run the codegen targeting the new framework's HTTP library:

| Codegen Tool                 | Old Target                                   | New Target                                | Notes                                         |
| ---------------------------- | -------------------------------------------- | ----------------------------------------- | --------------------------------------------- |
| NSwag                        | Angular `HttpClient` + `Observable`          | Axios + `Promise` or Fetch                | NSwag supports multiple targets natively      |
| OpenAPI Generator            | Angular `HttpClient`                         | `typescript-axios` or `typescript-fetch`  | Change the generator flag                     |
| `openapi-typescript-codegen` | N/A                                          | Axios / Fetch                             | React-friendly alternative                    |
| Orval                        | N/A                                          | TanStack Query hooks                      | Generates React Query hooks from OpenAPI spec |
| GraphQL Codegen              | `@graphql-codegen/typescript-apollo-angular` | `@graphql-codegen/typescript-react-query` | Plugin swap                                   |

**This is a one-time automated effort**, but every consumer file must update from the old return type pattern (e.g., `Observable` → `Promise` or TanStack Query). Plan ~1 week for codegen + consumer updates.

---

## Extraction Examples

### Types / Models

```typescript
// packages/types/src/user.ts
export interface User {
  id: string;
  email: string;
  name: string;
  role: UserRole;
  createdAt: string;
  updatedAt: string;
}

export type UserRole = 'admin' | 'editor' | 'viewer';

export interface CreateUserDto {
  email: string;
  name: string;
  role: UserRole;
}

export interface UpdateUserDto {
  name?: string;
  role?: UserRole;
}
```

Both frameworks import identically:

```typescript
// Angular service
import type { User, CreateUserDto } from '@org/types';

// React hook
import type { User, CreateUserDto } from '@org/types';
```

### Validation

```typescript
// packages/validation/src/schemas.ts
export interface ValidationResult {
  valid: boolean;
  errors: Record<string, string>;
}

export function validateEmail(email: string): string | null {
  const pattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return pattern.test(email) ? null : 'Invalid email format';
}

export function validatePassword(password: string): string | null {
  if (password.length < 8) return 'Password must be at least 8 characters';
  if (!/[A-Z]/.test(password)) return 'Password must contain uppercase letter';
  if (!/[0-9]/.test(password)) return 'Password must contain a number';
  return null;
}

export function validateUser(data: CreateUserDto): ValidationResult {
  const errors: Record<string, string> = {};
  const emailError = validateEmail(data.email);
  if (emailError) errors.email = emailError;
  if (!data.name.trim()) errors.name = 'Name is required';
  return { valid: Object.keys(errors).length === 0, errors };
}
```

### Business Logic

```typescript
// packages/utils/src/pricing.ts
export interface PriceBreakdown {
  subtotal: number;
  tax: number;
  discount: number;
  total: number;
}

export function calculatePrice(
  items: { price: number; quantity: number }[],
  taxRate: number,
  discountPercent: number = 0,
): PriceBreakdown {
  const subtotal = items.reduce(
    (sum, item) => sum + item.price * item.quantity,
    0,
  );
  const discount = subtotal * (discountPercent / 100);
  const taxable = subtotal - discount;
  const tax = taxable * (taxRate / 100);
  const total = taxable + tax;

  return {
    subtotal: Math.round(subtotal * 100) / 100,
    tax: Math.round(tax * 100) / 100,
    discount: Math.round(discount * 100) / 100,
    total: Math.round(total * 100) / 100,
  };
}
```

### API Contracts

```typescript
// packages/api-contracts/src/endpoints.ts
export const API_ENDPOINTS = {
  users: {
    list: '/api/users',
    get: (id: string) => `/api/users/${id}`,
    create: '/api/users',
    update: (id: string) => `/api/users/${id}`,
    delete: (id: string) => `/api/users/${id}`,
  },
  auth: {
    login: '/api/auth/login',
    logout: '/api/auth/logout',
    refresh: '/api/auth/refresh',
  },
} as const;
```

---

## Monorepo Tools

### Nx

```bash
# Create Nx workspace
npx create-nx-workspace@latest my-org --preset=ts
```

```json
// nx.json — enforce dependency constraints
{
  "targetDefaults": {
    "build": { "dependsOn": ["^build"] }
  }
}
```

### Turborepo

```json
// turbo.json
{
  "pipeline": {
    "build": { "dependsOn": ["^build"] },
    "test": { "dependsOn": ["build"] },
    "lint": {}
  }
}
```

### npm Workspaces (Simplest)

```json
// root package.json
{
  "workspaces": ["apps/*", "packages/*"]
}
```

```json
// apps/react-app/package.json
{
  "dependencies": {
    "@org/types": "workspace:*",
    "@org/validation": "workspace:*",
    "@org/utils": "workspace:*"
  }
}
```

---

## TypeScript Configuration

Both apps must resolve shared package imports via the same path aliases. This requires a `tsconfig.base.json` at the monorepo root.

### Root `tsconfig.base.json`

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@org/types": ["packages/types/src/index.ts"],
      "@org/types/*": ["packages/types/src/*"],
      "@org/validation": ["packages/validation/src/index.ts"],
      "@org/utils": ["packages/utils/src/index.ts"],
      "@org/auth": ["packages/auth/src/index.ts"],
      "@org/api-contracts": ["packages/api-contracts/src/index.ts"]
    },
    "strict": true,
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  }
}
```

### App-Level `tsconfig.json`

Each app extends the base config:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "references": [
    { "path": "../../packages/types" },
    { "path": "../../packages/validation" },
    { "path": "../../packages/utils" },
    { "path": "../../packages/auth" }
  ]
}
```

### Package-Level `tsconfig.json`

Each shared package also extends the base:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src",
    "composite": true
  },
  "include": ["src/**/*"]
}
```

### Package `package.json` Exports

Each shared package declares its entry point so both bundlers and TypeScript resolve correctly:

```json
{
  "name": "@org/types",
  "version": "0.0.0",
  "private": true,
  "main": "./src/index.ts",
  "types": "./src/index.ts",
  "exports": {
    ".": "./src/index.ts",
    "./*": "./src/*"
  }
}
```

> **Why `main` points to source, not `dist`?** During migration, both apps import source directly — the app bundler (Vite, webpack) handles compilation. This avoids a build step for shared packages during development. For published packages (private registry), point to `dist/` instead.

---

## Different Repo Scenarios

Not every team can use a monorepo. Choose the approach that matches your constraints:

### Same Monorepo (Recommended)

Both apps + shared packages in one repo. Workspace protocol links packages at development time.

```
my-org/
├── apps/angular-app/
├── apps/react-app/
├── packages/types/        ← import "@org/types"
└── packages/validation/   ← import "@org/validation"
```

**Pros:** Single source of truth, atomic commits, instant feedback.
**Cons:** Repo size grows, CI must handle both apps.

### Separate Repos + Private Registry

Shared packages are published to a private npm registry (GitHub Packages, Verdaccio, Artifactory). Each app installs them as normal dependencies.

```bash
# In the shared packages repo
npm publish --registry https://npm.myorg.com

# In each app repo
npm install @org/types@latest --registry https://npm.myorg.com
```

**Pros:** Clean repo boundaries, independent deployments.
**Cons:** Version drift risk — both apps must stay on the same package version. Requires publish + install cycle for every change.

### Separate Repos + Git Submodules

Shared packages live in their own repo, included as a git submodule in each app repo.

```bash
# In each app repo
git submodule add https://github.com/org/shared-packages.git packages
```

**Pros:** Single source of truth without monorepo tooling.
**Cons:** Git submodules are notoriously error-prone. Teams must remember to update the submodule pointer. Not recommended unless the team is already experienced with submodules.

### Decision Matrix

```
Can both apps live in one repo?
│
├── Yes → Monorepo with workspaces (best option)
│
└── No (different teams, different deploy pipelines, org policy)
    │
    ├── Do you have a private registry? → Publish shared packages
    │
    └── No registry? → Git submodules (last resort)
```

> **Migration tip:** If the apps are currently in separate repos, consider moving to a monorepo as part of the migration foundation (Phase 1). The overhead is front-loaded but saves significant coordination effort for the entire migration.

---

## CI for Shared Packages

When shared code changes, **both apps must be tested**. A change to `packages/types/` that breaks the Angular app but not the React app (or vice versa) is a regression.

### Dependency-Aware CI

#### Nx

```bash
# Only test projects affected by the current PR
npx nx affected --target=test --base=main
npx nx affected --target=build --base=main
npx nx affected --target=lint --base=main
```

Nx understands the dependency graph: a change to `packages/types/` triggers tests for both `apps/angular-app` and `apps/react-app` (since both depend on `@org/types`).

#### Turborepo

```bash
# Filter to changed packages + their dependents
npx turbo run test --filter=...[HEAD^1]
```

#### npm Workspaces (Manual)

Without Nx or Turborepo, use a CI script that detects changes:

```yaml
# .github/workflows/ci.yml
jobs:
  detect-changes:
    outputs:
      shared: ${{ steps.filter.outputs.shared }}
    steps:
      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            shared:
              - 'packages/**'

  test-angular:
    needs: detect-changes
    if: needs.detect-changes.outputs.shared == 'true' || contains(github.event.pull_request.files, 'apps/angular-app')
    steps:
      - run: npm test --workspace=apps/angular-app

  test-react:
    needs: detect-changes
    if: needs.detect-changes.outputs.shared == 'true' || contains(github.event.pull_request.files, 'apps/react-app')
    steps:
      - run: npm test --workspace=apps/react-app
```

### Shared Package Tests

Every shared package should have its own test suite that runs independently:

```bash
# Run shared package tests in CI regardless of which app changed
npm test --workspace=packages/types
npm test --workspace=packages/validation
npm test --workspace=packages/utils
npm test --workspace=packages/auth
```

---

## Breaking Change Management

During migration, shared packages evolve as you extract more code. A breaking change to a shared package breaks both apps simultaneously. Manage this carefully.

### Rules

1. **Additive changes are safe** — new types, new functions, new fields with defaults
2. **Removals break consumers** — don't remove until both apps have migrated off
3. **Type changes break consumers** — use deprecation + new type instead of modifying
4. **Test both apps after every shared package change** — CI enforces this (see above)

### Deprecation Pattern

```typescript
// packages/types/src/user.ts

/** @deprecated Use UserV2 instead — name split into firstName/lastName */
export interface User {
  id: string;
  name: string;
  email: string;
}

export interface UserV2 {
  id: string;
  firstName: string;
  lastName: string;
  email: string;
}

// Migration helper
export function toUserV2(user: User): UserV2 {
  const [firstName, ...rest] = user.name.split(' ');
  return {
    id: user.id,
    firstName,
    lastName: rest.join(' '),
    email: user.email,
  };
}
```

### Versioning Strategy

| Approach                           | When                               | How                                                 |
| ---------------------------------- | ---------------------------------- | --------------------------------------------------- |
| **No versioning** (workspace link) | Monorepo, both apps always at HEAD | `"@org/types": "workspace:*"` — always latest       |
| **Pinned versions**                | Separate repos, need stability     | `"@org/types": "1.2.3"` — explicit upgrade          |
| **Range versions**                 | Separate repos, trust CI           | `"@org/types": "^1.2.0"` — auto-patch, manual minor |

> **Recommendation for migration:** Use workspace linking (no versioning) in a monorepo. Both apps always consume the latest shared code. CI catches breakage immediately. Versioning adds overhead that's not worth it when both apps are actively being developed by the same team.

---

## Extraction Process

### The Principle: Loosest Knots First

Extract the least-coupled code first. Each extraction reduces the coupling surface of what remains, making the next extraction easier — like working knots out of a tangled string.

```
1. Types / interfaces     ← zero deps, pure data shapes
2. Constants / enums       ← zero deps
3. Validation              ← depends on types only
4. Business logic          ← depends on types + validation
5. API contracts           ← depends on types
6. Auth logic              ← depends on types + API contracts
7. State logic (reducers)  ← depends on types + business logic
8. UI components           ← most coupled, last (framework-specific)
```

Each step is a small, safe commit. Each step makes the next one easier. Don't skip ahead — if you extract auth before types, you'll end up with duplicate type definitions. See `strategies.md` → Incremental Decoupling for the full rationale and diagrams.

### Step 1: Identify Shared Code

```bash
# Find files with no framework imports
grep -rL "@angular\|react\|react-dom" src/ --include="*.ts" | head -20
```

### Step 2: Categorize

For each file without framework imports:

| File                      | Contains           | Extract To                                |
| ------------------------- | ------------------ | ----------------------------------------- |
| `src/models/user.ts`      | Types only         | `packages/types/`                         |
| `src/utils/date.ts`       | Pure functions     | `packages/utils/`                         |
| `src/validators/email.ts` | Validation logic   | `packages/validation/`                    |
| `src/services/auth.ts`    | Mixed (DI + logic) | Split: logic → `packages/auth/`, DI stays |

### Step 3: Extract and Replace

1. Copy file to shared package
2. Remove framework imports (if any)
3. Update imports in source app to point to shared package
4. Run tests — everything should still pass
5. Commit

### Step 4: Verify Independence

```bash
# Shared package should build without framework deps
cd packages/types && npm run build
cd packages/utils && npm run build

# Shared package tests should pass independently
cd packages/validation && npm test
```

---

## Anti-Patterns

| Anti-Pattern                         | Problem                               | Fix                                                             |
| ------------------------------------ | ------------------------------------- | --------------------------------------------------------------- |
| Framework types in shared packages   | Couples shared code to framework      | Use plain TypeScript interfaces                                 |
| RxJS in shared packages              | Couples to Angular ecosystem          | Return Promises, let consumer wrap in Observable                |
| Angular DI decorators in shared code | `@Injectable()` is framework-specific | Use plain classes or factory functions                          |
| React hooks in shared packages       | Couples to React                      | Extract logic as plain functions, wrap in hooks in React app    |
| Shared state management              | Redux/NgRx are framework-specific     | Extract reducers as pure functions, integrate in each framework |

---

## Checklist

- [ ] Shared types extracted (no framework imports)
- [ ] Validation logic extracted (pure functions)
- [ ] Business logic extracted (pure functions)
- [ ] API contracts extracted (endpoint definitions + types)
- [ ] Utilities extracted (pure functions)
- [ ] Auth logic extracted (token parsing, permission checks)
- [ ] All shared packages build independently
- [ ] All shared packages have their own test suites
- [ ] Both apps import from shared packages (not duplicating)
- [ ] No framework imports in any shared package
- [ ] Monorepo tool configured (Nx, Turborepo, or npm workspaces)

---

## See Also

- `concept-mapping.md` — What maps between frameworks
- `coexistence.md` — Running both frameworks
- `strategies.md` — Migration approaches
- `../../cs/architecture/clean-architecture.md` — Dependency rule
- `../../cs/architecture/hexagonal.md` — Ports and adapters
- `../../cs/functional/pure-functions.md` — Pure functions for shared logic
