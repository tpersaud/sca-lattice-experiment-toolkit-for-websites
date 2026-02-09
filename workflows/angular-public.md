# Angular Public Workflow

Workflow for building public-facing Angular applications with SSR, SEO, and stricter security.

---

## When to Use

- Public websites indexed by search engines
- Customer-facing applications
- Marketing apps, public portals, SaaS products
- Any Angular site accessible without authentication
- Angular CLI project (v15–19+)

## Extends

This workflow extends `angular-internal.md` with additional requirements for public exposure. All rules from the internal workflow apply — this document adds public-specific concerns.

---

## Stage Detection

Identify the target stage from the prompt. If not stated, default to **MVP (01)**.

| Prompt signals                                      | Stage      | Load                       |
| --------------------------------------------------- | ---------- | -------------------------- |
| "prototype", "experiment", "spike"                  | 00-sandbox | No stage rules             |
| "MVP", "prove concept", "demo" (or no signal)       | 01-mvp     | `general/stage/01-mvp/*`   |
| "internal testing", "dogfood", "alpha"              | 02-alpha   | `general/stage/02-alpha/*` |
| "beta", "limited users", "release candidate"        | 03-beta    | `general/stage/03-beta/*`  |
| "production", "production-ready", "GA", "all users" | 04-prod    | `general/stage/04-prod/*`  |

---

## Rules to Load

Everything from `angular-internal.md`, **plus:**

### Additional Core (Public Exposure)

```
core/02-architecture-boundaries.md ← Layer separation
core/03-error-model.md             ← Error classification
core/04-security-baseline.md       ← CSP, XSS prevention (CRITICAL for public)
core/05-observability-baseline.md  ← Monitoring, analytics
```

### Additional Web UI

```
discipline/web-ui/seo.md           ← Meta tags, structured data (REQUIRED for public)
```

---

## Frontend Detection

This workflow assumes Angular. If the prompt does not indicate Angular, redirect:

| Prompt signals                                | Frontend | Redirect to         |
| --------------------------------------------- | -------- | ------------------- |
| "vanilla", "plain HTML", "no framework"       | vanilla  | `vanilla-public.md` |
| "Angular", "ng" (or Angular project detected) | angular  | **This workflow**   |
| "React", "JSX", "TSX"                         | react    | `react-public.md`   |

## Backend Detection

Same as `angular-internal.md`.

---

## Rendering Strategy Detection

Not all public Angular apps need SSR. The rendering strategy is independent of backend choice — a MEAN stack, ASP.NET Core, or Python API can all serve an Angular SPA as static files without Angular SSR.

### SSR vs SPA — the key distinction

- **SPA (no SSR):** Angular is built to static files (`ng build`). The backend (Express, ASP.NET, Django, etc.) serves these files and provides APIs. The browser downloads the JS bundle and renders the UI client-side.
- **SSR:** A **Node.js process** runs Angular on the server to generate HTML per request. This is a separate concern from your API backend — even if your API is ASP.NET or Python, SSR requires an additional Node layer.

### Detection table

| Prompt signals                                                  | Strategy                  | Angular SSR?                                       | Examples                                            |
| --------------------------------------------------------------- | ------------------------- | -------------------------------------------------- | --------------------------------------------------- |
| "GitHub Pages", "static hosting", "S3"                          | **Static SPA**            | No                                                 | GitHub Pages, S3, Netlify static                    |
| "MEAN stack", "Express API", "ASP.NET backend", "Django API"    | **SPA served by backend** | No — backend serves static Angular build + API     | Any backend that can serve static files             |
| "SEO critical on dynamic routes", "server-rendered HTML needed" | **SSR**                   | Yes — requires Node.js layer for Angular rendering | Cloud Run, Vercel serverless, dedicated Node server |
| "some pages need SEO, most are behind auth"                     | **Hybrid**                | Partial — pre-render public routes, SPA for auth'd | Vercel, Netlify with functions                      |
| No SEO signal (redirect to internal workflow)                   | **SPA**                   | No                                                 | Any host                                            |

### Decision rule

Ask these two questions:

1. **Do search engines need to crawl dynamic, per-request content?** If no → SPA (no SSR).
2. **Can you add a Node.js rendering layer?** If no (e.g., backend is ASP.NET/Python only, no Node in the stack) → SPA (no SSR), even if SEO matters — use pre-rendering at build time instead.

> **Common misconception:** Having a Node/Express backend (MEAN stack) does **not** mean you need Angular SSR. SSR is about rendering Angular templates on the server for SEO/performance — not about having a Node API. Most Angular apps work perfectly as SPAs served as static files alongside their API backend.

