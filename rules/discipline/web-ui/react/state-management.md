# React — State Management

Context API, Zustand, and Jotai — when to use which, performance considerations, and patterns.

→ `cs/architecture/state-machines.md`

---

## State Categories

| Category | Examples | Solution |
|----------|----------|----------|
| **UI state** | Modal open, sidebar collapsed, active tab | `useState` / `useReducer` locally |
| **Form state** | Input values, validation, submission | `useState` / React Hook Form / Formik |
| **Server state** | API data, cache, loading/error | TanStack Query / SWR (see `data-fetching.md`) |
| **Global client state** | Theme, locale, auth user, feature flags | Context / Zustand / Jotai |
| **URL state** | Current route, search params, filters | React Router (`useSearchParams`, `useParams`) |

**Key insight:** Most "state management" problems are actually **server state** problems. Use TanStack Query for API data — don't put it in Redux/Zustand.

---

## React Context

### When to Use

- Values that change **infrequently**: theme, locale, auth user
- Data that many components need at different depths
- Dependency injection (providing services/config)

### When NOT to Use

- Frequently updating values (causes re-renders of all consumers)
- Complex state with many actions (use Zustand/Redux instead)
- Server data (use TanStack Query)

### Basic Pattern

```tsx
// 1. Create context with type
interface AuthContextType {
  user: User | null;
  login: (credentials: Credentials) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | null>(null);

// 2. Create provider
function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);

  const login = useCallback(async (credentials: Credentials) => {
    const user = await authApi.login(credentials);
    setUser(user);
  }, []);

  const logout = useCallback(() => {
    authApi.logout();
    setUser(null);
  }, []);

  const value = useMemo(() => ({ user, login, logout }), [user, login, logout]);

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

// 3. Create typed hook
function useAuth(): AuthContextType {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth must be used within AuthProvider');
  return context;
}

// 4. Use in components
function UserMenu() {
  const { user, logout } = useAuth();
  if (!user) return <LoginButton />;
  return <button onClick={logout}>{user.name}</button>;
}
```

### Context Performance Pitfall

**Problem:** Every consumer re-renders when any part of the context value changes.

```tsx
// ❌ All consumers re-render when ANY value changes
const value = { user, theme, locale, settings };
return <AppContext.Provider value={value}>{children}</AppContext.Provider>;
```

**Solution:** Split contexts by update frequency.

```tsx
// ✅ Separate contexts
<AuthContext.Provider value={authValue}>
  <ThemeContext.Provider value={themeValue}>
    <LocaleContext.Provider value={localeValue}>
      {children}
    </LocaleContext.Provider>
  </ThemeContext.Provider>
</AuthContext.Provider>
```

### Context + useReducer

For medium-complexity state that doesn't warrant an external library:

```tsx
interface AppState {
  theme: 'light' | 'dark';
  sidebarOpen: boolean;
  notifications: Notification[];
}

type AppAction =
  | { type: 'TOGGLE_THEME' }
  | { type: 'TOGGLE_SIDEBAR' }
  | { type: 'ADD_NOTIFICATION'; payload: Notification }
  | { type: 'DISMISS_NOTIFICATION'; id: string };

const AppStateContext = createContext<AppState | null>(null);
const AppDispatchContext = createContext<React.Dispatch<AppAction> | null>(null);

function AppProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = useReducer(appReducer, initialState);
  return (
    <AppStateContext.Provider value={state}>
      <AppDispatchContext.Provider value={dispatch}>
        {children}
      </AppDispatchContext.Provider>
    </AppStateContext.Provider>
  );
}

// Separate state and dispatch contexts prevents unnecessary re-renders
// Components that only dispatch don't re-render when state changes
```

---

## Zustand

Lightweight store (< 1kb). No boilerplate, no providers, works outside React.

### When to Use

- Global client state that updates frequently
- State shared across many components
- When Context re-render performance is a problem
- When you want store logic outside React (utils, services)

### Basic Store

```tsx
import { create } from 'zustand';

interface CounterStore {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
}

const useCounterStore = create<CounterStore>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}));

// Usage — no provider needed
function Counter() {
  const count = useCounterStore((state) => state.count);
  const increment = useCounterStore((state) => state.increment);
  return <button onClick={increment}>{count}</button>;
}
```

### Selectors (Performance)

```tsx
// ✅ Select only what you need — component only re-renders when selected value changes
const count = useCounterStore((state) => state.count);

// ❌ Selecting entire store — re-renders on any change
const store = useCounterStore();
```

### Middleware

```tsx
import { create } from 'zustand';
import { devtools, persist, immer } from 'zustand/middleware';

const useStore = create<StoreState>()(
  devtools(
    persist(
      immer((set) => ({
        users: [],
        addUser: (user: User) =>
          set((state) => {
            state.users.push(user); // Immer allows "mutations"
          }),
      })),
      { name: 'app-storage' }, // localStorage key
    ),
  ),
);
```

| Middleware | Purpose |
|-----------|---------|
| `devtools` | Redux DevTools integration |
| `persist` | Save to localStorage/sessionStorage |
| `immer` | Write "mutable" updates (Immer handles immutability) |
| `subscribeWithSelector` | Subscribe to specific state slices |

### Async Actions

```tsx
const useUserStore = create<UserStore>((set, get) => ({
  users: [],
  loading: false,
  error: null,

  fetchUsers: async () => {
    set({ loading: true, error: null });
    try {
      const users = await api.getUsers();
      set({ users, loading: false });
    } catch (error) {
      set({ error: error as Error, loading: false });
    }
  },

  // Access current state with get()
  getUserById: (id: string) => get().users.find(u => u.id === id),
}));
```

### Store Slices

Split large stores into composable slices:

