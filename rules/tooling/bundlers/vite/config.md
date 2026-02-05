# Vite — Configuration

vite.config.ts options and patterns.

---

## Basic Config

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
});
```

---

## Common Options

### Server

```typescript
export default defineConfig({
  server: {
    port: 3000,
    open: true,           // Open browser on start
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },
});
```

### Build

```typescript
export default defineConfig({
  build: {
    outDir: 'dist',
    sourcemap: true,
    minify: 'esbuild',    // or 'terser'
    target: 'es2020',
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
        },
      },
    },
  },
});
```

### Resolve

```typescript
export default defineConfig({
  resolve: {
    alias: {
      '@': '/src',
      '@components': '/src/components',
    },
  },
});
```

---

## Environment Variables

### .env Files

```bash
# .env
VITE_API_URL=https://api.example.com

# .env.development
VITE_API_URL=http://localhost:8080

# .env.production
VITE_API_URL=https://api.prod.example.com
```

### Usage

```typescript
// Must prefix with VITE_
const apiUrl = import.meta.env.VITE_API_URL;

// Built-in
import.meta.env.MODE        // 'development' | 'production'
import.meta.env.DEV         // true in dev
import.meta.env.PROD        // true in prod
```

### TypeScript Types

```typescript
// src/vite-env.d.ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_API_URL: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

---

## CSS

### CSS Modules

```typescript
// Enabled by default for .module.css files
import styles from './Button.module.css';

<button className={styles.primary}>Click</button>
```

### Preprocessors

```bash
# Install preprocessor
npm install -D sass
```

```typescript
// vite.config.ts
export default defineConfig({
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `@import "@/styles/variables.scss";`,
      },
    },
  },
});
```

---

## Path Aliases with TypeScript

```typescript
// vite.config.ts
import path from 'path';

export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

---

## Multiple Entry Points

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      input: {
        main: 'index.html',
        admin: 'admin.html',
      },
    },
  },
});
```

---

## Library Mode

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    lib: {
      entry: 'src/index.ts',
      name: 'MyLib',
      fileName: 'my-lib',
    },
    rollupOptions: {
      external: ['react', 'react-dom'],
      output: {
        globals: {
          react: 'React',
          'react-dom': 'ReactDOM',
        },
      },
    },
  },
});
```

---

## Checklist

- [ ] `vite.config.ts` created
- [ ] Path aliases configured (+ tsconfig)
- [ ] Environment variables typed
- [ ] Proxy configured (if needed)
- [ ] Build output directory set

---

## See Also

- `plugins.md` — Plugin configuration
- `frameworks.md` — Framework-specific setup