---

## Strategy A: Pre-rendered SPA (Static Hosting)

For static hosts like **GitHub Pages**, S3, or Netlify static. HTML is generated at **build time**, deployed as static files. No server runtime needed.

### Build for Static Deployment

```bash
# Standard production build (SPA — client-rendered)
ng build --configuration production

# [v17+] Pre-render specific routes at build time
ng build --configuration production --prerender
```

### GitHub Pages Deployment

```bash
# Install GitHub Pages deploy tool
ng add angular-cli-ghpages --skip-confirmation

# Deploy to GitHub Pages
npx angular-cli-ghpages --dir=dist/<project-name>/browser
```

### SPA Routing on Static Hosts

Static hosts don't have a server to handle Angular routes. Deep links (e.g., `/dashboard/users`) will 404 unless configured.

**Option 1: `HashLocationStrategy`** (simplest — works everywhere)

```typescript
// app.module.ts (v15)
import { HashLocationStrategy, LocationStrategy } from '@angular/common';

@NgModule({
  providers: [{ provide: LocationStrategy, useClass: HashLocationStrategy }],
})
export class AppModule {}
```

URLs become `https://example.com/#/dashboard/users` — all routing happens client-side.

**Option 2: 404.html redirect trick** (clean URLs on GitHub Pages)

Copy `index.html` to `404.html` in the build output. GitHub Pages serves `404.html` for unknown paths, which loads Angular and lets the router handle it.

```bash
# Post-build step
cp dist/<project-name>/browser/index.html dist/<project-name>/browser/404.html
```

**Option 3: Host-specific config** (Netlify, Vercel, S3)

```
# Netlify: _redirects file
/*    /index.html   200

# Vercel: vercel.json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```

### Pre-rendered SPA Checklist

- [ ] `ng build --configuration production` succeeds
- [ ] Routing strategy chosen (`HashLocationStrategy` or 404 redirect)
- [ ] Deep links work after deployment
- [ ] `<base href>` set correctly for subdirectory hosting (e.g., `<base href="/repo-name/">`)
- [ ] Static assets (images, fonts) use relative paths or correct base href
- [ ] CI/CD pipeline configured (GitHub Actions, Netlify build, etc.)

---

## Strategy B: SSR (Server-Side Rendering)

For hosts with a **Node runtime**. HTML is generated at **request time** on the server. Required when SEO is needed on routes with dynamic, per-request content.

### Angular 15: Angular Universal

```bash
ng add @nguniversal/express-engine --skip-confirmation
```

```
src/
├── app/
│   └── app.server.module.ts     ← Server-specific module
├── main.server.ts               ← Server entry point
└── server.ts                    ← Express server
```

Key patterns:

- `TransferState` to avoid duplicate API calls (server fetches → client hydrates)
- `isPlatformBrowser()` / `isPlatformServer()` guards for platform-specific code
- Avoid direct `window`, `document`, `localStorage` access in components

```typescript
import { isPlatformBrowser } from '@angular/common';
import { PLATFORM_ID, inject } from '@angular/core';

@Component({
  /* ... */
})
export class MyComponent {
  private isBrowser = isPlatformBrowser(inject(PLATFORM_ID));

  ngOnInit(): void {
    if (this.isBrowser) {
      // Browser-only code (localStorage, window events, etc.)
    }
  }
}
```

### [v16+] Hydration

```typescript
// app.config.ts
import { provideClientHydration } from '@angular/platform-browser';

export const appConfig: ApplicationConfig = {
  providers: [provideClientHydration()],
};
```

Non-destructive hydration reuses server-rendered DOM instead of re-rendering — improves LCP and CLS.

### [v17+] `@angular/ssr`

Replaces `@nguniversal/*`:

```bash
ng add @angular/ssr --skip-confirmation
```

Simplified setup with standalone APIs. Pre-rendering and SSR supported via route configuration.

### SSR Checklist

- [ ] `TransferState` used for API calls to avoid duplicate requests
- [ ] No direct `window`/`document` access outside `isPlatformBrowser()` guards
- [ ] Third-party libraries checked for SSR compatibility
- [ ] Error pages render correctly on server
- [ ] Performance: server response time < 200ms for cached routes

---

## SEO

### Angular Meta Services

Use Angular's built-in `Meta` and `Title` services — do not manipulate `<head>` directly.

