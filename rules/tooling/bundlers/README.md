# Bundlers

JavaScript/TypeScript build tools and transpilers.

---

## Purpose

Bundlers transform source code into optimized production assets. This folder covers when to use each tool and how to configure them.

## Structure

```
bundlers/
├── vite/              ← Complex: multiple aspects
├── webpack/           ← Complex: multiple aspects
├── esbuild.md         ← Simple: single file
├── rollup.md          ← Simple: single file
├── babel.md           ← Simple: single file
├── parcel.md          ← Simple: single file
└── node/              ← Node.js specific
    ├── tsx.md
    └── tsup.md
```

## When to Use Each

| Bundler | Best For | Framework |
|---------|----------|-----------|
| **Vite** | Modern apps, fast dev | React, Vue, Svelte, Angular 17+ |
| **Webpack** | Complex configs, legacy | CRA, Angular <17 |
| **esbuild** | Fast builds, Angular 17+ | Direct, Angular |
| **Rollup** | Libraries | Library authors |
| **Parcel** | Quick prototypes | Any |
| **Babel** | Legacy transpilation | Polyfills |

## Framework → Bundler Mapping

| Framework | Current | Legacy |
|-----------|---------|--------|
| React | Vite | CRA (Webpack) |
| Vue | Vite | Vue CLI (Webpack) |
| Svelte | Vite | Rollup |
| Angular | esbuild (17+) | Webpack (<17) |
| Next.js | Turbopack | Webpack |
| Node.js/Express | tsx/tsup | Babel |

## Decision Tree

```
New project?
├─ Yes → Use Vite
└─ No (existing)
   ├─ Works fine? → Keep current
   └─ Pain points?
      ├─ Slow builds → Consider esbuild/Vite
      └─ Complex config → Consider migration
```

## See Also

- `../linting/` — ESLint, Prettier (often integrated with bundlers)
- `../../general/git/local/hooks.md` — Build in pre-push
