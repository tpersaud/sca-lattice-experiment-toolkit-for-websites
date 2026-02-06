# Angular Frontend Scaffold

Angular application using the official Angular CLI.

---

## Official CLI

`@angular/cli` — the **only** official scaffolding tool for Angular.

> Do NOT use Vite templates, third-party Angular generators, or manual package.json for Angular projects. Angular CLI generates the correct project structure, build configuration, and tooling.

---

## Turbo-Safe Scaffold Command

```bash
npx @angular/cli@latest new <project-name> \
  --defaults \
  --skip-git \
  --skip-install \
  --package-manager=npm \
  --style=css \
  --ssr=false \
  --routing=true
```

### Flags Explained

| Flag | Purpose |
|------|---------|
| `--defaults` | Disables all interactive prompts, uses sensible defaults |
| `--skip-git` | Our agentic git workflow handles git init separately |
| `--skip-install` | We run `npm install` after stage-aware deps are resolved |
| `--package-manager=npm` | Use npm (override in project rules if pnpm/yarn needed) |
| `--style=css` | Plain CSS (override in project rules if SCSS needed) |
| `--ssr=false` | No server-side rendering by default |
| `--routing=true` | Include Angular Router |

---

## Stage-Aware Testing

Angular ships with **Karma + Jasmine** by default. Adjust the scaffold command based on detected stage:

| Stage      | Scaffold adjustment                                           | Testing approach                            |
| ---------- | ------------------------------------------------------------- | ------------------------------------------- |
| 00-sandbox | Add `--skip-tests` to `ng new`                                | No test files generated                     |
| 01-mvp     | Add `--skip-tests` to `ng new`                                | Manual smoke tests only                     |
| 02-alpha   | Default (Karma + Jasmine included)                            | 70% coverage target                         |
| 03-beta    | Default + `npm install -D karma-coverage`                     | 80% coverage target, coverage reports       |
| 04-prod    | Default + `karma-coverage` + Playwright for E2E               | 85% coverage target, full E2E suite         |

> Karma + Jasmine is the official Angular default. Preferred per "official tools only" policy. If the team explicitly requests Jest or Vitest, the scaffold can swap — but do not default to non-official test runners.

---

## Install

```bash
cd <project-name>
npm install
```

---

## Folder Structure

Angular CLI generates this structure:

```
project/
├── src/
│   ├── app/
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   ├── app.component.css
│   │   ├── app.component.spec.ts  (if tests not skipped)
│   │   ├── app.config.ts
│   │   └── app.routes.ts
│   ├── index.html
│   ├── main.ts
│   └── styles.css
├── public/
├── angular.json
├── package.json
├── tsconfig.json
├── tsconfig.app.json
└── tsconfig.spec.json  (if tests not skipped)
```

Do NOT reorganize Angular's folder structure — it follows Angular conventions.

---

## Dev Server

```bash
ng serve
# or
npm start
```

---

## Build

```bash
ng build
# Output: dist/<project-name>/
```

---

## See Also

- `../../../bundlers/vite/frameworks.md` — Angular 17+ uses Vite internally
- `../../../general/testing/README.md` — Testing strategies
