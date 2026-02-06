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

## Git Workflow

Follow `../rules/general/git/agentic-workflow.md` for the full agentic git lifecycle: init → branch per iteration → frequent commits → squash merge → tag milestones.

All vanilla workflows (`vanilla-internal.md`, `vanilla-public.md`, `vanilla-business.md`) load this rule by default.
