# Playbook: Angular → React Migration

Step-by-step guide for migrating an Angular application to React.

---

## Prerequisites

Before starting, ensure:

- [ ] `risk-assessment.md` completed — migration is justified
- [ ] `strategies.md` reviewed — strategy chosen
- [ ] `fidelity.md` reviewed — fidelity level agreed
- [ ] Migration charter signed off by stakeholders (incl. QA automation strategy)
- [ ] Team has basic React proficiency (or training plan in place)
- [ ] BA and QA assigned to migration team

---

## Phase 0: Audit (1-2 Weeks)

### Step 1: Application Inventory

Document the current Angular application:

```markdown
## Application Audit

### Framework Version

- Angular: [version]
- TypeScript: [version]
- Node.js: [version]
- Package manager: [npm/yarn/pnpm]

### Size Metrics

- Components: [count]
- Services: [count]
- Modules: [count]
- Routes (lazy-loaded): [count]
- Total lines of code: [count]
- Test coverage: [%]

### Architecture

- State management: [NgRx / NGXS / service-based / signals]
- CSS approach: [SCSS / CSS / CSS Modules]
- API communication: [HttpClient / REST / GraphQL]
- Auth mechanism: [JWT / session / OAuth]
- SSR: [Yes (Universal) / No]
```

### Step 2: Dependency Audit

Use the **Coupling Depth Audit** framework from `risk-assessment.md` to classify each dependency by severity (🔴 Critical / 🟠 Major / 🟡 Moderate / 🟢 Low). Map every `@angular/*` and third-party dependency to a React equivalent:

| Angular Dependency  | Purpose    | React Equivalent        | Status           |
| ------------------- | ---------- | ----------------------- | ---------------- |
| `@angular/router`   | Routing    | `react-router-dom` v7   | Direct mapping   |
| `@angular/forms`    | Forms      | React Hook Form         | Different API    |
| `@ngrx/store`       | State      | Redux Toolkit           | Close mapping    |
| `@angular/material` | UI         | MUI / shadcn/ui / Radix | Evaluate options |
| `rxjs`              | Reactivity | TanStack Query + hooks  | Pattern shift    |
| `ngx-translate`     | i18n       | react-i18next           | Direct mapping   |
| `@angular/cdk`      | Utilities  | Radix primitives        | Partial mapping  |

### Step 3: Third-Party / Vendor Audit

| Item                     | Current | React Equivalent            | Risk                                 |
| ------------------------ | ------- | --------------------------- | ------------------------------------ |
| ThemeForest theme        | [name]  | [alternative or rebuild]    | High — may need full rebuild         |
| jQuery plugins           | [list]  | [React alternatives]        | Medium — find React-native solutions |
| Custom Angular libraries | [list]  | [extract or rewrite]        | Medium                               |
| Analytics SDK            | [name]  | [same SDK or React wrapper] | Low                                  |

### Step 4: BDD Scenario Inventory

BA writes Gherkin feature files describing all critical user journeys in the current system. Business reviews and approves before migration begins.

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

### Step 5: Test Runner Archaeology

Detect layered test runner migrations in the Angular project:

```bash
# Check for leftover configs
ls karma.conf.js jest.config.* vitest.config.* .babelrc 2>/dev/null

# Check for mixed assertion patterns
grep -r "expect(" src/ --include="*.spec.ts" | head -5
# Jasmine: expect(value).toBe(expected)
# Jest: expect(value).toBe(expected) — same API
# Check for Jasmine-specific: spyOn without vi.

# Check for Protractor
ls e2e/ protractor.conf.js 2>/dev/null
```

**Target for React:** Clean Vitest + React Testing Library + Playwright. No legacy test runner artifacts.

---

## Phase 1: Foundation (2-4 Weeks)

### Step 6: Set Up Monorepo

Your starting point determines the setup. Identify which scenario matches your repo:

#### Scenario A: Angular App Is the Entire Repo

