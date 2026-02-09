# Vanilla Public Website Workflow

Workflow for building public-facing vanilla (no framework) websites with SEO and stricter security.

---

## When to Use

- Public websites indexed by search engines
- Marketing sites, blogs, landing pages
- Any site accessible without authentication
- Vanilla HTML/CSS/JavaScript (no React, Vue, etc.)

## Extends

This workflow extends `vanilla-internal.md` with additional requirements for public exposure.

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

The detected stage determines which `general/stage/{stage}/*` rules to load **in addition to** the base rules listed below.

---

## Rules to Load

Load these rules in order:

### 1. Core (Always)

```
core/00-precedence.md              ← Project rules win
core/01-precision-contracts.md     ← Error boundaries
core/02-architecture-boundaries.md ← Layer separation
core/03-error-model.md             ← Error classification
core/04-security-baseline.md       ← CSP, XSS prevention (CRITICAL for public)
core/05-observability-baseline.md  ← Monitoring, analytics
```

### 2. Discipline (Web UI)

```
discipline/web-ui/html.md               ← Document structure, forms
discipline/web-ui/css.md                ← BEM, responsive
discipline/web-ui/javascript.md         ← ES modules, DOM
discipline/web-ui/accessibility.md      ← WCAG 2.2 AA
discipline/web-ui/performance.md        ← Core Web Vitals (SEO ranking factor)
discipline/web-ui/seo.md                ← Meta tags, structured data (REQUIRED)
```

### 3. Git (Agentic — Always)

```
general/git/agentic-workflow.md          ← Full agentic git lifecycle
```

### 4. Testing (Always)

```
general/testing/README.md                ← Testing strategy, Vitest quick-start
general/testing/unit.md                  ← Unit test patterns (AAA)
general/testing/organization.md          ← File structure, naming, coverage
```

### 5. Stage (Based on Detection)

```
general/stage/{detected-stage}/*         ← Requirements for target stage
```

### 6. Scaffold (Based on Detection)

```
tooling/scaffolds/frontend/{detected-frontend}.md  ← Frontend scaffold
tooling/scaffolds/backend/{detected-backend}.md    ← Backend scaffold
```

---

## Frontend Detection

Identify the frontend approach from the prompt. If not stated, default to **vanilla**.

| Prompt signals                                    | Frontend | Load                                    |
| ------------------------------------------------- | -------- | --------------------------------------- |
| "vanilla", "plain HTML", "no framework" (or none) | vanilla  | `tooling/scaffolds/frontend/vanilla.md` |
| "Angular", "ng"                                   | angular  | `tooling/scaffolds/frontend/angular.md` |
| "React", "JSX", "TSX"                             | react    | `tooling/scaffolds/frontend/react.md`   |

> **Framework redirect:** If the project uses Angular, switch to `angular-public.md`. If it uses React, switch to `react-public.md`. Those workflows load framework-specific discipline rules, SSR setup, and checklists.

## Backend Detection

Identify the backend from the prompt. If not stated, default to **static** (no backend).

| Prompt signals                                           | Backend | Load                                  |
| -------------------------------------------------------- | ------- | ------------------------------------- |
| "frontend only", "static site", "GitHub Pages" (or none) | static  | `tooling/scaffolds/backend/static.md` |
| "Express", "Node", "Fastify", "server-side JS"           | node    | `tooling/scaffolds/backend/node.md`   |
| "Flask", "Django", "FastAPI", "Python backend"           | python  | `tooling/scaffolds/backend/python.md` |
| "Actix", "Axum", "Rust backend"                          | rust    | `tooling/scaffolds/backend/rust.md`   |
| "ASP.NET", ".NET", "C# backend"                          | dotnet  | `tooling/scaffolds/backend/dotnet.md` |

---

## Public-Specific Requirements

### Security (Stricter)

Public sites are attack targets. Apply these strictly:

- [ ] CSP header configured and tested
- [ ] HTTPS enforced with HSTS preload
- [ ] All forms have CSRF protection
- [ ] Rate limiting on form submissions
- [ ] Honeypot fields for bot protection
- [ ] No sensitive data in client-side code

### SEO (Required)

```html
<head>
  <!-- Essential -->
  <title>Page Title | Brand (50-60 chars)</title>
  <meta name="description" content="155-160 char description" />
  <link rel="canonical" href="https://example.com/page" />

  <!-- Open Graph -->
  <meta property="og:title" content="Page Title" />
  <meta property="og:description" content="Description" />
  <meta property="og:image" content="https://example.com/og-image.jpg" />

  <!-- Structured Data -->
  <script type="application/ld+json">
    { "@context": "https://schema.org", ... }
  </script>
</head>
```

### Performance (SEO Impact)

Core Web Vitals affect search rankings:

| Metric | Target  | Priority |
| ------ | ------- | -------- |
| LCP    | < 2.5s  | Critical |
| INP    | < 200ms | High     |
| CLS    | < 0.1   | High     |

### Analytics (Privacy-First)

```javascript
// Only load after consent
if (userConsent.analytics) {
  loadAnalytics();
}
```

---

## Project Setup

