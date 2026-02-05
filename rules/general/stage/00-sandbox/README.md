# Stage 0: Sandbox

Learning and experimentation — no rules apply.

---

## Purpose

Sandbox is for **playing**. Like a kid in a sandbox, you're free to experiment, make mistakes, and learn without consequences.

## When You're in Sandbox

- Learning a new technology
- Exploring an idea
- Following a tutorial
- Building a proof of concept
- Trying something crazy

## What Sandbox Means

### No Rules

- Break things freely
- Skip best practices
- Ignore code quality
- Don't worry about security
- No tests required

### Disposable Code

- Expect to throw it away
- Don't get attached
- It's not production code
- It's not even prototype code

### Learning Focus

- Understanding > perfection
- Speed > quality
- Exploration > delivery

---

## What Sandbox is NOT

- ❌ A prototype to show stakeholders
- ❌ Something you'll deploy
- ❌ Code to build on later
- ❌ Something for your portfolio

---

## Graduating from Sandbox

When you've learned what you needed, you have two paths:

### Path 1: Archive

The most common path. You learned, now move on.

```bash
# Move to archive or delete
mv sandbox-project ~/archive/
rm -rf sandbox-project
```

### Path 2: Start Fresh for MVP

If the idea has legs, **start over** with proper foundations:

```bash
# Don't upgrade sandbox code
# Start fresh with good foundations
npx create-vite my-real-project
```

**Why start fresh?**
- Sandbox code has bad habits baked in
- Technical debt from day one
- Harder to fix than rewrite

---

## Sandbox Best Practices

Even with "no rules," some habits help:

### Use a Dedicated Folder

```
~/sandbox/
├── learning-react/
├── trying-rust/
└── ai-experiment/
```

### Date Your Experiments

```
~/sandbox/
├── 2026-01-learning-react/
├── 2026-02-trying-rust/
```

### Keep Notes

```markdown
# What I Learned

## Goal
Understand React hooks

## Outcome
- useState is simple
- useEffect is tricky
- Custom hooks are powerful

## Next Steps
Ready to build real project with React
```

---

## Checklist (For Graduating)

Before moving to MVP, confirm:

- [ ] I understand the core concepts
- [ ] I know the major pitfalls
- [ ] I'm ready to do it "right"
- [ ] I'm willing to start fresh

---

## See Also

- `../01-mvp/` — First real stage
