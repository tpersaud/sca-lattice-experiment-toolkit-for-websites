# Babel

JavaScript transpiler for legacy browser support.

---

## Why Babel

- **Legacy support** — Transpile modern JS to ES5
- **JSX** — Transform React JSX
- **Polyfills** — Add missing features
- **Plugins** — Extensive transformation ecosystem

## When to Use

- ✅ Supporting IE11 or old browsers
- ✅ Using experimental JS features
- ✅ Custom code transforms
- ⚠️ Modern browsers: esbuild is faster

---

## Installation

```bash
npm install -D @babel/core @babel/cli @babel/preset-env
```

---

## Configuration

### babel.config.json (Recommended)

```json
{
  "presets": [
    ["@babel/preset-env", {
      "targets": "> 0.25%, not dead"
    }]
  ]
}
```

### .babelrc.json (Per-directory)

```json
{
  "presets": ["@babel/preset-env"]
}
```

---

## Presets

### @babel/preset-env

Automatically determines transforms needed.

```json
{
  "presets": [
    ["@babel/preset-env", {
      "targets": {
        "browsers": ["> 1%", "last 2 versions", "not dead"]
      },
      "useBuiltIns": "usage",
      "corejs": 3
    }]
  ]
}
```

### @babel/preset-react

JSX transformation.

```bash
npm install -D @babel/preset-react
```

```json
{
  "presets": [
    "@babel/preset-env",
    ["@babel/preset-react", {
      "runtime": "automatic"
    }]
  ]
}
```

### @babel/preset-typescript

TypeScript support.

```bash
npm install -D @babel/preset-typescript
```

```json
{
  "presets": [
    "@babel/preset-env",
    "@babel/preset-typescript"
  ]
}
```

---

## Full React + TypeScript Config

```json
{
  "presets": [
    ["@babel/preset-env", {
      "targets": "> 0.25%, not dead",
      "useBuiltIns": "usage",
      "corejs": 3
    }],
    ["@babel/preset-react", {
      "runtime": "automatic"
    }],
    "@babel/preset-typescript"
  ]
}
```

---

## Polyfills

### core-js (Recommended)

```bash
npm install core-js
```

```json
{
  "presets": [
    ["@babel/preset-env", {
      "useBuiltIns": "usage",
      "corejs": 3
    }]
  ]
}
```

| useBuiltIns | Behavior |
|-------------|----------|
| `"usage"` | Add polyfills per-file as needed |
| `"entry"` | Add all polyfills at entry point |
| `false` | No automatic polyfills |

---

## CLI Usage

```bash
# Transpile file
npx babel src/index.js --out-file dist/index.js

# Transpile directory
npx babel src --out-dir dist

# Watch mode
npx babel src --out-dir dist --watch
```

---

## With Webpack

```bash
npm install -D babel-loader
```

```javascript
// webpack.config.js
module.exports = {
  module: {
    rules: [
      {
        test: /\.[jt]sx?$/,
        exclude: /node_modules/,
        use: 'babel-loader',
      },
    ],
  },
};
```

---

## Browserslist

Define target browsers in `package.json`:

```json
{
  "browserslist": [
    "> 1%",
    "last 2 versions",
    "not dead",
    "not ie 11"
  ]
}
```

Or `.browserslistrc`:

```
> 1%
last 2 versions
not dead
not ie 11
```

---

## Common Plugins

### Class Properties

```bash
npm install -D @babel/plugin-proposal-class-properties
```

### Optional Chaining (Legacy)

Built into preset-env for modern targets.

### Decorators

```bash
npm install -D @babel/plugin-proposal-decorators
```

```json
{
  "plugins": [
    ["@babel/plugin-proposal-decorators", { "version": "2023-11" }]
  ]
}
```

---

## Performance Tips

1. **Use `cacheDirectory`** in babel-loader:

```javascript
{
  loader: 'babel-loader',
  options: {
    cacheDirectory: true,
  },
}
```

2. **Exclude node_modules**:

```javascript
{
  test: /\.js$/,
  exclude: /node_modules/,
}
```

3. **Consider esbuild** for faster builds if you don't need Babel-specific transforms.

---

## Modern Alternative

For most projects, esbuild or SWC are faster:

| Tool | Speed | Babel Compat |
|------|-------|--------------|
| Babel | Slow | 100% |
| esbuild | Fast | ~90% |
| SWC | Fast | ~95% |

Use Babel when you need:
- Specific Babel plugins
- Full decorator support
- Custom transforms

---

## See Also

- `esbuild.md` — Faster alternative
- `webpack/loaders.md` — babel-loader usage
- `vite/` — Uses esbuild by default
