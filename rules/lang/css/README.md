# CSS

Styling patterns for Cascading Style Sheets.

---

## Purpose

This folder covers CSS fundamentals that apply to any project using stylesheets — browser, email, or hybrid apps.

## Files

| File | Purpose |
|------|---------|
| `architecture.md` | BEM methodology, naming conventions, organization |
| `responsive.md` | Media queries, container queries, fluid design |
| `variables.md` | Custom properties, theming, design tokens |

## Applies To

Any project using CSS:

- Browser (vanilla, frameworks)
- Email templates
- React Native (via libraries)
- Hybrid apps (Capacitor, Cordova)

## Key Principles

- **Flat BEM** — No native nesting (Safari support)
- **Mobile-first** — Use `min-width` media queries
- **Custom properties** — Variables for colors, spacing, typography
- **No `!important`** — Fix specificity at the source

## CSS-in-JS

If using CSS-in-JS (styled-components, Emotion):

- Architecture patterns still apply (naming, organization)
- Responsive patterns still apply
- Variables may use JS instead of custom properties

Document exceptions in project-level rules.

## See Also

- `../../discipline/web-ui/css.md` — Browser-specific CSS rules
- `../html/` — Document structure that CSS styles
