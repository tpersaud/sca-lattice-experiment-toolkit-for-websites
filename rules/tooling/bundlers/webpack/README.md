# Webpack

Highly configurable module bundler for complex build requirements.

---

## When to Use

- ✅ Legacy projects (CRA, Angular <17)
- ✅ Complex build requirements
- ✅ Fine-grained control needed
- ⚠️ New projects: Consider Vite first

## When to Migrate Away

- Slow dev server startup
- Simple project, complex config
- Team frustrated with configuration

## Files in This Folder

| File | Purpose |
|------|---------|
| `config.md` | webpack.config.js basics |
| `loaders.md` | Processing different file types |
| `plugins.md` | Extending functionality |
| `migration.md` | Moving to Vite |

## Key Concepts

- **Entry** — Starting point(s) of the bundle
- **Output** — Where to emit bundles
- **Loaders** — Transform non-JS files
- **Plugins** — Extend functionality
- **Mode** — development vs production

## Quick Reference

```javascript
// webpack.config.js
module.exports = {
  mode: 'production',
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js',
  },
  module: {
    rules: [/* loaders */],
  },
  plugins: [/* plugins */],
};
```

## See Also

- `../vite/` — Modern alternative
- `migration.md` — Migration guide
