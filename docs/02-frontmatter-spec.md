# Skill Frontmatter Specification

Every routable skill MUST begin with a YAML frontmatter block. This block is the primary interface between a skill and any routing layer — it allows skill selection without parsing the skill body.

## Schema

```yaml
---
skill: <string>           # Unique skill identifier (kebab-case)
version: <semver>         # e.g. 1.0.0
tier: <nano|focused|full> # Attention budget tier (see docs/03-tier-model.md)
capability: <string>      # Single sentence: what this skill does
inputs: [<string>, ...]   # Named inputs the skill expects
outputs: [<string>, ...]  # Named outputs the skill produces
tokens: <string>          # Estimated token footprint, e.g. "~150"
tags: [<string>, ...]     # Capability tags for routing and discovery
deps: [<skill-id>, ...]   # Other skills this one depends on (optional)
disclosure: <string>      # Path to extended content, if any (optional)
---
```

## Field Definitions

| Field | Required | Description |
|---|---|---|
| `skill` | ✅ | Unique ID. Used by routers to reference this skill. Use kebab-case. |
| `version` | ✅ | Semantic version. Routers may pin to a version. |
| `tier` | ✅ | `nano`, `focused`, or `full`. Determines routing priority and attention cost. |
| `capability` | ✅ | One sentence describing what this skill does. This is what a router reads to select. |
| `inputs` | ✅ | List of named inputs. Helps routers validate context before invocation. |
| `outputs` | ✅ | List of named outputs. Enables skill chaining. |
| `tokens` | ✅ | Rough token footprint of the skill body. Use `~N` format. |
| `tags` | ✅ | Capability domain tags. Used for fuzzy routing and discovery. |
| `deps` | ❌ | Skill IDs that must be resolved before this skill runs. |
| `disclosure` | ❌ | Path to an extended version of this skill for complex cases. |

## Example

```yaml
---
skill: summarize-thread
version: 1.2.0
tier: focused
capability: Summarize a conversation thread into key decisions and action items
inputs: [thread_text, max_length]
outputs: [summary, action_items]
tokens: ~350
tags: [summarization, communication, productivity]
deps: []
disclosure: skills/summarize-thread/extended.md
---
```

## Rules

1. The frontmatter block MUST appear at the very top of the skill file.
2. The `capability` field MUST be written so a routing LLM can use it for selection with no other context.
3. `tokens` is a soft estimate, not enforced — but violations should be flagged in review.
4. Skills with `deps` declare a tree structure. Routers MUST resolve deps before invocation.
