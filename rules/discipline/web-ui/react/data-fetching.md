# React — Data Fetching

Fetch API, Axios, TanStack Query, SWR, Suspense, GraphQL, and server state management.

→ `cs/optimization/memoization.md`

---

## Server State vs Client State

| Concern             | Server State                     | Client State                     |
| ------------------- | -------------------------------- | -------------------------------- |
| **Source of truth** | Remote server                    | Local app                        |
| **Examples**        | Users, posts, orders             | Theme, sidebar open, form values |
| **Challenges**      | Caching, staleness, sync         | Simple state management          |
| **Solution**        | TanStack Query / SWR / RTK Query | useState / Zustand / Redux       |

**Key insight:** Server state has fundamentally different challenges than client state. Don't manage API data with Redux/Zustand — use a purpose-built solution.

---

## TanStack Query (Recommended)

### Setup

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5 minutes — data considered fresh
      gcTime: 10 * 60 * 1000, // 10 minutes — garbage collect unused
      retry: 3, // Retry failed requests
      refetchOnWindowFocus: true, // Refetch when tab regains focus
    },
  },
});

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Router />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

### useQuery (Read Data)

```tsx
import { useQuery } from '@tanstack/react-query';

function UserList() {
  const {
    data: users,
    isLoading, // First load (no cached data)
    isFetching, // Any fetch (including background refetch)
    isError,
    error,
    refetch,
  } = useQuery({
    queryKey: ['users'],
    queryFn: () => api.getUsers(),
  });

  if (isLoading) return <Spinner />;
  if (isError) return <ErrorMessage error={error} onRetry={refetch} />;

  return (
    <ul>
      {users.map((user) => (
        <UserItem key={user.id} user={user} />
      ))}
    </ul>
  );
}
```

### Query Keys

```tsx
// Simple
useQuery({ queryKey: ['users'], queryFn: fetchUsers });

// With parameters
useQuery({ queryKey: ['users', userId], queryFn: () => fetchUser(userId) });

// With filters
useQuery({
  queryKey: ['users', { status: 'active', page: 1 }],
  queryFn: () => fetchUsers({ status: 'active', page: 1 }),
});

// Hierarchical — invalidating ['users'] also invalidates ['users', userId]
```

### Dependent Queries

```tsx
function UserPosts({ userId }: { userId: string }) {
  const { data: user } = useQuery({
    queryKey: ['users', userId],
    queryFn: () => fetchUser(userId),
  });

  const { data: posts } = useQuery({
    queryKey: ['posts', { authorId: user?.id }],
    queryFn: () => fetchPosts(user!.id),
    enabled: !!user, // Only fetch when user is loaded
  });

  return <PostList posts={posts} />;
}
```

### useMutation (Write Data)

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query';

