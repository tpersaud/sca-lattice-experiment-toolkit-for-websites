# Angular Testing

Jasmine, Karma, Jest, Vitest, TestBed, component testing, service testing, marble testing, and migration paths.

---

## Test Runners

### Jasmine + Karma (v15 Default)

```typescript
// describe/it/expect — Jasmine BDD syntax
describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService],
    });
    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify(); // Ensure no outstanding requests
  });

  it('should fetch users', () => {
    const mockUsers: User[] = [{ id: '1', name: 'Alice' }];

    service.getUsers().subscribe(users => {
      expect(users).toEqual(mockUsers);
    });

    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('GET');
    req.flush(mockUsers);
  });
});
```

### Jasmine Spies

```typescript
// spyOn — spy on existing method
const authService = TestBed.inject(AuthService);
spyOn(authService, 'isAuthenticated').and.returnValue(true);

// createSpy — standalone spy
const callback = jasmine.createSpy('callback');
service.onComplete(callback);
expect(callback).toHaveBeenCalledWith('done');
expect(callback).toHaveBeenCalledTimes(1);

// spyOnProperty
spyOnProperty(authService, 'currentUser', 'get').and.returnValue(mockUser);

// Call through to real implementation
spyOn(service, 'calculate').and.callThrough();

// Return different values on successive calls
spyOn(service, 'getNext')
  .and.returnValues('first', 'second', 'third');
```

### Async Testing (Jasmine)

```typescript
// waitForAsync — waits for all async operations
it('should load users', waitForAsync(() => {
  service.getUsers().subscribe(users => {
    expect(users.length).toBe(3);
  });
  httpMock.expectOne('/api/users').flush(mockUsers);
}));

// fakeAsync + tick — control time
it('should debounce search', fakeAsync(() => {
  component.searchControl.setValue('hello');
  tick(300); // Advance time by 300ms (debounceTime)
  fixture.detectChanges();
  expect(component.results.length).toBeGreaterThan(0);
}));

// fakeAsync + flush — drain all pending async
it('should complete all timers', fakeAsync(() => {
  component.startPolling();
  flush(); // Drain all pending setTimeout/setInterval
  expect(component.data).toBeDefined();
}));
```

---

### Jest

```typescript
// jest-preset-angular setup
// jest.config.ts
export default {
  preset: 'jest-preset-angular',
  setupFilesAfterSetup: ['<rootDir>/setup-jest.ts'],
  moduleNameMapper: {
    '@app/(.*)': '<rootDir>/src/app/$1',
    '@env/(.*)': '<rootDir>/src/environments/$1',
  },
};

// setup-jest.ts
import 'jest-preset-angular/setup-jest';

// Key differences from Jasmine:
// jest.spyOn() instead of spyOn()
// jest.fn() instead of jasmine.createSpy()
// expect(x).toHaveBeenCalledWith() — same API

// Jest-specific matchers
expect(value).toMatchSnapshot();
expect(fn).toThrow(Error);
expect(promise).resolves.toBe(value);
expect(promise).rejects.toThrow();
```

### Vitest `[v16+]`

```typescript
// @analogjs/vitest-angular
// vite.config.ts
import angular from '@analogjs/vitest-angular';

export default defineConfig({
  plugins: [angular()],
  test: {
    globals: true,
    setupFiles: ['src/test-setup.ts'],
    include: ['**/*.spec.ts'],
  },
});

// test-setup.ts
import '@analogjs/vitest-angular/setup-zone';

// Vitest uses the same expect API — minimal migration from Jest
// Main benefit: Vite-based, significantly faster than Karma or Jest
```

### Test Runner Migration Paths

```
Karma/Jasmine (v15 default)
    ↓
Jest (jest-preset-angular)
    ↓
Vitest (@analogjs/vitest-angular) [v16+]

Artifacts to look for during migration:
- karma.conf.js          → Remove when moving to Jest/Vitest
- jest.config.ts          → Present if Jest was adopted
- jasmine.createSpy()     → Replace with jest.fn() or vi.fn()
- spyOn()                 → Replace with jest.spyOn() or vi.spyOn()
- waitForAsync()          → Works in all runners
- fakeAsync()/tick()      → Works in all runners (Zone.js based)
- TestBed                 → Works in all runners
```

---

## TestBed

The Angular testing utility that creates a testing module to configure components and services.

