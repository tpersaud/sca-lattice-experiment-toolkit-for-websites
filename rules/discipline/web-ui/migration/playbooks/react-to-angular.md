# Playbook: React → Angular Migration

Step-by-step guide for migrating a React application to Angular.

---

## Prerequisites

Before starting, ensure:

- [ ] `risk-assessment.md` completed — migration is justified
- [ ] `strategies.md` reviewed — strategy chosen
- [ ] `fidelity.md` reviewed — fidelity level agreed
- [ ] Migration charter signed off by stakeholders (incl. QA automation strategy)
- [ ] Team has basic Angular proficiency (or training plan in place)
- [ ] BA and QA assigned to migration team

---

## When React → Angular?

This direction is less common but occurs in specific scenarios:

| Scenario                     | Why Angular?                                                       |
| ---------------------------- | ------------------------------------------------------------------ |
| **Enterprise consolidation** | Organization standardized on Angular                               |
| **Acquisition**              | Acquired company uses React, parent uses Angular                   |
| **Platform requirements**    | Angular's built-in DI, forms, HTTP client preferred                |
| **Team expertise**           | Team is stronger in Angular                                        |
| **Strict architecture**      | Angular's opinionated structure preferred over React's flexibility |

---

## Phase 0: Audit (1-2 Weeks)

### Step 1: Application Inventory

```markdown
## Application Audit

### Framework Version

- React: [version]
- TypeScript: [version]
- Build tool: [Vite / webpack / Next.js]
- Node.js: [version]

### Size Metrics

- Components: [count]
- Custom hooks: [count]
- Routes: [count]
- Total lines of code: [count]
- Test coverage: [%]

### Architecture

- State management: [Context / Zustand / Redux / Jotai / MobX]
- CSS approach: [CSS Modules / Tailwind / styled-components / Emotion]
- API communication: [fetch / Axios / TanStack Query / SWR]
- Auth mechanism: [JWT / session / OAuth]
- SSR: [Next.js / Remix / None]
```

### Step 2: Dependency Audit

Use the **Coupling Depth Audit** framework from `risk-assessment.md` to classify each dependency by severity (🔴 Critical / 🟠 Major / 🟡 Moderate / 🟢 Low).

| React Dependency        | Purpose       | Angular Equivalent                    | Notes                      |
| ----------------------- | ------------- | ------------------------------------- | -------------------------- |
| `react-router-dom`      | Routing       | `@angular/router`                     | Built-in                   |
| `react-hook-form`       | Forms         | `@angular/forms` (Reactive)           | Built-in                   |
| `@tanstack/react-query` | Data fetching | `HttpClient` + services               | Or NgRx for complex cases  |
| `zustand` / `redux`     | State         | NgRx / NGXS / signals                 | Architecture decision      |
| `tailwindcss`           | Styling       | Tailwind + Angular (works)            | Or component-scoped SCSS   |
| MUI / shadcn            | UI library    | Angular Material / PrimeNG            | Different component APIs   |
| `axios`                 | HTTP          | `HttpClient`                          | Built-in with interceptors |
| `react-i18next`         | i18n          | `ngx-translate` / `@angular/localize` | Direct mapping             |

### Step 3: Identify React-Specific Patterns

Patterns that need architectural translation:

| React Pattern        | Angular Equivalent                                | Complexity               |
| -------------------- | ------------------------------------------------- | ------------------------ |
| Custom hooks         | Services + inject()                               | Medium — DI is different |
| Context providers    | Module/component-level DI                         | Medium                   |
| HOCs                 | Directives or services                            | Low-Medium               |
| Render props         | `<ng-template>` + template outlets                | Medium                   |
| Children composition | `<ng-content>`                                    | Low                      |
| useEffect            | `ngOnInit` / `afterNextRender` / signals effect() | Medium                   |
| useMemo              | computed() signal [v16+] or pipe                  | Low                      |
| Suspense             | `@defer` [v17+] or loading state                  | Low                      |
| Error boundaries     | ErrorHandler + error components                   | Medium                   |
| React.lazy           | `loadChildren` / `loadComponent`                  | Low                      |

