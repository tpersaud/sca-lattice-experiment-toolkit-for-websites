# Discipline

Platform-specific rules organized by **deployment target**.

---

## Purpose

While `general/` contains universal knowledge, `discipline/` contains rules specific to a platform or deployment context. A "discipline" is a category of software development with its own constraints, patterns, and best practices.

## Structure

```
discipline/
└── web-ui/         ← Browser front-end (HTML/CSS/JS)
```

## Current Disciplines

### web-ui/

Rules for browser-based user interfaces:

- Document structure, forms, validation
- CSS architecture, responsive design
- JavaScript modules, DOM interaction
- Accessibility (WCAG 2.2)
- Performance (Core Web Vitals)
- SEO

## Future Disciplines

- `discipline/api/` — REST/GraphQL APIs (Iteration 10)
- `discipline/mobile/` — iOS, Android, cross-platform (Iteration 10)
- `discipline/desktop/` — Electron, native apps (Iteration 10)
- `discipline/scripting/` — CLI tools, automation (Iteration 9)

## How Disciplines Work

Each discipline:

1. Has an `_index.md` router explaining its contents
2. References `general/core/*` for universal rules
3. References `lang/*` for language-specific patterns
4. Can have nested platform splits (e.g., `mobile/ios/`, `mobile/android/`)

## See Also

- `../general/` — Shared knowledge
- `../lang/` — Language deep dives referenced by disciplines
- `../workflows/` — Entry points that compose general + discipline
