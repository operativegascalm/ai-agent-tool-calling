# Deterministic Tool Use & Function Calling across Claude, OpenAI & Gemini

Deterministic Tool Use & Function Calling across Claude, OpenAI & Gemini — production Agent Skills (ai, claude, openai, gemini, llm) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `operativegascalm/ai-agent-tool-calling`
- **Skills**: 6 domain-native Agent Skills
- **Stacks**: Python / Anthropic SDK (`anthropic`) Extended Thinking & Tool Loop (1), Python / LLM Evaluation Harness, Schema Grading & CI Quality Gates (1), TypeScript / Google GenAI SDK (`@google/genai`) (1), TypeScript / Model Context Protocol Client (`@modelcontextprotocol/sdk`) (1), TypeScript / OpenAI SDK (`openai`) Responses API & Structured Outputs (1), TypeScript / Provider-Agnostic AI Gateway, Circuit Breaker & Cost Guardrails (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add operativegascalm/ai-agent-tool-calling
```

List available skills or install specific skills selectively:

```bash
npx skills add operativegascalm/ai-agent-tool-calling --list
npx skills add operativegascalm/ai-agent-tool-calling --skill ai
npx skills add operativegascalm/ai-agent-tool-calling --skill ai --skill claude
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`ai`](./skills/ai/SKILL.md) | AI | AI Engineering Core | TypeScript / Provider-Agnostic AI Gateway, Circuit Breaker & Cost Guardrails | [`check-ai.mjs`](./skills/ai/scripts/check-ai.mjs) | `npx skills add operativegascalm/ai-agent-tool-calling --skill ai` |
| 2 | [`claude`](./skills/claude/SKILL.md) | Claude | Frontier Model Providers | Python / Anthropic SDK (`anthropic`) Extended Thinking & Tool Loop | [`check-claude.mjs`](./skills/claude/scripts/check-claude.mjs) | `npx skills add operativegascalm/ai-agent-tool-calling --skill claude` |
| 3 | [`openai`](./skills/openai/SKILL.md) | OpenAI | Frontier Model Providers | TypeScript / OpenAI SDK (`openai`) Responses API & Structured Outputs | [`check-openai.mjs`](./skills/openai/scripts/check-openai.mjs) | `npx skills add operativegascalm/ai-agent-tool-calling --skill openai` |
| 4 | [`gemini`](./skills/gemini/SKILL.md) | Gemini | Frontier Model Providers | TypeScript / Google GenAI SDK (`@google/genai`) | [`check-gemini.mjs`](./skills/gemini/scripts/check-gemini.mjs) | `npx skills add operativegascalm/ai-agent-tool-calling --skill gemini` |
| 5 | [`llm`](./skills/llm/SKILL.md) | LLM | AI Engineering Core | Python / LLM Evaluation Harness, Schema Grading & CI Quality Gates | [`check-llm.mjs`](./skills/llm/scripts/check-llm.mjs) | `npx skills add operativegascalm/ai-agent-tool-calling --skill llm` |
| 6 | [`mcp`](./skills/mcp/SKILL.md) | MCP | Model Context Protocol | TypeScript / Model Context Protocol Client (`@modelcontextprotocol/sdk`) | [`check-mcp.mjs`](./skills/mcp/scripts/check-mcp.mjs) | `npx skills add operativegascalm/ai-agent-tool-calling --skill mcp` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`ai`](./skills/ai/SKILL.md) | Production AI engineering architecture covering provider-agnostic model routing, sliding-window circuit breakers, per-tenant tokens and spend budgets, deterministic fallback tiers, and latency telemetry. | [Architecture](./skills/ai/references/architecture-rules.md) · [Checklist](./skills/ai/references/verification-checklist.md) |
| [`claude`](./skills/claude/SKILL.md) | Production Claude Python architecture covering extended thinking budget configuration, preserving signed thinking blocks across tool turns, bounded tool loops, and typed usage telemetry. | [Architecture](./skills/claude/references/architecture-rules.md) · [Checklist](./skills/claude/references/verification-checklist.md) |
| [`openai`](./skills/openai/SKILL.md) | Production OpenAI API architecture using the official Responses API, strict JSON Schema / Zod Structured Outputs, refusal detection, data-minimization flags (`store: false`), and request-ID telemetry. | [Architecture](./skills/openai/references/architecture-rules.md) · [Checklist](./skills/openai/references/verification-checklist.md) |
| [`gemini`](./skills/gemini/SKILL.md) | Production Google Gemini API architecture using the unified `@google/genai` SDK, strict JSON `responseSchema` enforcement, explicit context caching, token budgeting, and bounded tool loops. | [Architecture](./skills/gemini/references/architecture-rules.md) · [Checklist](./skills/gemini/references/verification-checklist.md) |
| [`llm`](./skills/llm/SKILL.md) | Production LLM engineering patterns covering golden evaluation datasets, exact schema conformance grading, grounded citation checks, latency percentile budgets, and fail-closed CI release gates. | [Architecture](./skills/llm/references/architecture-rules.md) · [Checklist](./skills/llm/references/verification-checklist.md) |
| [`mcp`](./skills/mcp/SKILL.md) | Production Model Context Protocol (MCP) client and transport patterns covering capability negotiation, stdio/Streamable HTTP lifecycle teardown, tool-schema allowlisting, per-call timeouts, and result validation. | [Architecture](./skills/mcp/references/architecture-rules.md) · [Checklist](./skills/mcp/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
ai-agent-tool-calling/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── ai/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-ai.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/ai/scripts/check-ai.mjs
node skills/ai/scripts/check-ai.mjs --json --cwd .
node skills/ai/scripts/check-ai.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Operative Gasca. See [LICENSE](./LICENSE).
