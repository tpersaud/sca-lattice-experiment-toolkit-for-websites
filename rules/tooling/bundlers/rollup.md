# Rollup

ES module bundler, ideal for libraries.

---

## Why Rollup

- **Tree shaking** — Best dead code elimination
- **ES modules** — Native ESM output
- **Small bundles** — Minimal runtime overhead
- **Used by** — Vite (production), library authors

## When to Use

- ✅ Publishing npm packages
- ✅ Building libraries
- ✅ Need multiple output formats
- ⚠️ Applications: Use Vite instead

---

## Installation

```bash
npm install -D rollup
```

---

## Basic Config

```javascript
// rollup.config.js
export default {
  input: 'src/index.js',
  output: {
    file: 'dist/bundle.js',
    format: 'esm',
  },
};
```

### Run

```bash
npx rollup -c
npx rollup -c --watch
```

---

## Output Formats

```javascript
export default {
  input: 'src/index.js',
  output: [
    { file: 'dist/bundle.esm.js', format: 'esm' },
    { file: 'dist/bundle.cjs.js', format: 'cjs' },
    { file: 'dist/bundle.umd.js', format: 'umd', name: 'MyLib' },
  ],
};
```

| Format | Use Case |
|--------|----------|
| `esm` | Modern bundlers, browsers |
| `cjs` | Node.js (CommonJS) |
| `umd` | Browser script tag, AMD |
| `iife` | Browser script tag |

---

## Essential Plugins

### Node Resolve

Resolve node_modules imports.

```bash
npm install -D @rollup/plugin-node-resolve
```

```javascript
import resolve from '@rollup/plugin-node-resolve';

export default {
  plugins: [resolve()],
};
```

### CommonJS

Convert CommonJS to ESM.

```bash
npm install -D @rollup/plugin-commonjs
```

```javascript
import commonjs from '@rollup/plugin-commonjs';

export default {
  plugins: [commonjs()],
};
```

### TypeScript

```bash
npm install -D @rollup/plugin-typescript typescript
```

```javascript
import typescript from '@rollup/plugin-typescript';

export default {
  input: 'src/index.ts',
  plugins: [typescript()],
};
```

### Terser (Minification)

```bash
npm install -D @rollup/plugin-terser
```

```javascript
import terser from '@rollup/plugin-terser';

export default {
  plugins: [terser()],
};
```

---

## Library Config Example

```javascript
// rollup.config.js
import resolve from '@rollup/plugin-node-resolve';
import commonjs from '@rollup/plugin-commonjs';
import typescript from '@rollup/plugin-typescript';
import terser from '@rollup/plugin-terser';
import pkg from './package.json' assert { type: 'json' };

export default {
  input: 'src/index.ts',
  output: [
    {
      file: pkg.main,
      format: 'cjs',
      sourcemap: true,
    },
    {
      file: pkg.module,
      format: 'esm',
      sourcemap: true,
    },
  ],
  external: [
    ...Object.keys(pkg.dependencies || {}),
    ...Object.keys(pkg.peerDependencies || {}),
  ],
  plugins: [
    resolve(),
    commonjs(),
    typescript({ tsconfig: './tsconfig.json' }),
    terser(),
  ],
};
```

### package.json

```json
{
  "name": "my-library",
  "version": "1.0.0",
  "main": "dist/index.cjs.js",
  "module": "dist/index.esm.js",
  "types": "dist/index.d.ts",
  "files": ["dist"],
  "scripts": {
    "build": "rollup -c",
    "dev": "rollup -c --watch"
  }
}
```

---

## External Dependencies

Don't bundle peer dependencies:

```javascript
export default {
  external: ['react', 'react-dom'],
  output: {
    globals: {
      react: 'React',
      'react-dom': 'ReactDOM',
    },
  },
};
```

---

## Code Splitting

```javascript
export default {
  input: {
    main: 'src/index.js',
    utils: 'src/utils.js',
  },
  output: {
    dir: 'dist',
    format: 'esm',
  },
};
```

---

## Watch Mode

```bash
npx rollup -c --watch
```

Or in config:

```javascript
export default {
  watch: {
    include: 'src/**',
    clearScreen: false,
  },
};
```

---

## Checklist for Libraries

- [ ] Multiple output formats (ESM + CJS)
- [ ] External peer dependencies
- [ ] Source maps included
- [ ] TypeScript declarations generated
- [ ] Minified production build
- [ ] package.json exports configured

---

## See Also

- `vite/` — Uses Rollup for production
- `esbuild.md` — Faster alternative for simple builds
