# Vanilla Internal Website Workflow

Workflow for building internal vanilla (no framework) websites.

---

## When to Use

- Internal tools, dashboards, prototypes
- No public SEO requirements
- Known user base (employees, team members)
- Vanilla HTML/CSS/JavaScript (no React, Vue, etc.)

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
```

### 2. Discipline (Web UI)

```
discipline/web-ui/html.md          ← Document structure, forms
discipline/web-ui/css.md           ← BEM, responsive
discipline/web-ui/javascript.md    ← ES modules, DOM
discipline/web-ui/accessibility.md ← A11y (still important for internal!)
discipline/web-ui/performance.md   ← Core Web Vitals
```

### 3. Skip for Internal

```
discipline/web-ui/seo.md           ← Not needed (no public indexing)
```

### 4. Git (Agentic — Always)

```
general/git/agentic-workflow.md    ← Full agentic git lifecycle
```

### 5. Testing (Always)

```
general/testing/README.md          ← Testing strategy, Vitest quick-start
general/testing/unit.md            ← Unit test patterns (AAA)
general/testing/organization.md    ← File structure, naming, coverage
```

### 6. Stage (Based on Detection)

```
general/stage/{detected-stage}/*   ← Requirements for target stage
```

### 7. Scaffold (Based on Detection)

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

> **Framework redirect:** If the project uses Angular, switch to `angular-internal.md`. If it uses React, switch to `react-internal.md`. Those workflows load framework-specific discipline rules, folder structures, and checklists.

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
│   └── index.html
├── src/
│   ├── css/
│   │   └── main.css
│   └── js/
│       └── main.js
├── assets/
│   └── images/
└── docs/
```

### Starter HTML

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>App Name</title>
    <link rel="stylesheet" href="/src/css/main.css" />
  </head>
  <body>
    <a href="#main" class="skip-link">Skip to content</a>

    <header class="header" role="banner">
      <nav class="nav" role="navigation" aria-label="Main">
        <!-- Navigation -->
      </nav>
    </header>

    <main id="main" class="main" role="main">
      <!-- Content -->
    </main>

    <footer class="footer" role="contentinfo">
      <!-- Footer -->
    </footer>

    <script type="module" src="/src/js/main.js"></script>
  </body>
</html>
```

### Starter CSS

```css
/* Reset */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

/* Variables */
:root {
  --color-primary: #3b82f6;
  --color-error: #dc2626;
  --color-success: #10b981;

  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;

  --transition-fast: 150ms ease;
}

/* Skip Link */
.skip-link {
  position: absolute;
  top: -100%;
  left: 0;
  padding: var(--spacing-sm) var(--spacing-md);
  background: var(--color-primary);
  color: white;
  z-index: 1000;
}

.skip-link:focus {
  top: 0;
}

/* Focus Visible */
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}
```

### Starter JavaScript

```javascript
// main.js
import { initApp } from './app.js';

// Global error handlers
window.addEventListener('error', (event) => {
  console.error('Uncaught error:', event.message);
});

window.addEventListener('unhandledrejection', (event) => {
  console.error('Unhandled rejection:', event.reason);
  event.preventDefault();
});

// Initialize
document.addEventListener('DOMContentLoaded', () => {
  initApp();
});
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
> `react-internal.md` and `angular-internal.md` for framework-specific build-order rules.

---

## Development Checklist

### Before Starting

- [ ] Folder structure created
- [ ] Starter files in place
- [ ] Dev server running (e.g., `npx serve public`)

### During Development

- [ ] Using flat BEM for CSS
- [ ] ES modules with `.js` extensions
- [ ] Forms have proper labels and aria attributes
- [ ] Interactive elements are keyboard accessible
- [ ] Error states have visual + text indicators

### Before Deployment

- [ ] All images have dimensions (width/height)
- [ ] No console errors
- [ ] Keyboard navigation works
- [ ] Touch targets are 44x44px minimum
- [ ] Tested in Chrome, Safari, Firefox

---

## Quick Reference

| Task                  | Rule File                            |
| --------------------- | ------------------------------------ |
| Form validation       | `discipline/web-ui/html.md`          |
| Responsive layout     | `discipline/web-ui/css.md`           |
| Async error handling  | `core/01-precision-contracts.md`     |
| Screen reader support | `discipline/web-ui/accessibility.md` |
| Image optimization    | `discipline/web-ui/performance.md`   |

---

## See Also

- `../README.md` — Lattice router
- `vanilla-public.md` — For public sites (adds SEO) [Iteration 2]
- `vanilla-business.md` — For production apps (adds QA) [Iteration 3]
