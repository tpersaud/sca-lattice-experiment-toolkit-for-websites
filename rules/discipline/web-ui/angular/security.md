# Angular Security

Built-in XSS protection, DomSanitizer, CSP, CSRF, authentication patterns, and route protection.

---

## Built-in XSS Protection

Angular **automatically sanitizes** values bound to the DOM. By default, Angular treats all values as untrusted.

```typescript
// Angular escapes dangerous values automatically
@Component({
  template: `
    <!-- Safe — Angular escapes HTML entities -->
    <p>{{ userInput }}</p>
    <!-- If userInput = '<script>alert("xss")</script>'
         Renders: &lt;script&gt;alert("xss")&lt;/script&gt; -->

    <!-- Safe — Angular sanitizes bound HTML -->
    <div [innerHTML]="userHtml"></div>
    <!-- Strips <script>, onclick, etc. Keeps safe HTML -->

    <!-- Safe — Angular sanitizes URLs -->
    <a [href]="userUrl">Link</a>
    <!-- Blocks javascript: URLs -->

    <!-- Safe — Angular sanitizes style -->
    <div [style.background]="userStyle">...</div>
  `
})
```

### Security Contexts

| Context | Binding | Sanitization |
|---------|---------|-------------|
| **HTML** | `[innerHTML]` | Strips scripts, event handlers |
| **Style** | `[style.*]` | Blocks `url()`, `expression()` |
| **URL** | `[href]`, `[src]` | Blocks `javascript:` |
| **Resource URL** | `<iframe [src]>`, `<script [src]>` | **Blocked entirely** unless trusted |

---

## DomSanitizer

When you **intentionally** need to bind trusted content that Angular would otherwise sanitize:

```typescript
import { DomSanitizer, SafeHtml, SafeResourceUrl } from '@angular/platform-browser';

@Component({
  template: `
    <div [innerHTML]="trustedHtml"></div>
    <iframe [src]="trustedUrl"></iframe>
  `
})
export class ContentComponent {
  trustedHtml: SafeHtml;
  trustedUrl: SafeResourceUrl;

  constructor(private sanitizer: DomSanitizer) {
    // ⚠️ Only bypass for content YOU control — never user input
    this.trustedHtml = this.sanitizer.bypassSecurityTrustHtml(
      '<div class="widget"><b>Trusted content</b></div>'
    );
    this.trustedUrl = this.sanitizer.bypassSecurityTrustResourceUrl(
      'https://trusted-embed.example.com/widget'
    );
  }
}
```

### Bypass Methods

| Method | Use Case | Risk |
|--------|----------|------|
| `bypassSecurityTrustHtml` | Trusted HTML from CMS | XSS if HTML contains user input |
| `bypassSecurityTrustStyle` | Dynamic CSS from config | CSS injection |
| `bypassSecurityTrustScript` | Trusted inline scripts | Full XSS |
| `bypassSecurityTrustUrl` | Trusted navigation URLs | Open redirect |
| `bypassSecurityTrustResourceUrl` | Trusted iframe/embed src | Iframe injection |

**Rule:** Never bypass sanitization for user-controlled content. If you must render user HTML, sanitize it server-side first with a library like DOMPurify.

### Custom Sanitization Pipe

```typescript
@Pipe({ name: 'safeHtml' })
export class SafeHtmlPipe implements PipeTransform {
  constructor(private sanitizer: DomSanitizer) {}

  transform(value: string): SafeHtml {
    // ⚠️ Use with caution — document why this content is trusted
    return this.sanitizer.bypassSecurityTrustHtml(value);
  }
}
// Usage: <div [innerHTML]="cmsContent | safeHtml"></div>
```

---

## Content Security Policy (CSP)

CSP headers tell the browser which sources of content are allowed:

```html
<!-- In index.html or server response headers -->
<meta http-equiv="Content-Security-Policy"
  content="
    default-src 'self';
    script-src 'self';
    style-src 'self' 'unsafe-inline';
    img-src 'self' data: https://cdn.example.com;
    font-src 'self' https://fonts.gstatic.com;
    connect-src 'self' https://api.example.com;
    frame-src 'none';
  ">
```

### Angular-Specific CSP Considerations

```
// Angular CLI (v15) uses inline styles by default
// Options:
// 1. Allow 'unsafe-inline' for styles (easiest, less secure)
// 2. Use nonce-based CSP [v16+]:
//    ng build --optimization --extract-css --nonce=random-value

// [v16+] Nonce support
// angular.json: { "security": { "autoCsp": true } }
// Angular adds nonce attribute to all inline styles automatically
```

---

## CSRF Protection

### HttpXsrfModule (v15)

