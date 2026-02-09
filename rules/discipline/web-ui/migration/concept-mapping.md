# Concept Mapping — Angular ↔ React

Bidirectional equivalence table: what Angular concepts map to in React and vice versa.

→ `../angular/README.md`, `../react/README.md`

---

## Architecture

| Angular                     | React                                   | Notes                                                               |
| --------------------------- | --------------------------------------- | ------------------------------------------------------------------- |
| `NgModule`                  | File-based organization                 | React has no module system — organize by feature folders            |
| `@Component` (class)        | Function component                      | React 19: always functional + hooks                                 |
| `@Component` template       | JSX return value                        | JSX is JavaScript, not HTML — expressions, not directives           |
| `@Component` styles         | CSS Modules / Tailwind / CSS-in-JS      | React has no built-in style encapsulation                           |
| `AppModule`                 | `App.tsx` + providers                   | Root component wraps with QueryClientProvider, RouterProvider, etc. |
| `SharedModule`              | `shared/` folder + barrel exports       | No module boundary enforcement (use lint rules)                     |
| `CoreModule`                | `app/` folder (providers, router)       | Singleton services → Context providers at app level                 |
| Lazy-loaded feature module  | `React.lazy(() => import(...))`         | Route-level code splitting                                          |
| `standalone: true` [v15.2+] | Default (all components are standalone) | React never had modules                                             |

---

## Dependency Injection

| Angular                               | React                               | Notes                                   |
| ------------------------------------- | ----------------------------------- | --------------------------------------- |
| `@Injectable({ providedIn: 'root' })` | Context provider at app level       | Or Zustand store (no provider needed)   |
| `@Injectable()` with module scope     | Context provider at feature level   | Scope by placement in component tree    |
| Constructor injection                 | `useContext()` hook                 | Or custom hook wrapping context         |
| `InjectionToken`                      | Context with typed default          | `createContext<T>(defaultValue)`        |
| `useFactory` provider                 | Factory function / custom hook      | Return value from hook is the "service" |
| `useExisting` / `useClass`            | Composition / wrapper hooks         | Less formal — just wrap and re-export   |
| Hierarchical injectors                | Nested Context providers            | Provider closest to consumer wins       |
| `inject()` function [v14+]            | `useContext()` / `use()` [React 19] | Both are call-site injection            |

---

## Reactivity

| Angular                            | React                                      | Notes                                               |
| ---------------------------------- | ------------------------------------------ | --------------------------------------------------- |
| Zone.js change detection           | Re-render on state change                  | React re-renders component + children on `setState` |
| `OnPush` change detection          | `React.memo`                               | Skip re-render if props haven't changed             |
| Signal [v16+]                      | `useState`                                 | Fine-grained reactivity vs re-render model          |
| `computed()` [v16+]                | `useMemo`                                  | Derived values cached until deps change             |
| `effect()` [v16+]                  | `useEffect`                                | Side effects in response to state changes           |
| `signal.set()` / `signal.update()` | `setState(newValue)`                       | Both trigger UI updates                             |
| RxJS `Observable`                  | `useState` + `useEffect`                   | Or TanStack Query for async data                    |
| RxJS `Subject`                     | Event handler / callback                   | Or custom event bus for pub/sub                     |
| `async` pipe                       | Suspense + TanStack Query                  | Automatic subscription management                   |
| `BehaviorSubject`                  | `useState` with initial value              | Or Zustand atom                                     |
| `combineLatest`                    | Multiple `useQuery` or `useMemo`           | Compose derived values                              |
| `switchMap`                        | `useEffect` with cleanup + AbortController | Cancel previous request                             |

---

## Templates

| Angular                            | React                                         | Notes                                               |
| ---------------------------------- | --------------------------------------------- | --------------------------------------------------- |
| `{{ expression }}`                 | `{expression}`                                | JSX uses single braces                              |
| `*ngIf` / `@if` [v17+]             | `{condition && <Component />}`                | Or ternary: `{cond ? <A /> : <B />}`                |
| `*ngFor` / `@for` [v17+]           | `{items.map(item => <Item key={item.id} />)}` | Always provide `key` prop                           |
| `*ngSwitch` / `@switch` [v17+]     | Switch expression or lookup object            | No built-in directive equivalent                    |
| `[ngClass]`                        | `className={clsx(...)}`                       | Use `clsx` or `classnames` library                  |
| `[ngStyle]`                        | `style={{ color: 'red' }}`                    | Object syntax, camelCase properties                 |
| `(click)`                          | `onClick={handler}`                           | React uses camelCase event names                    |
| `[(ngModel)]` (two-way binding)    | `value={state} onChange={handler}`            | React: explicit one-way + handler                   |
| `@Input()`                         | Props                                         | `interface Props { value: string }`                 |
| `@Output()` + `EventEmitter`       | Callback props                                | `interface Props { onChange: (v: string) => void }` |
| `<ng-content>`                     | `children` prop                               | `{ children }: PropsWithChildren`                   |
| `<ng-content select>`              | Named slot via props                          | `{ header, footer, children }`                      |
| `<ng-template>`                    | Render prop / children as function            | `{ render: (data) => ReactNode }`                   |
| Angular pipe `{{ value \| date }}` | Function call `{formatDate(value)}`           | Or custom hook for complex transforms               |
| `@ViewChild`                       | `useRef`                                      | Direct DOM/component reference                      |
| `@HostListener`                    | `useEffect` + `addEventListener`              | Or event handler on element                         |