```typescript
// Basic TestBed setup
beforeEach(() => {
  TestBed.configureTestingModule({
    declarations: [UserListComponent, UserCardComponent],
    imports: [SharedModule, HttpClientTestingModule],
    providers: [
      UserService,
      { provide: AuthService, useValue: mockAuthService },
    ],
  });
});

// Override a provider for a specific test
beforeEach(() => {
  TestBed.configureTestingModule({
    declarations: [UserListComponent],
    providers: [UserService],
  })
  .overrideProvider(UserService, { useValue: mockUserService })
  .compileComponents();
});

// Override a component's template
TestBed.overrideComponent(UserListComponent, {
  set: { template: '<div>Simplified template</div>' }
});
```

---

## Component Testing

### Isolated Test (No TestBed)

```typescript
// Test component logic without Angular overhead
describe('CounterComponent (isolated)', () => {
  let component: CounterComponent;

  beforeEach(() => {
    component = new CounterComponent();
  });

  it('should start at 0', () => {
    expect(component.count).toBe(0);
  });

  it('should increment', () => {
    component.increment();
    expect(component.count).toBe(1);
  });
});
```

### Integrated Test (With TestBed)

```typescript
describe('UserListComponent', () => {
  let component: UserListComponent;
  let fixture: ComponentFixture<UserListComponent>;
  let userService: jasmine.SpyObj<UserService>;

  beforeEach(async () => {
    userService = jasmine.createSpyObj('UserService', ['getUsers']);
    userService.getUsers.and.returnValue(of(mockUsers));

    await TestBed.configureTestingModule({
      declarations: [UserListComponent, UserCardComponent],
      imports: [CommonModule],
      providers: [{ provide: UserService, useValue: userService }],
    }).compileComponents();

    fixture = TestBed.createComponent(UserListComponent);
    component = fixture.componentInstance;
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should display users after init', () => {
    fixture.detectChanges(); // Triggers ngOnInit

    const cards = fixture.debugElement.queryAll(By.css('app-user-card'));
    expect(cards.length).toBe(mockUsers.length);
  });

  it('should show loading spinner initially', () => {
    // Before detectChanges — loading state
    component.loading = true;
    fixture.detectChanges();

    const spinner = fixture.debugElement.query(By.css('app-spinner'));
    expect(spinner).toBeTruthy();
  });

  it('should emit when user is selected', () => {
    fixture.detectChanges();
    spyOn(component.userSelected, 'emit');

    const firstCard = fixture.debugElement.query(By.css('app-user-card'));
    firstCard.triggerEventHandler('click', null);

    expect(component.userSelected.emit).toHaveBeenCalledWith(mockUsers[0]);
  });
});
```

---

## Service Testing

### Without DI

```typescript
describe('ValidationService', () => {
  let service: ValidationService;

  beforeEach(() => {
    service = new ValidationService(); // No DI needed for pure logic
  });

  it('should validate email', () => {
    expect(service.isValidEmail('test@example.com')).toBe(true);
    expect(service.isValidEmail('invalid')).toBe(false);
  });
});
```

### With HttpClient

```typescript
describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService],
    });
    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should GET users', () => {
    service.getUsers().subscribe(users => {
      expect(users.length).toBe(2);
      expect(users[0].name).toBe('Alice');
    });

    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('GET');
    req.flush([{ id: '1', name: 'Alice' }, { id: '2', name: 'Bob' }]);
  });

  it('should handle HTTP error', () => {
    service.getUsers().subscribe({
      error: err => {
        expect(err.message).toContain('Server error');
      }
    });

    const req = httpMock.expectOne('/api/users');
    req.flush('Server error', { status: 500, statusText: 'Internal Server Error' });
  });
});
```

---

## Signal Testing `[v16+]`

```typescript
describe('CounterComponent (signals)', () => {
  it('should track count signal', () => {
    const component = new CounterComponent();

    expect(component.count()).toBe(0);

    component.count.set(5);
    expect(component.count()).toBe(5);

    component.count.update(n => n + 1);
    expect(component.count()).toBe(6);
  });

  it('should compute doubled', () => {
    const component = new CounterComponent();
    component.count.set(3);
    expect(component.doubled()).toBe(6);  // computed auto-updates
  });
});
```

---

## RxJS Marble Testing

