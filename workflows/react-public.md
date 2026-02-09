# React Public Workflow

Workflow for building public-facing React applications with SSR/SSG, SEO, and stricter security.

---

## When to Use

- Public websites indexed by search engines
- Customer-facing applications
- Marketing apps, public portals, SaaS products
- Any React site accessible without authentication

## Extends

This workflow extends `react-internal.md` with additional requirements for public exposure. All rules from the internal workflow apply — this document adds public-specific concerns.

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

Everything from `react-internal.md`, **plus:**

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

This workflow assumes React. If the prompt does not indicate React, redirect:

| Prompt signals                                    | Frontend | Redirect to           |
| ------------------------------------------------- | -------- | --------------------- |
| "vanilla", "plain HTML", "no framework"           | vanilla  | `vanilla-public.md`   |
| "Angular", "ng" (or Angular project detected)     | angular  | `angular-public.md`   |
| "React", "JSX", "TSX" (or React project detected) | react    | **This workflow**     |

## Backend Detection

Same as `react-internal.md`.

---

## Rendering Strategy Detection

Not all public React apps need SSR. The rendering strategy depends on SEO requirements and hosting environment.

### SSR vs SPA — the key distinction

- **SPA (no SSR):** React is built to static files (`npm run build`). The browser downloads the JS bundle and renders the UI client-side. Fine for apps behind auth or without SEO needs.
- **SSR:** A **Node.js process** runs React on the server to generate HTML per request. Required when search engines need to crawl dynamic, per-request content.
- **SSG (Static Site Generation):** HTML is generated at **build time** for known routes. Best for content that rarely changes (blogs, docs, marketing pages).

### Detection table

| Prompt signals                                                       | Strategy          | SSR Framework?                                  | Examples                                     |
| -------------------------------------------------------------------- | ----------------- | ----------------------------------------------- | -------------------------------------------- |
| "GitHub Pages", "static hosting", "S3"                               | **Static SPA**    | No — Vite build to static files                 | GitHub Pages, S3, Netlify static             |
| "Express API", "Node backend", "ASP.NET", "Django API"               | **SPA + API**     | No — Vite build served by backend + API         | Any backend that can serve static files      |
| "SEO critical on dynamic routes", "server-rendered HTML needed"      | **SSR**           | Yes — Next.js (App Router) or Remix             | Vercel, AWS Lambda, Cloud Run                |
| "blog", "docs site", "marketing pages", "content-heavy"             | **SSG**           | Next.js `generateStaticParams` or Astro         | Vercel, Netlify, Cloudflare Pages            |
| "some pages need SEO, most are behind auth"                          | **Hybrid**        | Next.js (mix static + dynamic routes)           | Vercel, Netlify with functions               |
| No SEO signal (redirect to internal workflow)                        | **SPA**           | No                                              | Any host                                     |

### Decision rule

Ask these two questions:

1. **Do search engines need to crawl dynamic, per-request content?** If no → SPA or SSG (no SSR).
2. **Is the content known at build time?** If yes → SSG. If no → SSR.

> **Common misconception:** Having a Node/Express backend does **not** mean you need SSR. SSR is about rendering React components on the server for SEO/performance — not about having a Node API. Most React apps work perfectly as SPAs served as static files alongside their API backend.

---

## Strategy A: Static SPA (Vite Build)

For static hosts like **GitHub Pages**, S3, or Netlify static. HTML is a single shell; React renders everything client-side.

### Build for Static Deployment

```bash
# Standard production build
npm run build
# Output: dist/
```

### SPA Routing on Static Hosts

Static hosts don't handle client-side routes. Deep links (e.g., `/dashboard/users`) will 404 unless configured.

**Option 1: Hash router** (simplest — works everywhere)

```tsx
import { createHashRouter, RouterProvider } from 'react-router-dom';

const router = createHashRouter([
  { path: '/', element: <Home /> },
  { path: '/about', element: <About /> },
]);

function App() {
  return <RouterProvider router={router} />;
}
```

