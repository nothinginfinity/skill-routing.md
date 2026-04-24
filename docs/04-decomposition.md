# Skill Decomposition: Breaking Monoliths

Most skills in the wild today are monolithic. They handle setup, execution, edge cases, and teardown in a single file. This doc shows how to decompose them into routable skill trees.

## The Decomposition Process

### Step 1: Identify the capability surface
List every distinct thing the skill does. Each item is a candidate for its own `nano` or `focused` skill.

### Step 2: Separate setup from execution
Setup logic (install, upgrade, version-check) is almost never needed on every invocation. Move it to a dedicated `setup-*` skill with `tier: focused`. The execution skill should assume the environment is ready.

### Step 3: Apply progressive disclosure
If a skill has an "advanced" or "edge case" section that's rarely needed, move it to an extended file referenced by the `disclosure` field in frontmatter. The base skill stays small; the extended version is only loaded when needed.

### Step 4: Declare the skill tree
Use the `deps` field to declare which skills must run before this one. This lets the router assemble the full workflow from parts, rather than loading a monolith.

---

## Example: Before and After

### Before (Monolithic)

A 400-line skill file that:
- Checks if Node.js is installed
- Runs `npm install` if needed
- Configures a linter
- Runs the linter
- Formats the output
- Handles errors
- Suggests follow-up actions

Every invocation loads all 400 lines. The model spends attention on install-check logic even when Node is already installed and linting is the only goal.

### After (Decomposed Skill Tree)

```
lint-project (focused)
├── deps: [check-node-env, configure-linter]
│
check-node-env (nano)
├── capability: Verify Node.js is installed and meets version requirements
│
configure-linter (nano)
├── capability: Apply project linter config from .eslintrc or equivalent
│
format-lint-output (nano)
├── capability: Format linter results into a readable summary with counts
│
lint-error-handler (nano)  ← loaded only via disclosure, not by default
├── capability: Diagnose and suggest fixes for common linter errors
```

Now `lint-project` is a `focused` skill that assembles these pieces. Each piece is a `nano` with a tight token budget. The error handler is only disclosed when there are actual errors.

---

## Decomposition Checklist

- [ ] No skill body exceeds its tier's token budget
- [ ] Setup/init logic is in a separate skill with `tier: nano` or `focused`
- [ ] Inline bash scripts are extracted to their own skill or removed entirely
- [ ] Edge-case / advanced content uses `disclosure` rather than inline inclusion
- [ ] The `deps` tree is declared in frontmatter
- [ ] Each skill has a single, testable `capability` statement
