# Static Backend (No Backend)

Frontend-only project with no server-side runtime. Output is a static `dist/` folder deployable to any static host.

---

## When to Use

- Frontend-only websites
- GitHub Pages, Netlify, Vercel (static)
- No API endpoints needed
- No server-side rendering

---

## What This Scaffold Adds

Nothing. The frontend scaffold handles everything.

- No additional dependencies
- No server configuration
- No API boilerplate
- No runtime requirements

---

## Deployment Targets

| Host | Deploy Command |
|------|---------------|
| GitHub Pages | GitHub Actions → upload `dist/` |
| Netlify | `npm run build` → publish `dist/` |
| Vercel | Auto-detect from framework |
| Any static host | Upload `dist/` contents |

---

## Build Output

All frontend scaffolds produce a `dist/` folder via their build command:

```bash
npm run build
# Output: dist/
```

This folder contains static HTML, CSS, JS, and assets — ready to serve from any web server or CDN.

---

## See Also

- `../frontend/vanilla.md` — Vanilla frontend scaffold
- `../frontend/angular.md` — Angular frontend scaffold
- `../frontend/react.md` — React frontend scaffold
