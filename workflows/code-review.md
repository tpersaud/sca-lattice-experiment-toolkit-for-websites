# Code Review Rules (2026 Standards)

## Review Goals

1. **Catch bugs** before production
2. **Share knowledge** across team
3. **Maintain consistency** in codebase
4. **Improve code quality** over time

---

## Reviewer Checklist

### Correctness

- [ ] Logic is correct and handles edge cases
- [ ] Error handling is appropriate
- [ ] No obvious bugs or typos
- [ ] Business requirements are met

### Security

- [ ] No hardcoded secrets or credentials
- [ ] User input is validated and sanitized
- [ ] No SQL injection vulnerabilities
- [ ] No XSS vulnerabilities
- [ ] Authentication/authorization correct

### Performance

- [ ] No unnecessary loops or re-renders
- [ ] Database queries are optimized
- [ ] No memory leaks
- [ ] Lazy loading where appropriate

### Maintainability

- [ ] Code is readable and self-documenting
- [ ] Functions are focused (single responsibility)
- [ ] No magic numbers (use constants)
- [ ] DRY (Don't Repeat Yourself)

### Testing

- [ ] Tests cover new functionality
- [ ] Tests cover edge cases
- [ ] Tests are readable and maintainable
- [ ] No skipped or disabled tests without reason

### Style

- [ ] Follows project conventions
- [ ] Consistent naming
- [ ] Proper formatting (should be auto-enforced)
- [ ] No commented-out code

---

## Giving Feedback

### Tone

```markdown
# Good

"Consider using a Map here for O(1) lookup instead of array.find()"

"This could be simplified with optional chaining: user?.profile?.name"

"What do you think about extracting this into a separate function?"

# Avoid

"This is wrong"
"Why did you do it this way?"
"This code is messy"
```

### Prefixes for Clarity

| Prefix        | Meaning                            |
| ------------- | ---------------------------------- |
| `nit:`        | Nitpick, optional style preference |
| `suggestion:` | Non-blocking improvement idea      |
| `question:`   | Need clarification                 |
| `blocker:`    | Must be fixed before merge         |

### Examples

```markdown
nit: Consider renaming `data` to `userResponse` for clarity

suggestion: This could use the nullish coalescing operator: `value ?? 'default'`

question: Is this intentional? It looks like it might skip the first item.

blocker: This exposes the API key in the client bundle
```

---

## Receiving Feedback

### Attitude

- Assume good intent
- Don't take it personally
- Ask for clarification if needed
- Thank reviewers for catching issues

### Responding

```markdown
# Good responses

"Good catch, fixed in abc123"
"I chose this approach because... but I see your point, updated"
"Can you elaborate? I'm not sure I understand the concern"

# Avoid

"It works fine"
"That's just style preference"
No response at all
```

---

## PR Size Guidelines

### Ideal PR Size

| Lines Changed | Rating                       |
| ------------- | ---------------------------- |
| < 200         | Excellent                    |
| 200-400       | Good                         |
| 400-800       | Acceptable                   |
| > 800         | Too large, split if possible |

### When Large PRs Are Okay

- Initial project setup
- Major refactoring (with approval)
- Generated code
- Dependency updates

### Splitting Large PRs

```
# Instead of one 1000-line PR:

PR 1: Add database models (150 lines)
PR 2: Add API endpoints (200 lines)
PR 3: Add frontend components (250 lines)
PR 4: Wire up and integrate (150 lines)
```

---

## Review Timing

### Response Time

| Priority      | Initial Response | Resolution |
| ------------- | ---------------- | ---------- |
| Hotfix        | < 1 hour         | < 4 hours  |
| Normal        | < 4 hours        | < 24 hours |
| Large/Complex | < 24 hours       | < 48 hours |

### Avoid Review Fatigue

- Review in focused sessions (30-60 min max)
- Take breaks between large reviews
- Start with high-priority PRs

---

## Automated Checks

### Must Pass Before Review

```yaml
# CI checks
- Linting (ESLint)
- Formatting (Prettier)
- Type checking (TypeScript)
- Unit tests
- Build succeeds
```

### Review After Automation

Human review focuses on:

- Logic and architecture
- Security implications
- User experience
- Edge cases machines miss

---

## Special Review Cases

### Security-Sensitive Code

- Authentication/authorization changes
- Payment processing
- Personal data handling
- API key management

**Require:** Senior developer or security review

### Database Changes

- Schema migrations
- Index changes
- Query modifications

**Require:** Backup plan documented

### Breaking Changes

- API contract changes
- Configuration changes
- Dependency major versions

**Require:** Migration guide, changelog update

---

## Review Tools

### GitHub Features

- Request specific reviewers
- Add labels (needs-review, WIP, blocked)
- Use draft PRs for early feedback
- Link related issues

### Code Suggestions

```suggestion
const result = items.find(item => item.id === targetId);
```

### File-Level Comments

Use for architectural feedback that applies to multiple lines.

---

## Self-Review Checklist

### Before Requesting Review

- [ ] PR description explains what and why
- [ ] All CI checks pass
- [ ] Self-reviewed the diff
- [ ] Removed debug code and console.logs
- [ ] Added/updated tests
- [ ] Updated documentation if needed
- [ ] PR is appropriately sized

---

## Review Metrics (Team Health)

### Track

| Metric               | Healthy    |
| -------------------- | ---------- |
| Time to first review | < 4 hours  |
| Time to merge        | < 24 hours |
| Review iterations    | 1-2 rounds |
| PR rejection rate    | < 10%      |

### Warning Signs

- PRs sitting unreviewed for days
- Same issues caught repeatedly
- Review comments ignored
- Reviews with only "LGTM"

---

## Checklist Summary

### Reviewer

- [ ] Checked correctness and edge cases
- [ ] Verified security considerations
- [ ] Assessed performance impact
- [ ] Confirmed tests exist and pass
- [ ] Provided constructive feedback
- [ ] Used clear prefixes (nit/suggestion/blocker)

### Author

- [ ] Self-reviewed before requesting
- [ ] Responded to all comments
- [ ] Made requested changes or explained why not
- [ ] CI checks pass
- [ ] Ready for final approval
