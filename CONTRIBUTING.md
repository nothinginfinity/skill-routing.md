# Contributing to skill-routing.md

Thank you for your interest. This protocol is community-developed and benefits most from real-world examples and implementation feedback.

## Ways to Contribute

### 1. Submit a real-world decomposition example
Find a monolithic skill in the wild (g-stack, Claude projects, custom system prompts, etc.). Add a before/after decomposition in `examples/before/` and `examples/after/`. This is the highest-value contribution right now.

### 2. Propose frontmatter schema changes
Open an issue with the label `schema`. Describe the field, its purpose, and whether it should be required or optional. Include a concrete example.

### 3. Share a routing implementation
If you've built a router that uses this protocol (or something compatible), open a PR adding a reference in `docs/05-routing-patterns.md` or a new file in `docs/implementations/`.

### 4. Report adherence data
If you have empirical data on how skill size affects LLM adherence, open an issue with label `research`. This is foundational to the protocol's claims.

## PR Guidelines

- Keep PRs focused on a single change
- Frontmatter in all skill files must pass schema validation (see `docs/02-frontmatter-spec.md`)
- Examples must include both a `before` and `after` counterpart
- Docs should be written for an LLM builder audience (assume familiarity with transformers and prompting)

## Code of Conduct

Be direct, be specific, be kind. Vague feedback is not useful. Cite evidence when making technical claims.
