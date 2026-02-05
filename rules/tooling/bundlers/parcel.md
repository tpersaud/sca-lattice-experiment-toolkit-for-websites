# Parcel

Zero-configuration bundler for quick projects.

---

## Why Parcel

- **Zero config** — Works out of the box
- **Fast** — Multicore compilation, caching
- **Simple** — No webpack.config.js needed
- **Auto-install** — Installs missing dependencies

## When to Use

- ✅ Quick prototypes
- ✅ Learning projects
- ✅ Simple applications
- ⚠️ Complex needs: Use Vite or Webpack

---

## Installation

```bash
npm install -D parcel
```

---

## Quick Start

### Project Structure

```
my-app/
├── src/
│   ├── index.html
│   ├── index.js
│   └── styles.css
└── package.json
```

### index.html

```html
<!DOCTYPE html>
<html>
  <head>
    <link rel="stylesheet" href="./styles.css">
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="./index.js"></script>
  </body>
</html>
```

### package.json

```json
{
  "source": "src/index.html",
  "scripts": {
    "dev": "parcel",
    "build": "parcel build"
  }
}
```

### Run

```bash
npm run dev    # Development server
npm run build  # Production build
```

---

## Features (Zero Config)

| Feature | Status |
|---------|--------|
| JavaScript/TypeScript | ✅ Auto |
| JSX/React | ✅ Auto |
| CSS/SCSS/Less | ✅ Auto |
| Images/Fonts | ✅ Auto |
| Hot Module Replacement | ✅ Auto |
| Code Splitting | ✅ Auto |
| Tree Shaking | ✅ Auto |
| Minification | ✅ Auto (production) |

---

## TypeScript

Just use `.ts` or `.tsx` files — Parcel handles it:

```typescript
// src/index.tsx
import React from 'react';
import { createRoot } from 'react-dom/client';

const App = () => <h1>Hello Parcel!</h1>;

createRoot(document.getElementById('app')!).render(<App />);
```

Parcel will:
1. Detect TypeScript
2. Install `typescript` if missing
3. Create `tsconfig.json` if missing

---

## React

```bash
npm install react react-dom
```

```jsx
// src/index.jsx
import React from 'react';
import { createRoot } from 'react-dom/client';

function App() {
  return <h1>Hello React!</h1>;
}

createRoot(document.getElementById('app')).render(<App />);
```

No Babel config needed — Parcel handles JSX automatically.

---

## CSS

### Regular CSS

```javascript
import './styles.css';
```

### CSS Modules

```javascript
import * as styles from './Button.module.css';

<button className={styles.primary}>Click</button>
```

### SCSS

```bash
# Parcel auto-installs sass
```

```javascript
import './styles.scss';
```

---

## Environment Variables

### .env

```bash
API_URL=https://api.example.com
```

### Usage

```javascript
console.log(process.env.API_URL);
```

---

## Configuration (When Needed)

### package.json

```json
{
  "targets": {
    "default": {
      "distDir": "./dist"
    }
  },
  "browserslist": "> 0.5%, last 2 versions, not dead"
}
```

### .parcelrc (Advanced)

```json
{
  "extends": "@parcel/config-default",
  "transformers": {
    "*.svg": ["@parcel/transformer-svg-react"]
  }
}
```

---

## Multiple Entry Points

```json
{
  "source": ["src/index.html", "src/admin.html"],
  "scripts": {
    "dev": "parcel",
    "build": "parcel build"
  }
}
```

---

## Library Mode

```json
{
  "source": "src/index.ts",
  "main": "dist/main.js",
  "module": "dist/module.js",
  "types": "dist/types.d.ts",
  "scripts": {
    "build": "parcel build"
  }
}
```

---

## Limitations

| Feature | Status |
|---------|--------|
| Webpack plugins | ❌ Not compatible |
| Complex customization | ⚠️ Limited |
| Large team projects | ⚠️ Consider Vite |
| Monorepos | ⚠️ Can be tricky |

---

## Parcel vs Vite

| Aspect | Parcel | Vite |
|--------|--------|------|
| Config | Zero | Minimal |
| Speed | Fast | Faster (ESM) |
| Ecosystem | Smaller | Larger |
| Customization | Limited | Flexible |

**Recommendation:** Use Parcel for quick prototypes, Vite for real projects.

---

## See Also

- `vite/` — More flexible modern bundler
- `webpack/` — When you need full control
