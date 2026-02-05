# Webpack — Loaders

Transform files into modules.

---

## How Loaders Work

Loaders transform files before they're added to the bundle:

```
source file → loader → module
```

```javascript
module.exports = {
  module: {
    rules: [
      {
        test: /\.css$/,      // Match files
        use: ['style-loader', 'css-loader'], // Apply loaders (right to left)
      },
    ],
  },
};
```

---

## JavaScript/TypeScript

### Babel

```bash
npm install -D babel-loader @babel/core @babel/preset-env
```

```javascript
{
  test: /\.js$/,
  exclude: /node_modules/,
  use: {
    loader: 'babel-loader',
    options: {
      presets: ['@babel/preset-env'],
    },
  },
}
```

### TypeScript

```bash
npm install -D ts-loader typescript
```

```javascript
{
  test: /\.tsx?$/,
  use: 'ts-loader',
  exclude: /node_modules/,
}
```

### esbuild (Fast)

```bash
npm install -D esbuild-loader
```

```javascript
{
  test: /\.[jt]sx?$/,
  loader: 'esbuild-loader',
  options: {
    target: 'es2020',
  },
}
```

---

## CSS

### Basic CSS

```bash
npm install -D style-loader css-loader
```

```javascript
{
  test: /\.css$/,
  use: ['style-loader', 'css-loader'],
}
```

### CSS Modules

```javascript
{
  test: /\.module\.css$/,
  use: [
    'style-loader',
    {
      loader: 'css-loader',
      options: {
        modules: true,
      },
    },
  ],
}
```

### Extract CSS (Production)

```bash
npm install -D mini-css-extract-plugin
```

```javascript
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

{
  test: /\.css$/,
  use: [
    process.env.NODE_ENV === 'production'
      ? MiniCssExtractPlugin.loader
      : 'style-loader',
    'css-loader',
  ],
}
```

### SCSS/Sass

```bash
npm install -D sass-loader sass
```

```javascript
{
  test: /\.scss$/,
  use: ['style-loader', 'css-loader', 'sass-loader'],
}
```

### PostCSS

```bash
npm install -D postcss-loader postcss autoprefixer
```

```javascript
{
  test: /\.css$/,
  use: [
    'style-loader',
    'css-loader',
    {
      loader: 'postcss-loader',
      options: {
        postcssOptions: {
          plugins: ['autoprefixer'],
        },
      },
    },
  ],
}
```

---

## Assets

### Images

```javascript
// Webpack 5 built-in
{
  test: /\.(png|svg|jpg|jpeg|gif)$/i,
  type: 'asset/resource',
}
```

### Inline Small Images

```javascript
{
  test: /\.(png|svg|jpg|jpeg|gif)$/i,
  type: 'asset',
  parser: {
    dataUrlCondition: {
      maxSize: 8 * 1024, // 8kb
    },
  },
}
```

### Fonts

```javascript
{
  test: /\.(woff|woff2|eot|ttf|otf)$/i,
  type: 'asset/resource',
}
```

### SVG as React Component

```bash
npm install -D @svgr/webpack
```

```javascript
{
  test: /\.svg$/,
  use: ['@svgr/webpack', 'url-loader'],
}
```

---

## JSON/YAML

### JSON (Built-in)

```javascript
// No config needed - works by default
import data from './data.json';
```

### YAML

```bash
npm install -D yaml-loader
```

```javascript
{
  test: /\.ya?ml$/,
  use: 'yaml-loader',
}
```

---

## Loader Execution Order

Loaders execute **right to left** (or bottom to top):

```javascript
{
  test: /\.scss$/,
  use: [
    'style-loader',    // 3. Inject into DOM
    'css-loader',      // 2. Resolve @import/url()
    'sass-loader',     // 1. Compile SCSS to CSS
  ],
}
```

---

## Conditional Loaders

```javascript
const isProduction = process.env.NODE_ENV === 'production';

{
  test: /\.css$/,
  use: [
    isProduction ? MiniCssExtractPlugin.loader : 'style-loader',
    'css-loader',
  ],
}
```

---

## Common Loader Patterns

### JavaScript + React

```javascript
{
  test: /\.[jt]sx?$/,
  exclude: /node_modules/,
  use: {
    loader: 'babel-loader',
    options: {
      presets: [
        '@babel/preset-env',
        ['@babel/preset-react', { runtime: 'automatic' }],
        '@babel/preset-typescript',
      ],
    },
  },
}
```

### CSS + SCSS + Modules

```javascript
// Regular CSS
{
  test: /\.css$/,
  exclude: /\.module\.css$/,
  use: ['style-loader', 'css-loader'],
},
// CSS Modules
{
  test: /\.module\.css$/,
  use: ['style-loader', { loader: 'css-loader', options: { modules: true } }],
},
// SCSS
{
  test: /\.scss$/,
  use: ['style-loader', 'css-loader', 'sass-loader'],
}
```

---

## See Also

- `config.md` — Base configuration
- `plugins.md` — Extending functionality
