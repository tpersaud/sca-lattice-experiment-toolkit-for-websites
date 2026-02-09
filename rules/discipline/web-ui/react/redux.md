# React — Redux

Redux Toolkit, RTK Query, slices, middleware, selectors, and entity adapter.

→ `patterns/behavioral/command.md`, `cs/functional/pure-functions.md`, `cs/architecture/state-machines.md`, `cs/architecture/flux.md`

---

## When to Use Redux

- Large apps with complex shared state
- Many actions with side effects (async workflows)
- Need time-travel debugging
- Team already knows Redux
- State logic is shared across many features

**Don't use Redux for:**
- Server data (use TanStack Query)
- Simple UI state (use useState/Zustand)
- Small apps (overhead not justified)

---

## Redux Toolkit (RTK)

RTK is the official, opinionated way to use Redux. Never use vanilla Redux for new projects.

### Store Setup

```tsx
import { configureStore } from '@reduxjs/toolkit';
import { TypedUseSelectorHook, useDispatch, useSelector } from 'react-redux';

const store = configureStore({
  reducer: {
    users: usersReducer,
    posts: postsReducer,
    ui: uiReducer,
  },
});

// Typed hooks
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;

export const useAppDispatch: () => AppDispatch = useDispatch;
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

### Provider

```tsx
import { Provider } from 'react-redux';

function App() {
  return (
    <Provider store={store}>
      <Router />
    </Provider>
  );
}
```

---

## Slices

### createSlice

```tsx
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface UsersState {
  items: User[];
  selectedId: string | null;
  filter: string;
}

const initialState: UsersState = {
  items: [],
  selectedId: null,
  filter: '',
};

const usersSlice = createSlice({
  name: 'users',
  initialState,
  reducers: {
    setFilter(state, action: PayloadAction<string>) {
      state.filter = action.payload; // Immer allows "mutations"
    },
    selectUser(state, action: PayloadAction<string>) {
      state.selectedId = action.payload;
    },
    addUser(state, action: PayloadAction<User>) {
      state.items.push(action.payload); // Immer handles immutability
    },
    removeUser(state, action: PayloadAction<string>) {
      state.items = state.items.filter(u => u.id !== action.payload);
    },
    updateUser(state, action: PayloadAction<{ id: string; changes: Partial<User> }>) {
      const user = state.items.find(u => u.id === action.payload.id);
      if (user) Object.assign(user, action.payload.changes);
    },
  },
});

export const { setFilter, selectUser, addUser, removeUser, updateUser } = usersSlice.actions;
export default usersSlice.reducer;
```

> **Immer under the hood:** RTK uses Immer, so you can write "mutating" code in reducers. Immer produces immutable updates. This is intentional and correct.

### Prepare Callback

Add metadata to actions before they reach the reducer:

```tsx
const todosSlice = createSlice({
  name: 'todos',
  initialState: [] as Todo[],
  reducers: {
    addTodo: {
      reducer(state, action: PayloadAction<Todo>) {
        state.push(action.payload);
      },
      prepare(text: string) {
        return {
          payload: {
            id: crypto.randomUUID(),
            text,
            completed: false,
            createdAt: new Date().toISOString(),
          },
        };
      },
    },
  },
});
```

---

## Async Thunks

### createAsyncThunk

```tsx
import { createAsyncThunk } from '@reduxjs/toolkit';

export const fetchUsers = createAsyncThunk(
  'users/fetchUsers',
  async (_, { rejectWithValue }) => {
    try {
      const response = await api.getUsers();
      return response.data;
    } catch (error) {
      return rejectWithValue((error as Error).message);
    }
  },
);

// Handle in slice
const usersSlice = createSlice({
  name: 'users',
  initialState: {
    items: [] as User[],
    loading: false,
    error: null as string | null,
  },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.loading = false;
        state.items = action.payload;
      })
      .addCase(fetchUsers.rejected, (state, action) => {
        state.loading = false;
        state.error = action.payload as string;
      });
  },
});
```

### Thunk with Parameters

```tsx
export const fetchUserById = createAsyncThunk(
  'users/fetchById',
  async (userId: string, { getState, dispatch }) => {
    const state = getState() as RootState;
    // Can access state and dispatch other actions
    const response = await api.getUser(userId);
    return response.data;
  },
);
```

---

## Selectors

### createSelector (Memoized)

```tsx
import { createSelector } from '@reduxjs/toolkit';

