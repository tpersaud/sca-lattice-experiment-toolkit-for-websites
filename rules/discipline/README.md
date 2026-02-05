# Discipline

Platform-specific rules organized by **deployment target**.

---

## Purpose

While `general/` contains universal knowledge, `discipline/` contains rules specific to a platform or deployment context. A "discipline" is a category of software development with its own constraints, patterns, and best practices.

## Structure

```
discipline/
├── web-ui/         ← Browser front-end (HTML/CSS/JS)
├── api/            ← REST/GraphQL APIs
├── mobile/         ← iOS, Android, cross-platform
└── desktop/        ← Electron, Tauri, native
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

### api/

Rules for building web APIs:

- REST conventions (HTTP methods, status codes)
- GraphQL patterns
- Authentication (JWT, OAuth, API keys)
- Versioning and rate limiting
- Documentation (OpenAPI/Swagger)

### mobile/

Rules for mobile applications:

- Cross-platform (React Native, Flutter, Capacitor)
- iOS-specific (Swift/SwiftUI)
- Android-specific (Kotlin/Compose)
- Navigation and offline patterns

### desktop/

Rules for desktop applications:

- Electron patterns and security
- Tauri (Rust + web) — **preferred for new projects**
- Native considerations
- Packaging and distribution

## Future Disciplines

- `discipline/scripting/` — CLI tools, automation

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