function CreateUserForm() {
  const queryClient = useQueryClient();

  const createUser = useMutation({
    mutationFn: (newUser: CreateUserDto) => api.createUser(newUser),
    onSuccess: () => {
      // Invalidate and refetch user list
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
    onError: (error) => {
      toast.error(`Failed to create user: ${error.message}`);
    },
  });

  function handleSubmit(data: CreateUserDto) {
    createUser.mutate(data);
  }

  return (
    <form onSubmit={handleSubmit}>
      {/* ... */}
      <button disabled={createUser.isPending}>
        {createUser.isPending ? 'Creating...' : 'Create User'}
      </button>
    </form>
  );
}
```

### Optimistic Updates

```tsx
const updateUser = useMutation({
  mutationFn: ({ id, changes }: { id: string; changes: Partial<User> }) =>
    api.updateUser(id, changes),

  onMutate: async ({ id, changes }) => {
    // Cancel in-flight queries
    await queryClient.cancelQueries({ queryKey: ['users'] });

    // Snapshot previous value
    const previousUsers = queryClient.getQueryData<User[]>(['users']);

    // Optimistically update
    queryClient.setQueryData<User[]>(['users'], (old) =>
      old?.map((u) => (u.id === id ? { ...u, ...changes } : u)),
    );

    return { previousUsers }; // Context for rollback
  },

  onError: (_error, _variables, context) => {
    // Rollback on error
    queryClient.setQueryData(['users'], context?.previousUsers);
  },

  onSettled: () => {
    // Refetch to ensure server truth
    queryClient.invalidateQueries({ queryKey: ['users'] });
  },
});
```

### Infinite Queries (Pagination)

```tsx
import { useInfiniteQuery } from '@tanstack/react-query';

function InfiniteUserList() {
  const { data, fetchNextPage, hasNextPage, isFetchingNextPage } =
    useInfiniteQuery({
      queryKey: ['users', 'infinite'],
      queryFn: ({ pageParam }) => fetchUsers({ cursor: pageParam }),
      initialPageParam: undefined as string | undefined,
      getNextPageParam: (lastPage) => lastPage.nextCursor,
    });

  const users = data?.pages.flatMap((page) => page.items) ?? [];

  return (
    <>
      <ul>
        {users.map((u) => (
          <UserItem key={u.id} user={u} />
        ))}
      </ul>
      {hasNextPage && (
        <button onClick={() => fetchNextPage()} disabled={isFetchingNextPage}>
          {isFetchingNextPage ? 'Loading...' : 'Load More'}
        </button>
      )}
    </>
  );
}
```

### Prefetching

```tsx
// Prefetch on hover
function UserLink({ userId }: { userId: string }) {
  const queryClient = useQueryClient();

  const prefetch = () => {
    queryClient.prefetchQuery({
      queryKey: ['users', userId],
      queryFn: () => fetchUser(userId),
      staleTime: 5 * 60 * 1000,
    });
  };

  return (
    <Link to={`/users/${userId}`} onMouseEnter={prefetch}>
      View User
    </Link>
  );
}
```

---

## SWR

Lighter alternative to TanStack Query. Similar stale-while-revalidate pattern.

```tsx
import useSWR from 'swr';

const fetcher = (url: string) => fetch(url).then((r) => r.json());

function UserProfile({ userId }: { userId: string }) {
  const { data, error, isLoading, mutate } = useSWR(
    `/api/users/${userId}`,
    fetcher,
  );

  if (isLoading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;
  return <div>{data.name}</div>;
}
```

### TanStack Query vs SWR

| Feature            | TanStack Query               | SWR                     |
| ------------------ | ---------------------------- | ----------------------- |
| Bundle size        | ~13kb                        | ~4kb                    |
| DevTools           | Excellent                    | Basic                   |
| Mutations          | Built-in (useMutation)       | Manual (mutate)         |
| Infinite queries   | Built-in                     | Built-in                |
| Optimistic updates | First-class                  | Manual                  |
| Cache invalidation | Tag-based (queryKey)         | Key-based               |
| Offline support    | Built-in                     | Plugin                  |
| Parallel queries   | Built-in                     | Built-in                |
| **Best for**       | Complex apps, many mutations | Simple apps, read-heavy |

---

## Suspense for Data Fetching

### With TanStack Query

```tsx
function UserProfile({ userId }: { userId: string }) {
  // useSuspenseQuery throws promise — caught by Suspense boundary
  const { data: user } = useSuspenseQuery({
    queryKey: ['users', userId],
    queryFn: () => fetchUser(userId),
  });

  // No loading/error checks needed — Suspense handles loading,
  // ErrorBoundary handles errors
  return <div>{user.name}</div>;
}

// Parent wraps with Suspense + ErrorBoundary
function UserPage({ userId }: { userId: string }) {
  return (
    <ErrorBoundary fallback={<ErrorMessage />}>
      <Suspense fallback={<Spinner />}>
        <UserProfile userId={userId} />
      </Suspense>
    </ErrorBoundary>
  );
}
```

### React 19 `use()`

```tsx
// Read a promise during render
function UserProfile({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise);
  return <div>{user.name}</div>;
}
```

---

## GraphQL

### Apollo Client

```tsx
import {
  ApolloClient,
  InMemoryCache,
  ApolloProvider,
  gql,
  useQuery,
} from '@apollo/client';

const client = new ApolloClient({
  uri: '/graphql',
  cache: new InMemoryCache(),
});

function App() {
  return (
    <ApolloProvider client={client}>
      <Router />
    </ApolloProvider>
  );
}

// Query
const GET_USERS = gql`
  query GetUsers($status: String) {
    users(status: $status) {
      id
      name
      email
    }
  }
`;

function UserList() {
  const { data, loading, error } = useQuery(GET_USERS, {
    variables: { status: 'active' },
  });

  if (loading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;
  return (
    <ul>
      {data.users.map((u: User) => (
        <UserItem key={u.id} user={u} />
      ))}
    </ul>
  );
}

// Mutation
const CREATE_USER = gql`
  mutation CreateUser($input: CreateUserInput!) {
    createUser(input: $input) {
      id
      name
    }
  }
`;

function CreateUserForm() {
  const [createUser, { loading }] = useMutation(CREATE_USER, {
    refetchQueries: [{ query: GET_USERS }],
  });

  async function handleSubmit(data: CreateUserDto) {
    await createUser({ variables: { input: data } });
  }

  return <form onSubmit={handleSubmit}>{/* ... */}</form>;
}
```

### urql (Lighter Alternative)

```tsx
import { createClient, Provider, useQuery } from 'urql';

const client = createClient({ url: '/graphql' });

function App() {
  return (
    <Provider value={client}>
      <Router />
    </Provider>
  );
}

function UserList() {
  const [result] = useQuery({ query: GET_USERS });
  const { data, fetching, error } = result;
  // ...
}
```

### REST vs GraphQL

| Criteria            | REST                   | GraphQL                                |
| ------------------- | ---------------------- | -------------------------------------- |
| Over/under-fetching | Common                 | Solved (request exactly what you need) |
| Multiple resources  | Multiple requests      | Single request                         |
| Caching             | HTTP cache (simple)    | Normalized cache (complex)             |
| Error handling      | HTTP status codes      | 200 with errors field                  |
| File uploads        | Native                 | Requires spec/multipart                |
| Learning curve      | Low                    | Medium                                 |
| Tooling             | Widespread             | Specialized                            |
| **Best for**        | CRUD APIs, simple data | Complex data relationships, mobile     |

---

## HTTP Clients

TanStack Query, SWR, and RTK Query are **caching/state layers** that sit on top of an HTTP client. You still need something to make the actual request.

### Fetch API (Built-in)

The browser-native way to make HTTP requests. No dependencies required.

```typescript
// Basic GET
const response = await fetch('/api/users');
if (!response.ok) throw new Error(`HTTP ${response.status}`);
const users: User[] = await response.json();

// POST with JSON body
const response = await fetch('/api/users', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name: 'Alice', email: 'alice@example.com' }),
});

