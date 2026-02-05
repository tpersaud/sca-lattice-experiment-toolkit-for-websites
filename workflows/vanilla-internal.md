# Vanilla Internal Website Workflow

Workflow for building internal vanilla (no framework) websites.

---

## When to Use

- Internal tools, dashboards, prototypes
- No public SEO requirements
- Known user base (employees, team members)
- Vanilla HTML/CSS/JavaScript (no React, Vue, etc.)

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

---

## Project Setup

### Folder Structure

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

| Task                  | Rule File                                |
| --------------------- | ---------------------------------------- |
| Form validation       | `discipline/web-ui/html.md`              |
| Responsive layout     | `discipline/web-ui/css.md`               |
| Async error handling  | `general/core/01-precision-contracts.md` |
| Screen reader support | `discipline/web-ui/accessibility.md`     |
| Image optimization    | `discipline/web-ui/performance.md`       |

---

## See Also

- `../00-index.md` — Lattice router
- `vanilla-public.md` — For public sites (adds SEO) [Iteration 2]
- `vanilla-business.md` — For production apps (adds QA) [Iteration 3]
