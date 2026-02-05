# Webpack — Configuration

webpack.config.js fundamentals.

---

## Basic Config

```javascript
// webpack.config.js
const path = require('path');

module.exports = {
  mode: 'production', // or 'development'
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js',
  },
};
```

---

## Mode

```javascript
module.exports = {
  mode: 'development', // Faster builds, source maps
  // mode: 'production', // Minification, tree shaking
};
```

| Mode | Optimizations |
|------|---------------|
| `development` | Named modules, eval source maps |
| `production` | Minification, tree shaking, scope hoisting |

---

## Entry Points

### Single Entry

```javascript
module.exports = {
  entry: './src/index.js',
};
```

### Multiple Entry Points

```javascript
module.exports = {
  entry: {
    main: './src/index.js',
    admin: './src/admin.js',
  },
};
```

### With Vendor Split

```javascript
module.exports = {
  entry: {
    main: './src/index.js',
    vendor: ['react', 'react-dom'],
  },
};
```

---

## Output

### Basic

```javascript
module.exports = {
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js',
  },
};
```

### With Hash (Cache Busting)

```javascript
module.exports = {
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js',
    clean: true, // Clean dist folder before build
  },
};
```

### Public Path

```javascript
module.exports = {
  output: {
    publicPath: '/assets/', // URL prefix for assets
  },
};
```

---

## Resolve

### Extensions

```javascript
module.exports = {
  resolve: {
    extensions: ['.ts', '.tsx', '.js', '.jsx'],
  },
};
```

### Aliases

```javascript
module.exports = {
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src'),
      '@components': path.resolve(__dirname, 'src/components'),
    },
  },
};
```

---

## Dev Server

```javascript
module.exports = {
  devServer: {
    static: './dist',
    port: 3000,
    hot: true,
    open: true,
    proxy: {
      '/api': 'http://localhost:8080',
    },
  },
};
```

---

## Source Maps

```javascript
module.exports = {
  // Development: fast, good quality
  devtool: 'eval-source-map',
  
  // Production: slow build, best quality
  // devtool: 'source-map',
};
```

| devtool | Build | Rebuild | Quality |
|---------|-------|---------|---------|
| `eval` | Fast | Fast | Low |
| `eval-source-map` | Slow | Fast | High |
| `source-map` | Slow | Slow | Best |

---

## Optimization

```javascript
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
        },
      },
    },
    runtimeChunk: 'single',
  },
};
```

---

## Environment Variables

```javascript
const webpack = require('webpack');

module.exports = {
  plugins: [
    new webpack.DefinePlugin({
      'process.env.API_URL': JSON.stringify(process.env.API_URL),
    }),
  ],
};
```

Or use `dotenv-webpack`:

```javascript
const Dotenv = require('dotenv-webpack');

module.exports = {
  plugins: [new Dotenv()],
};
```

---

## TypeScript Config

```javascript
module.exports = {
  entry: './src/index.ts',
  resolve: {
    extensions: ['.ts', '.tsx', '.js'],
  },
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        use: 'ts-loader',
        exclude: /node_modules/,
      },
    ],
  },
};
```

---

## Full Example

```javascript
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  mode: process.env.NODE_ENV || 'development',
  entry: './src/index.tsx',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js',
    clean: true,
  },
  resolve: {
    extensions: ['.ts', '.tsx', '.js'],
    alias: {
      '@': path.resolve(__dirname, 'src'),
    },
  },
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        use: 'ts-loader',
        exclude: /node_modules/,
      },
      {
        test: /\.css$/,
        use: [MiniCssExtractPlugin.loader, 'css-loader'],
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html',
    }),
    new MiniCssExtractPlugin({
      filename: '[name].[contenthash].css',
    }),
  ],
  devServer: {
    port: 3000,
    hot: true,
  },
};
```

---

## See Also

- `loaders.md` — File transformations
- `plugins.md` — Extending functionality