// With AbortController (cancellation)
const controller = new AbortController();
const response = await fetch('/api/users', { signal: controller.signal });
// controller.abort() to cancel

// With timeout
const response = await fetch('/api/users', {
  signal: AbortSignal.timeout(10_000), // 10s timeout
});
```

**Fetch caveats:**

- Does **not** reject on HTTP errors (4xx, 5xx) — you must check `response.ok`
- Does **not** automatically serialize/deserialize JSON — you call `.json()` manually
- Does **not** support request/response interceptors natively
- Does **not** have built-in timeout (use `AbortSignal.timeout`)

### Axios

Popular third-party HTTP client (~14kb). Adds convenience over fetch.

```bash
npm install axios
```

```typescript
import axios from 'axios';

// Create configured instance
const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10_000,
  headers: { 'Content-Type': 'application/json' },
});

// Request interceptor (auth token)
api.interceptors.request.use((config) => {
  const token = getAuthToken();
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// Response interceptor (error handling)
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) redirectToLogin();
    return Promise.reject(error);
  },
);

// Usage — auto-serializes JSON, auto-throws on error status
const { data: users } = await api.get<User[]>('/users');
const { data: newUser } = await api.post<User>('/users', { name: 'Alice' });
await api.patch(`/users/${id}`, { name: 'Updated' });
await api.delete(`/users/${id}`);
```

### Axios with TanStack Query

```tsx
const api = axios.create({ baseURL: '/api' });

function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: async () => {
      const { data } = await api.get<User[]>('/users');
      return data;
    },
  });
}
```

### Fetch vs Axios

| Feature               | Fetch API                   | Axios                             |
| --------------------- | --------------------------- | --------------------------------- |
| **Bundle size**       | 0 (built-in)                | ~14kb                             |
| **JSON handling**     | Manual (`.json()`)          | Automatic                         |
| **Error on 4xx/5xx**  | No (`response.ok` check)    | Yes (throws)                      |
| **Interceptors**      | No (manual wrapper)         | Built-in                          |
| **Timeout**           | `AbortSignal.timeout`       | `timeout` option                  |
| **Cancellation**      | `AbortController`           | `CancelToken` / `AbortController` |
| **Progress tracking** | No                          | Yes (upload/download)             |
| **Node.js support**   | v18+ (experimental earlier) | Yes                               |
| **TypeScript**        | Built-in types              | Built-in types                    |

### When to Use Which

| Scenario                          | Recommendation                       |
| --------------------------------- | ------------------------------------ |
| Simple app, few API calls         | **Fetch** (no extra dependency)      |
| Need interceptors (auth, logging) | **Axios** or custom fetch wrapper    |
| File upload with progress         | **Axios**                            |
| Already using TanStack Query      | Either (Query handles caching/retry) |
| Minimizing bundle size            | **Fetch**                            |
| Team familiar with Axios          | **Axios**                            |

> **Note:** TanStack Query and SWR are **not** HTTP clients — they manage caching, deduplication, and state around whatever HTTP client you use (fetch, Axios, or anything else).

---

## API Client Layer

Regardless of whether you use Fetch or Axios, wrap your API calls in a typed client layer.

### With Fetch

```typescript
// services/api.ts — shared fetch wrapper
const BASE_URL = import.meta.env.VITE_API_URL;