Follow the detected **frontend scaffold** (`tooling/scaffolds/frontend/{detected}.md`) for:

- Creating `package.json` (or using the official CLI)
- Stage-aware dependency additions
- Running `npm install`

Then follow the detected **backend scaffold** (`tooling/scaffolds/backend/{detected}.md`) for any additional server-side setup.

### Folder Structure

For vanilla frontend, organize into:

```
project/
├── public/
│   ├── index.html
│   ├── robots.txt          ← Required for public
│   └── sitemap.xml         ← Required for public
├── src/
│   ├── css/
│   └── js/
├── assets/
│   ├── images/
│   └── og-images/          ← Social sharing images
└── docs/
```

### Required Files

#### robots.txt

```
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /api/

Sitemap: https://example.com/sitemap.xml
```

#### sitemap.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2026-01-18</lastmod>
    <priority>1.0</priority>
  </url>
</urlset>
```

---

## Git Lifecycle (Required)

Follow `general/git/agentic-workflow.md` throughout the project:

### 1. Init (before any code)

`git init` → `.gitignore` → `git commit -m "chore: initial project scaffold"`

### 2. Branch per iteration

`git checkout -b iteration/01-<description>`

- One branch per iteration or significant task
- Agent commits freely on iteration branches
- Never commit directly to main

### 3. Commit frequently

- Commit after each component, fix, or refactor
- Use conventional commit messages (feat, fix, refactor, style, chore, docs)
- Detailed messages on branches — they tell the story

### 4. Squash merge to main

- After user review/approval only
- `git merge --squash iteration/XX-...` → single summary commit on main
- Delete the iteration branch after merge

### 5. Tag milestones

- Tag on main after significant iterations: `git tag -a v0.1.0 -m "Milestone: ..."`
- Tag before deployments
- Push tags: `git push origin --tags`

---

## Build Order (Vanilla Projects Only)

When building a **vanilla** (no-framework) website, build in this sequence — do NOT skip ahead:

1. **HTML first** — Semantic document structure, all content in markup
2. **CSS second** — Layout, typography, responsive design via classes
3. **JavaScript last** — Progressive enhancement for interactivity only

### Vanilla anti-patterns

- ❌ Generating all page content via `document.createElement` chains
- ❌ Empty `<body>` with a single `<div id="app">` and JS rendering the whole page
- ❌ Using JS for layout or styling that CSS can handle

### Vanilla correct pattern

- ✅ Full page readable with JS disabled (content lives in HTML)
- ✅ CSS handles all visual presentation via class toggling
- ✅ JS enhances — sort, filter, animate — but doesn't create the document structure

> **Scope note:** These rules apply to vanilla HTML/CSS/JS projects only.
> Framework-based projects (React, Vue, Svelte, etc.) use JS/TS-driven
> rendering by design — that is correct for those workflows. See
> `react-public.md` and `angular-public.md` for framework-specific build-order rules.

---

## Pre-Launch Checklist

### Security

- [ ] CSP header tested (no console errors)
- [ ] HTTPS with valid certificate
- [ ] HSTS header configured
- [ ] Security headers scan passes (securityheaders.com)
- [ ] Forms have CSRF tokens
- [ ] No API keys in client code

### SEO

- [ ] Unique title per page (50-60 chars)
- [ ] Unique meta description per page (155-160 chars)
- [ ] Canonical URLs set
- [ ] Open Graph tags for social sharing
- [ ] JSON-LD structured data
- [ ] robots.txt configured
- [ ] sitemap.xml submitted to Search Console
- [ ] Mobile-friendly (responsive)

### Performance

- [ ] Lighthouse score > 90 (all categories)
- [ ] Core Web Vitals passing
- [ ] Images optimized (AVIF/WebP)
- [ ] Hero image preloaded
- [ ] No render-blocking resources

### Accessibility

- [ ] Lighthouse accessibility score 100
- [ ] Keyboard navigation works
- [ ] Screen reader tested
- [ ] Color contrast passes

### Analytics

- [ ] Consent banner implemented
- [ ] Analytics loads only after consent
- [ ] Privacy policy linked

---

## Quick Reference

| Task                       | Rule File                           |
| -------------------------- | ----------------------------------- |
| Meta tags, structured data | `discipline/web-ui/seo.md`          |
| CSP, XSS prevention        | `core/04-security-baseline.md`      |
| Core Web Vitals            | `discipline/web-ui/performance.md`  |
| Error tracking             | `core/05-observability-baseline.md` |
| Form security              | `discipline/web-ui/html.md`         |

---

## Difference from Internal

| Aspect      | Internal   | Public                     |
| ----------- | ---------- | -------------------------- |
| SEO         | Not needed | Required                   |
| Security    | Standard   | Stricter (public exposure) |
| Analytics   | Optional   | Required (with consent)    |
| Monitoring  | Basic      | Full observability         |
| Error pages | Simple     | Branded, accessible        |

---

## See Also

- `vanilla-internal.md` — Base workflow (internal sites)
- `vanilla-business.md` — For production apps (adds QA gates) [Iteration 3]
- `../README.md` — Lattice router