```typescript
import { Meta, Title } from '@angular/platform-browser';

@Component({
  /* ... */
})
export class PageComponent implements OnInit {
  constructor(
    private meta: Meta,
    private title: Title,
  ) {}

  ngOnInit(): void {
    this.title.setTitle('Page Title | Brand');

    this.meta.updateTag({
      name: 'description',
      content: '155-160 char description',
    });
    this.meta.updateTag({ property: 'og:title', content: 'Page Title' });
    this.meta.updateTag({ property: 'og:description', content: 'Description' });
    this.meta.updateTag({
      property: 'og:image',
      content: 'https://example.com/og.jpg',
    });
    this.meta.updateTag({ rel: 'canonical', href: 'https://example.com/page' });
  }
}
```

### Route-Level Meta via Resolver or Route Data

```typescript
// In route config
{
  path: 'about',
  component: AboutComponent,
  data: {
    title: 'About Us | Brand',
    description: 'Learn about our company...',
  },
}
```

```typescript
// In a global title strategy or route subscriber
this.router.events
  .pipe(
    filter((event) => event instanceof NavigationEnd),
    map(() => this.activatedRoute),
    map((route) => {
      while (route.firstChild) route = route.firstChild;
      return route;
    }),
    switchMap((route) => route.data),
  )
  .subscribe((data) => {
    this.title.setTitle(data['title'] ?? 'Default Title');
    if (data['description']) {
      this.meta.updateTag({
        name: 'description',
        content: data['description'],
      });
    }
  });
```

### Structured Data (JSON-LD)

```typescript
// Inject via service or component
const jsonLd = {
  '@context': 'https://schema.org',
  '@type': 'WebApplication',
  name: 'App Name',
  url: 'https://example.com',
};

// Render in index.html or via Angular's DomSanitizer for dynamic injection
```

### Required SEO Files

```
src/
├── assets/
│   └── robots.txt
└── sitemap.xml        ← Generate from route config or build step
```

```
# robots.txt
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /api/

Sitemap: https://example.com/sitemap.xml
```

---

## Security (Stricter for Public)

Public sites are attack targets. Apply these strictly **in addition to** the internal security checklist.

### HTTP Security Headers

```typescript
// In Express server (SSR) or reverse proxy
app.use((req, res, next) => {
  res.setHeader(
    'Content-Security-Policy',
    "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'",
  );
  res.setHeader(
    'Strict-Transport-Security',
    'max-age=31536000; includeSubDomains; preload',
  );
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');
  res.setHeader(
    'Permissions-Policy',
    'camera=(), microphone=(), geolocation=()',
  );
  next();
});
```

### CSRF Protection

```typescript
// Angular's built-in CSRF support
import { HttpClientXsrfModule } from '@angular/common/http';

@NgModule({
  imports: [
    HttpClientModule,
    HttpClientXsrfModule.withOptions({
      cookieName: 'XSRF-TOKEN',
      headerName: 'X-XSRF-TOKEN',
    }),
  ],
})
export class AppModule {}
```

### Public Security Checklist

- [ ] CSP header configured and tested (no console errors)
- [ ] HTTPS enforced with HSTS preload
- [ ] All forms have CSRF protection
- [ ] Rate limiting on API endpoints and form submissions
- [ ] No API keys, secrets, or tokens in client bundles
- [ ] Angular's built-in XSS protection not bypassed (`bypassSecurityTrust*` audited)
- [ ] Auth tokens stored in httpOnly cookies (not localStorage)
- [ ] Sensitive routes protected by auth guards
- [ ] Dependency audit (`npm audit`) clean
- [ ] Security headers scan passes (securityheaders.com)

---

## Performance (SEO Impact)

Core Web Vitals affect search rankings. Angular-specific targets:

| Metric | Target  | Angular Lever                                                 |
| ------ | ------- | ------------------------------------------------------------- |
| LCP    | < 2.5s  | SSR, preloading, image optimization, bundle splitting         |
| INP    | < 200ms | OnPush, zoneless [v18+], minimal template expressions         |
| CLS    | < 0.1   | SSR hydration [v16+], explicit image dimensions, font loading |

### Bundle Size Budgets

```json
// angular.json — stricter for public
{
  "budgets": [
    { "type": "initial", "maximumWarning": "300kb", "maximumError": "500kb" },
    {
      "type": "anyComponentStyle",
      "maximumWarning": "2kb",
      "maximumError": "4kb"
    }
  ]
}
```

### Image Optimization

```html
<!-- Angular NgOptimizedImage [v15+] -->
<img ngSrc="hero.jpg" width="1200" height="630" priority />
```

