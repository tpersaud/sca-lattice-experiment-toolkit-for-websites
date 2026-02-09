# Web UI Discipline

Rules for building **browser-based user interfaces**.

---

## Purpose

This discipline covers everything needed to build accessible, performant, SEO-friendly web interfaces using HTML, CSS, and JavaScript.

## Files

| File               | Purpose                                        |
| ------------------ | ---------------------------------------------- |
| `_index.md`        | Discipline router, load order, dependencies    |
| `html.md`          | Document structure, forms, validation          |
| `css.md`           | BEM architecture, responsive design, variables |
| `javascript.md`    | ES modules, DOM interaction, compatibility     |
| `accessibility.md` | WCAG 2.2 AA, ARIA, screen readers              |
| `performance.md`   | Core Web Vitals, image optimization            |
| `seo.md`           | Meta tags, structured data, technical SEO      |

### Framework Subdisciplines

| Directory    | Purpose                                            |
| ------------ | -------------------------------------------------- |
| `angular/`   | Angular 15–19+ rules, patterns, playbooks          |
| `react/`     | React 19 rules, hooks-first, playbooks             |
| `migration/` | Framework migration theory, coexistence, playbooks |

## Load Order

```
1. html.md          ← Document foundation
2. css.md           ← Styling rules
3. javascript.md    ← Interactivity
4. accessibility.md ← A11y requirements
5. performance.md   ← Optimization
6. seo.md           ← Discoverability (public sites only)
```

## Dependencies

This discipline requires:

- `core/*` — Universal invariants
- `lang/javascript/*` — JS patterns (referenced, not duplicated)
- `lang/css/*` — CSS patterns (referenced, not duplicated)
- `lang/html/*` — HTML patterns (referenced, not duplicated)

## Workflows Using This Discipline

- `vanilla-internal.md` — Internal sites (no SEO)
- `vanilla-public.md` — Public sites (with SEO)

## See Also

- `../../core/` — Core invariants
- `../../lang/` — Language deep dives
