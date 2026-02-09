# Agentic Workflow Rules

## Provide Complete Context Upfront

Before requesting generation:

- All visual states
- All content/text
- All interactions
- Target browsers

## Request Modular Output

"Create the folder structure first, then implement each module."

## Verify Incrementally

After each major component, test before proceeding.

## Stop When Adding Overrides

If you're patching instead of fixing, stop and refactor.

## State via Classes

```javascript
// ❌ element.style.color = 'red';
// ✅ element.classList.add('element--error');
```

## Angular-Specific Agentic Notes

```bash
# Non-interactive Angular CLI — bypasses all prompts
ng new <project-name> --routing --style=scss --strict --defaults --skip-git

# Non-interactive package additions
ng add @angular/ssr --skip-confirmation
ng add angular-cli-ghpages --skip-confirmation
```

- `--defaults` suppresses all interactive prompts
- `--skip-git` lets agentic git workflow manage git
- `--skip-confirmation` for `ng add` commands

## React-Specific Agentic Notes

```bash
# Non-interactive Vite scaffold — bypasses all prompts
npm create vite@latest <project-name> -- --template react-ts

# Non-interactive Next.js scaffold — bypasses all prompts
npx create-next-app@latest <project-name> \
  --ts --app --tailwind --eslint --src-dir --use-npm
```

After scaffolding, **always clean up default demo files** before writing code:

```bash
# Vite defaults to remove
rm src/App.css src/index.css src/assets/react.svg public/vite.svg

# Next.js defaults to remove
rm src/app/page.module.css
rm -rf public/*.svg
```

### Interactive Commands to Avoid

| Command                          | Problem                         | Alternative                                          |
| -------------------------------- | ------------------------------- | ---------------------------------------------------- |
| `npm create vite` (no template)  | Prompts for framework + variant | Add `-- --template react-ts`                         |
| `npx create-next-app` (no flags) | Prompts for every option        | Add all flags (see above)                            |
| `npx eslint --init`              | Interactive wizard              | Install packages directly + write `eslint.config.js` |
| `npx create-remix` (no template) | Prompts for template            | Add `--template remix-run/remix/templates/vite`      |

## Git Workflow

Follow `../rules/general/git/agentic-workflow.md` for the full agentic git lifecycle: init → branch per iteration → frequent commits → squash merge → tag milestones.

All workflows (`vanilla-*`, `angular-*`, `react-*`) load this rule by default.