- Use `NgOptimizedImage` directive for automatic lazy loading, srcset, and priority hints
- `priority` attribute on above-the-fold images (disables lazy loading)
- Serve AVIF/WebP with fallbacks

### Preloading Strategy

```typescript
// Selective preloading for public routes
@NgModule({
  imports: [
    RouterModule.forRoot(routes, {
      preloadingStrategy: PreloadAllModules, // or custom strategy
    }),
  ],
})
export class AppRoutingModule {}
```

See `angular/routing.md` for custom preloading strategies (network-aware, viewport-based).

---

## Analytics (Privacy-First)

```typescript
@Injectable({ providedIn: 'root' })
export class AnalyticsService {
  private consentGiven = false;

  grantConsent(): void {
    this.consentGiven = true;
    this.loadAnalytics();
  }

  private loadAnalytics(): void {
    if (!this.consentGiven) return;
    // Load analytics script dynamically
  }

  trackPageView(url: string): void {
    if (!this.consentGiven) return;
    // Send page view event
  }
}
```

- Only load analytics scripts after user consent
- Integrate with Angular Router for automatic page view tracking
- Privacy policy must be linked from consent banner

---

## Pre-Launch Checklist

### Security

- [ ] CSP header tested (no console errors)
- [ ] HTTPS with valid certificate
- [ ] HSTS header configured
- [ ] Security headers scan passes
- [ ] CSRF protection enabled
- [ ] No secrets in client bundles

### SEO

- [ ] Unique `<title>` per route (50–60 chars)
- [ ] Unique meta description per route (155–160 chars)
- [ ] Canonical URLs set
- [ ] Open Graph tags for social sharing
- [ ] JSON-LD structured data
- [ ] `robots.txt` configured
- [ ] `sitemap.xml` generated and submitted
- [ ] Mobile-friendly (responsive)
- [ ] SSR renders critical content

### Performance

- [ ] Lighthouse score > 90 (all categories)
- [ ] Core Web Vitals passing
- [ ] Images optimized (AVIF/WebP) with `NgOptimizedImage`
- [ ] Hero image has `priority` attribute
- [ ] Bundle size within budget
- [ ] Lazy loading enabled for all feature modules
- [ ] No render-blocking resources

### Accessibility

- [ ] Lighthouse accessibility score 100
- [ ] Keyboard navigation works across all routes
- [ ] Screen reader tested
- [ ] Color contrast passes

### Analytics

- [ ] Consent banner implemented
- [ ] Analytics loads only after consent
- [ ] Privacy policy linked

---

## Difference from Internal

| Aspect              | Angular Internal       | Angular Public                                  |
| ------------------- | ---------------------- | ----------------------------------------------- |
| **SEO**             | Not needed             | Required (Meta/Title services, structured data) |
| **SSR**             | Optional               | Required (Angular Universal / @angular/ssr)     |
| **Security**        | Standard               | Stricter (CSP, HSTS, CSRF, rate limiting)       |
| **Analytics**       | Optional               | Required (with consent)                         |
| **Monitoring**      | Basic                  | Full observability                              |
| **Bundle budget**   | 500kb warn / 1mb error | 300kb warn / 500kb error                        |
| **Error pages**     | Simple                 | Branded, accessible, SEO-friendly               |
| **Core Web Vitals** | Best effort            | Required (SEO ranking factor)                   |

---

## Quick Reference

| Task                  | Rule File                                                |
| --------------------- | -------------------------------------------------------- |
| SSR patterns          | `discipline/web-ui/angular/performance.md` (SSR section) |
| SEO meta tags         | `discipline/web-ui/seo.md`                               |
| Security headers      | `core/04-security-baseline.md`                           |
| XSS / DomSanitizer    | `discipline/web-ui/angular/security.md`                  |
| Core Web Vitals       | `discipline/web-ui/performance.md`                       |
| Image optimization    | `discipline/web-ui/angular/performance.md`               |
| Error tracking        | `core/05-observability-baseline.md`                      |
| Preloading strategies | `discipline/web-ui/angular/routing.md`                   |

---

## See Also

- `angular-internal.md` — Base Angular workflow (this extends it)
- `angular-business.md` — For enterprise Angular (adds stage gates, QA)
- `vanilla-public.md` — Vanilla equivalent
- `../rules/discipline/web-ui/angular/README.md` — Angular discipline overview
- `../rules/discipline/web-ui/angular/security.md` — Angular security deep dive
- `../README.md` — Workflow router
