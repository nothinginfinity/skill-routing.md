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

## Pattern 5: Router-Owned Sequencing

**Nano skills must not encode sequencing — push deps up to the router.**

A `nano` skill is atomic by definition: one input set, one output, no deps. If a nano skill declares a `dep`, it is encoding sequencing knowledge that belongs to the router, not the skill. This creates two problems:

1. **Tier violation** — the skill is no longer atomic; it is implicitly `focused`
2. **Coupling** — the skill can only be invoked after its dep, even in contexts where the sequencing is irrelevant or already guaranteed by the caller

The correct pattern is to lift the sequencing concern entirely into the router (or the calling PWA/orchestrator) and document the expectation in the skill's Rules section as a caller contract:

```
❌ Wrong — nano skill encodes its own sequencing:

---
skill: generate-space-instructions
tier: nano
deps: [register-network-node]   ← tier violation
---

✅ Correct — router owns the sequence, skill stays atomic:

---
skill: generate-space-instructions
tier: nano
# no deps
---

## Rules
- Sequencing note: the caller is responsible for ensuring the node
  is registered before invoking this skill.
```

```
Router-owned sequence:

  [create-github-repo]          nano
         │
         ▼
  [setup-space-mailbox]         focused
         │
         ▼
  [register-network-node]       focused
         │
         ▼
  [generate-space-instructions] nano  ← atomic, no deps, router sequences it
```

**Rule:** If you find yourself adding a `dep` to a `nano` skill, stop. Either the skill scope has grown to `focused`, or the dep belongs in the router's execution plan — not the skill file.

**When to use:** Any time a nano skill is the terminal step in a chain. The router holds the DAG; the skill holds only its own logic.

---

## Routing Implementation Notes

- Routers SHOULD cache parsed frontmatter; re-parsing on every request defeats the purpose
- Routers SHOULD score `capability` against the request using semantic similarity, not just keyword match
- Routers MAY use `tags` for coarse filtering before semantic scoring
- Routers MUST respect `deps` ordering; out-of-order dep execution is undefined behavior
- Routers SHOULD emit a trace of which skills were selected and why (for debugging and improvement)
- Routers MUST own sequencing for nano skills — never rely on a nano skill's `deps` field to enforce call order