The repo root IS the Angular project (`angular.json`, `src/`, `package.json` all at root).

```bash
# 1. Create monorepo structure around the existing app
mkdir -p apps packages/{types,utils,validation,auth,api-contracts}

# 2. Move the Angular app into apps/angular-app
# WARNING: move carefully — update CI, paths, angular.json baseHref
git mv src apps/angular-app/src
git mv angular.json apps/angular-app/
git mv tsconfig*.json apps/angular-app/
git mv package.json apps/angular-app/
# Move other Angular-specific files (karma.conf, .browserslistrc, etc.)

# 3. Create root package.json with workspaces
npm init -y
# Then add workspaces config (see below)
```

#### Scenario B: Existing Monorepo (Frontend + Backend + Mobile, etc.)

The repo already has multiple projects (e.g., `/angular`, `/aspnet-core`, `/mobile`).

```bash
# 1. Add shared packages directory (if it doesn't exist)
mkdir -p packages/{types,utils,validation,auth,api-contracts}

# 2. Create the React app alongside the existing Angular app
# (scaffold in Step 8)

# 3. Add workspaces config to root package.json (see below)
```

#### Scenario C: Standalone Angular App in a Subfolder

The repo has the Angular app in a subfolder (e.g., `/frontend/angular/`).

```bash
# 1. Add shared packages directory at the repo root (or frontend root)
mkdir -p packages/{types,utils,validation,auth,api-contracts}

# 2. React app will be scaffolded alongside (e.g., /frontend/react/)
# (scaffold in Step 8)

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
# Nx (adds to existing repo)
npx nx@latest init

# Turborepo (adds to existing repo)
npx @turbo/codemod create-turbo-config
```

> **Key principle:** The Angular app stays where it is and keeps working. The monorepo structure is added around it — not the other way around. Never break the existing build to set up the migration.

### Step 7: Extract Shared Libraries

Follow `shared-libraries.md` to extract framework-agnostic code:

```
1. Types/models → packages/types/
2. Validation logic → packages/validation/
3. Business logic → packages/utils/
4. API contracts → packages/api-contracts/
5. Auth logic → packages/auth/   ← CRITICAL: do this before migrating any feature
```

**Auth extraction is the highest priority.** Decouple auth from the vendor-specific Angular integration package (interceptor, token service, session service, permission checker) into `packages/auth/` as pure TypeScript. Both apps will use this package — see `coexistence.md` → Shared Authentication for the full pattern.

If the Angular app uses auto-generated API clients (NSwag, OpenAPI Generator), re-run the codegen targeting Axios/fetch for the React app. See `shared-libraries.md` → CI for Shared Packages.

**Verify:** Each package builds and tests independently with zero Angular imports.

### Step 8: Scaffold React Application

```bash
# Non-interactive Vite scaffold
npm create vite@latest apps/react-app -- --template react-ts

# Clean up defaults
cd apps/react-app
rm src/App.css src/index.css src/assets/react.svg public/vite.svg

# Install core dependencies
npm install react-router-dom @tanstack/react-query
npm install -D vitest @testing-library/react @testing-library/jest-dom \
  @testing-library/user-event jsdom
npm install -D eslint @eslint/js typescript-eslint \
  eslint-plugin-react eslint-plugin-react-hooks \
  eslint-plugin-jsx-a11y eslint-plugin-react-refresh \
  eslint-config-prettier prettier
```

### Step 9: Configure React Project

Set up according to `react-internal.md` workflow:

- Path aliases (`@/`, `@features/`, `@shared/`)
- Vite proxy config (same API as Angular project)
- Environment variables (`.env`)
- ESLint config (`eslint.config.js` — write directly, no `--init`)
- Vitest config
- Design tokens (shared CSS custom properties)

### Step 10: Set Up E2E Tests

