# Precedence Rules

Project-level rules always win. This lattice provides defaults.

---

## Rule Priority (Highest to Lowest)

1. **Inline directives** — Comments in code (`// @rule-override: ...`)
2. **Project config** — `.windsurf/rules/*.md`, `package.json` settings
3. **Workspace config** — Shared team settings
4. **Lattice defaults** — This `docs/rules/` folder

---

## Conflict Resolution

When rules conflict:

```
Project says X, Lattice says Y → Use X
Lattice A says X, Lattice B says Y → More specific wins (discipline > general)
Same level conflict → Explicitly choose and document why
```

---

## Override Syntax

### In Code (Inline)

```javascript
// @rule-override: allow-mutation (performance-critical hot path)
array.sort((a, b) => a - b);
```

### In Project Config

```markdown
<!-- .windsurf/rules/project-overrides.md -->
# Project Overrides

## CSS
- Allow native nesting (browser support confirmed for this project)

## JavaScript  
- Allow `var` in legacy modules marked with `// @legacy`
```

---

## Applies When

- Always (this is the root precedence rule)

## Depends On

- None (this is foundational)

## See Also

- `../00-index.md` — Lattice router
