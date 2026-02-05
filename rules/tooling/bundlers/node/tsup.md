# tsup

Bundle TypeScript for Node.js production.

---

## Why tsup

- **Zero config** — Works out of the box
- **Fast** — Uses esbuild
- **Multiple formats** — ESM, CJS, IIFE
- **DTS generation** — TypeScript declarations

## When to Use

- ✅ Publishing npm packages
- ✅ Node.js production builds
- ✅ CLI tools
- ✅ Serverless functions

---

## Installation

```bash
npm install -D tsup
```

---

## Quick Start

```bash
npx tsup src/index.ts
```

Output: `dist/index.js`

---

## Configuration

### CLI

```bash
npx tsup src/index.ts \
  --format esm,cjs \
  --dts \
  --minify
```

### tsup.config.ts

```typescript
import { defineConfig } from 'tsup';

export default defineConfig({
  entry: ['src/index.ts'],
  format: ['esm', 'cjs'],
  dts: true,
  splitting: false,
  sourcemap: true,
  clean: true,
});
```

### package.json

```json
{
  "scripts": {
    "build": "tsup"
  },
  "tsup": {
    "entry": ["src/index.ts"],
    "format": ["esm", "cjs"],
    "dts": true
  }
}
```

---

## Common Options

```typescript
export default defineConfig({
  // Entry points
  entry: ['src/index.ts'],
  entry: { main: 'src/index.ts', cli: 'src/cli.ts' },
  
  // Output formats
  format: ['esm', 'cjs'],
  
  // TypeScript declarations
  dts: true,
  
  // Minification
  minify: true,
  
  // Source maps
  sourcemap: true,
  
  // Clean output directory
  clean: true,
  
  // External dependencies
  external: ['express'],
  
  // Bundle all dependencies
  noExternal: [/.*/],
  
  // Target environment
  target: 'node18',
  
  // Shims for ESM/CJS interop
  shims: true,
});
```

---

## Library Package Setup

### package.json

```json
{
  "name": "my-library",
  "version": "1.0.0",
  "main": "./dist/index.cjs",
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    }
  },
  "files": ["dist"],
  "scripts": {
    "build": "tsup",
    "dev": "tsup --watch"
  }
}
```

### tsup.config.ts

```typescript
import { defineConfig } from 'tsup';

export default defineConfig({
  entry: ['src/index.ts'],
  format: ['esm', 'cjs'],
  dts: true,
  clean: true,
  sourcemap: true,
});
```

---

## CLI Tool Setup

```typescript
// src/cli.ts
#!/usr/bin/env node

import { program } from 'commander';

program
  .name('my-cli')
  .version('1.0.0')
  .command('greet <name>')
  .action((name) => {
    console.log(`Hello, ${name}!`);
  });

program.parse();
```

### package.json

```json
{
  "name": "my-cli",
  "bin": {
    "my-cli": "./dist/cli.js"
  },
  "scripts": {
    "build": "tsup src/cli.ts --format esm"
  }
}
```

---

## Multiple Entry Points

```typescript
export default defineConfig({
  entry: {
    index: 'src/index.ts',
    cli: 'src/cli.ts',
    utils: 'src/utils/index.ts',
  },
  format: ['esm', 'cjs'],
  dts: true,
});
```

---

## Watch Mode

```bash
npx tsup --watch
```

```typescript
export default defineConfig({
  watch: true,
  onSuccess: 'node dist/index.js',
});
```

---

## External Dependencies

### Default: External node_modules

```typescript
// Dependencies in package.json are external by default
export default defineConfig({
  entry: ['src/index.ts'],
});
```

### Bundle Everything

```typescript
export default defineConfig({
  entry: ['src/index.ts'],
  noExternal: [/.*/], // Bundle all dependencies
});
```

### Specific External

```typescript
export default defineConfig({
  external: ['express', 'lodash'],
});
```

---

## Serverless / Lambda

Bundle everything for deployment:

```typescript
export default defineConfig({
  entry: ['src/handler.ts'],
  format: ['cjs'],
  noExternal: [/.*/],
  minify: true,
  target: 'node18',
});
```

---

## vs Other Tools

| Tool | Speed | DTS | Config |
|------|-------|-----|--------|
| tsup | ⚡ | ✅ | Minimal |
| tsc | 🐢 | ✅ | tsconfig |
| esbuild | ⚡ | ❌ | Manual |
| Rollup | Medium | Plugin | Complex |

---

## Checklist

- [ ] Entry points defined
- [ ] Formats: ESM + CJS for libraries
- [ ] DTS enabled for type definitions
- [ ] External dependencies configured
- [ ] package.json exports configured

---

## See Also

- `tsx.md` — Development without bundling
- `../esbuild.md` — What tsup uses internally
- `../rollup.md` — Alternative for complex libraries