---

## State Management

| Angular                        | React                             | Notes                        |
| ------------------------------ | --------------------------------- | ---------------------------- |
| Component property             | `useState`                        | Local state                  |
| Service with `BehaviorSubject` | Context + `useState`              | Shared state via provider    |
| NgRx Store                     | Redux Toolkit (RTK)               | Closest 1:1 mapping          |
| NgRx Actions                   | RTK slice actions                 | `slice.actions.actionName()` |
| NgRx Reducers                  | RTK `createSlice` reducers        | Immer built into RTK         |
| NgRx Effects                   | RTK `createAsyncThunk` / Listener | Side effects from actions    |
| NgRx Selectors                 | RTK `createSelector`              | Memoized derived state       |
| NGXS                           | Zustand                           | Simpler alternative to Redux |
| Akita                          | Zustand or Jotai                  | Entity-based state           |
| Service-based state            | Zustand (no provider needed)      | Subscribe from anywhere      |
| `@ngrx/component-store`        | Zustand store per feature         | Scoped state management      |
| RxJS-based state               | TanStack Query (server state)     | For API data specifically    |

---

## Routing

| Angular                         | React                              | Notes                                    |
| ------------------------------- | ---------------------------------- | ---------------------------------------- |
| `@angular/router`               | `react-router-dom` v7              | Both support nested routes, lazy loading |
| `RouterModule.forRoot(routes)`  | `createBrowserRouter(routes)`      | Configuration-based                      |
| `RouterModule.forChild(routes)` | Nested route config                | No separate "child" API                  |
| `loadChildren` (lazy modules)   | `React.lazy(() => import(...))`    | Route-level code splitting               |
| Route guards (`CanActivate`)    | Layout route with auth check       | Or `loader` function                     |
| `Resolve`                       | React Router `loader`              | Prefetch data before render              |
| `ActivatedRoute`                | `useParams()`, `useSearchParams()` | Hooks for route data                     |
| `Router.navigate()`             | `useNavigate()`                    | Programmatic navigation                  |
| `routerLink`                    | `<Link to="...">`                  | Declarative navigation                   |
| `routerLinkActive`              | `<NavLink className={...}>`        | Active state styling                     |
| Route data                      | Route `handle` or `loader`         | Attach metadata to routes                |

---

## Forms

| Angular                        | React                               | Notes                                           |
| ------------------------------ | ----------------------------------- | ----------------------------------------------- |
| Template-driven forms          | Uncontrolled inputs + `useRef`      | Simple forms                                    |
| Reactive Forms (`FormBuilder`) | React Hook Form / Formik            | Complex forms with validation                   |
| `FormControl`                  | `register()` (React Hook Form)      | Field registration                              |
| `FormGroup`                    | Form schema                         | Object grouping fields                          |
| `Validators.required`          | `{ required: 'Field is required' }` | Validation rules                                |
| `formControlName`              | `{...register('fieldName')}`        | Bind input to form                              |
| `form.valid`                   | `formState.isValid`                 | Form validity check                             |
| `form.value`                   | `getValues()` / `watch()`           | Read form data                                  |
| `form.patchValue()`            | `setValue('field', value)`          | Update field programmatically                   |
| `AsyncValidator`               | Custom `validate` function          | Async validation (e.g., check email uniqueness) |

---

## Services & HTTP

| Angular                | React                              | Notes                   |
| ---------------------- | ---------------------------------- | ----------------------- |
| `HttpClient`           | `fetch` / Axios                    | HTTP client             |
| HTTP interceptors      | Axios interceptors / fetch wrapper | Middleware for requests |
| `HttpClient.get<T>()`  | `api.get<T>()` (typed wrapper)     | Type-safe API calls     |
| Service + `Observable` | Custom hook + TanStack Query       | Data fetching pattern   |
| `catchError` (RxJS)    | `try/catch` or `.catch()`          | Error handling          |
| `retry` (RxJS)         | TanStack Query `retry` option      | Automatic retry         |
| `TransferState` (SSR)  | Next.js Server Components / RSC    | Avoid duplicate fetches |

---

## Authentication & Authorization

