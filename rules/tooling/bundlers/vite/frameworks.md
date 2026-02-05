# Vite — Framework Setup

React, Vue, Svelte, and Angular configuration.

---

## React

### New Project

```bash
npm create vite@latest my-react-app -- --template react-ts
```

### Config

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
});
```

### With SWC (20x faster refresh)

```bash
npm install -D @vitejs/plugin-react-swc
```

```typescript
import react from '@vitejs/plugin-react-swc';

export default defineConfig({
  plugins: [react()],
});
```

### Migrating from CRA

1. Remove `react-scripts`
2. Install Vite + plugin
3. Move `index.html` to root
4. Update scripts in `package.json`
5. Rename `.env` vars to `VITE_*`

```json
// package.json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

```html
<!-- index.html (in root, not public/) -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My App</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

---

## Vue

### New Project

```bash
npm create vite@latest my-vue-app -- --template vue-ts
```

### Config

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
  plugins: [vue()],
});
```

### With Auto-Import

```typescript
import vue from '@vitejs/plugin-vue';
import AutoImport from 'unplugin-auto-import/vite';
import Components from 'unplugin-vue-components/vite';

export default defineConfig({
  plugins: [
    vue(),
    AutoImport({
      imports: ['vue', 'vue-router', 'pinia'],
      dts: 'src/auto-imports.d.ts',
    }),
    Components({
      dts: 'src/components.d.ts',
    }),
  ],
});
```

---

## Svelte

### New Project

```bash
npm create vite@latest my-svelte-app -- --template svelte-ts
```

### Config

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import { svelte } from '@sveltejs/vite-plugin-svelte';

export default defineConfig({
  plugins: [svelte()],
});
```

### SvelteKit (Full Framework)

```bash
npm create svelte@latest my-sveltekit-app
```

SvelteKit uses Vite internally — no separate config needed.

---

## Angular (17+)

Angular 17+ uses Vite + esbuild by default via the `application` builder.

### New Project

```bash
ng new my-angular-app
```

### Existing Project Migration

```json
// angular.json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "builder": "@angular-devkit/build-angular:application",
          // ... rest of config
        }
      }
    }
  }
}
```

### Vite-Only (Experimental)

```bash
npm install -D @analogjs/vite-plugin-angular
```

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import angular from '@analogjs/vite-plugin-angular';

export default defineConfig({
  plugins: [angular()],
});
```

---

## Solid

### New Project

```bash
npm create vite@latest my-solid-app -- --template solid-ts
```

### Config

```typescript
import { defineConfig } from 'vite';
import solid from 'vite-plugin-solid';

export default defineConfig({
  plugins: [solid()],
});
```

---

## Common Patterns Across Frameworks

### Path Aliases

```typescript
// vite.config.ts (all frameworks)
import path from 'path';

export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

### Environment Variables

```bash
# .env (all frameworks)
VITE_API_URL=https://api.example.com
```

```typescript
// Usage (all frameworks)
const apiUrl = import.meta.env.VITE_API_URL;
```

### Proxy

```typescript
// vite.config.ts (all frameworks)
export default defineConfig({
  server: {
    proxy: {
      '/api': 'http://localhost:8080',
    },
  },
});
```

---

## Framework Comparison

| Feature | React | Vue | Svelte | Angular |
|---------|-------|-----|--------|---------|
| Plugin | `@vitejs/plugin-react` | `@vitejs/plugin-vue` | `@sveltejs/vite-plugin-svelte` | Built-in (17+) |
| Fast Refresh | ✅ | ✅ | ✅ | ✅ |
| TypeScript | ✅ | ✅ | ✅ | ✅ |
| SSR | Via Next/Remix | Via Nuxt | Via SvelteKit | Via Angular Universal |

---

## See Also

- `config.md` — Base configuration
- `plugins.md` — Plugin ecosystem
- `../webpack/migration.md` — Migration guide