URLs become `https://example.com/#/about` — all routing happens client-side.

**Option 2: 404.html redirect** (clean URLs on GitHub Pages)

```bash
# Post-build step — copy index.html to 404.html
cp dist/index.html dist/404.html
```

**Option 3: Host-specific config** (Netlify, Vercel, S3)

```
# Netlify: public/_redirects
/*    /index.html   200

# Vercel: vercel.json
{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }
```

### Static SPA Checklist

- [ ] `npm run build` succeeds
- [ ] Routing strategy chosen (hash router or 404 redirect)
- [ ] Deep links work after deployment
- [ ] `base` in `vite.config.ts` set correctly for subdirectory hosting
- [ ] Static assets use correct paths
- [ ] CI/CD pipeline configured

---

## Strategy B: SSR with Next.js

For sites needing server-side rendering. **Next.js App Router** is the primary recommendation.

### Scaffold (Non-Interactive)

```bash
# Fully non-interactive — all prompts bypassed
npx create-next-app@latest <project-name> \
  --ts --app --tailwind --eslint --src-dir --use-npm

# Alternative: without Tailwind
npx create-next-app@latest <project-name> \
  --ts --app --no-tailwind --eslint --src-dir --use-npm
```

> **Why these flags?** `--ts` (TypeScript), `--app` (App Router), `--eslint` (linting), `--src-dir` (src/ folder). Each flag bypasses an interactive prompt — required for agentic workflows.

### Clean Up Next.js Defaults

```bash
# Delete default demo content
rm src/app/page.module.css
rm -rf public/*.svg
# Replace src/app/page.tsx and src/app/layout.tsx with clean starting points
```

### Next.js SEO — `generateMetadata`

```tsx
// src/app/about/page.tsx
import type { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'About Us | Brand',
  description: '155-160 char description of the about page.',
  openGraph: {
    title: 'About Us | Brand',
    description: 'Description for social sharing.',
    images: ['/og-about.jpg'],
  },
};

export default function AboutPage() {
  return <main><h1>About Us</h1></main>;
}
```

### Dynamic Metadata

```tsx
// src/app/blog/[slug]/page.tsx
import type { Metadata } from 'next';

type Props = { params: Promise<{ slug: string }> };

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);
  return {
    title: `${post.title} | Blog`,
    description: post.excerpt,
    openGraph: { title: post.title, images: [post.coverImage] },
  };
}

export default async function BlogPost({ params }: Props) {
  const { slug } = await params;
  const post = await getPost(slug);
  return <article><h1>{post.title}</h1><div>{post.content}</div></article>;
}
```

### Static Generation (SSG) with Next.js

```tsx
// Pre-render known routes at build time
export async function generateStaticParams() {
  const posts = await getAllPosts();
  return posts.map((post) => ({ slug: post.slug }));
}
```

### ISR (Incremental Static Regeneration)

```tsx
// Revalidate every 60 seconds
export const revalidate = 60;

export default async function ProductsPage() {
  const products = await getProducts();
  return <ProductList products={products} />;
}
```

### Next.js SSR Checklist

- [ ] App Router used (not Pages Router for new projects)
- [ ] `generateMetadata` on every public route
- [ ] `generateStaticParams` for known dynamic routes (SSG)
- [ ] `revalidate` configured for ISR routes
- [ ] No client-only APIs (`window`, `localStorage`) in Server Components
- [ ] `'use client'` directive only on interactive components
- [ ] Image optimization via `next/image`
- [ ] Error and loading boundaries per route segment

---

## Strategy C: SSR with Remix (Alternative)

Remix is an alternative to Next.js, built on web standards (Request/Response) with loader-based data fetching.

```bash
# Non-interactive scaffold
npx create-remix@latest <project-name> --template remix-run/remix/templates/vite
```

### Key Differences from Next.js