// Input selectors
const selectUsers = (state: RootState) => state.users.items;
const selectFilter = (state: RootState) => state.users.filter;

// Memoized selector — only recomputes when inputs change
export const selectFilteredUsers = createSelector(
  [selectUsers, selectFilter],
  (users, filter) => {
    if (!filter) return users;
    return users.filter(u =>
      u.name.toLowerCase().includes(filter.toLowerCase()),
    );
  },
);

// Parameterized selector
export const selectUserById = createSelector(
  [selectUsers, (_state: RootState, userId: string) => userId],
  (users, userId) => users.find(u => u.id === userId),
);

// Usage in component
function UserList() {
  const filteredUsers = useAppSelector(selectFilteredUsers);
  return <ul>{filteredUsers.map(u => <UserItem key={u.id} user={u} />)}</ul>;
}

function UserDetail({ userId }: { userId: string }) {
  const user = useAppSelector(state => selectUserById(state, userId));
  return user ? <div>{user.name}</div> : null;
}
```

→ `cs/optimization/memoization.md` — Selector memoization prevents unnecessary re-renders.

---

## Entity Adapter

Normalized state management for collections:

```tsx
import { createEntityAdapter, createSlice } from '@reduxjs/toolkit';

const usersAdapter = createEntityAdapter<User>({
  selectId: (user) => user.id,
  sortComparer: (a, b) => a.name.localeCompare(b.name),
});

const usersSlice = createSlice({
  name: 'users',
  initialState: usersAdapter.getInitialState({
    loading: false,
  }),
  reducers: {
    addUser: usersAdapter.addOne,
    addUsers: usersAdapter.addMany,
    updateUser: usersAdapter.updateOne,
    removeUser: usersAdapter.removeOne,
    setAllUsers: usersAdapter.setAll,
  },
  extraReducers: (builder) => {
    builder.addCase(fetchUsers.fulfilled, (state, action) => {
      usersAdapter.setAll(state, action.payload);
      state.loading = false;
    });
  },
});

// Generated selectors
export const {
  selectAll: selectAllUsers,
  selectById: selectUserById,
  selectIds: selectUserIds,
  selectTotal: selectUserCount,
} = usersAdapter.getSelectors((state: RootState) => state.users);
```

Entity adapter provides: `addOne`, `addMany`, `setOne`, `setAll`, `updateOne`, `updateMany`, `removeOne`, `removeMany`, `upsertOne`, `upsertMany`.

---

## RTK Query

Built-in data fetching and caching. **Use this instead of manual thunks for API data.**

### API Definition

```tsx
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const apiSlice = createApi({
  reducerPath: 'api',
  baseQuery: fetchBaseQuery({
    baseUrl: '/api',
    prepareHeaders: (headers, { getState }) => {
      const token = (getState() as RootState).auth.token;
      if (token) headers.set('Authorization', `Bearer ${token}`);
      return headers;
    },
  }),
  tagTypes: ['User', 'Post'],
  endpoints: (builder) => ({
    // Query (GET)
    getUsers: builder.query<User[], void>({
      query: () => '/users',
      providesTags: ['User'],
    }),

    getUserById: builder.query<User, string>({
      query: (id) => `/users/${id}`,
      providesTags: (result, error, id) => [{ type: 'User', id }],
    }),

    // Mutation (POST/PUT/DELETE)
    createUser: builder.mutation<User, Omit<User, 'id'>>({
      query: (newUser) => ({
        url: '/users',
        method: 'POST',
        body: newUser,
      }),
      invalidatesTags: ['User'], // Refetch user lists
    }),

    updateUser: builder.mutation<User, { id: string; changes: Partial<User> }>({
      query: ({ id, changes }) => ({
        url: `/users/${id}`,
        method: 'PATCH',
        body: changes,
      }),
      invalidatesTags: (result, error, { id }) => [{ type: 'User', id }],
    }),

    deleteUser: builder.mutation<void, string>({
      query: (id) => ({
        url: `/users/${id}`,
        method: 'DELETE',
      }),
      invalidatesTags: ['User'],
    }),
  }),
});

