# The Tier Model: Attention Budget Tiers

Skill tiers classify skills by their attention cost and scope. Tiers help routers make fast decisions about which skill to invoke and allow orchestrators to enforce budget constraints.

## Tiers

### 🟢 nano
- **Token budget:** ≤ 300 tokens
- **Scope:** Single, atomic operation
- **Examples:** Format a code block, extract a date, classify sentiment, validate an email
- **Rule:** No setup content, no conditionals, no deps. One input → one output.

### 🔵 focused
- **Token budget:** 300–800 tokens
- **Scope:** A well-defined sub-task within a larger workflow
- **Examples:** Summarize a thread, generate a PR description, review a diff for style issues
- **Rule:** May have deps. Should not include install/setup logic. Progressive disclosure allowed via `disclosure` field.

### 🟣 full
- **Token budget:** 800–2000 tokens
- **Scope:** A complete, multi-step workflow
- **Examples:** Full code review, end-to-end feature spec, onboarding checklist execution
- **Rule:** Must be decomposable into a tree of `nano` and `focused` skills. If a `full` skill cannot be decomposed, it should be refactored.

---

## Routing Priority

When multiple skills could handle a request, routers SHOULD prefer the lowest applicable tier:

```
nano > focused > full
```

This minimizes attention cost and maximizes adherence.

---

## Anti-Patterns by Tier

| Tier | Anti-Pattern |
|---|---|
| nano | Including any conditional logic or branching |
| focused | Embedding install/upgrade/setup steps |
| full | Not being decomposable into smaller skills |
| any | Repeating context that already exists in the conversation |
| any | Inline bash scripts that get re-read on every invocation |

---

## Token Counting Guidance

- Count only the skill body (after frontmatter)
- Use a tokenizer consistent with your target model (e.g. tiktoken for GPT-family)
- Include all prose, code blocks, and examples in your count
- Frontmatter is excluded from the tier budget (it is read by the router, not the model body)