| Aspect | Next.js | Remix |
|--------|---------|-------|
| **Data loading** | Server Components, `fetch` in RSC | `loader` functions per route |
| **Mutations** | Server Actions | `action` functions per route |
| **Rendering** | RSC + Client Components | Server-rendered + progressive enhancement |
| **Routing** | File-system (app/) | File-system (routes/) |
| **Philosophy** | React-first | Web-standards-first |
| **Hosting** | Vercel-optimized, portable | Portable (any Node host) |

Use Remix when: web-standards alignment matters, you prefer explicit loaders/actions, or Vercel lock-in is a concern.

---

## SEO (SPA without SSR)

If using a Vite SPA (Strategy A) with SEO needs, use `react-helmet-async`:

```bash
npm install react-helmet-async
```

```tsx
import { HelmetProvider, Helmet } from 'react-helmet-async';

// In App.tsx — wrap with provider
function App() {
  return (
    <HelmetProvider>
      <RouterProvider router={router} />
    </HelmetProvider>
  );
}

// In page component
function AboutPage() {
  return (
    <>
      <Helmet>
        <title>About Us | Brand</title>
        <meta name="description" content="155-160 char description" />
        <meta property="og:title" content="About Us | Brand" />
        <link rel="canonical" href="https://example.com/about" />
      </Helmet>
      <main><h1>About Us</h1></main>
    </>
  );
}
```

> **Limitation:** `react-helmet-async` only works client-side. Search engine crawlers that don't execute JS won't see the tags. For full SEO, use SSR (Strategy B or C).

### Structured Data (JSON-LD)

```tsx
function ProductPage({ product }: { product: Product }) {
  const jsonLd = {
    '@context': 'https://schema.org',
    '@type': 'Product',
    name: product.name,
    description: product.description,
    image: product.image,
  };

  return (
    <>
      <Helmet>
        <script type="application/ld+json">{JSON.stringify(jsonLd)}</script>
      </Helmet>
      <main>{/* product content */}</main>
    </>
  );
}
```

### Required SEO Files

```
public/
├── robots.txt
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

Configure on the server (Express, Nginx, Vercel, Netlify):

```typescript
// Express middleware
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

```json
// Vercel: vercel.json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "X-Frame-Options", "value": "DENY" },
        { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" }
      ]
    }
  ]
}
```

```
# Netlify: netlify.toml
[[headers]]
  for = "/*"
  [headers.values]
    X-Content-Type-Options = "nosniff"
    X-Frame-Options = "DENY"
    Referrer-Policy = "strict-origin-when-cross-origin"
```

### Public Security Checklist

- [ ] CSP header configured and tested (no console errors)
- [ ] HTTPS enforced with HSTS preload
- [ ] All forms have CSRF protection
- [ ] Rate limiting on API endpoints and form submissions
- [ ] No API keys, secrets, or tokens in client bundles
- [ ] `dangerouslySetInnerHTML` usage audited and sanitized with DOMPurify
- [ ] Auth tokens stored in httpOnly cookies (not localStorage)
- [ ] Sensitive routes protected by auth checks
- [ ] Dependency audit (`npm audit`) clean
- [ ] Security headers scan passes (securityheaders.com)

---

## Performance (SEO Impact)

Core Web Vitals affect search rankings. React-specific targets:

| Metric | Target  | React Lever                                                         |
| ------ | ------- | ------------------------------------------------------------------- |
| LCP    | < 2.5s  | SSR/SSG, route preloading, image optimization, code splitting       |
| INP    | < 200ms | useTransition, useDeferredValue, event handler optimization         |
| CLS    | < 0.1   | SSR hydration, explicit image dimensions, font-display: swap        |

### Bundle Size Budgets (Stricter for Public)

| Metric | Warning | Error |
|--------|---------|-------|
| Initial JS (gzipped) | > 120kb | > 200kb |
| Per-route chunk | > 25kb | > 60kb |
| Total CSS | > 25kb | > 50kb |

### Image Optimization

#### Next.js

