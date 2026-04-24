# Interoperability: MCP, m-mcp, and gstack

Skill-routing.md is a protocol layer, not a runtime. It is designed to compose with existing capability systems rather than replace them.

## MCP (Model Context Protocol)

MCP defines how tools and resources are exposed to LLMs. Skill-routing.md is complementary:

- An MCP **tool** is a runtime-invocable function with a defined schema.
- A skill-routing.md **skill** is a structured instruction set for LLM behavior.
- Skills can *describe* how to use MCP tools without being MCP tools themselves.

**Integration pattern:** A skill's `outputs` map to MCP tool inputs. The routing layer selects a skill, the skill specifies which MCP tool to call, and the tool executes.

## m-mcp (Mobile MCP)

m-mcp adds a capability registry, orchestrator, and policy layer on top of MCP for mobile-first environments. Skill-routing.md integrates naturally:

- m-mcp's **capability registry** is the runtime store; skill frontmatter is the declaration layer that feeds it.
- m-mcp's **policy layer** (local-first, budget constraints) maps directly to skill tier enforcement.
- m-mcp's **orchestrator** implements tree routing (Pattern 2) and budget-constrained routing (Pattern 3) from this spec.

**Integration pattern:** On skill load, parse frontmatter and register capability metadata in the m-mcp registry. The orchestrator uses skill tier and deps to build its execution plan.

## gstack

gstack packages organizational knowledge as skill files distributed via a CLI. Skill-routing.md is compatible with gstack's distribution model and addresses its known technical limitations:

| gstack pattern | skill-routing.md improvement |
|---|---|
| Monolithic skill files | Decompose into nano/focused/full tiers |
| Long preambles on every invocation | Move to disclosure path or separate setup skill |
| Inline bash for state management | Extract to dedicated nano skill |
| No routing metadata | Add frontmatter with capability + tags |

A gstack skill refactored to follow this protocol is still a valid gstack skill — the frontmatter is additive and does not break existing tooling.

## General Compatibility

Skill-routing.md makes **no assumptions** about:
- The underlying LLM provider
- The transport layer (REST, local, edge)
- The skill distribution mechanism (git, npm, CLI, API)

The frontmatter schema is plain YAML. The tier model is a convention, not an enforced runtime constraint. Any system that can read a markdown file can implement this protocol.
