# Routing Patterns

A routing layer selects and sequences skills in response to a user request. This doc describes the canonical routing patterns for skill-routing.md compliant systems.

## Pattern 1: Direct Routing

The simplest pattern. The router reads skill frontmatter, matches `capability` and `tags` to the user request, and invokes the best-fit skill.

```
User Request
     │
     ▼
  Router
  (reads frontmatter only)
     │
     ▼
  Best-fit Skill
  (invoked with user context)
```

**When to use:** Single-step requests where one skill clearly applies.

---

## Pattern 2: Tree Routing

The router resolves a skill's `deps` tree before invocation. Each dep is resolved in order, and outputs are passed as inputs to the next skill.

```
User Request
     │
     ▼
  Router selects root skill
     │
     ▼
  Resolve deps (depth-first)
  [dep-1] → [dep-2] → [root skill]
     │
     ▼
  Final output
```

**When to use:** Multi-step workflows where each step depends on the output of the previous.

---

## Pattern 3: Budget-Constrained Routing

The router enforces a token budget. If the best-fit skill exceeds the budget, the router prefers the next-best lower-tier skill, or decomposes the request.

```
User Request + Budget Constraint
     │
     ▼
  Router filters by tier ≤ budget
     │
     ▼
  Invoke lowest-cost sufficient skill
```

**When to use:** Contexts with strict latency or cost constraints (e.g. mobile, real-time).

---

## Pattern 4: Progressive Disclosure Routing

The router invokes the base skill first. If the result is insufficient or an edge case is detected, the router loads the `disclosure` path and re-invokes.

```
  Base Skill
     │
     ├─ sufficient? → return result
     │
     └─ needs more? → load disclosure path → re-invoke
```

**When to use:** Skills with rare edge cases that shouldn't penalize the common case.

---

## Routing Implementation Notes

- Routers SHOULD cache parsed frontmatter; re-parsing on every request defeats the purpose
- Routers SHOULD score `capability` against the request using semantic similarity, not just keyword match
- Routers MAY use `tags` for coarse filtering before semantic scoring
- Routers MUST respect `deps` ordering; out-of-order dep execution is undefined behavior
- Routers SHOULD emit a trace of which skills were selected and why (for debugging and improvement)