### Step 4: BDD Scenario Inventory

BA writes Gherkin feature files describing all critical user journeys in the current React system. Business reviews and approves before migration begins.

```
1. BA documents each feature as .feature files (Gherkin)
2. Business stakeholder reviews and signs off on scenarios
3. QA automates scenarios with Playwright step definitions
4. Run automated scenarios against OLD system — all must pass
5. Decide Page Object strategy:
   — Same UI layout? → Single POM with role-based selectors
   — Different UI layout? → Dual POM (behavioral interface + per-build implementations)
```

See `testing.md` → "QA Automation as Shared Contract" and "Behavior Testing Across Different UIs" for full details.

---

## Phase 1: Foundation (2-4 Weeks)

### Step 5: Set Up Monorepo

Your starting point determines the setup. Identify which scenario matches your repo:

#### Scenario A: React App Is the Entire Repo

The repo root IS the React project (`vite.config.ts`, `src/`, `package.json` all at root).

```bash
# 1. Create monorepo structure around the existing app
mkdir -p apps packages/{types,utils,validation,auth,api-contracts}

# 2. Move the React app into apps/react-app
git mv src apps/react-app/src
git mv vite.config.ts apps/react-app/
git mv tsconfig*.json apps/react-app/
git mv package.json apps/react-app/
# Move other React-specific files (index.html, public/, etc.)

# 3. Create root package.json with workspaces
npm init -y
# Then add workspaces config (see below)
```

#### Scenario B: Existing Monorepo (Frontend + Backend + Mobile, etc.)

The repo already has multiple projects (e.g., `/react`, `/api`, `/mobile`).

```bash
# 1. Add shared packages directory (if it doesn't exist)
mkdir -p packages/{types,utils,validation,auth,api-contracts}

# 2. Angular app will be scaffolded alongside (Step 7)

# 3. Add workspaces config to root package.json (see below)
```

#### Scenario C: React App in a Subfolder

The repo has the React app in a subfolder (e.g., `/frontend/react/`).

```bash
# 1. Add shared packages directory at the repo root (or frontend root)
mkdir -p packages/{types,utils,validation,auth,api-contracts}

# 2. Angular app will be scaffolded alongside (e.g., /frontend/angular/)
# (scaffold in Step 7)

# 3. Add workspaces config to the appropriate package.json (see below)
```

#### Workspaces Configuration

Regardless of scenario, configure workspaces in the root `package.json`:

```json
{
  "name": "my-org",
  "private": true,
  "workspaces": ["apps/*", "packages/*"]
}
```

Or use a dedicated monorepo tool:

```bash
# Nx (adds to existing repo — recommended for Angular target)
npx nx@latest init

# Turborepo (adds to existing repo)
npx @turbo/codemod create-turbo-config
```

> **Key principle:** The React app stays where it is and keeps working. The monorepo structure is added around it — not the other way around. Never break the existing build to set up the migration.

### Step 6: Extract Shared Libraries

Follow `shared-libraries.md` — same process as Angular → React:

```
1. Types/models → packages/types/
2. Validation logic → packages/validation/
3. Business logic → packages/utils/
4. API contracts → packages/api-contracts/
5. Auth logic → packages/auth/   ← CRITICAL: do this before migrating any feature
```

**Auth extraction is the highest priority.** Decouple auth from React hooks/context (e.g., `useAuth`, auth context provider, Axios interceptors) into `packages/auth/` as pure TypeScript. Both apps will use this package — see `coexistence.md` → Shared Authentication for the full pattern.

**Critical:** No React imports (`react`, `react-dom`) in shared packages. No hooks — extract the logic that hooks wrap.

