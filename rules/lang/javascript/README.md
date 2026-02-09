# JavaScript

Runtime patterns for JavaScript (ES2024+).

---

## Purpose

This folder covers JavaScript **runtime behavior** — patterns that apply regardless of whether you're using TypeScript, React, Node.js, or vanilla JS.

## Files

| File                   | Purpose                                                   |
| ---------------------- | --------------------------------------------------------- |
| `esm.md`               | ES Modules (import/export, dynamic imports)               |
| `async.md`             | Promises, async/await, concurrency patterns               |
| `data-structures.md`   | Arrays, objects, Maps, Sets, WeakMaps                     |
| `workers.md`           | Web Workers, shared workers, service workers              |
| `reactive-overview.md` | Reactive JS landscape — streams vs signals decision guide |
| `rxjs.md`              | RxJS library (Observables, operators, patterns)           |
| `mobx.md`              | MobX library (observable state, computed, actions)        |

## Applies To

Any project using JavaScript:

- Browser (vanilla JS, React, Vue, etc.)
- Node.js (APIs, CLI tools)
- React Native
- Electron
- Deno/Bun

## TypeScript Users

If you're using TypeScript, load **both**:

1. `lang/javascript/*` — Runtime patterns
2. `lang/typescript/*` — Type system additions

TypeScript compiles to JavaScript, so all runtime patterns apply.

## Package Managers

| Manager   | Use Case                            |
| --------- | ----------------------------------- |
| **npm**   | Default, comes with Node.js         |
| **yarn**  | Faster installs, workspaces         |
| **pnpm**  | Disk-efficient, strict dependencies |
| **bun**   | Fast runtime + package manager      |
| **bower** | ⚠️ Deprecated — migrate to npm      |

### Recommendations

- **New projects:** Use `npm` or `pnpm`
- **Monorepos:** Use `pnpm` or `yarn` workspaces
- **Performance-critical:** Consider `bun`
- **Legacy projects with bower:** Migrate to npm

### Lock Files

Always commit your lock file:

| Manager | Lock File           |
| ------- | ------------------- |
| npm     | `package-lock.json` |
| yarn    | `yarn.lock`         |
| pnpm    | `pnpm-lock.yaml`    |
| bun     | `bun.lockb`         |

## Key Principles

- **ES Modules only** — No CommonJS in new code
- **Async/await over callbacks** — Cleaner error handling
- **Built-in data structures** — Use Map/Set when appropriate
- **Web Workers for heavy computation** — Keep main thread responsive
- **RxJS for complex async** — Use when Promises aren't enough (multi-stream coordination, cancellation, backpressure)
- **MobX for auto-tracked state** — Use when you want signal-style reactivity with OOP patterns
- **Lock files committed** — Reproducible builds

## See Also

- `../typescript/` — Type system extensions
- `../../discipline/web-ui/javascript.md` — Browser-specific JS rules