async function fetchApi<T>(path: string, options?: RequestInit): Promise<T> {
  const response = await fetch(`${BASE_URL}${path}`, {
    headers: {
      'Content-Type': 'application/json',
      ...getAuthHeaders(),
    },
    ...options,
  });

  if (!response.ok) {
    throw new ApiError(response.status, await response.text());
  }

  return response.json();
}

export const api = {
  getUsers: () => fetchApi<User[]>('/users'),
  getUser: (id: string) => fetchApi<User>(`/users/${id}`),
  createUser: (data: CreateUserDto) =>
    fetchApi<User>('/users', { method: 'POST', body: JSON.stringify(data) }),
  updateUser: (id: string, data: Partial<User>) =>
    fetchApi<User>(`/users/${id}`, {
      method: 'PATCH',
      body: JSON.stringify(data),
    }),
  deleteUser: (id: string) =>
    fetchApi<void>(`/users/${id}`, { method: 'DELETE' }),
};
```

### With Axios

```typescript
// services/api.ts — shared Axios instance
import axios from 'axios';

const client = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10_000,
});

client.interceptors.request.use((config) => {
  const token = getAuthToken();
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

export const api = {
  getUsers: () => client.get<User[]>('/users').then((r) => r.data),
  getUser: (id: string) => client.get<User>(`/users/${id}`).then((r) => r.data),
  createUser: (data: CreateUserDto) =>
    client.post<User>('/users', data).then((r) => r.data),
  updateUser: (id: string, data: Partial<User>) =>
    client.patch<User>(`/users/${id}`, data).then((r) => r.data),
  deleteUser: (id: string) => client.delete(`/users/${id}`).then((r) => r.data),
};
```

> **Both patterns** expose the same `api` interface. TanStack Query / SWR calls work identically regardless of whether Fetch or Axios is underneath.

### Error Handling

```tsx
class ApiError extends Error {
  constructor(
    public status: number,
    public body: string,
  ) {
    super(`API Error ${status}: ${body}`);
    this.name = 'ApiError';
  }

  get isNotFound() {
    return this.status === 404;
  }
  get isUnauthorized() {
    return this.status === 401;
  }
  get isServerError() {
    return this.status >= 500;
  }
}

// Global error handler in TanStack Query
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: (failureCount, error) => {
        if (error instanceof ApiError && error.isNotFound) return false;
        return failureCount < 3;
      },
    },
    mutations: {
      onError: (error) => {
        if (error instanceof ApiError && error.isUnauthorized) {
          redirectToLogin();
        }
      },
    },
  },
});
```

---

## Decision Matrix

| Question                           | Solution                          |
| ---------------------------------- | --------------------------------- |
| REST API, many queries + mutations | TanStack Query (+ fetch or Axios) |
| REST API, mostly reads, small app  | SWR (+ fetch or Axios)            |
| REST API, already using Redux      | RTK Query                         |
| GraphQL API                        | Apollo Client or urql             |
| Simple one-off fetch               | Plain fetch + useState (rare)     |
| Need interceptors (auth, logging)  | Axios (or custom fetch wrapper)   |
| Minimize dependencies              | Fetch API (built-in)              |
| File upload with progress          | Axios                             |
| Need Suspense integration          | useSuspenseQuery (TanStack)       |

---

## Checklist

- [ ] Server state managed with TanStack Query / SWR (not Redux/Zustand)
- [ ] API client layer abstracted (not fetch calls in components)
- [ ] Query keys are structured and hierarchical
- [ ] Stale time configured appropriately
- [ ] Error handling covers auth errors, network errors, server errors
- [ ] Loading/error states handled in UI
- [ ] Mutations invalidate relevant queries
- [ ] Optimistic updates for user-facing mutations
- [ ] DevTools enabled in development
- [ ] Prefetching for predictable navigation

---

## See Also

- `state-management.md` — Client state alternatives
- `redux.md` — RTK Query (Redux-integrated data fetching)
- `performance.md` — Suspense, code splitting
- `routing.md` — Route loaders for data prefetching
- `security.md` — Auth token management in fetch
- `../../cs/optimization/memoization.md` — Cache strategies