export const {
  useGetUsersQuery,
  useGetUserByIdQuery,
  useCreateUserMutation,
  useUpdateUserMutation,
  useDeleteUserMutation,
} = apiSlice;
```

### Store Setup with RTK Query

```tsx
const store = configureStore({
  reducer: {
    [apiSlice.reducerPath]: apiSlice.reducer,
    users: usersReducer,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(apiSlice.middleware),
});
```

### Usage in Components

```tsx
function UserList() {
  const { data: users, isLoading, error } = useGetUsersQuery();
  const [deleteUser] = useDeleteUserMutation();

  if (isLoading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;

  return (
    <ul>
      {users?.map(user => (
        <li key={user.id}>
          {user.name}
          <button onClick={() => deleteUser(user.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

### Optimistic Updates

```tsx
updateUser: builder.mutation<User, { id: string; changes: Partial<User> }>({
  query: ({ id, changes }) => ({
    url: `/users/${id}`,
    method: 'PATCH',
    body: changes,
  }),
  async onQueryStarted({ id, changes }, { dispatch, queryFulfilled }) {
    // Optimistic update
    const patchResult = dispatch(
      apiSlice.util.updateQueryData('getUsers', undefined, (draft) => {
        const user = draft.find(u => u.id === id);
        if (user) Object.assign(user, changes);
      }),
    );
    try {
      await queryFulfilled;
    } catch {
      patchResult.undo(); // Rollback on failure
    }
  },
  invalidatesTags: (result, error, { id }) => [{ type: 'User', id }],
}),
```

---

## Middleware

### Listener Middleware

RTK's recommended side-effect model (replaces redux-saga for most cases):

```tsx
import { createListenerMiddleware } from '@reduxjs/toolkit';

const listenerMiddleware = createListenerMiddleware();

// React to actions
listenerMiddleware.startListening({
  actionCreator: addUser,
  effect: async (action, listenerApi) => {
    // Run side effects
    await analytics.track('user_added', { userId: action.payload.id });

    // Conditional dispatch
    const state = listenerApi.getState() as RootState;
    if (state.users.items.length > 100) {
      listenerApi.dispatch(showWarning('User limit approaching'));
    }
  },
});

// Add to store
const store = configureStore({
  reducer: { /* ... */ },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().prepend(listenerMiddleware.middleware),
});
```

→ `patterns/functional/middleware.md` — Middleware pattern theory.

### When to Use Which

| Side Effect | Solution |
|-------------|----------|
| API calls | RTK Query (preferred) or createAsyncThunk |
| React to actions (analytics, logging) | Listener middleware |
| Complex async workflows | Listener middleware |
| Simple one-off async | createAsyncThunk |

---

## Redux DevTools

```tsx
// Enabled by default with configureStore
const store = configureStore({
  reducer: rootReducer,
  devTools: process.env.NODE_ENV !== 'production',
});
```

Features:
- Action history with payloads
- State diff between actions
- Time-travel debugging
- Action replay
- State export/import

---

## File Organization

```
src/
├── store/
│   ├── store.ts           ← configureStore, typed hooks
│   ├── rootReducer.ts     ← combineReducers (if needed)
│   └── middleware.ts       ← Listener middleware setup
├── features/
│   ├── users/
│   │   ├── usersSlice.ts  ← Slice + selectors
│   │   ├── usersApi.ts    ← RTK Query endpoints (or in shared api)
│   │   └── usersTypes.ts  ← Types
│   └── posts/
│       ├── postsSlice.ts
│       └── postsApi.ts
└── services/
    └── api.ts             ← Base RTK Query API (createApi)
```

---

## Checklist

- [ ] Using Redux Toolkit (not vanilla Redux)
- [ ] Typed hooks (`useAppDispatch`, `useAppSelector`)
- [ ] Slices for each feature domain
- [ ] Selectors with `createSelector` for derived data
- [ ] RTK Query for API data (not manual thunks)
- [ ] Cache invalidation tags configured
- [ ] Middleware for side effects (not in components)
- [ ] DevTools enabled in development only
- [ ] Entity adapter for normalized collections
- [ ] No direct state mutation outside Immer context

---

## See Also

- `state-management.md` — When to use Redux vs alternatives
- `data-fetching.md` — TanStack Query as Redux alternative for server state
- `testing.md` — Testing Redux stores
- `../../cs/architecture/flux.md` — Flux architecture (Redux origin)
- `../../cs/architecture/state-machines.md` — State transitions
- `../../cs/functional/pure-functions.md` — Reducers as pure functions
- `../../patterns/behavioral/command.md` — Actions as commands
- `../../patterns/functional/middleware.md` — Middleware pattern
