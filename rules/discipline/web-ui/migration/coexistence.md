# Framework Coexistence

Running two frameworks side-by-side: shared shell, routing handoff, shared auth/state, and deployment.

→ `patterns/functional/pub-sub.md`, `cs/architecture/event-driven.md`

---

## Why Coexistence?

During any non-big-bang migration, two frameworks run simultaneously in production. This is expected — not a failure state. This file covers how to make coexistence work reliably.

---

## Shared Shell Architecture

The shell is the outermost layer that both frameworks live inside.

```
┌─────────────────────────────────────────┐
│              Shared Shell                │
│  ┌─────────────────────────────────────┐ │
│  │            Shared Header            │ │
│  ├──────────────┬──────────────────────┤ │
│  │              │                      │ │
│  │   Angular    │       React          │ │
│  │   Routes     │       Routes         │ │
│  │              │                      │ │
│  ├──────────────┴──────────────────────┤ │
│  │            Shared Footer            │ │
│  └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

### Shell Options

| Approach                  | Complexity  | Best For                                    |
| ------------------------- | ----------- | ------------------------------------------- |
| **Reverse proxy routing** | Low         | Route-level split (different apps per path) |
| **iframe embedding**      | Low         | Complete isolation (legacy containment)     |
| **Module Federation**     | Medium      | Shared dependencies, runtime composition    |
| **single-spa**            | Medium-High | Multiple frameworks in one page             |
| **Custom web components** | Medium      | Gradual component-level migration           |

---

## Routing Handoff

### Reverse Proxy (Simplest)

Route different paths to different applications at the server level:

```nginx
# nginx.conf
server {
    # React app (new)
    location /dashboard {
        proxy_pass http://react-app:3000;
    }
    location /users {
        proxy_pass http://react-app:3000;
    }

    # Angular app (legacy)
    location /settings {
        proxy_pass http://angular-app:4200;
    }
    location /reports {
        proxy_pass http://angular-app:4200;
    }

    # Shared assets
    location /api {
        proxy_pass http://api-server:8080;
    }
}
```

**Pros:** Zero framework coupling. Each app is fully independent.
**Cons:** Full page reload on cross-framework navigation.

#### Docker Compose Orchestration

If your project already uses Docker (or plans to), the reverse proxy pattern maps naturally to a `docker-compose.yml`:

```yaml
# docker-compose.yml
services:
  api:
    build: ./api
    ports:
      - '5000:5000'

  angular:
    build: ./apps/angular-app
    ports:
      - '4200:4200'

  react:
    build: ./apps/react-app
    ports:
      - '3000:3000'

  proxy:
    image: nginx:alpine
    ports:
      - '443:443'
      - '80:80'
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - angular
      - react
      - api
```

```nginx
# nginx.conf — route-level switching
upstream angular { server angular:4200; }
upstream react   { server react:3000; }
upstream api     { server api:5000; }

