# Angular Best Practices

Style guide, naming conventions, anti-patterns, accessibility, and internationalization.

---

## Naming Conventions

### Files

```
feature-name.type.ts

Examples:
  user-profile.component.ts
  user-profile.component.html
  user-profile.component.scss
  user-profile.component.spec.ts
  auth.service.ts
  auth.guard.ts
  user.model.ts
  date-format.pipe.ts
  highlight.directive.ts
  auth.interceptor.ts
  user.resolver.ts
  app.module.ts
  shared.module.ts
```

### Classes

```typescript
// Components — suffix with Component
@Component({ selector: 'app-user-profile' })
export class UserProfileComponent {}

// Services — suffix with Service
@Injectable({ providedIn: 'root' })
export class AuthService {}

// Modules — suffix with Module
@NgModule({})
export class SharedModule {}

// Pipes — suffix with Pipe
@Pipe({ name: 'dateFormat' })
export class DateFormatPipe {}

// Directives — suffix with Directive
@Directive({ selector: '[appHighlight]' })
export class HighlightDirective {}

// Guards — suffix with Guard
@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {}

// Interceptors — suffix with Interceptor
@Injectable()
export class AuthInterceptor implements HttpInterceptor {}
```

### Selectors

```typescript
// Components — use app- prefix (or team prefix), kebab-case
@Component({ selector: 'app-user-profile' })

// Directives — use app prefix, camelCase
@Directive({ selector: '[appHighlight]' })

// Pipes — camelCase
@Pipe({ name: 'dateFormat' })
```

---

## Component Design

### Single Responsibility

```typescript
// ❌ God component — does everything
@Component({ selector: 'app-dashboard' })
export class DashboardComponent {
  users: User[];
  orders: Order[];
  analytics: Analytics;
  // Fetches data, formats dates, handles clicks, manages state...
}

// ✅ Decomposed — each component has one job
@Component({ selector: 'app-dashboard' })
export class DashboardComponent {}  // Layout + routing

@Component({ selector: 'app-user-list' })
export class UserListComponent {
  @Input() users: User[];  // Receives data, renders list
}

@Component({ selector: 'app-order-summary' })
export class OrderSummaryComponent {
  @Input() orders: Order[];  // Receives data, renders summary
}
```

### Smart vs Presentational Components

```
Smart (Container):              Presentational (Dumb):
- Knows about services          - Knows only @Input/@Output
- Fetches data                  - Receives data via @Input
- Manages state                 - Emits events via @Output
- Few in number                 - Many, reusable
- Connected to store            - No service dependencies
- In feature modules            - In shared module

app-user-page (smart)
  └── app-user-list (presentational)
       └── app-user-card (presentational)
```

```typescript
// Smart component — fetches data, passes to children
@Component({
  selector: 'app-user-page',
  template: `
    <app-user-list
      [users]="users$ | async"
      (userSelected)="onSelect($event)">
    </app-user-list>
  `
})
export class UserPageComponent implements OnInit {
  users$: Observable<User[]>;

  constructor(private userService: UserService) {}

  ngOnInit(): void {
    this.users$ = this.userService.getUsers();
  }

  onSelect(user: User): void {
    this.router.navigate(['/users', user.id]);
  }
}

// Presentational component — pure rendering
@Component({
  selector: 'app-user-list',
  template: `
    <div *ngFor="let user of users; trackBy: trackById">
      <app-user-card
        [user]="user"
        (click)="userSelected.emit(user)">
      </app-user-card>
    </div>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class UserListComponent {
  @Input() users: User[] = [];
  @Output() userSelected = new EventEmitter<User>();

  trackById(index: number, user: User): string {
    return user.id;
  }
}
```

---

## Anti-Patterns

### Subscription Leaks

```typescript
// ❌ Never unsubscribed — memory leak
export class BadComponent implements OnInit {
  ngOnInit(): void {
    this.service.getData().subscribe(data => this.data = data);
  }
}

// ✅ Option 1: async pipe (preferred — auto-unsubscribes)
@Component({
  template: `<div *ngIf="data$ | async as data">{{ data.name }}</div>`
})
export class GoodComponent {
  data$ = this.service.getData();
  constructor(private service: DataService) {}
}

// ✅ Option 2: takeUntilDestroyed [v16+]
export class GoodComponent {
  constructor(private service: DataService) {
    this.service.getData()
      .pipe(takeUntilDestroyed())
      .subscribe(data => this.data = data);
  }
}

