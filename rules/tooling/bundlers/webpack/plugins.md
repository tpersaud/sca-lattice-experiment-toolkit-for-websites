# Webpack — Plugins

Extend Webpack functionality.

---

## How Plugins Work

Plugins hook into the build process:

```javascript
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html',
    }),
  ],
};
```

---

## Essential Plugins

### HtmlWebpackPlugin

Generates HTML with script tags.

```bash
npm install -D html-webpack-plugin
```

```javascript
const HtmlWebpackPlugin = require('html-webpack-plugin');

new HtmlWebpackPlugin({
  template: './src/index.html',
  filename: 'index.html',
  minify: {
    collapseWhitespace: true,
    removeComments: true,
  },
})
```

### MiniCssExtractPlugin

Extracts CSS into separate files.

```bash
npm install -D mini-css-extract-plugin
```

```javascript
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

new MiniCssExtractPlugin({
  filename: '[name].[contenthash].css',
})
```

### CleanWebpackPlugin

Cleans output directory before build.

```bash
npm install -D clean-webpack-plugin
```

```javascript
const { CleanWebpackPlugin } = require('clean-webpack-plugin');

new CleanWebpackPlugin()
```

**Note:** Webpack 5 has `output.clean: true` built-in.

---

## Optimization Plugins

### CssMinimizerPlugin

Minifies CSS.

```bash
npm install -D css-minimizer-webpack-plugin
```

```javascript
const CssMinimizerPlugin = require('css-minimizer-webpack-plugin');

module.exports = {
  optimization: {
    minimizer: [
      '...', // Keep default minimizers
      new CssMinimizerPlugin(),
    ],
  },
};
```

### TerserPlugin

Minifies JavaScript (included by default in production).

```bash
npm install -D terser-webpack-plugin
```

```javascript
const TerserPlugin = require('terser-webpack-plugin');

module.exports = {
  optimization: {
    minimizer: [
      new TerserPlugin({
        terserOptions: {
          compress: {
            drop_console: true,
          },
        },
      }),
    ],
  },
};
```

### CompressionPlugin

Creates gzipped versions of assets.

```bash
npm install -D compression-webpack-plugin
```

```javascript
const CompressionPlugin = require('compression-webpack-plugin');

new CompressionPlugin({
  algorithm: 'gzip',
})
```

---

## Development Plugins

### HotModuleReplacementPlugin

Hot Module Replacement (usually enabled via devServer).

```javascript
const webpack = require('webpack');

new webpack.HotModuleReplacementPlugin()
```

### BundleAnalyzerPlugin

Visualize bundle contents.

```bash
npm install -D webpack-bundle-analyzer
```

```javascript
const { BundleAnalyzerPlugin } = require('webpack-bundle-analyzer');

new BundleAnalyzerPlugin({
  analyzerMode: 'static',
  openAnalyzer: false,
})
```

---

## Environment Plugins

### DefinePlugin

Define compile-time constants.

```javascript
const webpack = require('webpack');

new webpack.DefinePlugin({
  'process.env.NODE_ENV': JSON.stringify('production'),
  'process.env.API_URL': JSON.stringify('https://api.example.com'),
  __DEV__: JSON.stringify(false),
})
```

### DotenvPlugin

Load .env files.

```bash
npm install -D dotenv-webpack
```

```javascript
const Dotenv = require('dotenv-webpack');

new Dotenv({
  path: './.env',
  safe: true, // Require .env.example
})
```

### EnvironmentPlugin

Shorthand for DefinePlugin with process.env.

```javascript
const webpack = require('webpack');

new webpack.EnvironmentPlugin({
  NODE_ENV: 'development', // Default value
  API_URL: null, // Required, no default
})
```

---

## Copy & Move Plugins

### CopyWebpackPlugin

Copy static files.

```bash
npm install -D copy-webpack-plugin
```

```javascript
const CopyPlugin = require('copy-webpack-plugin');

new CopyPlugin({
  patterns: [
    { from: 'public', to: '' },
    { from: 'static/images', to: 'images' },
  ],
})
```

---

## Progress & Info Plugins

### ProgressPlugin

Show build progress.

```javascript
const webpack = require('webpack');

new webpack.ProgressPlugin()
```

### WebpackBar

Pretty progress bar.

```bash
npm install -D webpackbar
```

```javascript
const WebpackBar = require('webpackbar');

new WebpackBar()
```

---

## PWA Plugins

### WorkboxPlugin

Service worker generation.

```bash
npm install -D workbox-webpack-plugin
```

```javascript
const WorkboxPlugin = require('workbox-webpack-plugin');

new WorkboxPlugin.GenerateSW({
  clientsClaim: true,
  skipWaiting: true,
})
```

---

## Full Example

```javascript
const path = require('path');
const webpack = require('webpack');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');
const CssMinimizerPlugin = require('css-minimizer-webpack-plugin');
const { BundleAnalyzerPlugin } = require('webpack-bundle-analyzer');

const isProduction = process.env.NODE_ENV === 'production';

module.exports = {
  mode: isProduction ? 'production' : 'development',
  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html',
    }),
    new MiniCssExtractPlugin({
      filename: '[name].[contenthash].css',
    }),
    new webpack.DefinePlugin({
      'process.env.API_URL': JSON.stringify(process.env.API_URL),
    }),
    isProduction && new BundleAnalyzerPlugin({
      analyzerMode: 'static',
      openAnalyzer: false,
    }),
  ].filter(Boolean),
  optimization: {
    minimizer: [
      '...',
      new CssMinimizerPlugin(),
    ],
  },
};
```

---

## See Also

- `config.md` — Base configuration
- `loaders.md` — File transformations
- `migration.md` — Moving to Vite
