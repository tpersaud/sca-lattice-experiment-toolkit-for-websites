# Anti-Patterns (Cause Rework)

| Anti-Pattern             | Consequence            | Prevention       |
| ------------------------ | ---------------------- | ---------------- |
| Native CSS nesting       | Browser inconsistency  | Flat BEM only    |
| Monolithic files         | Late splitting painful | Start modular    |
| Inline text in JS        | Hard to edit content   | JSON from start  |
| Override sections        | Specificity wars       | Fix at source    |
| Batched untested changes | Hidden bugs compound   | Test each change |
