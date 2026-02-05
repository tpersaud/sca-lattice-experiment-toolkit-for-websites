# Webpack — Migration to Vite

Moving from Webpack to Vite.

---

## Why Migrate

| Concern | Webpack | Vite |
|---------|---------|------|
| Dev server start | 10-30s | <1s |
| HMR speed | 1-3s | <100ms |
| Config complexity | High | Low |
| Learning curve | Steep | Gentle |

---

## Migration Checklist

- [ ] Audit current Webpack config
- [ ] Identify loader/plugin equivalents
- [ ] Move `index.html` to project root
- [ ] Update environment variables
- [ ] Update import paths
- [ ] Test all features
- [ ] Remove Webpack dependencies

---

## Step-by-Step

### 1. Install Vite

```bash
npm install -D vite @vitejs/plugin-react
npm uninstall webpack webpack-cli webpack-dev-server
```

### 2. Create Vite Config

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
});
```

### 3. Move index.html

```bash
mv public/index.html ./index.html
```

Update `index.html`:

```html
<!-- Remove %PUBLIC_URL% -->
<link rel="icon" href="/favicon.ico" />

<!-- Add module script -->
<script type="module" src="/src/index.tsx"></script>
```

### 4. Update package.json

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

### 5. Update Environment Variables

```bash
# Before (Webpack/CRA)
REACT_APP_API_URL=https://api.example.com

# After (Vite)
VITE_API_URL=https://api.example.com
```

```typescript
// Before
process.env.REACT_APP_API_URL

// After
import.meta.env.VITE_API_URL
```

---

## Loader → Vite Equivalents

| Webpack Loader | Vite Equivalent |
|----------------|-----------------|
| `babel-loader` | Built-in (esbuild) |
| `ts-loader` | Built-in (esbuild) |
| `css-loader` | Built-in |
| `sass-loader` | `npm i -D sass` (auto-detected) |
| `file-loader` | Built-in (assets) |
| `url-loader` | Built-in (assets) |
| `svg-loader` | `vite-plugin-svgr` |

---

## Plugin → Vite Equivalents

| Webpack Plugin | Vite Equivalent |
|----------------|-----------------|
| `HtmlWebpackPlugin` | Built-in |
| `MiniCssExtractPlugin` | Built-in |
| `DefinePlugin` | `define` in config |
| `CopyWebpackPlugin` | `vite-plugin-static-copy` or `public/` folder |
| `BundleAnalyzerPlugin` | `rollup-plugin-visualizer` |
| `CompressionPlugin` | `vite-plugin-compression` |

---

## Common Migration Issues

### 1. require() Doesn't Work

```typescript
// Before (CommonJS)
const config = require('./config.json');

// After (ESM)
import config from './config.json';
```

### 2. __dirname Not Defined

```typescript
// Before
path.resolve(__dirname, 'src')

// After
import { fileURLToPath } from 'url';
import { dirname } from 'path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

// Or in vite.config.ts
import.meta.dirname // Node 20.11+
```

### 3. Global Variables

```typescript
// Before (Webpack)
new webpack.ProvidePlugin({
  React: 'react',
})

// After (Vite) - just import explicitly
import React from 'react';
```

### 4. CSS Imports

```typescript
// Works the same
import './styles.css';
import styles from './Button.module.css';
```

### 5. Asset Imports

```typescript
// Before
import logo from './logo.png';

// After (same, but can also use)
import logo from './logo.png?url'; // Explicit URL
import logoRaw from './logo.svg?raw'; // Raw string
```

---

## Path Aliases

### Before (Webpack)

```javascript
// webpack.config.js
resolve: {
  alias: {
    '@': path.resolve(__dirname, 'src'),
  },
}

// tsconfig.json
{
  "paths": {
    "@/*": ["src/*"]
  }
}
```

### After (Vite)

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

// tsconfig.json (same)
{
  "paths": {
    "@/*": ["src/*"]
  }
}
```

---

## Proxy Configuration

### Before (Webpack)

```javascript
devServer: {
  proxy: {
    '/api': {
      target: 'http://localhost:8080',
      changeOrigin: true,
    },
  },
}
```

### After (Vite)

```typescript
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },
});
```

---

## CRA-Specific Migration

If migrating from Create React App:

1. Eject is NOT required
2. Remove `react-scripts`
3. Most CRA features have Vite equivalents
4. Testing: Use Vitest instead of Jest (or keep Jest)

```bash
# Remove CRA
npm uninstall react-scripts

# Install Vite
npm install -D vite @vitejs/plugin-react
```

---

## Keeping Webpack (When Necessary)

Sometimes migration isn't worth it:

- Complex custom loaders
- Large legacy codebase
- Webpack-specific plugins with no alternatives
- Team familiarity

Consider:
- Upgrading to Webpack 5
- Using `esbuild-loader` for faster builds
- Caching improvements

---

## See Also

- `../vite/` — Vite documentation
- `config.md` — Webpack configuration
