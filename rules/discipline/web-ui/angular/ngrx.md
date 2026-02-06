# NgRx State Management

Redux-inspired state management for Angular — Store, Actions, Reducers, Selectors, Effects, and SignalStore.

---

## Architecture Overview

```
Component ──dispatch──→ Action ──→ Reducer ──→ Store (state)
    ↑                      │                      │
    │                      ↓                      │
    │                   Effects ──→ Side effects   │
    │                   (HTTP, etc.)               │
    └────── select ←── Selectors ←─────────────────┘
```

NgRx implements the **Flux/Redux pattern**: unidirectional data flow with a single source of truth.

---

## Actions

Plain objects describing **what happened**. Type string + optional payload.

```typescript
import { createAction, props } from '@ngrx/store';

// No payload
export const loadUsers = createAction('[User Page] Load Users');

// With payload
export const loadUsersSuccess = createAction(
  '[User API] Load Users Success',
  props<{ users: User[] }>()
);

export const loadUsersFailure = createAction(
  '[User API] Load Users Failure',
  props<{ error: string }>()
);

export const selectUser = createAction(
  '[User List] Select User',
  props<{ userId: string }>()
);

export const deleteUser = createAction(
  '[User Detail] Delete User',
  props<{ userId: string }>()
);
```

### Action Naming Convention

```
[Source] Event Description

[User Page] Load Users        ← Component initiated
[User API] Load Users Success ← API response
[User API] Load Users Failure ← API error
[Router] Navigate to User     ← Router event
```

---

## Reducers

Pure functions: `(state, action) → newState`. No side effects.

```typescript
import { createReducer, on } from '@ngrx/store';

export interface UserState {
  users: User[];
  selectedUserId: string | null;
  loading: boolean;
  error: string | null;
}

const initialState: UserState = {
  users: [],
  selectedUserId: null,
  loading: false,
  error: null,
};

export const userReducer = createReducer(
  initialState,

  on(loadUsers, (state) => ({
    ...state,
    loading: true,
    error: null,
  })),

  on(loadUsersSuccess, (state, { users }) => ({
    ...state,
    users,
    loading: false,
  })),

  on(loadUsersFailure, (state, { error }) => ({
    ...state,
    loading: false,
    error,
  })),

  on(selectUser, (state, { userId }) => ({
    ...state,
    selectedUserId: userId,
  })),

  on(deleteUser, (state, { userId }) => ({
    ...state,
    users: state.users.filter(u => u.id !== userId),
  })),
);
```

---

## Selectors

Memoized projections of state. Compose small selectors into complex queries.

```typescript
import { createFeatureSelector, createSelector } from '@ngrx/store';

// Feature selector — selects the feature state slice
const selectUserState = createFeatureSelector<UserState>('users');

// Simple selectors
export const selectAllUsers = createSelector(
  selectUserState,
  state => state.users
);

export const selectUsersLoading = createSelector(
  selectUserState,
  state => state.loading
);

export const selectUsersError = createSelector(
  selectUserState,
  state => state.error
);

export const selectSelectedUserId = createSelector(
  selectUserState,
  state => state.selectedUserId
);

// Composed selector — derives from other selectors
export const selectSelectedUser = createSelector(
  selectAllUsers,
  selectSelectedUserId,
  (users, selectedId) => users.find(u => u.id === selectedId) ?? null
);

// Parameterized selector
export const selectUserById = (id: string) => createSelector(
  selectAllUsers,
  users => users.find(u => u.id === id) ?? null
);

// View model selector — shapes data for a specific component
export const selectUserListViewModel = createSelector(
  selectAllUsers,
  selectUsersLoading,
  selectUsersError,
  (users, loading, error) => ({ users, loading, error })
);
```

### Using Selectors

```typescript
@Component({
  template: `
    <ng-container *ngIf="vm$ | async as vm">
      <app-spinner *ngIf="vm.loading"></app-spinner>
      <app-error *ngIf="vm.error" [message]="vm.error"></app-error>
      <app-user-list *ngIf="!vm.loading" [users]="vm.users"></app-user-list>
    </ng-container>
  `
})
export class UserListPageComponent implements OnInit {
  vm$ = this.store.select(selectUserListViewModel);

  constructor(private store: Store) {}

  ngOnInit(): void {
    this.store.dispatch(loadUsers());
  }
}
```

---

## Effects

Handle side effects (HTTP, navigation, logging) triggered by actions.

```typescript
import { Actions, createEffect, ofType } from '@ngrx/effects';

@Injectable()
export class UserEffects {
  constructor(
    private actions$: Actions,
    private userService: UserService,
    private router: Router,
  ) {}

  // Load users — HTTP call
  loadUsers$ = createEffect(() =>
    this.actions$.pipe(
      ofType(loadUsers),
      switchMap(() =>
        this.userService.getUsers().pipe(
          map(users => loadUsersSuccess({ users })),
          catchError(error => of(loadUsersFailure({ error: error.message }))),
        )
      ),
    )
  );

  // Delete user — HTTP + success action
  deleteUser$ = createEffect(() =>
    this.actions$.pipe(
      ofType(deleteUser),
      mergeMap(({ userId }) =>
        this.userService.deleteUser(userId).pipe(
          map(() => deleteUserSuccess({ userId })),
          catchError(error => of(deleteUserFailure({ error: error.message }))),
        )
      ),
    )
  );

  // Navigation effect — no dispatched action
  navigateToUser$ = createEffect(() =>
    this.actions$.pipe(
      ofType(selectUser),
      tap(({ userId }) => this.router.navigate(['/users', userId])),
    ),
    { dispatch: false }  // Don't dispatch an action
  );
}
```

---

## Entity Adapter