```typescript
// ❌ Shared package with React dependency
import { useState } from 'react';
export function useCounter() { ... }

// ✅ Shared package — pure logic
export function incrementCounter(count: number, max: number): number {
  return count < max ? count + 1 : count;
}

// Angular service wraps the shared logic
// React hook wraps the shared logic
```

### Step 7: Scaffold Angular Application

```bash
# Non-interactive Angular CLI
ng new apps/angular-app --routing --style=scss --strict --defaults --skip-git

# Or with Nx
nx generate @nx/angular:application angular-app
```

### Step 8: Configure Angular Project

Set up according to `angular-internal.md` workflow:

- `angular.json` budgets configured
- `proxy.conf.json` pointing to same API
- Environment files
- ESLint with `angular-eslint`
- Folder structure: `core/shared/features/`

### Step 9: Set Up E2E Tests

Same approach as Angular → React — write framework-agnostic E2E tests:

```typescript
// playwright.config.ts
export default defineConfig({
  projects: [
    { name: 'react', use: { baseURL: 'http://localhost:5173' } },
    { name: 'angular', use: { baseURL: 'http://localhost:4200' } },
  ],
});
```

---

## Phase 2: Migrate Feature by Feature

> **QA gate:** Before migrating each feature, confirm its Gherkin scenarios are automated and passing against the old React system. After migration, the same scenarios must pass against the new Angular system. QA signs off per feature using the template in `testing.md`.

### Step 10: Component Migration

