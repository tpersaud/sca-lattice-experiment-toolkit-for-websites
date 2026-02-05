# HTML

Markup patterns for HyperText Markup Language.

---

## Purpose

This folder covers HTML fundamentals — semantic structure, forms, and embedded content that apply to any project outputting HTML.

## Files

| File | Purpose |
|------|---------|
| `semantic.md` | Elements, landmarks, document structure |
| `forms.md` | Input types, validation, autocomplete |
| `svg.md` | Inline SVG, optimization, animation |

## Applies To

Any project outputting HTML:

- Browser applications
- Server-side rendered pages
- Static site generators
- Email templates (subset)
- React/Vue/Angular (JSX/templates compile to HTML)

## Key Principles

- **Semantic elements** — Use `<article>`, `<nav>`, `<aside>`, not just `<div>`
- **Landmarks** — Screen readers navigate by landmarks
- **Forms are accessible** — Labels, aria-describedby, error states
- **SVG inline for icons** — Better control, smaller than icon fonts

## JSX/Templates

If using JSX or template syntax:

- Same semantic principles apply
- Use `className` instead of `class` (JSX)
- Components should output semantic HTML

## See Also

- `../../discipline/web-ui/html.md` — Browser-specific HTML rules
- `../css/` — Styling the HTML
- `../../discipline/web-ui/accessibility.md` — ARIA and screen readers
