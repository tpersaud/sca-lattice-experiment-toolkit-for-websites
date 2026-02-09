# React — Routing

React Router v7, loaders, defer/Await, preloading, nested routes, and auth guards.

→ `cs/optimization/lazy-evaluation.md`

---

## React Router v7

### Setup

```tsx
import { createBrowserRouter, RouterProvider } from 'react-router-dom';

const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    errorElement: <ErrorPage />,
    children: [
      { index: true, element: <Home /> },
      { path: 'users', element: <UsersPage />, loader: usersLoader },
      { path: 'users/:id', element: <UserDetail />, loader: userDetailLoader },
      { path: 'settings', element: <Settings /> },
    ],
  },
]);

function App() {
  return <RouterProvider router={router} />;
}
```

### Route Configuration Patterns

```tsx
// Centralized route config
const routes: RouteObject[] = [
  {
    path: '/',
    element: <RootLayout />,
    errorElement: <RootError />,
    children: [
      // Public routes
      { path: 'login', element: <Login /> },
      { path: 'register', element: <Register /> },

      // Protected routes
      {
        element: <AuthGuard />,
        children: [
          { path: 'dashboard', element: <Dashboard />, loader: dashboardLoader },
          { path: 'profile', element: <Profile /> },
          {
            path: 'admin',
            element: <AdminLayout />,
            children: [
              { index: true, element: <AdminDashboard /> },
              { path: 'users', element: <AdminUsers /> },
            ],
          },
        ],
      },

      // Catch-all
      { path: '*', element: <NotFound /> },
    ],
  },
];
```

---

## Nested Routes and Layouts

```tsx
// RootLayout — shared across all routes
function RootLayout() {
  return (
    <div className="app">
      <Header />
      <main>
        <Outlet /> {/* Child routes render here */}
      </main>
      <Footer />
    </div>
  );
}

// AdminLayout — shared across admin routes
function AdminLayout() {
  return (
    <div className="admin">
      <AdminSidebar />
      <div className="admin__content">
        <Outlet />
      </div>
    </div>
  );
}
```

### Layout Routes (Pathless)

Group routes under a shared layout without adding a URL segment:

```tsx
{
  // No path — just provides layout
  element: <DashboardLayout />,
  children: [
    { path: 'overview', element: <Overview /> },
    { path: 'analytics', element: <Analytics /> },
  ],
}
```

---

## Loaders (Data Fetching)

Loaders fetch data **before** the route component renders. Equivalent to Angular resolvers.

```tsx
// Define loader
async function usersLoader(): Promise<User[]> {
  const response = await fetch('/api/users');
  if (!response.ok) throw new Response('Failed', { status: response.status });
  return response.json();
}

// Use in route config
{ path: 'users', element: <UsersPage />, loader: usersLoader }

// Access in component
import { useLoaderData } from 'react-router-dom';

function UsersPage() {
  const users = useLoaderData() as User[];
  return <UserList users={users} />;
}
```

### Loader with Parameters

```tsx
import { LoaderFunctionArgs } from 'react-router-dom';

async function userDetailLoader({ params }: LoaderFunctionArgs) {
  const response = await fetch(`/api/users/${params.id}`);
  if (!response.ok) {
    throw new Response('User not found', { status: 404 });
  }
  return response.json();
}

function UserDetail() {
  const user = useLoaderData() as User;
  return <div>{user.name}</div>;
}
```

### Loader with TanStack Query

Combine router loaders with query caching:

```tsx
function usersLoader(queryClient: QueryClient) {
  return async () => {
    const query = { queryKey: ['users'], queryFn: fetchUsers };
    // Return cached data or fetch
    return queryClient.getQueryData(query.queryKey) ??
      (await queryClient.fetchQuery(query));
  };
}

// Route config
{ path: 'users', loader: usersLoader(queryClient), element: <UsersPage /> }

// Component still uses useQuery for reactivity
function UsersPage() {
  const { data: users } = useQuery({ queryKey: ['users'], queryFn: fetchUsers });
  return <UserList users={users!} />;
}
```

---

## defer() and Await (Non-Blocking Data)

Load the page immediately, stream data as it resolves. Equivalent to Angular's non-blocking service prefetch pattern.

```tsx
import { defer, Await, useLoaderData } from 'react-router-dom';

// Loader returns deferred data
function dashboardLoader() {
  return defer({
    user: fetchCurrentUser(),        // Critical — awaited before render
    stats: fetchDashboardStats(),    // Non-critical — streamed
    activity: fetchRecentActivity(), // Non-critical — streamed
  });
}

// Component renders immediately, deferred data fills in
function Dashboard() {
  const { user, stats, activity } = useLoaderData() as {
    user: User;
    stats: Promise<Stats>;
    activity: Promise<Activity[]>;
  };

  return (
    <div>
      {/* Available immediately */}
      <h1>Welcome, {user.name}</h1>

      {/* Streams in when ready */}
      <Suspense fallback={<StatsPlaceholder />}>
        <Await resolve={stats}>
          {(resolvedStats) => <StatsPanel stats={resolvedStats} />}
        </Await>
      </Suspense>

      <Suspense fallback={<ActivityPlaceholder />}>
        <Await resolve={activity}>
          {(resolvedActivity) => <ActivityFeed items={resolvedActivity} />}
        </Await>
      </Suspense>
    </div>
  );
}
```

---

## Code Splitting (Lazy Routes)

### React.lazy + Suspense

