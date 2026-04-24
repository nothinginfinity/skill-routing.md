# skill-routing.md

> A community protocol for skill routing in LLM systems — attention budgeting, progressive disclosure, and decomposition patterns for skills that actually scale.

---

## Why This Exists

Skills (structured instruction sets for LLMs) are proliferating fast. Repos like [design.md](https://github.com/google-labs-code/design.md) show there's real appetite for community-maintained knowledge packaged as skills. But the execution patterns used in most skill systems today have a fundamental problem:

**They waste attention.**

Transformer attention is finite. Every token spent on setup scaffolding, bash init scripts, upgrade preambles, and inline state management is a token *not* spent on the user's actual problem. As skill files grow to 200+ instructions, adherence degrades — the model spreads its attention so thin that no single instruction gets reliable weight.

This repo proposes a lightweight, composable protocol for how skills should be **structured**, **declared**, and **routed** so that LLM systems can scale to large numbers of skills without degrading in quality.

---

## The Three Core Problems

### 1. Instruction Budget Exhaustion
Most skills today are monolithic. A single skill file covers install, upgrade, configuration, execution, and edge-case handling all at once. This means every invocation loads the full budget — even when the user only needs one small capability.

### 2. No Progressive Disclosure
Skills expose everything upfront. Long preambles, inline bash scripts, and version management logic get read on every invocation — whether or not they're relevant. There's no concept of "show me less until I need more."

### 3. No Routing Layer
There's no standard way for an LLM or orchestrator to look at a set of skills and decide *which one to invoke, at what scope, and with what context*. Without routing metadata, the LLM has to read every skill to understand what it does.

---

## The Protocol

Skill routing is defined across four layers:

```
┌──────────────────────────────────┐
│        Routing Layer             │  ← reads metadata, selects skill
├──────────────────────────────────┤
│        Skill Declaration         │  ← frontmatter: name, tier, deps
├──────────────────────────────────┤
│        Skill Body                │  ← scoped, single-capability
├──────────────────────────────────┤
│        Progressive Disclosure    │  ← expand only what's needed
└──────────────────────────────────┘
```

See [`docs/`](./docs/) for full specs on each layer.

---

## Quick Start

A minimal routable skill looks like this:

```markdown
---
skill: format-code
version: 1.0.0
tier: nano
capability: Format source code to match project style
inputs: [code_block, language]
outputs: [formatted_code]
tokens: ~200
tags: [formatting, code]
---

## format-code

You are formatting code. Apply consistent style to the provided `code_block` in `language`.
Do not rewrite logic. Return only the formatted code block.
```

A router can read the frontmatter without parsing the body, select the right skill, and inject only what's needed.

---

## Repo Structure

```
skill-routing.md/
├── README.md                  ← this file
├── docs/
│   ├── 01-problem.md          ← full problem statement
│   ├── 02-frontmatter-spec.md ← skill declaration schema
│   ├── 03-tier-model.md       ← nano / focused / full tiers
│   ├── 04-decomposition.md    ← how to split monolithic skills
│   ├── 05-routing-patterns.md ← routing logic & orchestrator design
│   └── 06-interop.md          ← MCP, m-mcp, gstack compatibility
├── examples/
│   ├── before/                ← monolithic skill examples
│   └── after/                 ← refactored routable skill trees
└── CONTRIBUTING.md
```

---

## Status

🟡 **Draft** — Protocol is being actively developed. All docs are open for discussion via Issues.

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). The best contributions right now are:
- Real-world monolithic skills you've seen that need decomposition
- Feedback on the frontmatter schema
- Routing pattern examples from your own orchestrators