```bash
npm install -D @playwright/test
npx playwright install
```

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  projects: [
    {
      name: 'angular',
      use: { baseURL: 'http://localhost:4200' },
    },
    {
      name: 'react',
      use: { baseURL: 'http://localhost:5173' },
    },
  ],
});
```

Write E2E tests against the Angular app first (if they don't exist). These become the acceptance gate.

---

## Phase 2: Migrate Feature by Feature (Bulk of Time)

### Step 11: Prioritize Features

> **QA gate:** Before migrating each feature, confirm its Gherkin scenarios are automated and passing against the old system. After migration, the same scenarios must pass against the new system. QA signs off per feature using the template in `testing.md`.

Order features by:

1. **Leaf features first** — self-contained modules with few cross-dependencies (good proof-of-concept)
2. **High-value, low-coupling** — features that benefit most from migration with least risk
3. **Deeply-coupled modules last** — login/auth UI, admin CRUD, layout shell

> **Auth package vs login UI:** The shared auth _package_ (`packages/auth/`) is extracted in Phase 1 (Step 7) so both apps can share tokens. The login _page_ itself is migrated last — it's typically deeply coupled to vendor bootstrap, external identity providers, impersonation flows, and multi-tenant initialization.

```markdown
## Migration Order

| #   | Feature    | Routes | Components | Dependencies   | Effort | Priority                              |
| --- | ---------- | ------ | ---------- | -------------- | ------ | ------------------------------------- |
| 1   | Settings   | 2      | 4          | forms          | S      | First (leaf, quick win)               |
| 2   | Dashboard  | 1      | 5          | API, charts    | M      | Second (high traffic, validates path) |
| 3   | Users      | 4      | 8          | forms, CRUD    | M      | Third (mid-complexity)                |
| 4   | Reports    | 3      | 12         | charts, export | L      | Fourth (complex)                      |
| 5   | Auth/Login | 2      | 3+         | vendor auth    | M-L    | Last (vendor-coupled)                 |
```

### Step 12: Migrate One Feature (Repeat for Each)

For each feature, follow this sequence:

```
1. Create feature folder in React app
   └── features/<name>/components/, hooks/, services/, types.ts, index.ts

2. Map Angular components → React components
   └── Use concept-mapping.md for reference

3. Map Angular services → React hooks + API layer
   └── HttpClient calls → TanStack Query hooks
   └── RxJS subscriptions → useEffect or TanStack Query
   └── Injectable services → Context providers or Zustand stores

4. Map Angular templates → JSX
   └── *ngIf → conditional rendering
   └── *ngFor → .map()
   └── @Input/@Output → props/callback props
   └── Pipes → utility functions

5. Map Angular forms → React forms
   └── Reactive Forms → React Hook Form
   └── Template-driven → controlled inputs

6. Write React component tests (RTL)

7. Run E2E tests against React implementation

8. Run Gherkin scenarios against new implementation (must pass)

9. QA sign-off (see testing.md template)

10. Business demo and approval

11. Deploy behind feature flag

12. Monitor and validate