```tsx
interface AuthSlice {
  user: User | null;
  login: (creds: Credentials) => Promise<void>;
  logout: () => void;
}

interface UISlice {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

const createAuthSlice: StateCreator<AuthSlice & UISlice, [], [], AuthSlice> = (set) => ({
  user: null,
  login: async (creds) => { /* ... */ },
  logout: () => set({ user: null }),
});

const createUISlice: StateCreator<AuthSlice & UISlice, [], [], UISlice> = (set) => ({
  theme: 'light',
  toggleTheme: () => set((state) => ({ theme: state.theme === 'light' ? 'dark' : 'light' })),
});

const useStore = create<AuthSlice & UISlice>()((...args) => ({
  ...createAuthSlice(...args),
  ...createUISlice(...args),
}));
```

---

## Jotai

Atomic state management. Each piece of state is an **atom** — components subscribe to individual atoms.

### When to Use

- Fine-grained reactivity needed (many independent state pieces)
- Derived state is common (computed atoms)
- You want atom-level subscription (no selector boilerplate)
- Simpler mental model than Zustand for certain patterns

### Basic Atoms

```tsx
import { atom, useAtom, useAtomValue, useSetAtom } from 'jotai';

// Primitive atom
const countAtom = atom(0);

// Usage
function Counter() {
  const [count, setCount] = useAtom(countAtom);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}

// Read-only (useAtomValue) or write-only (useSetAtom)
function Display() {
  const count = useAtomValue(countAtom); // Only re-renders when count changes
  return <span>{count}</span>;
}

function IncrementButton() {
  const setCount = useSetAtom(countAtom); // Never re-renders from count changes
  return <button onClick={() => setCount(c => c + 1)}>+</button>;
}
```

### Derived Atoms

```tsx
const usersAtom = atom<User[]>([]);
const filterAtom = atom('');

// Read-only derived atom
const filteredUsersAtom = atom((get) => {
  const users = get(usersAtom);
  const filter = get(filterAtom);
  return users.filter(u => u.name.includes(filter));
});

// Read-write derived atom
const uppercaseFilterAtom = atom(
  (get) => get(filterAtom).toUpperCase(),
  (_get, set, newValue: string) => set(filterAtom, newValue.toLowerCase()),
);
```

### Async Atoms

```tsx
const userAtom = atom(async () => {
  const response = await fetch('/api/user');
  return response.json();
});

// Component using async atom — wrap in Suspense
function UserProfile() {
  const user = useAtomValue(userAtom); // Suspends until resolved
  return <div>{user.name}</div>;
}

<Suspense fallback={<Loading />}>
  <UserProfile />
</Suspense>
```

### Atom Families

```tsx
import { atomFamily } from 'jotai/utils';

const userAtomFamily = atomFamily((id: string) =>
  atom(async () => {
    const response = await fetch(`/api/users/${id}`);
    return response.json();
  }),
);

function UserCard({ id }: { id: string }) {
  const user = useAtomValue(userAtomFamily(id));
  return <div>{user.name}</div>;
}
```

---

## Decision Matrix

| Criteria | Context | Zustand | Jotai | Redux (see `redux.md`) |
|----------|---------|---------|-------|------------------------|
| **Bundle size** | 0 (built-in) | ~1kb | ~2kb | ~10kb+ |
| **Boilerplate** | Medium | Low | Low | Medium-High |
| **DevTools** | React DevTools | Redux DevTools | Jotai DevTools | Redux DevTools |
| **Provider needed** | Yes | No | Optional | Yes |
| **Update frequency** | Low (re-render issue) | High | High | High |
| **Derived state** | Manual (useMemo) | Selectors | Derived atoms (built-in) | createSelector |
| **Async** | Manual | Built-in | Built-in (Suspense) | Thunks/Sagas |
| **Outside React** | No | Yes | No | Yes |
| **Learning curve** | Low | Low | Low | Medium |
| **Best for** | Theme, auth, locale | Global UI state, medium apps | Fine-grained, derived state | Large apps, complex flows |

### Quick Decision

```
Is it server data?
  → TanStack Query (not state management)

Is it URL state?
  → React Router (useSearchParams)

Is it used by 1-2 components?
  → useState / useReducer locally

Is it infrequently changing global data (theme, auth)?
  → Context

Is it frequently changing global data?
  → Zustand (simple) or Jotai (derived-heavy)

Is it complex with many actions, middleware, side effects?
  → Redux Toolkit (see redux.md)
```

---

## Combining Approaches

Most real apps use multiple approaches:

```tsx
function App() {
  return (
    // Context: auth, theme (infrequent changes)
    <AuthProvider>
      <ThemeProvider>
        {/* TanStack Query: server data */}
        <QueryClientProvider client={queryClient}>
          {/* Zustand: UI state (used via hooks, no provider) */}
          <Router />
        </QueryClientProvider>
      </ThemeProvider>
    </AuthProvider>
  );
}
```

---

## Checklist

- [ ] Server data uses TanStack Query / SWR (not client state)
- [ ] URL state uses React Router
- [ ] Local state stays local (useState/useReducer)
- [ ] Context split by update frequency
- [ ] Context values memoized (useMemo)
- [ ] Zustand selectors used (not full store)
- [ ] No unnecessary global state (colocate first)

---

## See Also

- `redux.md` — Redux Toolkit for complex state
- `mobx.md` — MobX observable state
- `data-fetching.md` — Server state (TanStack Query, SWR)
- `hooks.md` — useState, useReducer, useContext
- `props-and-state.md` — Local state patterns
- `../../cs/architecture/state-machines.md` — State machine patterns
- `../../patterns/functional/pub-sub.md` — Event-driven state communication
