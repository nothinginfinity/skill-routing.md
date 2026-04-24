# The Problem: Attention Is Finite

## Background

Skills — structured instruction sets that give LLMs packaged knowledge and behavior — are becoming a primary unit of AI composition. Projects like g-stack package whole organizational workflows as skill files. The vision is compelling: encode expert knowledge once, give it to everyone.

But as skill files grow in size and number, a structural problem emerges: **transformer attention is a finite, zero-sum resource.**

## How Attention Works (Simply)

When a transformer processes a prompt, it distributes attention across all tokens in context. The more tokens present, the more the attention budget is diluted. A 200-instruction skill file means each instruction receives roughly 1/200th of the available attention weight — and that's before adding the user's actual context, conversation history, and system prompt.

This has a predictable consequence: **adherence degrades as skill size grows.**

## The Three Failure Modes

### Failure Mode 1: Instruction Budget Exhaustion

Skill files with 200+ instructions see measurably lower adherence to any individual instruction. The model is not "forgetting" — it's distributing limited attention across too many competing signals. The fix is not better prompting inside the skill. The fix is **routing to smaller, more focused skills**.

### Failure Mode 2: Setup Noise on Every Invocation

Most skill files today include:
- Long preambles ("before you begin, ensure you have X installed...")
- Inline bash scripts for upgrades and state management
- Version checking logic
- Init sequences

This content is read by the model on **every invocation**, whether or not it's relevant. It is pure attention waste.

### Failure Mode 3: No Routing Signal

Without standardized metadata, a routing layer (human or machine) must read every skill's full body to understand what it does and when to invoke it. This scales poorly. As skill libraries grow to hundreds of entries, the cost of skill selection itself becomes a bottleneck.

## What Good Looks Like

A well-structured skill system has:

1. **Small, single-capability skills** — each skill does one thing well, within a tight token budget
2. **Machine-readable metadata** — a router can select the right skill without reading its body
3. **Progressive disclosure** — setup and edge-case content is deferred until actually needed
4. **Composable skill trees** — complex workflows are assembled from small skills at routing time, not baked into monolithic files

This is the problem space `skill-routing.md` addresses.