server {
    listen 80;

    # API calls go to backend
    location /api/ { proxy_pass http://api; }

    # Migrated routes go to new framework
    location /app/main/profile/ { proxy_pass http://react; }
    location /app/main/settings/ { proxy_pass http://react; }

    # Everything else stays in old framework
    location / { proxy_pass http://angular; }
}
```

To migrate a route, add a new `location` block pointing to the new framework and redeploy the proxy config. No code changes needed in either app.

### Module Federation (Runtime Composition)

Both frameworks loaded in the same page, sharing dependencies:

```javascript
// webpack.config.js — Shell (host)
new ModuleFederationPlugin({
  name: 'shell',
  remotes: {
    reactApp: 'reactApp@http://localhost:3001/remoteEntry.js',
    angularApp: 'angularApp@http://localhost:4200/remoteEntry.js',
  },
  shared: {
    // Shared dependencies — loaded once
    react: { singleton: true, requiredVersion: '^19.0.0' },
    'react-dom': { singleton: true, requiredVersion: '^19.0.0' },
  },
});
```

```javascript
// webpack.config.js — React micro-frontend (remote)
new ModuleFederationPlugin({
  name: 'reactApp',
  filename: 'remoteEntry.js',
  exposes: {
    './DashboardModule': './src/features/dashboard/index.tsx',
  },
  shared: {
    react: { singleton: true },
    'react-dom': { singleton: true },
  },
});
```

### single-spa (Multi-Framework Orchestrator)

```javascript
// root-config.js
import { registerApplication, start } from 'single-spa';

registerApplication({
  name: 'angular-legacy',
  app: () => System.import('@org/angular-app'),
  activeWhen: ['/settings', '/reports'],
});

registerApplication({
  name: 'react-new',
  app: () => System.import('@org/react-app'),
  activeWhen: ['/dashboard', '/users'],
});

start();
```

### Cross-App Navigation UX

When using a reverse proxy (not Module Federation or single-spa), navigating between frameworks triggers a **full page load** — the browser leaves one SPA and enters another. This is the main UX tradeoff.

#### Why It Happens

Each framework is its own SPA with its own router. A link from Angular's `/settings` page to React's `/dashboard` can't be handled by Angular's router — it must be a standard `<a href>` that the browser navigates to, hitting the reverse proxy, which serves the React app.

#### Mitigations

| Technique                                                    | Effect                                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `<link rel="prefetch" href="/react-app/main.js">` in old app | Pre-loads new app's JS bundle — faster transition            |
| Visually identical shell (sidebar, topbar, footer)           | User doesn't perceive a "different app" — just a brief flash |
| Shared CSS / design tokens                                   | Both apps look the same — no jarring style changes           |
| Loading skeleton                                             | Show a consistent skeleton during the transition             |

#### Link Rules

```html
<!-- WITHIN the same framework — use SPA router link -->
<!-- Angular -->
<a routerLink="/settings">Settings</a>
<!-- React -->
<Link to="/dashboard">Dashboard</Link>

<!-- CROSSING the framework boundary — use standard <a href> -->
<!-- Angular page linking to React route -->
<a href="/dashboard">Dashboard</a>
<!-- React page linking to Angular route -->
<a href="/settings">Settings</a>
```

> **Rule of thumb:** If the target route is served by the same framework, use the SPA router link. If it's served by the other framework, use a plain `<a href>`. The reverse proxy handles the rest.

#### When Full Page Load Is Unacceptable

If SPA-like transitions across the framework boundary are a hard requirement, use **Module Federation** or **single-spa** instead of a reverse proxy. This comes with significantly more build complexity but eliminates the page reload.

---

## Shared Authentication

Both frameworks must share the same auth state. A user who logs in via one framework must be seamlessly authenticated in the other — no re-login, no session mismatch.

### Same-Origin Requirement

Shared auth is trivial when both apps are on the **same origin** (same domain + port). Different origins make it significantly harder.

| Deployment                                                   | Cookie Sharing                    | localStorage Sharing | Complexity          |
| ------------------------------------------------------------ | --------------------------------- | -------------------- | ------------------- |
| Same domain, path-based proxy (`/ng/*`, `/react/*`)          | ✅ Automatic                      | ✅ Automatic         | Low                 |
| Different subdomains (`ng.example.com`, `react.example.com`) | ⚠️ Requires `domain=.example.com` | ❌ Not shared        | Medium              |
| Different domains                                            | ❌ Not shared                     | ❌ Not shared        | High (SSO required) |

> **Recommendation:** Use same-origin deployment with a reverse proxy. This is the simplest path — cookies and `localStorage` are shared automatically with zero additional configuration.

### Token Storage Alignment

Both apps must read and write tokens using the **same storage keys**. If the old app stores the access token in `localStorage` under a specific key, the new app must use the same key.

```typescript
// packages/auth/src/storage.ts — shared token storage
const TOKEN_KEYS = {
  accessToken: 'access_token', // match whatever the old app uses
  refreshToken: 'refresh_token',
  encryptedToken: 'enc_auth_token', // if backend returns an encrypted variant
} as const;

export function getAccessToken(): string | null {
  return localStorage.getItem(TOKEN_KEYS.accessToken);
}

export function setAccessToken(token: string): void {
  localStorage.setItem(TOKEN_KEYS.accessToken, token);
}

export function getRefreshToken(): string | null {
  return localStorage.getItem(TOKEN_KEYS.refreshToken);
}

export function setRefreshToken(token: string): void {
  localStorage.setItem(TOKEN_KEYS.refreshToken, token);
}

export function clearTokens(): void {
  Object.values(TOKEN_KEYS).forEach((key) => localStorage.removeItem(key));
}
```

> **Important:** Audit the old app to find the exact key names it uses. Vendor frameworks often use non-obvious keys (e.g., `enc_auth_token`, `Abp.AuthToken`, `oidc.user:...`). The new app must match these exactly.

### Cross-App Logout Detection

When one app clears tokens (user logs out), the other app must detect it. Use the `StorageEvent` API — it fires when `localStorage` changes in **another tab or window** on the same origin.

```typescript
// packages/auth/src/storage.ts — add to the storage module
export function onTokenCleared(callback: () => void): () => void {
  const handler = (event: StorageEvent) => {
    if (event.key === TOKEN_KEYS.accessToken && event.newValue === null) {
      callback(); // Token was removed — redirect to login
    }
  };
  window.addEventListener('storage', handler);
  return () => window.removeEventListener('storage', handler);
}
```

```typescript
// Angular — app.component.ts
onTokenCleared(() => this.router.navigate(['/login']));

// React — App.tsx
useEffect(() => onTokenCleared(() => navigate('/login')), []);
```

### Framework-Agnostic Auth Package

Extract all auth logic into `packages/auth/` — pure TypeScript, no framework imports. See `shared-libraries.md` for full package structure and rules.

```
packages/auth/src/
├── token.ts        ← Parse JWT, check expiry, extract claims
├── storage.ts      ← Read/write tokens (cookies + localStorage), cross-app logout
├── refresh.ts      ← Call refresh endpoint on 401, update storage, return new token
├── permissions.ts  ← Load granted permissions, isGranted(), hasAny(), hasAll()
├── session.ts      ← Call session bootstrap endpoint, return user/tenant/settings
└── index.ts        ← Public API barrel export
```

#### `token.ts` — JWT Parsing

```typescript
// packages/auth/src/token.ts
export interface TokenClaims {
  sub: string;
  email?: string;
  roles?: string[];
  permissions?: string[];
  exp: number;
  iat: number;
  [key: string]: unknown;
}

export function parseToken(jwt: string): TokenClaims | null {
  try {
    const payload = JSON.parse(atob(jwt.split('.')[1]));
    return payload as TokenClaims;
  } catch {
    return null;
  }
}

export function isTokenExpired(jwt: string, bufferSeconds = 30): boolean {
  const claims = parseToken(jwt);
  if (!claims) return true;
  return claims.exp * 1000 < Date.now() + bufferSeconds * 1000;
}

export function getTokenClaim<T = unknown>(
  jwt: string,
  claim: string,
): T | undefined {
  const claims = parseToken(jwt);
  return claims?.[claim] as T | undefined;
}
```

#### `refresh.ts` — Token Refresh

```typescript
// packages/auth/src/refresh.ts
import {
  getRefreshToken,
  setAccessToken,
  setRefreshToken,
  clearTokens,
} from './storage';

let refreshPromise: Promise<string | null> | null = null;

export async function refreshAccessToken(
  refreshEndpoint: string,
): Promise<string | null> {
  // Deduplicate concurrent refresh calls
  if (refreshPromise) return refreshPromise;

  refreshPromise = (async () => {
    const refreshToken = getRefreshToken();
    if (!refreshToken) return null;

    try {
      const response = await fetch(refreshEndpoint, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ refreshToken }),
      });

      if (!response.ok) {
        clearTokens();
        return null;
      }

      const data = await response.json();
      setAccessToken(data.accessToken);
      if (data.refreshToken) setRefreshToken(data.refreshToken);
      return data.accessToken;
    } catch {
      clearTokens();
      return null;
    } finally {
      refreshPromise = null;
    }
  })();

  return refreshPromise;
}
```

#### `permissions.ts` — Client-Side Permission Checks

```typescript
// packages/auth/src/permissions.ts
let grantedPermissions: Set<string> = new Set();

export function loadPermissions(
  permissions: Record<string, boolean> | string[],
): void {
  if (Array.isArray(permissions)) {
    grantedPermissions = new Set(permissions);
  } else {
    grantedPermissions = new Set(
      Object.entries(permissions)
        .filter(([, granted]) => granted)
        .map(([name]) => name),
    );
  }
}

export function isGranted(permission: string): boolean {
  return grantedPermissions.has(permission);
}

export function hasAny(...permissions: string[]): boolean {
  return permissions.some((p) => grantedPermissions.has(p));
}

export function hasAll(...permissions: string[]): boolean {
  return permissions.every((p) => grantedPermissions.has(p));
}
```

### HTTP Interceptor Parity

Both frameworks need to attach the Bearer token to every API request and handle 401 responses with token refresh. The logic is identical — only the framework wrapper differs.

```
┌──────────────────────────────────────────────┐
│          packages/auth/ (shared)             │
│  getAccessToken() → refreshAccessToken()     │
├──────────────────┬───────────────────────────┤
│  Angular wrapper │  React wrapper            │
│  HttpInterceptor │  Axios interceptor        │
│  inject(HTTP_..  │  axios.interceptors       │
└──────────────────┴───────────────────────────┘
```

```typescript
// Angular — auth.interceptor.ts
import { getAccessToken, isTokenExpired } from '@org/auth';
import { refreshAccessToken } from '@org/auth';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = getAccessToken();
  if (token && !isTokenExpired(token)) {
    req = req.clone({ setHeaders: { Authorization: `Bearer ${token}` } });
  }
  return next(req).pipe(
    catchError((error) => {
      if (error.status === 401) {
        return from(refreshAccessToken('/api/auth/refresh')).pipe(
          switchMap((newToken) => {
            if (!newToken) throw error;
            req = req.clone({
              setHeaders: { Authorization: `Bearer ${newToken}` },
            });
            return next(req);
          }),
        );
      }
      throw error;
    }),
  );
};
```

```typescript
// React — api-client.ts
import axios from 'axios';
import { getAccessToken, isTokenExpired } from '@org/auth';
import { refreshAccessToken } from '@org/auth';

const api = axios.create({ baseURL: '/api' });

api.interceptors.request.use((config) => {
  const token = getAccessToken();
  if (token && !isTokenExpired(token)) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401 && !error.config._retry) {
      error.config._retry = true;
      const newToken = await refreshAccessToken('/api/auth/refresh');
      if (newToken) {
        error.config.headers.Authorization = `Bearer ${newToken}`;
        return api(error.config);
      }
    }
    return Promise.reject(error);
  },
);

export { api };
```

### Session Bootstrap

Many backends provide a "session bootstrap" endpoint that returns the current user, their permissions, tenant info, locale, settings, and other data needed before the app renders. Both frameworks must call this on startup.

```typescript
// packages/auth/src/session.ts
import { getAccessToken } from './storage';
import { loadPermissions } from './permissions';

export interface SessionInfo {
  user: { id: string; name: string; email: string; roles: string[] } | null;
  permissions: Record<string, boolean>;
  tenant?: { id: string; name: string } | null;
  settings?: Record<string, string>;
  locale?: string;
}

export async function initializeSession(
  sessionEndpoint: string,
): Promise<SessionInfo | null> {
  const token = getAccessToken();
  if (!token) return null;

  const response = await fetch(sessionEndpoint, {
    headers: { Authorization: `Bearer ${token}` },
  });

  if (!response.ok) return null;

  const session: SessionInfo = await response.json();
  loadPermissions(session.permissions);
  return session;
}
```

```typescript
// Angular — APP_INITIALIZER
export function initApp(/* inject deps */) {
  return () => initializeSession('/api/session/current');
}

// React — before rendering
const session = await initializeSession('/api/session/current');
root.render(<App session={session} />);
```

### External / Social Login

If the app supports OAuth/OIDC (Azure AD, Google, etc.), the flow is:

1. User clicks "Login with Google" → redirected to provider
2. Provider returns a token to the **old framework's** callback URL
3. Old framework exchanges provider token for a JWT via the backend
4. JWT is stored in shared storage (same keys used by both apps)
5. User navigates to a route served by the new framework → token is already there

> **Keep the login page in the old framework** until it's one of the last things to migrate. Login is deeply coupled to vendor bootstrap, external provider configuration, impersonation flows, and multi-tenant initialization.

### Encrypted Tokens

Some backends return an encrypted version of the access token alongside (or instead of) the raw JWT. If the old framework stores and uses this encrypted token, the new framework must either:

1. **Use the raw JWT instead** (if the backend accepts it directly) — simplest
2. **Use the same decryption logic** — extract into `packages/auth/` as a shared function
3. **Request a backend change** — have the backend return both raw and encrypted tokens, each app uses what it needs

### Integration Layer Estimate

The amount of code needed in `packages/auth/` depends on how complex the old framework's vendor integration is:

| Vendor Complexity                                           | Examples                                           | Estimated LOC |
| ----------------------------------------------------------- | -------------------------------------------------- | ------------- |
| Simple (standard JWT + refresh)                             | Custom auth, Auth0, Firebase                       | 200-300 lines |
| Moderate (session bootstrap + permissions)                  | Custom with RBAC, AWS Cognito                      | 300-500 lines |
| Complex (global runtime + encrypted tokens + multi-tenancy) | ABP, ASP.NET Zero, Keycloak with custom extensions | 500-800 lines |

This is a **one-time extraction cost** — once the shared auth package works, both frameworks use it identically.

---

## Shared State

### What to Share

| State Type               | Share?   | Mechanism                            |
| ------------------------ | -------- | ------------------------------------ |
| Auth (user, token)       | Yes      | Shared cookie + auth service         |
| Theme (light/dark)       | Yes      | CSS custom properties + localStorage |
| Locale (language)        | Yes      | localStorage + shared service        |
| Feature flags            | Yes      | Shared service or LaunchDarkly SDK   |
| Route state (URL params) | Implicit | URL is the shared state              |
| Component state          | No       | Keep framework-local                 |
| Server cache             | No       | Each framework manages its own       |

### Cross-Framework Communication

Use window events (pub/sub) for loose coupling:

```typescript
// Shared event types
interface MigrationEvents {
  'auth:logout': void;
  'theme:change': 'light' | 'dark';
  'locale:change': string;
  'notification:show': { message: string; type: 'info' | 'error' };
}

// Publisher (either framework)
window.dispatchEvent(
  new CustomEvent('theme:change', {
    detail: 'dark',
  }),
);

// Subscriber — Angular
window.addEventListener('theme:change', (event: CustomEvent) => {
  this.themeService.setTheme(event.detail);
});

// Subscriber — React
useEffect(() => {
  const handler = (event: CustomEvent) => setTheme(event.detail);
  window.addEventListener('theme:change', handler);
  return () => window.removeEventListener('theme:change', handler);
}, []);
```

→ `patterns/functional/pub-sub.md` — Full pub/sub pattern details.

---

## Shared UI / Design System

### CSS Custom Properties (Design Tokens)

```css
/* shared/tokens.css — loaded by both frameworks */
:root {
  --color-primary: #2563eb;
  --color-secondary: #64748b;
  --color-background: #ffffff;
  --color-surface: #f8fafc;
  --color-text: #0f172a;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;
  --radius-sm: 0.25rem;
  --radius-md: 0.5rem;
  --font-sans: 'Inter', system-ui, sans-serif;
}
```

Both frameworks consume the same tokens:

```scss
// Angular component
.card {
  background: var(--color-surface);
  border-radius: var(--radius-md);
}
```

```css
/* React CSS Module */
.card {
  background: var(--color-surface);
  border-radius: var(--radius-md);
}
```

### Shared Component Library (Web Components)

For components that must be identical across frameworks:

```typescript
// packages/ui/src/Button.ts — framework-agnostic web component
class SharedButton extends HTMLElement {
  connectedCallback() {
    this.innerHTML = `<button class="shared-btn"><slot></slot></button>`;
  }
}
customElements.define('shared-button', SharedButton);
```

```html
<!-- Works in both Angular and React -->
<shared-button>Click me</shared-button>
```

> **Recommendation:** Only use web components for the small set of shared UI that must be pixel-identical across frameworks. Framework-native components are preferable for everything else.

---

## Deployment

### Separate Deployments (Recommended)

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ React App    │    │ Angular App  │    │ API Server   │
│ CDN / Vercel │    │ CDN / Nginx  │    │ Cloud Run    │
│ /dashboard/* │    │ /settings/*  │    │ /api/*       │
└──────────────┘    └──────────────┘    └──────────────┘
        │                   │                   │
        └───────────────────┴───────────────────┘
                            │
                    ┌───────────────┐
                    │ Reverse Proxy │
                    │ (Nginx/CDN)   │
                    └───────────────┘
```

Each framework app:

- Has its own CI/CD pipeline
- Deploys independently
- Can roll back independently
- Has its own bundle size budget

### Shared Deployment Concerns

- [ ] Both apps use the same domain (no CORS issues)
- [ ] Auth cookies scoped to the shared domain
- [ ] Design tokens CSS loaded before either framework
- [ ] 404 handling routes to the correct framework
- [ ] Health checks cover both apps
- [ ] Monitoring spans both apps (unified error tracking)

---

## Coexistence Checklist

- [ ] Shell architecture chosen (proxy, Module Federation, single-spa)
- [ ] Routing handoff works without full page reload (or reload is acceptable)
- [ ] Auth is shared (cookie-based recommended)
- [ ] Theme/locale shared via CSS custom properties + localStorage
- [ ] Cross-framework events defined (CustomEvent-based pub/sub)
- [ ] Design tokens shared (`tokens.css`)
- [ ] Deployment pipeline supports both apps
- [ ] Monitoring covers both frameworks
- [ ] Migration progress tracked (routes migrated vs remaining)
- [ ] Timeline for removing old framework established

---

## See Also

- `strategies.md` — Which migration strategy to use
- `shared-libraries.md` — Extracting framework-agnostic code
- `parallel-development.md` — Managing development on both systems
- `../../patterns/functional/pub-sub.md` — Cross-framework events
- `../../cs/architecture/event-driven.md` — Event-driven architecture
- `../angular/README.md` — Angular discipline
- `../react/README.md` — React discipline
