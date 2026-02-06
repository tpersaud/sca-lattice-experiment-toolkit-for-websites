# Web UI Discipline

Rules for browser-based front-end development.

---

## Applies When

- Building websites or web applications
- Target runtime is the browser
- Using HTML, CSS, JavaScript (vanilla or framework)

## Ignore When

- Building APIs (see `discipline/api/`)
- Building mobile apps (see `discipline/mobile/`)
- Building CLI tools (see `discipline/scripting/`)

---

## Files in This Discipline

| File               | Purpose                                                |
| ------------------ | ------------------------------------------------------ |
| `html.md`          | Document structure, forms, validation, semantic markup |
| `css.md`           | Architecture (BEM), responsive design, variables       |
| `javascript.md`    | ES modules, browser compatibility, DOM interaction     |
| `accessibility.md` | WCAG 2.2 AA, ARIA, screen readers, keyboard nav        |
| `performance.md`   | Core Web Vitals (LCP, INP, CLS), loading strategies    |
| `seo.md`           | Meta tags, structured data, technical SEO              |

---

## Build Order

> **Agent directive (vanilla projects):** Build the page in load-order sequence. Complete HTML structure before writing CSS. Complete CSS before writing JS. JavaScript enhances existing markup — it does not replace it. This does not apply to framework projects (React, Vue, etc.) where component-driven rendering is expected.

## Load Order

For vanilla web projects, load in this order:

1. `../../core/00-precedence.md` — Precedence rules
2. `../../core/01-precision-contracts.md` — Error boundaries
3. `html.md` — Structure first
4. `css.md` — Styling
5. `javascript.md` — Behavior
6. `accessibility.md` — A11y review
7. `performance.md` — Performance audit
8. `seo.md` — SEO checklist (if public-facing)

---

## Depends On

- `core/*` — Universal invariants

## See Also

- `../../workflows/vanilla-internal.md` — Workflow that composes these rules
