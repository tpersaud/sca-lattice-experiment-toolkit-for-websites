# Mobile Discipline

Rules for building mobile applications — cross-platform and native.

---

## Purpose

This folder contains patterns and best practices for mobile app development. These rules apply when building iOS, Android, or cross-platform mobile applications.

## Files

| File                | Purpose                               |
| ------------------- | ------------------------------------- |
| `cross-platform.md` | React Native, Flutter, Capacitor      |
| `ios.md`            | iOS-specific patterns (Swift/SwiftUI) |
| `android.md`        | Android-specific patterns (Kotlin)    |
| `navigation.md`     | Mobile navigation patterns            |
| `offline.md`        | Offline-first, sync strategies        |

## Applies To

Any mobile project:

- React Native apps
- Flutter apps
- Capacitor/Ionic apps
- Native iOS (Swift)
- Native Android (Kotlin)

## Key Principles

- **Cross-platform first** — Unless you need native-only features
- **Offline-capable** — Mobile networks are unreliable
- **Performance matters** — 60fps animations, fast startup
- **Platform conventions** — Respect iOS/Android design patterns
- **Battery conscious** — Minimize background work

## Approach Comparison

| Approach     | Best For                             | Trade-offs                     |
| ------------ | ------------------------------------ | ------------------------------ |
| React Native | Web teams (React), shared code       | Native bridge overhead         |
| Flutter      | Custom UI, performance               | Larger app size, Dart learning |
| NativeScript | Web teams (Angular/Vue), native APIs | Smaller community              |
| Capacitor    | Existing web apps                    | Web performance limits         |
| .NET MAUI    | C# teams, enterprise                 | No web target                  |
| Native       | Platform-specific features           | Separate codebases             |

## Recommendation

```
Team knows C#?
├── Yes → .NET MAUI
└── No
    └── Web team with JS/TS?
        ├── Yes (React) → React Native
        ├── Yes (Angular/Vue) → NativeScript
        ├── Yes (existing web app) → Capacitor
        └── No → Flutter
```

**Prefer cross-platform** unless you need:

- Platform-specific APIs not available in bridges
- Maximum performance (games, video editing)
- Native look-and-feel as top priority

## See Also

- `../web-ui/` — Web patterns (many apply to mobile web views)
- `../api/` — Backend integration
- `../../lang/javascript/` — JS patterns for React Native