```typescript
import { TestScheduler } from 'rxjs/testing';

describe('Search Effects', () => {
  let scheduler: TestScheduler;

  beforeEach(() => {
    scheduler = new TestScheduler((actual, expected) => {
      expect(actual).toEqual(expected);
    });
  });

  it('should debounce and search', () => {
    scheduler.run(({ hot, cold, expectObservable }) => {
      // Marble syntax:
      // - = 1 frame (10ms virtual time)
      // a,b,c = emission with value
      // | = complete
      // # = error
      // ^ = subscription point
      // ! = unsubscription point

      const input    = hot('  -a--b-----c---|');
      const expected = '      -------b-------c---|';
      //                      300ms debounce ↑

      const result = input.pipe(
        debounceTime(30),  // 30ms = 3 frames
      );

      expectObservable(result).toBe(expected);
    });
  });

  it('should switchMap and cancel previous', () => {
    scheduler.run(({ hot, cold, expectObservable }) => {
      const searchTrigger = hot('-a---b--|');
      const apiResponse   = cold('  ---x|');

      const result = searchTrigger.pipe(
        switchMap(() => apiResponse),
      );

      // First 'a' triggers API, but 'b' arrives before response
      // switchMap cancels first, starts new
      expectObservable(result).toBe('--------x|');
    });
  });
});
```

---

## Pipe, Directive, and Router Testing

### Pipe Testing

```typescript
describe('TruncatePipe', () => {
  const pipe = new TruncatePipe();

  it('should truncate long strings', () => {
    expect(pipe.transform('Hello World', 5)).toBe('Hello...');
  });

  it('should not truncate short strings', () => {
    expect(pipe.transform('Hi', 5)).toBe('Hi');
  });
});
```

### Router Testing

```typescript
describe('AppRouting', () => {
  let router: Router;
  let location: Location;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [
        RouterTestingModule.withRoutes(routes),
        // Declare all routed components
      ],
    });
    router = TestBed.inject(Router);
    location = TestBed.inject(Location);
    fixture = TestBed.createComponent(AppComponent);
    router.initialNavigation();
  });

  it('should navigate to /users', fakeAsync(() => {
    router.navigate(['/users']);
    tick();
    expect(location.path()).toBe('/users');
  }));
});
```

---

## NgRx Testing

### Reducer (Pure Function)

```typescript
describe('userReducer', () => {
  it('should set loading on loadUsers', () => {
    const state = userReducer(initialState, loadUsers());
    expect(state.loading).toBe(true);
    expect(state.error).toBeNull();
  });

  it('should set users on loadUsersSuccess', () => {
    const users = [{ id: '1', name: 'Alice' }];
    const state = userReducer(initialState, loadUsersSuccess({ users }));
    expect(state.users).toEqual(users);
    expect(state.loading).toBe(false);
  });
});
```

### Selector (Memoized)

```typescript
describe('User Selectors', () => {
  const state: UserState = {
    users: [
      { id: '1', name: 'Alice', active: true },
      { id: '2', name: 'Bob', active: false },
    ],
    selectedUserId: '1',
    loading: false,
    error: null,
  };

  it('should select all users', () => {
    expect(selectAllUsers.projector(state)).toEqual(state.users);
  });

  it('should select selected user', () => {
    const result = selectSelectedUser.projector(state.users, state.selectedUserId);
    expect(result?.name).toBe('Alice');
  });
});
```

### Effect (Marble)

```typescript
describe('UserEffects', () => {
  let effects: UserEffects;
  let actions$: Observable<Action>;
  let userService: jasmine.SpyObj<UserService>;

  beforeEach(() => {
    userService = jasmine.createSpyObj('UserService', ['getUsers']);

    TestBed.configureTestingModule({
      providers: [
        UserEffects,
        provideMockActions(() => actions$),
        { provide: UserService, useValue: userService },
      ],
    });

    effects = TestBed.inject(UserEffects);
  });

  it('should load users successfully', () => {
    const users = [{ id: '1', name: 'Alice' }];
    userService.getUsers.and.returnValue(of(users));

    actions$ = hot('-a', { a: loadUsers() });
    const expected = cold('-b', { b: loadUsersSuccess({ users }) });

    expect(effects.loadUsers$).toBeObservable(expected);
  });
});
```

---

## See Also

- `services.md` — Service patterns that need testing
- `rxjs.md` — Observable patterns tested with marbles
- `ngrx.md` — Store testing patterns
- `signals.md` — Signal testing `[v16+]`
- `debugging.md` — When tests reveal bugs
- `../../../cs/reactive/testing-streams.md` — Virtual time and marble theory