// ✅ Option 3: explicit destroy subject (v15)
export class GoodComponent implements OnInit, OnDestroy {
  private destroy$ = new Subject<void>();

  ngOnInit(): void {
    this.service.getData()
      .pipe(takeUntil(this.destroy$))
      .subscribe(data => this.data = data);
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

### Logic in Templates

```typescript
// ❌ Complex logic in template — hard to test, runs every CD cycle
@Component({
  template: `
    <div *ngIf="items.filter(i => i.active && i.role === 'admin').length > 0">
      {{ items.filter(i => i.active).reduce((sum, i) => sum + i.score, 0) }}
    </div>
  `
})

// ✅ Move to component or pipe
@Component({
  template: `
    <div *ngIf="hasActiveAdmins">
      {{ activeScore }}
    </div>
  `
})
export class GoodComponent {
  get hasActiveAdmins(): boolean {
    return this.items.some(i => i.active && i.role === 'admin');
  }

  get activeScore(): number {
    return this.items
      .filter(i => i.active)
      .reduce((sum, i) => sum + i.score, 0);
  }
}
```

### Direct DOM Manipulation

```typescript
// ❌ Direct DOM access — breaks SSR, breaks change detection
export class BadComponent {
  ngAfterViewInit(): void {
    document.getElementById('myDiv')!.style.color = 'red';
  }
}

// ✅ Use Renderer2 or template bindings
@Component({
  template: `<div [style.color]="textColor">Content</div>`
})
export class GoodComponent {
  textColor = 'red';
}
```

### Massive Services

```typescript
// ❌ God service — does everything
@Injectable({ providedIn: 'root' })
export class AppService {
  getUsers() { /* ... */ }
  getOrders() { /* ... */ }
  formatDate() { /* ... */ }
  validateEmail() { /* ... */ }
  calculateTax() { /* ... */ }
}

// ✅ Single responsibility per service
@Injectable({ providedIn: 'root' })
export class UserService { getUsers() { /* ... */ } }

@Injectable({ providedIn: 'root' })
export class OrderService { getOrders() { /* ... */ } }
```

---

## Accessibility (a11y)

### Key Practices

```html
<!-- Use semantic HTML first -->
<nav aria-label="Main navigation">
  <ul>
    <li><a routerLink="/home">Home</a></li>
    <li><a routerLink="/about">About</a></li>
  </ul>
</nav>

<!-- ARIA attributes for dynamic content -->
<div role="alert" aria-live="polite" *ngIf="errorMessage">
  {{ errorMessage }}
</div>

<!-- Form accessibility -->
<label for="email">Email</label>
<input id="email" type="email" [attr.aria-invalid]="!emailValid"
       [attr.aria-describedby]="emailValid ? null : 'email-error'">
<span id="email-error" *ngIf="!emailValid">Please enter a valid email</span>

<!-- Skip navigation -->
<a class="skip-link" href="#main-content">Skip to main content</a>
```

### Focus Management

```typescript
// Manage focus after route changes
@Component({ /* ... */ })
export class AppComponent {
  constructor(private router: Router) {
    this.router.events
      .pipe(filter(e => e instanceof NavigationEnd))
      .subscribe(() => {
        const main = document.getElementById('main-content');
        main?.focus();
      });
  }
}
```

---

## Internationalization (i18n)

### Built-in i18n

```html
<!-- Mark text for translation -->
<h1 i18n="site header|Main heading for the homepage">Welcome</h1>

<!-- With description and meaning -->
<span i18n="@@welcomeMessage">Hello, {{ userName }}</span>

<!-- Pluralization -->
<span i18n>{count, plural,
  =0 {No items}
  =1 {One item}
  other {{{ count }} items}
}</span>
```

### Runtime i18n (ngx-translate alternative)

```typescript
// For apps needing language switching without reload
// Use @ngx-translate/core or transloco
@Component({
  template: `
    <h1>{{ 'HOME.TITLE' | translate }}</h1>
    <button (click)="switchLang('es')">Español</button>
  `
})
export class HomeComponent {
  constructor(private translate: TranslateService) {
    translate.setDefaultLang('en');
  }

  switchLang(lang: string): void {
    this.translate.use(lang);
  }
}
```

---

## See Also

- `modules.md` — NgModule organization patterns
- `architecture.md` — Project structure decisions
- `performance.md` — OnPush, trackBy, optimization
- `../../accessibility.md` — General web accessibility rules
- `../../../cs/memory/memory-leaks.md` — Why subscription leaks matter
