### Component Schema & AI Contracts

A Claude skill for designing strict Zod/JSON metadata contracts that map a React (or other) design system to LLM function-calling tools — via MCP and the Vercel AI SDK — so AI agents generate deterministic, accessible, brand-compliant UI blocks with zero code hallucinations.

### When to use it

Claude reaches for this skill when a request involves:

Exposing a component library or design system to an LLM
Building an MCP server or AI SDK tool set over a UI kit
Letting an agent "generate UI" or build a form/dashboard/screen from a natural-language prompt
Wiring Storybook metadata into an AI-facing pipeline
Stopping an AI from inventing components, props, or class names that don't exist in the actual codebase
Anything described as a "component registry for LLMs," "JSON UI tree," or "text-to-UI" system

### What's inside
SKILL.md — the skill itself: architecture, extraction patterns, Zod contract examples, MCP/AI SDK tool definitions, the validation gate, accessibility/brand refinements, a failure-mode table, and a per-component checklist.


### Using it
Drop SKILL.md into a skills directory Claude has access to (or install it via the skill picker if you're viewing this in Claude.ai/Claude Code), then ask for the kind of task listed above — Claude will consult it automatically rather than improvising the pattern from memory.
