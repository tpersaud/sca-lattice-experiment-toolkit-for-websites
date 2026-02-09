# React — Security

XSS prevention, CSRF, auth patterns, CSP, route protection, and token management.

→ `core/04-security-baseline.md`

---

## XSS Prevention

### JSX Auto-Escapes

React escapes all values embedded in JSX by default. This is the primary XSS defense.

```tsx
// ✅ Safe — React escapes the string
const userInput = '<script>alert("xss")</script>';
return <div>{userInput}</div>;
// Renders: &lt;script&gt;alert("xss")&lt;/script&gt;
```

### dangerouslySetInnerHTML

The **only** way to inject raw HTML. Name is intentionally scary.

```tsx
// ❌ DANGEROUS — bypasses React's XSS protection
<div dangerouslySetInnerHTML={{ __html: userContent }} />

// ✅ If you must use it, sanitize first
import DOMPurify from 'dompurify';

function SafeHtml({ html }: { html: string }) {
  const sanitized = DOMPurify.sanitize(html, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'br'],
    ALLOWED_ATTR: ['href', 'target', 'rel'],
  });

  return <div dangerouslySetInnerHTML={{ __html: sanitized }} />;
}
```

### URL Injection

```tsx
// ❌ javascript: URLs bypass React's protection
const userUrl = 'javascript:alert("xss")';
<a href={userUrl}>Click</a> // Executes!

// ✅ Validate URLs
function SafeLink({ href, children }: { href: string; children: React.ReactNode }) {
  const isSafe = /^https?:\/\//.test(href) || href.startsWith('/');
  if (!isSafe) return <span>{children}</span>;
  return <a href={href} rel="noopener noreferrer">{children}</a>;
}
```

### Style Injection

```tsx
// ❌ User-controlled styles
<div style={{ background: userInput }} /> // Could inject CSS expressions

// ✅ Whitelist allowed values
const ALLOWED_COLORS = ['red', 'blue', 'green'] as const;
const safeColor = ALLOWED_COLORS.includes(userInput as any) ? userInput : 'inherit';
<div style={{ background: safeColor }} />
```

---

## CSRF Protection

### Token-Based

```tsx
// Include CSRF token in API requests
async function fetchWithCsrf(url: string, options: RequestInit = {}) {
  const csrfToken = document.querySelector<HTMLMetaElement>(
    'meta[name="csrf-token"]',
  )?.content;

  return fetch(url, {
    ...options,
    headers: {
      ...options.headers,
      'X-CSRF-TOKEN': csrfToken ?? '',
    },
    credentials: 'same-origin', // Send cookies
  });
}
```

### SameSite Cookies

Backend should set auth cookies with:

```
Set-Cookie: session=abc123; SameSite=Strict; Secure; HttpOnly; Path=/
```

| SameSite | Protection | Trade-off |
|----------|-----------|-----------|
| `Strict` | Full CSRF protection | Breaks cross-site navigation (login lost from external links) |
| `Lax` | Protection for POST/PUT/DELETE | GET requests from external sites send cookies |
| `None` | No CSRF protection | Required for cross-origin (with Secure) |

**Default:** `Lax` for most apps, `Strict` for sensitive apps (banking).

---

## Authentication Patterns

### JWT (JSON Web Tokens)

```tsx
// Auth context with JWT
interface AuthState {
  user: User | null;
  token: string | null;
}

function AuthProvider({ children }: { children: React.ReactNode }) {
  const [auth, setAuth] = useState<AuthState>({ user: null, token: null });

  const login = useCallback(async (credentials: Credentials) => {
    const { user, token } = await authApi.login(credentials);
    setAuth({ user, token });
  }, []);

  const logout = useCallback(() => {
    authApi.logout();
    setAuth({ user: null, token: null });
  }, []);

  // Auto-refresh token before expiry
  useEffect(() => {
    if (!auth.token) return;

    const payload = JSON.parse(atob(auth.token.split('.')[1]));
    const expiresIn = payload.exp * 1000 - Date.now();
    const refreshAt = expiresIn - 60_000; // 1 min before expiry

    if (refreshAt <= 0) {
      logout();
      return;
    }

    const timer = setTimeout(async () => {
      try {
        const { token } = await authApi.refresh();
        setAuth(prev => ({ ...prev, token }));
      } catch {
        logout();
      }
    }, refreshAt);

    return () => clearTimeout(timer);
  }, [auth.token, logout]);

  const value = useMemo(() => ({ ...auth, login, logout }), [auth, login, logout]);

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}
```

### Token Storage