13. Remove Angular implementation (after confidence period)
```

### Component Migration Template

```
Angular Component                    React Component
─────────────────                    ─────────────────
@Component({                         function UserCard({
  selector: 'app-user-card',           user,
  templateUrl: './user-card.html',     onEdit,
  styleUrls: ['./user-card.scss'],     onDelete,
  changeDetection: OnPush,           }: UserCardProps) {
})                                     return (
export class UserCardComponent {        <div className={styles.card}>
  @Input() user!: User;                 <h3>{user.name}</h3>
  @Output() edit = new EventEmitter();  <p>{user.email}</p>
  @Output() delete = new EventEmitter();<button onClick={() => onEdit(user.id)}>
                                           Edit
  onEdit(): void {                      </button>
    this.edit.emit(this.user.id);       <button onClick={() => onDelete(user.id)}>
  }                                       Delete
                                        </button>
  onDelete(): void {                   </div>
    this.delete.emit(this.user.id);   );
  }                                  }
}
```

### Service → Hook Migration Template

```
Angular Service                      React Hook
───────────────                      ──────────
@Injectable({                        function useUsers() {
  providedIn: 'root'                   return useQuery({
})                                       queryKey: ['users'],
export class UsersService {              queryFn: () => api.getUsers(),
  constructor(                         });
    private http: HttpClient,        }
  ) {}
                                     function useCreateUser() {
  getUsers(): Observable<User[]> {     const queryClient = useQueryClient();
    return this.http.get<User[]>(      return useMutation({
      '/api/users'                       mutationFn: api.createUser,
    );                                   onSuccess: () => {
  }                                        queryClient.invalidateQueries({
                                             queryKey: ['users'],
  createUser(data: CreateUserDto) {        });
    return this.http.post<User>(         },
      '/api/users', data                });
    );                               }
  }
}
```

---

## Phase 3: Coexistence (During Phase 2)

### Step 13: Set Up Routing Handoff

Choose routing approach from `coexistence.md`:

```nginx
# Simplest: reverse proxy
server {
    location /dashboard { proxy_pass http://react:5173; }
    location /users     { proxy_pass http://react:5173; }
    location /settings  { proxy_pass http://angular:4200; }  # Not yet migrated
    location /reports   { proxy_pass http://angular:4200; }  # Not yet migrated
    location /api       { proxy_pass http://api:8080; }
}
```

### Step 14: Shared Auth

Implement shared auth per `coexistence.md`:

- Cookie-based token shared across both apps
- Shared auth package (`packages/auth/`)
- Both apps redirect to same login page
- Token refresh works for both

### Step 15: Shared Design

- CSS custom properties in shared `tokens.css`
- Both apps import the same tokens
- Navigation/header/footer consistent across frameworks

---

## Phase 4: Cutover (1-2 Weeks)

### Step 16: Final Migration Verification

```bash
# All E2E tests pass against React
npx playwright test --project=react

# Performance comparison
npx lighthouse http://localhost:5173 --output=json > react-lighthouse.json
npx lighthouse http://localhost:4200 --output=json > angular-lighthouse.json
# Compare scores

# Bundle size check
npm run build --workspace=apps/react-app
du -sh apps/react-app/dist/
```

### Step 17: Cut Over

```
1. Route all traffic to React app
2. Keep Angular app running but not serving traffic
3. Monitor for 2 weeks:
   - Error rates
   - Performance metrics
   - User feedback
4. If issues: revert routing to Angular (instant rollback)
5. If stable: proceed to cleanup
```

### Step 18: Cleanup

```
1. Archive Angular app repository (or directory)
2. Remove Angular-related CI/CD pipelines
3. Remove reverse proxy split (all routes to React)
4. Remove feature flags
5. Update documentation
6. Remove Angular dependencies from monorepo
7. Simplify Playwright config (remove angular project)
```

---

## Timeline Template

| Phase                | Duration                | Key Deliverables                                 |
| -------------------- | ----------------------- | ------------------------------------------------ |
| Phase 0: Audit       | 1-2 weeks               | Inventory, dependency map, migration charter     |
| Phase 1: Foundation  | 2-4 weeks               | Monorepo, shared libs, React scaffold, E2E setup |
| Phase 2: Migrate     | 2-6 months              | Features migrated one by one                     |
| Phase 3: Coexistence | Concurrent with Phase 2 | Routing, auth, design sync                       |
| Phase 4: Cutover     | 1-2 weeks               | Full traffic to React, cleanup                   |
| **Total**            | **3-8 months**          | Depends on app size and team                     |

---

## See Also

- `../strategies.md` — Migration approaches
- `../coexistence.md` — Running both frameworks
- `../shared-libraries.md` — Extracting shared code
- `../concept-mapping.md` — Angular ↔ React equivalence
- `../fidelity.md` — Fidelity level requirements
- `../testing.md` — Tests as acceptance gate
- `../parallel-development.md` — Managing dual development
- `../risk-assessment.md` — Go/no-go and rollback
- `../../angular/README.md` — Angular discipline
- `../../react/README.md` — React discipline
