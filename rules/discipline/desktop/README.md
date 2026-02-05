# Desktop Discipline

Rules for building desktop applications — Electron, Tauri, and native.

---

## Purpose

This folder contains patterns and best practices for desktop application development. These rules apply when building cross-platform or native desktop applications.

## Files

| File              | Purpose                         |
| ----------------- | ------------------------------- |
| `electron.md`     | Electron patterns and security  |
| `tauri.md`        | Tauri (Rust + web technologies) |
| `native.md`       | Native desktop considerations   |
| `distribution.md` | Packaging, signing, and updates |

## Applies To

Any desktop project:

- Electron apps
- Tauri apps
- Native apps (when using web views)

## Key Principles

- **Tauri over Electron** — Smaller bundles, better security
- **Security first** — Desktop apps have filesystem access
- **Native feel** — Respect platform conventions
- **Auto-updates** — Users expect seamless updates
- **Offline capable** — Desktop apps should work offline

## Framework Comparison

| Feature        | Electron      | Tauri             | .NET (MAUI/WPF) |
| -------------- | ------------- | ----------------- | --------------- |
| Language       | JavaScript    | Rust + JS         | C#              |
| Bundle size    | ~150MB+       | ~5-10MB           | ~50-100MB       |
| Memory usage   | High          | Low               | Medium          |
| Security       | Requires care | Secure by default | Good            |
| Native APIs    | Node.js       | Rust              | .NET            |
| Learning curve | Low           | Medium            | Medium          |
| Maturity       | High          | Growing           | High            |
| Cross-platform | ✅            | ✅                | ✅ (MAUI)       |

## Recommendation

```
Team knows C#?
├── Yes → .NET MAUI (cross-platform) or WPF (Windows-only)
└── No
    └── Web team with JS/TS?
        ├── Yes → Tauri (preferred) or Electron
        └── No → Tauri (learn Rust basics)
```

**Prefer Tauri** for:

- Smaller download sizes
- Better security model
- Lower resource usage
- Web-based UI

**Prefer .NET MAUI** for:

- C# teams
- Enterprise environments
- Mobile + desktop from one codebase
- Native UI controls

**Consider Electron** for:

- Existing Electron apps
- Heavy Node.js dependencies

## See Also

- `../web-ui/` — Web patterns (UI layer)
- `../../lang/javascript/` — JS patterns
- `../../general/core/security.md` — Security principles
