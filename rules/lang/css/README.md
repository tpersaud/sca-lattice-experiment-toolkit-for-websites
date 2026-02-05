# CSS

Styling patterns for Cascading Style Sheets.

---

## Purpose

This folder covers CSS fundamentals that apply to any project using stylesheets — browser, email, or hybrid apps.

## Files

| File               | Purpose                                           |
| ------------------ | ------------------------------------------------- |
| `architecture.md`  | BEM methodology, naming conventions, organization |
| `responsive.md`    | Media queries, container queries, fluid design    |
| `variables.md`     | Custom properties, theming, design tokens         |
| `flexbox.md`       | One-dimensional layout, alignment                 |
| `grid.md`          | Two-dimensional layout, page structure            |
| `layout-choice.md` | Grid vs Flexbox decision guide                    |
| `preprocessors.md` | Sass/SCSS/Less — when to use (and when not to)    |
| `tailwind.md`      | Utility-first CSS framework                       |
| `css-in-js.md`     | styled-components, Emotion, vanilla-extract       |

## Applies To

Any project using CSS:

- Browser (vanilla, frameworks)
- Email templates
- React Native (via libraries)
- Hybrid apps (Capacitor, Cordova)

## Key Principles

- **Prefer vanilla CSS** — Native features first
- **Mobile-first** — Use `min-width` media queries
- **Custom properties** — Variables for colors, spacing, typography
- **No `!important`** — Fix specificity at the source
- **Grid for 2D, Flexbox for 1D** — See `layout-choice.md`

## Preference Order

```
Vanilla CSS > Tailwind > CSS-in-JS
```

Use the simplest approach that meets your needs.

## See Also

- `../../discipline/web-ui/css.md` — Browser-specific CSS rules
- `../html/` — Document structure that CSS styles