Normalized entity state management — avoids manual array manipulation.

```typescript
import { EntityState, EntityAdapter, createEntityAdapter } from '@ngrx/entity';

// Entity state extends EntityState
export interface UserState extends EntityState<User> {
  selectedUserId: string | null;
  loading: boolean;
}

// Adapter handles CRUD
const adapter: EntityAdapter<User> = createEntityAdapter<User>({
  selectId: user => user.id,
  sortComparer: (a, b) => a.name.localeCompare(b.name),
});

const initialState: UserState = adapter.getInitialState({
  selectedUserId: null,
  loading: false,
});

export const userReducer = createReducer(
  initialState,
  on(loadUsersSuccess, (state, { users }) =>
    adapter.setAll(users, { ...state, loading: false })
  ),
  on(addUserSuccess, (state, { user }) =>
    adapter.addOne(user, state)
  ),
  on(updateUserSuccess, (state, { user }) =>
    adapter.updateOne({ id: user.id, changes: user }, state)
  ),
  on(deleteUserSuccess, (state, { userId }) =>
    adapter.removeOne(userId, state)
  ),
);

// Adapter selectors
const { selectAll, selectEntities, selectIds, selectTotal } =
  adapter.getSelectors(selectUserState);

export const selectAllUsers = selectAll;
export const selectUserEntities = selectEntities;
export const selectUserCount = selectTotal;
```

---

## ComponentStore (Local State)

For component-level state that doesn't belong in the global store.

```typescript
import { ComponentStore } from '@ngrx/component-store';

interface FilterState {
  query: string;
  category: string;
  sortBy: string;
  page: number;
}

@Injectable()
export class FilterStore extends ComponentStore<FilterState> {
  constructor() {
    super({ query: '', category: 'all', sortBy: 'name', page: 1 });
  }

  // Selectors
  readonly query$ = this.select(s => s.query);
  readonly filters$ = this.select(s => ({
    query: s.query,
    category: s.category,
    sortBy: s.sortBy,
  }));

  // Updaters (synchronous)
  readonly setQuery = this.updater((state, query: string) => ({
    ...state, query, page: 1,
  }));

  readonly setCategory = this.updater((state, category: string) => ({
    ...state, category, page: 1,
  }));

  readonly nextPage = this.updater((state) => ({
    ...state, page: state.page + 1,
  }));

  // Effects (async)
  readonly search = this.effect((trigger$: Observable<void>) =>
    trigger$.pipe(
      withLatestFrom(this.filters$),
      switchMap(([_, filters]) =>
        this.searchService.search(filters).pipe(
          tapResponse(
            results => this.patchState({ results }),
            error => console.error(error),
          ),
        )
      ),
    )
  );
}

// Usage — provided at component level
@Component({
  providers: [FilterStore],
})
export class ProductListComponent {
  constructor(readonly filterStore: FilterStore) {}
}
```

---

## `[v17+]` SignalStore

Signal-based state management — replaces ComponentStore with signals.

```typescript
import { signalStore, withState, withComputed, withMethods, patchState } from '@ngrx/signals';

export const UserStore = signalStore(
  withState<UserState>({
    users: [],
    loading: false,
    error: null,
    filter: '',
  }),

  withComputed((store) => ({
    filteredUsers: computed(() => {
      const filter = store.filter().toLowerCase();
      return store.users().filter(u =>
        u.name.toLowerCase().includes(filter)
      );
    }),
    userCount: computed(() => store.users().length),
  })),

  withMethods((store, userService = inject(UserService)) => ({
    setFilter(filter: string): void {
      patchState(store, { filter });
    },

    async loadUsers(): Promise<void> {
      patchState(store, { loading: true });
      try {
        const users = await firstValueFrom(userService.getUsers());
        patchState(store, { users, loading: false });
      } catch (error) {
        patchState(store, { loading: false, error: 'Failed to load' });
      }
    },
  })),
);

// Usage — template reads signals directly
@Component({
  providers: [UserStore],
  template: `
    <input (input)="store.setFilter($event.target.value)">
    <div *ngFor="let user of store.filteredUsers()">{{ user.name }}</div>
    <p>{{ store.userCount() }} users</p>
  `
})
export class UserListComponent {
  readonly store = inject(UserStore);

  ngOnInit(): void {
    this.store.loadUsers();
  }
}
```

---

## When to Use What

| Scenario | Solution |
|----------|----------|
| App-wide state shared across features | **NgRx Store** |
| Component-local complex state (v15–v16) | **ComponentStore** |
| Component-local complex state (v17+) | **SignalStore** |
| Simple component state | **Signals** or `BehaviorSubject` |
| One-off HTTP → display | **Service + async pipe** (no store) |

---

## Registration (v15)

```typescript
// App module
@NgModule({
  imports: [
    StoreModule.forRoot({ router: routerReducer }),
    EffectsModule.forRoot([]),
    StoreDevtoolsModule.instrument({ maxAge: 25 }),
    StoreRouterConnectingModule.forRoot(),
  ],
})
export class AppModule {}

// Feature module (lazy loaded)
@NgModule({
  imports: [
    StoreModule.forFeature('users', userReducer),
    EffectsModule.forFeature([UserEffects]),
  ],
})
export class UserModule {}
```

---

## See Also

- `rxjs.md` — Effects use RxJS extensively
- `signals.md` — SignalStore builds on signals
- `services.md` — Facade pattern wraps store interactions
- `testing.md` — Reducer, selector, and effect testing
- `../../../cs/architecture/flux.md` — Flux/Redux theory
- `../../../cs/architecture/cqrs.md` — Dispatch = command, select = query
- `../../../cs/architecture/state-machines.md` — Reducers as state machines
