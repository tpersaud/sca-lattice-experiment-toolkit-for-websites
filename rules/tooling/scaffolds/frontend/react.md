# React Frontend Scaffold

React application using Vite as the dev server and bundler.

---

## Official CLI

None. Meta/Facebook does not provide an official React CLI.

> **CRA (Create React App) is deprecated** — do NOT use it.
>
> The React team recommends Vite or a meta-framework (Next.js, Remix).
> For standalone React without a meta-framework, use manual package.json + Vite.
> `@vitejs/plugin-react` is the official Vite plugin for React.

---

## Base package.json (all stages)

```json
{
  "name": "<project-name>",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^19",
    "react-dom": "^19"
  },
  "devDependencies": {
    "vite": "^6",
    "@vitejs/plugin-react": "^4",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "typescript": "^5"
  }
}
```

---

## Required Config Files

### vite.config.ts

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
});
```

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "isolatedModules": true,
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedSideEffectImports": true
  },
  "include": ["src"]
}
```

---

## Stage-Aware Additions

Add these based on the detected stage:

| Stage      | Add to devDependencies                                                        | Add to scripts                                             |
| ---------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------- |
| 00-sandbox | —                                                                             | —                                                          |
| 01-mvp     | —                                                                             | —                                                          |
| 02-alpha   | `"vitest": "^3"`, `"@testing-library/react": "^16"`                          | `"test": "vitest"`                                         |
| 03-beta    | above + `"@vitest/coverage-v8": "^3"`, `"@testing-library/jest-dom": "^6"`   | `"test": "vitest"`, `"test:coverage": "vitest --coverage"` |
| 04-prod    | same as beta                                                                  | same as beta                                               |

> `@testing-library/react` is the official React-recommended testing utility.
> `@testing-library/jest-dom` provides custom matchers for DOM assertions.

---

## Install

```bash
npm install
```

---

## Folder Structure

```
project/
├── index.html
├── package.json
├── vite.config.ts
├── tsconfig.json
├── src/
│   ├── App.tsx
│   ├── App.css
│   ├── main.tsx
│   └── index.css
└── public/
    └── (static assets)
```

---

## Dev Server

```bash
npm run dev
```

---

## Build

```bash
npm run build
# Output: dist/
```

---

## See Also

- `../../../bundlers/vite/frameworks.md` — React + Vite configuration
- `../../../bundlers/vite/config.md` — Vite configuration options
- `../../../general/testing/README.md` — Testing strategies