```
React Component                      Angular Component
─────────────────                    ─────────────────
function UserCard({                  @Component({
  user,                                selector: 'app-user-card',
  onEdit,                              template: `
  onDelete,                              <div class="card">
}: UserCardProps) {                        <h3>{{ user.name }}</h3>
  return (                                 <p>{{ user.email }}</p>
    <div className={styles.card}>          <button (click)="edit.emit(user.id)">
      <h3>{user.name}</h3>                   Edit
      <p>{user.email}</p>                  </button>
      <button onClick={() =>               <button (click)="delete.emit(user.id)">
        onEdit(user.id)}>                    Delete
        Edit                               </button>
      </button>                          </div>
      <button onClick={() =>           `,
        onDelete(user.id)}>            changeDetection: ChangeDetectionStrategy.OnPush,
        Delete                       })
      </button>                      export class UserCardComponent {
    </div>                             @Input({ required: true }) user!: User;
  );                                   @Output() edit = new EventEmitter<string>();
}                                      @Output() delete = new EventEmitter<string>();
                                     }
```

### Step 11: Hook → Service Migration

```
React Hook                           Angular Service
──────────                           ───────────────
function useUsers() {                @Injectable({ providedIn: 'root' })
  return useQuery({                  export class UsersService {
    queryKey: ['users'],               constructor(private http: HttpClient) {}
    queryFn: () =>
      api.getUsers(),                  getUsers(): Observable<User[]> {
  });                                    return this.http.get<User[]>('/api/users');
}                                      }

function useCreateUser() {             createUser(data: CreateUserDto): Observable<User> {
  const qc = useQueryClient();           return this.http.post<User>('/api/users', data);
  return useMutation({                 }
    mutationFn: api.createUser,      }
    onSuccess: () => {
      qc.invalidateQueries({         // Component consumes the service
        queryKey: ['users'],         export class UsersComponent {
      });                              users$ = inject(UsersService).getUsers();
    },                               }
  });
}
```

### Step 12: State Management Migration

| React State         | Angular Equivalent                                      |
| ------------------- | ------------------------------------------------------- |
| `useState`          | Component property + signal [v16+]                      |
| `useReducer`        | `@ngrx/component-store` or `useReducer`-style service   |
| Context             | Service with `providedIn: 'root'` or module scope       |
| Zustand store       | Service with `BehaviorSubject` or signal                |
| Redux store         | NgRx Store                                              |
| Redux Toolkit slice | NgRx feature (actions + reducer + selectors)            |
| RTK Query           | `HttpClient` + NgRx Effects (or manual service caching) |
| Jotai atoms         | Angular signals [v16+]                                  |

### Step 13: Routing Migration

```typescript
// React Router v7
const router = createBrowserRouter([
  {
    path: '/',
    element: <Layout />,
    children: [
      { path: 'dashboard', lazy: () => import('./pages/Dashboard') },
      { path: 'users', lazy: () => import('./pages/Users') },
      { path: 'users/:id', lazy: () => import('./pages/UserDetail') },
    ],
  },
]);

// Angular Router equivalent
const routes: Routes = [
  {
    path: '',
    component: LayoutComponent,
    children: [
      {
        path: 'dashboard',
        loadComponent: () => import('./pages/dashboard/dashboard.component')
          .then(m => m.DashboardComponent),
      },
      {
        path: 'users',
        loadComponent: () => import('./pages/users/users.component')
          .then(m => m.UsersComponent),
      },
      {
        path: 'users/:id',
        loadComponent: () => import('./pages/user-detail/user-detail.component')
          .then(m => m.UserDetailComponent),
      },
    ],
  },
];
```

### Step 14: Form Migration

```typescript
// React Hook Form
const { register, handleSubmit, formState } = useForm<UserForm>();
<form onSubmit={handleSubmit(onSubmit)}>
  <input {...register('name', { required: true })} />
  {formState.errors.name && <span>Required</span>}
</form>

// Angular Reactive Forms equivalent
export class UserFormComponent {
  private fb = inject(FormBuilder);

  form = this.fb.group({
    name: ['', Validators.required],
    email: ['', [Validators.required, Validators.email]],
  });

  onSubmit(): void {
    if (this.form.valid) {
      this.save.emit(this.form.value);
    }
  }
}
```

---

## Phase 3: Coexistence

Same as Angular → React (see `coexistence.md`):

- Reverse proxy routes traffic to correct app
- Shared auth via cookies
- Shared design tokens
- Feature flags for gradual rollout

---

## Phase 4: Cutover (1-2 Weeks)

### Step 15: Final Verification

```bash
# All E2E tests pass against Angular
npx playwright test --project=angular

# Angular-specific checks
ng build --configuration production  # No errors
ng lint                              # No warnings
ng test --watch=false --code-coverage # Coverage meets target
```

### Step 16: Cut Over and Cleanup

Same sequence as Angular → React playbook:

1. Route all traffic to Angular app
2. Monitor for 2 weeks
3. Archive React app
4. Remove React CI/CD, dependencies, proxy splits
5. Update documentation

---

## Angular-Specific Considerations

### Concepts React Developers Must Learn

| Concept                                 | Why It's Different                                            |
| --------------------------------------- | ------------------------------------------------------------- |
| **Dependency Injection**                | Angular DI is a core feature — no equivalent in React         |
| **Modules** (v15) / Standalone (v15.2+) | Organization mechanism React doesn't have                     |
| **RxJS**                                | Used pervasively — React developers rarely use it             |
| **Change Detection**                    | Zone.js vs explicit setState — mental model differs           |
| **Decorators**                          | `@Component`, `@Injectable`, `@Input` — TypeScript decorators |
| **Templates**                           | HTML-based, not JSX — directives instead of JS expressions    |
| **Two-way binding**                     | `[(ngModel)]` — React is always one-way                       |

### Training Plan

```
Week 1: Angular fundamentals (components, templates, DI, services)
Week 2: RxJS basics (Observable, Subject, operators, async pipe)
Week 3: Angular Router, Reactive Forms, HttpClient
Week 4: Pilot project (rebuild a small React feature in Angular)
```

---

## See Also

- `../strategies.md` — Migration approaches
- `../coexistence.md` — Running both frameworks
- `../shared-libraries.md` — Extracting shared code
- `../concept-mapping.md` — React ↔ Angular equivalence
- `../fidelity.md` — Fidelity level requirements
- `../testing.md` — Tests as acceptance gate
- `../../angular/README.md` — Angular discipline
- `../../react/README.md` — React discipline
