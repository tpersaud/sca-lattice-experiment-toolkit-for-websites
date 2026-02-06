# Vite

Modern build tool with fast dev server and optimized production builds.

---

## Why Vite

- **Fast dev server** — ESM-native, no bundling during dev
- **Instant HMR** — Updates in milliseconds
- **Optimized builds** — Rollup under the hood for production
- **Framework agnostic** — React, Vue, Svelte, Solid, etc.

## When to Use

- ✅ New projects (any framework)
- ✅ Migrating from CRA
- ✅ Fast iteration needed
- ⚠️ Complex Webpack configs may need adjustment

## Quick Start

### Vanilla (No Framework)

Do NOT use `npm create vite@latest -- --template vanilla` for vanilla projects — it generates demo files that must be cleaned up. Instead, follow the scaffold rule:

→ See `../../scaffolds/frontend/vanilla.md` — creates a manual `package.json` with Vite as a devDependency.

### React

No official CLI exists (CRA is deprecated). Follow the scaffold rule:

→ See `../../scaffolds/frontend/react.md` — creates a manual `package.json` with Vite + `@vitejs/plugin-react`.

### Angular

Angular 17+ uses Vite + esbuild internally. Use the official Angular CLI:

→ See `../../scaffolds/frontend/angular.md` — uses `ng new` with turbo-safe flags.

### Other Frameworks (Vite templates)

```bash
npm create vite@latest my-app -- --template vue-ts
npm create vite@latest my-app -- --template svelte-ts
```

> **Turbo mode:** Always pass `-- --template <name>` to avoid interactive prompts.

## Files in This Folder

| File            | Purpose                  |
| --------------- | ------------------------ |
| `config.md`     | vite.config.ts options   |
| `plugins.md`    | Plugin ecosystem         |
| `frameworks.md` | React, Vue, Svelte setup |

## Key Concepts

- **Dev:** Native ESM, no bundling
- **Build:** Rollup for production
- **Config:** `vite.config.ts`
- **Env:** `.env` files supported

## See Also

- `../webpack/migration.md` — Migrating from Webpack
- `../esbuild.md` — What Vite uses internally