```tsx
import Image from 'next/image';

<Image
  src="/hero.jpg"
  alt="Hero image"
  width={1200}
  height={630}
  priority              // Above-the-fold: disable lazy loading
  sizes="100vw"
/>
```

#### Vite SPA

```tsx
<img
  src="/hero.jpg"
  alt="Hero image"
  width={1200}
  height={630}
  fetchPriority="high"   // Above-the-fold
/>

<img
  src="/product.jpg"
  alt="Product image"
  width={400}
  height={300}
  loading="lazy"         // Below-the-fold
/>
```

- Serve AVIF/WebP with fallbacks
- Use responsive `srcSet` for different viewport sizes
- Explicit `width` and `height` on all images (prevents CLS)

---

## Analytics (Privacy-First)

```tsx
import { useEffect, useState } from 'react';

function useAnalytics() {
  const [consentGiven, setConsentGiven] = useState(false);

  useEffect(() => {
    if (!consentGiven) return;
    // Load analytics script dynamically
    const script = document.createElement('script');
    script.src = 'https://analytics.example.com/script.js';
    script.async = true;
    document.head.appendChild(script);
    return () => { document.head.removeChild(script); };
  }, [consentGiven]);

  return { consentGiven, grantConsent: () => setConsentGiven(true) };
}
```

- Only load analytics scripts after user consent
- Integrate with React Router for automatic page view tracking
- Privacy policy must be linked from consent banner

---

## Pre-Launch Checklist

### Security

- [ ] CSP header tested (no console errors)
- [ ] HTTPS with valid certificate
- [ ] HSTS header configured
- [ ] Security headers scan passes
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
- [ ] SSR/SSG renders critical content (if applicable)

### Performance

- [ ] Lighthouse score > 90 (all categories)
- [ ] Core Web Vitals passing
- [ ] Images optimized (AVIF/WebP, lazy loading, dimensions)
- [ ] Hero image has `priority` / `fetchPriority="high"`
- [ ] Bundle size within budget
- [ ] All routes lazy loaded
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

| Aspect              | React Internal             | React Public                                    |
| ------------------- | -------------------------- | ----------------------------------------------- |
| **SEO**             | Not needed                 | Required (Helmet/generateMetadata, JSON-LD)     |
| **SSR**             | No (Vite SPA)              | Yes if SEO on dynamic routes (Next.js/Remix)    |
| **Security**        | Standard                   | Stricter (CSP, HSTS, CSRF, rate limiting)       |
| **Analytics**       | Optional                   | Required (with consent)                         |
| **Monitoring**      | Basic                      | Full observability                              |
| **Bundle budget**   | 150kb warn / 250kb error   | 120kb warn / 200kb error                        |
| **Error pages**     | Simple                     | Branded, accessible, SEO-friendly               |
| **Core Web Vitals** | Best effort                | Required (SEO ranking factor)                   |

---

## Quick Reference

| Task                  | Rule File                                                |
| --------------------- | -------------------------------------------------------- |
| SSR patterns          | `discipline/web-ui/react/performance.md` (SSR section)   |
| SEO meta tags         | `discipline/web-ui/seo.md`                               |
| Security headers      | `core/04-security-baseline.md`                           |
| XSS / dangerouslySet  | `discipline/web-ui/react/security.md`                    |
| Core Web Vitals       | `discipline/web-ui/performance.md`                       |
| Image optimization    | `discipline/web-ui/react/performance.md`                 |
| Error tracking        | `core/05-observability-baseline.md`                      |
| Route preloading      | `discipline/web-ui/react/routing.md`                     |

---

## See Also

- `react-internal.md` — Base React workflow (this extends it)
- `react-business.md` — For enterprise React (adds stage gates, QA)
- `vanilla-public.md` — Vanilla equivalent
- `angular-public.md` — Angular equivalent
- `../rules/discipline/web-ui/react/README.md` — React discipline overview
- `../rules/discipline/web-ui/react/security.md` — React security deep dive
- `../README.md` — Workflow router
