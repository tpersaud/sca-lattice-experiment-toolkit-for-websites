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

```bash
# Non-interactive — turbo/agentic safe
npm create vite@latest my-app -- --template vanilla
cd my-app
npm install
```

> **Turbo mode:** Do NOT run `npm create vite@latest` without `-- --template vanilla` for vanilla projects. The interactive prompts are incompatible with turbo/agentic mode.

### With Framework

```bash
npm create vite@latest my-app -- --template react-ts
npm create vite@latest my-app -- --template vue-ts
npm create vite@latest my-app -- --template svelte-ts
```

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
