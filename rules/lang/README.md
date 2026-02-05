# Languages

Language-specific deep dives that are **cross-cutting** across disciplines.

---

## Purpose

Languages are shared across disciplines. JavaScript is used in web-ui, React Native, Node.js APIs, and Electron apps. Rather than duplicate patterns, `lang/` provides a single source of truth for language fundamentals.

## Structure

```
lang/
├── javascript/     ← Runtime patterns (ESM, async, data structures)
├── typescript/     ← Type system (extends JavaScript)
├── css/            ← Styling patterns (architecture, responsive)
└── html/           ← Markup patterns (semantic, forms, SVG)
```

## How It Works

Disciplines **reference** languages but don't duplicate content:

| Discipline | Languages Used |
|------------|----------------|
| `web-ui` | JavaScript, CSS, HTML |
| `api` (future) | JavaScript/TypeScript |
| `mobile` (future) | JavaScript/TypeScript |

A React Web project loads:
- `general/*` + `discipline/web-ui/*` + `lang/javascript/*`

A React Native project loads:
- `general/*` + `discipline/mobile/*` + `lang/javascript/*`

Both share `lang/javascript/*` — no duplication.

## TypeScript and JavaScript

TypeScript **extends** JavaScript. The TypeScript folder covers only type-system features:

- `lang/javascript/*` — Runtime behavior (ESM, async, data structures)
- `lang/typescript/*` — Type system only (generics, strict mode)

TypeScript projects load **both**.

## Future Languages

- `lang/sql/` — Query language patterns (Iteration 9)
- `lang/python/` — Python patterns
- `lang/swift/` — iOS native
- `lang/kotlin/` — Android native

## See Also

- `../discipline/` — Platform-specific rules that reference these
- `../workflows/` — Entry points specifying which languages apply