| Storage | XSS Safe? | CSRF Safe? | Recommendation |
|---------|-----------|-----------|----------------|
| **httpOnly cookie** | ✅ (JS can't read) | ❌ (need SameSite/CSRF token) | **Best for auth tokens** |
| **localStorage** | ❌ (any JS can read) | ✅ (not auto-sent) | Avoid for auth tokens |
| **sessionStorage** | ❌ (any JS can read) | ✅ (not auto-sent) | Avoid for auth tokens |
| **Memory (state)** | ✅ (not persisted) | ✅ (not auto-sent) | Good, but lost on refresh |

**Recommended:** httpOnly cookies for auth tokens + CSRF protection for state-changing requests.

### Fetch Interceptor

```tsx
// Centralized auth headers
function createAuthFetch(getToken: () => string | null) {
  return async (url: string, options: RequestInit = {}): Promise<Response> => {
    const token = getToken();
    const response = await fetch(url, {
      ...options,
      headers: {
        'Content-Type': 'application/json',
        ...(token ? { Authorization: `Bearer ${token}` } : {}),
        ...options.headers,
      },
    });

    if (response.status === 401) {
      // Token expired — redirect to login
      window.location.href = '/login';
    }

    return response;
  };
}
```

---

## Route Protection

### Auth Guard Component

```tsx
function AuthGuard({ children }: { children?: React.ReactNode }) {
  const { user, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) return <FullPageSpinner />;

  if (!user) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return children ?? <Outlet />;
}
```

### Role-Based Access

```tsx
function RequireRole({ roles, children }: {
  roles: string[];
  children?: React.ReactNode;
}) {
  const { user } = useAuth();

  if (!user || !roles.includes(user.role)) {
    return <Navigate to="/unauthorized" replace />;
  }

  return children ?? <Outlet />;
}

// Route config
{
  element: <RequireRole roles={['admin', 'manager']} />,
  children: [
    { path: 'admin', element: <AdminPanel /> },
  ],
}
```

### Feature-Level Access

```tsx
// Hide UI elements based on permissions
function usePermissions() {
  const { user } = useAuth();

  return {
    canEdit: user?.permissions.includes('edit') ?? false,
    canDelete: user?.permissions.includes('delete') ?? false,
    canAdmin: user?.role === 'admin',
  };
}

function UserActions({ userId }: { userId: string }) {
  const { canEdit, canDelete } = usePermissions();

  return (
    <div>
      {canEdit && <button>Edit</button>}
      {canDelete && <button>Delete</button>}
    </div>
  );
}
```

> **Important:** Client-side guards are for UX only. Always enforce authorization on the server. A user can bypass any client-side check.

---

## Content Security Policy (CSP)

### With React

```html
<!-- CSP header (set by server or meta tag) -->
<meta http-equiv="Content-Security-Policy"
  content="default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:;">
```

### CSP and CSS-in-JS

styled-components and Emotion inject `<style>` tags at runtime — requires `'unsafe-inline'` for `style-src` or a nonce:

```tsx
// With nonce (preferred)
// Server generates nonce per request
<meta http-equiv="Content-Security-Policy"
  content="style-src 'self' 'nonce-abc123';">

// styled-components with nonce
import { StyleSheetManager } from 'styled-components';

<StyleSheetManager nonce="abc123">
  <App />
</StyleSheetManager>
```

**Recommendation:** Use CSS Modules or Tailwind to avoid CSP issues with CSS-in-JS.

### CSP and Inline Scripts

```html
<!-- ❌ Blocked by CSP -->
<script>console.log('inline')</script>

<!-- ✅ Use nonce -->
<script nonce="abc123">console.log('allowed')</script>
```

---

## Dependency Security

### Audit

```bash
# Check for known vulnerabilities
npm audit

# Fix automatically
npm audit fix

# View details
npm audit --json
```

### Automated Scanning

```yaml
# GitHub Actions — run on every PR
- name: Security audit
  run: npm audit --audit-level=high
```

### Supply Chain

- Lock dependency versions (`package-lock.json`)
- Review new dependencies before adding
- Prefer well-maintained, widely-used packages
- Check npm download counts, last publish date, open issues

---

## Environment Variables

### Client-Side Safety

```bash
# .env — ONLY non-sensitive values
VITE_API_URL=https://api.example.com
VITE_APP_NAME=MyApp

# ❌ NEVER put secrets in client-side env vars
VITE_API_KEY=secret123  # ← Bundled into JS, visible to anyone
```

**Rule:** Anything prefixed with `VITE_` (or `REACT_APP_` for CRA) is bundled into the client. Never put secrets there.

### API Keys

```tsx
// ❌ Client-side API key
const response = await fetch(`https://api.service.com?key=${import.meta.env.VITE_API_KEY}`);

// ✅ Proxy through your backend
const response = await fetch('/api/proxy/service');
// Backend adds the API key server-side
```

---

## Security Checklist

### XSS
- [ ] No `dangerouslySetInnerHTML` without DOMPurify sanitization
- [ ] URLs validated (no `javascript:` protocol)
- [ ] User input never used in `eval()`, `new Function()`, or `innerHTML`
- [ ] Third-party scripts loaded with `integrity` attribute (SRI)

### Auth
- [ ] Auth tokens in httpOnly cookies (not localStorage)
- [ ] Token refresh before expiry
- [ ] Logout clears all auth state
- [ ] 401 responses redirect to login
- [ ] Auth enforced server-side (client guards are UX only)

### CSRF
- [ ] SameSite cookie attribute set (Lax or Strict)
- [ ] CSRF token for state-changing requests (if using cookies)

### CSP
- [ ] Content-Security-Policy header configured
- [ ] No `'unsafe-eval'` in CSP
- [ ] Nonce-based CSP if using CSS-in-JS

### General
- [ ] `npm audit` clean (no high/critical)
- [ ] No secrets in client-side env vars or bundles
- [ ] API keys proxied through backend
- [ ] Dependencies regularly updated
- [ ] Source maps not served in production

---

## See Also

- `routing.md` — Auth guards, protected routes
- `data-fetching.md` — Auth headers in API calls
- `debugging.md` — Security-related debugging
- `../../core/04-security-baseline.md` — Security fundamentals
