# esbuild

Extremely fast JavaScript/TypeScript bundler and minifier.

---

## Why esbuild

- **Speed** — 10-100x faster than Webpack/Rollup
- **Built-in TypeScript** — No separate compilation step
- **Simple API** — Minimal configuration
- **Used by** — Vite (dev), Angular 17+, tsx

## When to Use

- ✅ Angular 17+ (default)
- ✅ Fast build pipelines
- ✅ Simple bundling needs
- ⚠️ No HMR (use Vite for dev)

---

## CLI Usage

```bash
npm install -D esbuild
```

### Basic Bundle

```bash
esbuild src/index.ts --bundle --outfile=dist/bundle.js
```

### Production Build

```bash
esbuild src/index.ts \
  --bundle \
  --minify \
  --sourcemap \
  --target=es2020 \
  --outfile=dist/bundle.js
```

### Watch Mode

```bash
esbuild src/index.ts --bundle --watch --outfile=dist/bundle.js
```

---

## API Usage

```javascript
// build.js
const esbuild = require('esbuild');

esbuild.build({
  entryPoints: ['src/index.ts'],
  bundle: true,
  minify: true,
  sourcemap: true,
  target: ['es2020'],
  outfile: 'dist/bundle.js',
}).catch(() => process.exit(1));
```

### With Plugins

```javascript
const esbuild = require('esbuild');

esbuild.build({
  entryPoints: ['src/index.ts'],
  bundle: true,
  plugins: [
    {
      name: 'my-plugin',
      setup(build) {
        build.onLoad({ filter: /\.txt$/ }, async (args) => {
          const text = await fs.promises.readFile(args.path, 'utf8');
          return { contents: JSON.stringify(text), loader: 'json' };
        });
      },
    },
  ],
  outfile: 'dist/bundle.js',
});
```

---

## Common Options

```javascript
esbuild.build({
  // Entry
  entryPoints: ['src/index.ts'],
  
  // Output
  outfile: 'dist/bundle.js',      // Single file
  outdir: 'dist',                  // Multiple files
  
  // Bundling
  bundle: true,
  splitting: true,                 // Code splitting (ESM only)
  format: 'esm',                   // 'esm' | 'cjs' | 'iife'
  
  // Optimization
  minify: true,
  sourcemap: true,
  target: ['es2020', 'chrome90'],
  
  // Environment
  platform: 'browser',             // 'browser' | 'node' | 'neutral'
  define: {
    'process.env.NODE_ENV': '"production"',
  },
  
  // External
  external: ['react', 'react-dom'],
});
```

---

## React Example

```javascript
esbuild.build({
  entryPoints: ['src/index.tsx'],
  bundle: true,
  minify: true,
  sourcemap: true,
  target: ['es2020'],
  loader: {
    '.tsx': 'tsx',
    '.ts': 'ts',
  },
  jsxFactory: 'React.createElement',
  jsxFragment: 'React.Fragment',
  outfile: 'dist/bundle.js',
});
```

### With Automatic JSX Runtime

```javascript
esbuild.build({
  entryPoints: ['src/index.tsx'],
  bundle: true,
  jsx: 'automatic',
  outfile: 'dist/bundle.js',
});
```

---

## CSS Handling

```javascript
esbuild.build({
  entryPoints: ['src/index.ts', 'src/styles.css'],
  bundle: true,
  outdir: 'dist',
  loader: {
    '.png': 'file',
    '.svg': 'file',
  },
});
```

---

## Limitations

| Feature | Status |
|---------|--------|
| Hot Module Replacement | ❌ Use Vite |
| CSS Modules | ⚠️ Plugin required |
| Complex transforms | ⚠️ Limited plugin API |
| Full Babel compatibility | ❌ |

---

## esbuild in Webpack

Speed up Webpack with esbuild-loader:

```bash
npm install -D esbuild-loader
```

```javascript
// webpack.config.js
module.exports = {
  module: {
    rules: [
      {
        test: /\.[jt]sx?$/,
        loader: 'esbuild-loader',
        options: {
          target: 'es2020',
        },
      },
    ],
  },
};
```

---

## See Also

- `vite/` — Uses esbuild for dev transforms
- `node/tsx.md` — Uses esbuild for Node.js
- `babel.md` — When you need full Babel transforms