```typescript
@NgModule({
  imports: [
    HttpClientModule,
    HttpClientXsrfModule.withOptions({
      cookieName: 'XSRF-TOKEN',     // Cookie name set by server
      headerName: 'X-XSRF-TOKEN',   // Header Angular sends back
    }),
  ],
})
export class AppModule {}

// How it works:
// 1. Server sets XSRF-TOKEN cookie on first response
// 2. Angular reads the cookie automatically
// 3. Angular adds X-XSRF-TOKEN header to mutating requests (POST, PUT, DELETE)
// 4. Server verifies header matches cookie
// 5. Attacker's cross-origin request can't read the cookie → blocked
```

---

## Authentication Patterns

### JWT Token Management

```typescript
@Injectable({ providedIn: 'root' })
export class AuthService {
  private tokenKey = 'auth_token';
  private refreshTokenKey = 'refresh_token';

  getToken(): string | null {
    return localStorage.getItem(this.tokenKey);
  }

  isAuthenticated(): boolean {
    const token = this.getToken();
    if (!token) return false;
    return !this.isTokenExpired(token);
  }

  private isTokenExpired(token: string): boolean {
    try {
      const payload = JSON.parse(atob(token.split('.')[1]));
      return payload.exp * 1000 < Date.now();
    } catch {
      return true;
    }
  }

  login(credentials: LoginDto): Observable<AuthResponse> {
    return this.http.post<AuthResponse>('/api/auth/login', credentials).pipe(
      tap(response => {
        localStorage.setItem(this.tokenKey, response.accessToken);
        localStorage.setItem(this.refreshTokenKey, response.refreshToken);
      }),
    );
  }

  logout(): void {
    localStorage.removeItem(this.tokenKey);
    localStorage.removeItem(this.refreshTokenKey);
    this.router.navigate(['/login']);
  }

  refreshToken(): Observable<AuthResponse> {
    const refreshToken = localStorage.getItem(this.refreshTokenKey);
    return this.http.post<AuthResponse>('/api/auth/refresh', { refreshToken }).pipe(
      tap(response => {
        localStorage.setItem(this.tokenKey, response.accessToken);
      }),
    );
  }
}
```

### Auth Interceptor with Token Refresh

```typescript
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  private isRefreshing = false;
  private refreshSubject = new BehaviorSubject<string | null>(null);

  constructor(private auth: AuthService) {}

  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    const token = this.auth.getToken();

    if (token) {
      req = this.addToken(req, token);
    }

    return next.handle(req).pipe(
      catchError(error => {
        if (error instanceof HttpErrorResponse && error.status === 401) {
          return this.handle401(req, next);
        }
        return throwError(() => error);
      }),
    );
  }

  private handle401(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    if (!this.isRefreshing) {
      this.isRefreshing = true;
      this.refreshSubject.next(null);

      return this.auth.refreshToken().pipe(
        switchMap(response => {
          this.isRefreshing = false;
          this.refreshSubject.next(response.accessToken);
          return next.handle(this.addToken(req, response.accessToken));
        }),
        catchError(err => {
          this.isRefreshing = false;
          this.auth.logout();
          return throwError(() => err);
        }),
      );
    }

    // Queue requests while refresh is in progress
    return this.refreshSubject.pipe(
      filter(token => token !== null),
      take(1),
      switchMap(token => next.handle(this.addToken(req, token!))),
    );
  }

  private addToken(req: HttpRequest<unknown>, token: string): HttpRequest<unknown> {
    return req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
  }
}
```

---

## Route Protection

```typescript
// Auth guard — redirect to login
export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (!auth.isAuthenticated()) {
    return router.createUrlTree(['/login'], {
      queryParams: { returnUrl: state.url },
    });
  }
  return true;
};

// Role guard — check permissions
export const roleGuard = (...allowedRoles: string[]): CanActivateFn => {
  return () => {
    const auth = inject(AuthService);
    const user = auth.getCurrentUser();
    return user ? allowedRoles.includes(user.role) : false;
  };
};

// Usage
const routes: Routes = [
  { path: 'dashboard', component: DashboardComponent, canActivate: [authGuard] },
  { path: 'admin', component: AdminComponent, canActivate: [authGuard, roleGuard('admin')] },
];
```

---

## Security Checklist

| Category | Action | Priority |
|----------|--------|----------|
| **XSS** | Never bypass sanitizer for user content | Critical |
| **XSS** | Use `[innerHTML]` not `document.innerHTML` | High |
| **CSP** | Set Content-Security-Policy headers | High |
| **CSRF** | Enable HttpClientXsrfModule | High |
| **Auth** | Store tokens securely (httpOnly cookies preferred) | Critical |
| **Auth** | Implement token refresh with 401 retry | High |
| **Routes** | Protect routes with guards (canActivate + canLoad) | High |
| **API** | Validate all input server-side (client validation is UX, not security) | Critical |
| **Deps** | Audit dependencies (`npm audit`) | Medium |
| **HTTPS** | Enforce HTTPS in production | Critical |

---

## See Also

- `routing.md` — Guard patterns for route protection
- `services.md` — Interceptor patterns for auth headers
- `third-party.md` — Auditing third-party dependency security
- `../../../core/04-security-baseline.md` — Universal security rules
