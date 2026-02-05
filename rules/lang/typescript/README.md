# TypeScript

Type system patterns for TypeScript.

---

## Purpose

TypeScript is a **superset of JavaScript**. This folder covers only what TypeScript adds — the type system. For runtime behavior (ESM, async, data structures), see `lang/javascript/`.

## Files

| File                    | Purpose                                   |
| ----------------------- | ----------------------------------------- |
| `extends-javascript.md` | How TS extends JS, what carries over      |
| `strictness.md`         | tsconfig strict options, null safety      |
| `generics.md`           | Generics, constraints, utility types      |
| `advanced-types.md`     | Unions, discriminated unions, type guards |
| `enums.md`              | Enum patterns and alternatives            |

## Relationship to JavaScript

```
TypeScript = JavaScript + Type System
```

| Concern          | Folder             |
| ---------------- | ------------------ |
| Runtime behavior | `lang/javascript/` |
| Type annotations | `lang/typescript/` |

TypeScript projects should load **both**.

## Key Principles

- **Strict mode always** — Enable all strict options
- **Explicit over `any`** — Avoid `any`, use `unknown` if needed
- **Utility types** — Use `Partial`, `Pick`, `Omit`, `Required`
- **Discriminated unions** — For type-safe state machines
- **No runtime impact** — Types are erased at compile time

## See Also

- `../javascript/` — Runtime patterns (load first)
- `../../discipline/web-ui/javascript.md` — Browser-specific rules
