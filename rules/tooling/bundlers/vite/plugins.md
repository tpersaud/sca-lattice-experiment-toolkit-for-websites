# Vite — Plugins

Plugin ecosystem and configuration.

---

## Official Plugins

| Plugin | Purpose | Install |
|--------|---------|---------|
| `@vitejs/plugin-react` | React support | `npm i -D @vitejs/plugin-react` |
| `@vitejs/plugin-vue` | Vue support | `npm i -D @vitejs/plugin-vue` |
| `@vitejs/plugin-legacy` | Legacy browser support | `npm i -D @vitejs/plugin-legacy` |

---

## Framework Plugins

### React

```typescript
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
});
```

### React with SWC (Faster)

```bash
npm install -D @vitejs/plugin-react-swc
```

```typescript
import react from '@vitejs/plugin-react-swc';

export default defineConfig({
  plugins: [react()],
});
```

### Vue

```typescript
import vue from '@vitejs/plugin-vue';

export default defineConfig({
  plugins: [vue()],
});
```

### Svelte

```bash
npm install -D @sveltejs/vite-plugin-svelte
```

```typescript
import { svelte } from '@sveltejs/vite-plugin-svelte';

export default defineConfig({
  plugins: [svelte()],
});
```

---

## Utility Plugins

### Auto Import

```bash
npm install -D unplugin-auto-import
```

```typescript
import AutoImport from 'unplugin-auto-import/vite';

export default defineConfig({
  plugins: [
    AutoImport({
      imports: ['react', 'react-router-dom'],
      dts: 'src/auto-imports.d.ts',
    }),
  ],
});
```

### Component Auto Import (Vue)

```bash
npm install -D unplugin-vue-components
```

```typescript
import Components from 'unplugin-vue-components/vite';

export default defineConfig({
  plugins: [
    Components({
      dts: 'src/components.d.ts',
    }),
  ],
});
```

### SVG as Components

```bash
npm install -D vite-plugin-svgr  # React
```

```typescript
import svgr from 'vite-plugin-svgr';

export default defineConfig({
  plugins: [svgr()],
});
```

```typescript
// Usage
import Logo from './logo.svg?react';

<Logo className="logo" />
```

### PWA

```bash
npm install -D vite-plugin-pwa
```

```typescript
import { VitePWA } from 'vite-plugin-pwa';

export default defineConfig({
  plugins: [
    VitePWA({
      registerType: 'autoUpdate',
      manifest: {
        name: 'My App',
        short_name: 'App',
        theme_color: '#ffffff',
      },
    }),
  ],
});
```

---

## Development Plugins

### Inspect (Debug)

```bash
npm install -D vite-plugin-inspect
```

```typescript
import Inspect from 'vite-plugin-inspect';

export default defineConfig({
  plugins: [Inspect()],
});
```

Visit `/__inspect/` to see plugin transformations.

### Bundle Analyzer

```bash
npm install -D rollup-plugin-visualizer
```

```typescript
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig({
  plugins: [
    visualizer({
      open: true,
      filename: 'bundle-stats.html',
    }),
  ],
});
```

---

## Legacy Browser Support

```bash
npm install -D @vitejs/plugin-legacy
```

```typescript
import legacy from '@vitejs/plugin-legacy';

export default defineConfig({
  plugins: [
    legacy({
      targets: ['defaults', 'not IE 11'],
    }),
  ],
});
```

---

## Writing Custom Plugins

```typescript
// my-plugin.ts
import type { Plugin } from 'vite';

export function myPlugin(): Plugin {
  return {
    name: 'my-plugin',
    
    // Transform code
    transform(code, id) {
      if (id.endsWith('.special')) {
        return {
          code: transformedCode,
          map: null,
        };
      }
    },
    
    // Modify config
    config(config) {
      return {
        define: {
          __MY_VAR__: JSON.stringify('value'),
        },
      };
    },
  };
}
```

---

## Plugin Order

```typescript
export default defineConfig({
  plugins: [
    // Pre plugins run first
    { ...myPlugin(), enforce: 'pre' },
    
    // Normal plugins
    react(),
    
    // Post plugins run last
    { ...analyticsPlugin(), enforce: 'post' },
  ],
});
```

---

## Checklist

- [ ] Framework plugin installed
- [ ] Consider SWC for faster React builds
- [ ] Bundle analyzer for production audits
- [ ] Legacy plugin if supporting old browsers

---

## See Also

- `config.md` — Base configuration
- `frameworks.md` — Framework-specific setup