| Angular                                 | React                                              | Notes                                                         |
| --------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------- |
| `HttpInterceptor` / `HttpInterceptorFn` | Axios interceptor / fetch wrapper                  | Both attach `Bearer <token>` and handle 401 → refresh → retry |
| Token service (cookie / localStorage)   | Same storage, shared `packages/auth`               | Both apps read/write the same keys — see `coexistence.md`     |
| `CanActivate` route guard               | React Router `loader` / `<ProtectedRoute>` wrapper | Permission check before render                                |
| `CanActivateChild`                      | Nested `<ProtectedRoute>` in layout route          | Guards all child routes                                       |
| Permission checker service              | Permission context + `usePermission()` hook        | `isGranted('permission.name')` from shared `packages/auth`    |
| `APP_INITIALIZER` (session bootstrap)   | Root-level `await` before `createRoot()` or loader | Fetch session/permissions before first render                 |
| `*ngIf="hasPermission('...')"`          | `{isGranted('...') && <Component />}`              | Template-level permission gating                              |
| `@angular/fire` (Firebase Auth)         | `firebase/auth` + React context                    | Same SDK, different wrapper                                   |
| `@azure/msal-angular`                   | `@azure/msal-react`                                | Official SDKs for both frameworks                             |
| OAuth callback route                    | OAuth callback route                               | Same flow — provider token → backend exchange → JWT           |
| `AbpHttpInterceptor` (vendor)           | Axios interceptor using shared `packages/auth`     | Vendor-specific → extract to framework-agnostic package       |

---

## Testing

| Angular                                   | React                         | Notes                                   |
| ----------------------------------------- | ----------------------------- | --------------------------------------- |
| Jasmine + Karma                           | Vitest                        | Test runner                             |
| `TestBed.configureTestingModule`          | `render(<Component />)` (RTL) | Component setup                         |
| `ComponentFixture`                        | `screen` (RTL)                | Query rendered output                   |
| `fixture.detectChanges()`                 | Automatic (RTL re-renders)    | Trigger change detection                |
| `HttpClientTestingModule`                 | MSW (Mock Service Worker)     | Mock HTTP                               |
| `fixture.debugElement.query(By.css(...))` | `screen.getByRole(...)`       | Query by accessibility role (preferred) |
| `spyOn(service, 'method')`                | `vi.spyOn(module, 'method')`  | Vitest spy                              |
| `fakeAsync` / `tick`                      | `waitFor()` / `act()`         | Async test utilities                    |
| Marble testing (`cold`, `hot`)            | Not applicable (no RxJS)      | Unless using rxjs-hooks                 |
| Protractor (deprecated)                   | Playwright                    | E2E testing                             |
| Cypress                                   | Playwright or Cypress         | E2E testing                             |

---

## Lifecycle

| Angular                | React                         | Notes                                               |
| ---------------------- | ----------------------------- | --------------------------------------------------- |
| `ngOnInit`             | `useEffect(() => {}, [])`     | Run once on mount                                   |
| `ngOnDestroy`          | `useEffect` cleanup function  | `return () => { cleanup(); }`                       |
| `ngOnChanges`          | `useEffect(() => {}, [dep])`  | React to prop/state changes                         |
| `ngAfterViewInit`      | `useEffect` + `useRef`        | After DOM is painted                                |
| `ngDoCheck`            | No direct equivalent          | React re-renders automatically                      |
| `constructor`          | Function body (before return) | Runs every render — use `useMemo`/`useRef` for init |
| `takeUntilDestroyed()` | `useEffect` cleanup           | Both handle subscription cleanup                    |

---

## Project Tooling

| Angular                 | React                                 | Notes                                |
| ----------------------- | ------------------------------------- | ------------------------------------ |
| Angular CLI (`ng`)      | Vite (`npm create vite`)              | Project scaffold                     |
| `ng generate component` | Manual file creation                  | No built-in generator (use snippets) |
| `ng serve`              | `npm run dev` (Vite)                  | Dev server                           |
| `ng build`              | `npm run build` (Vite)                | Production build                     |
| `ng test`               | `npx vitest`                          | Test runner                          |
| `ng lint`               | `npx eslint .`                        | Linting                              |
| `angular-eslint`        | `eslint-plugin-react` + `react-hooks` | Framework-specific lint rules        |
| `angular.json`          | `vite.config.ts`                      | Build configuration                  |
| `environments/`         | `.env` files + `import.meta.env`      | Environment configuration            |
| `proxy.conf.json`       | `vite.config.ts` `server.proxy`       | Dev proxy                            |

---

## Quick Lookup

When migrating a specific pattern, find the Angular concept in the left column and read across for the React equivalent. Then consult the linked rule file for full implementation details.

---

## See Also

- `../angular/README.md` — Full Angular discipline
- `../react/README.md` — Full React discipline
- `fidelity.md` — How close the migration needs to be
- `shared-libraries.md` — What to extract before migrating
- `playbooks/angular-to-react.md` — Step-by-step migration guide
- `playbooks/react-to-angular.md` — Reverse migration guide