```tsx
const UsersPage = React.lazy(() => import('./features/users/UsersPage'));
const SettingsPage = React.lazy(() => import('./features/settings/SettingsPage'));

const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    children: [
      {
        path: 'users',
        element: (
          <Suspense fallback={<PageSkeleton />}>
            <UsersPage />
          </Suspense>
        ),
      },
      {
        path: 'settings',
        element: (
          <Suspense fallback={<PageSkeleton />}>
            <SettingsPage />
          </Suspense>
        ),
      },
    ],
  },
]);
```

### Preloading Strategies

#### Preload on Hover

```tsx
const UsersPage = React.lazy(() => import('./features/users/UsersPage'));

// Preload function
const preloadUsersPage = () => import('./features/users/UsersPage');

function NavLink() {
  return (
    <Link to="/users" onMouseEnter={preloadUsersPage}>
      Users
    </Link>
  );
}
```

#### Preload on Viewport Intersection

```tsx
function PreloadOnVisible({ preload, children }: {
  preload: () => void;
  children: React.ReactNode;
}) {
  const ref = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => { if (entry.isIntersecting) preload(); },
      { threshold: 0.1 },
    );
    if (ref.current) observer.observe(ref.current);
    return () => observer.disconnect();
  }, [preload]);

  return <div ref={ref}>{children}</div>;
}
```

#### Preload on Idle

```tsx
useEffect(() => {
  if ('requestIdleCallback' in window) {
    requestIdleCallback(() => {
      import('./features/settings/SettingsPage');
      import('./features/profile/ProfilePage');
    });
  }
}, []);
```

### Route-Level vs Component-Level Splitting

| Strategy | When | Example |
|----------|------|---------|
| Route-level | Always for page components | `React.lazy(() => import('./pages/Users'))` |
| Component-level | Heavy components (charts, editors) | `React.lazy(() => import('./components/Chart'))` |
| Library-level | Large optional deps | `React.lazy(() => import('./PdfViewer'))` |

---

## Auth Guards (Protected Routes)

### Layout-Based Guard

```tsx
function AuthGuard() {
  const { user, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) return <FullPageSpinner />;

  if (!user) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return <Outlet />;
}

// Route config
{
  element: <AuthGuard />,
  children: [
    { path: 'dashboard', element: <Dashboard /> },
    { path: 'profile', element: <Profile /> },
  ],
}
```

### Role-Based Guard

```tsx
function RoleGuard({ roles }: { roles: string[] }) {
  const { user } = useAuth();

  if (!user || !roles.includes(user.role)) {
    return <Navigate to="/unauthorized" replace />;
  }

  return <Outlet />;
}

// Route config
{
  element: <RoleGuard roles={['admin']} />,
  children: [
    { path: 'admin', element: <AdminDashboard /> },
  ],
}
```

### Redirect After Login

```tsx
function LoginPage() {
  const location = useLocation();
  const navigate = useNavigate();
  const { login } = useAuth();

  const from = (location.state as { from?: Location })?.from?.pathname || '/';

  async function handleLogin(credentials: Credentials) {
    await login(credentials);
    navigate(from, { replace: true });
  }

  return <LoginForm onSubmit={handleLogin} />;
}
```

---

## Navigation

### Programmatic Navigation

```tsx
import { useNavigate } from 'react-router-dom';

function UserActions({ userId }: { userId: string }) {
  const navigate = useNavigate();

  function handleEdit() {
    navigate(`/users/${userId}/edit`);
  }

  function handleBack() {
    navigate(-1); // Go back
  }

  return (
    <>
      <button onClick={handleEdit}>Edit</button>
      <button onClick={handleBack}>Back</button>
    </>
  );
}
```

### Search Params

```tsx
import { useSearchParams } from 'react-router-dom';

function UserList() {
  const [searchParams, setSearchParams] = useSearchParams();

  const page = Number(searchParams.get('page') ?? '1');
  const filter = searchParams.get('filter') ?? '';

  function setPage(newPage: number) {
    setSearchParams(prev => {
      prev.set('page', String(newPage));
      return prev;
    });
  }

  return (
    <>
      <input
        value={filter}
        onChange={e => setSearchParams({ filter: e.target.value, page: '1' })}
      />
      <Pagination page={page} onPageChange={setPage} />
    </>
  );
}
```

---

## Error Handling

```tsx
import { useRouteError, isRouteErrorResponse } from 'react-router-dom';

function ErrorPage() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    return (
      <div>
        <h1>{error.status}</h1>
        <p>{error.statusText}</p>
      </div>
    );
  }

  return (
    <div>
      <h1>Unexpected Error</h1>
      <p>{(error as Error).message}</p>
    </div>
  );
}

// Per-route error boundaries
{
  path: 'users',
  element: <UsersPage />,
  errorElement: <UsersError />,
  loader: usersLoader,
}
```

---

## Checklist

- [ ] Route config centralized (not scattered)
- [ ] Nested routes with layouts (Outlet)
- [ ] Lazy loading for all page-level routes
- [ ] Loaders for data prefetching (or TanStack Query)
- [ ] Auth guards via layout routes
- [ ] Error boundaries per route section
- [ ] Search params for URL-shareable state (filters, pagination)
- [ ] Preloading strategy (hover, idle, or viewport)
- [ ] 404 catch-all route defined

---

## See Also

- `performance.md` — Code splitting strategies
- `data-fetching.md` — TanStack Query with route loaders
- `security.md` — Route protection, auth patterns
- `architecture.md` — Feature-based route organization
- `../../cs/optimization/lazy-evaluation.md` — Lazy loading theory
