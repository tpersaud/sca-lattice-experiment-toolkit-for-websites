# Vanilla Frontend Scaffold

HTML-first frontend using Vite as the dev server and bundler. No framework.

---

## Official CLI

None. The agent creates `package.json` directly.

> Do NOT use `npm create vite@latest -- --template vanilla`. It generates demo files (counter.js, SVG logos, branded CSS) that must be cleaned up. Writing package.json directly is simpler and deterministic.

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
    "build": "vite build",
    "preview": "vite preview"
  },
  "devDependencies": {
    "vite": "^6"
  }
}
```

---

## Stage-Aware Additions

Add these based on the detected stage:

| Stage      | Add to devDependencies                           | Add to scripts                                             |
| ---------- | ------------------------------------------------ | ---------------------------------------------------------- |
| 00-sandbox | —                                                | —                                                          |
| 01-mvp     | —                                                | —                                                          |
| 02-alpha   | `"vitest": "^3"`                                 | `"test": "vitest"`                                         |
| 03-beta    | `"vitest": "^3"`, `"@vitest/coverage-v8": "^3"`  | `"test": "vitest"`, `"test:coverage": "vitest --coverage"` |
| 04-prod    | `"vitest": "^3"`, `"@vitest/coverage-v8": "^3"`  | `"test": "vitest"`, `"test:coverage": "vitest --coverage"` |

---

## Install

```bash
npm install
```

---

## Folder Structure

After creating package.json and running install, organize into:

```
project/
├── index.html
├── package.json
├── src/
│   ├── css/
│   │   └── main.css
│   └── js/
│       └── main.js
├── public/
│   └── (static assets)
├── assets/
│   └── images/
└── docs/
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

- `../../../bundlers/vite/config.md` — Vite configuration options
- `../../../general/testing/README.md` — Vitest quick-start
