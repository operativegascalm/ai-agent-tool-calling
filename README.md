# Ai Agent Tool Calling

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-operativegascalm%2Fai-agent-tool-calling-0A66C2?logo=github)](https://skills.sh/operativegascalm/ai-agent-tool-calling)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/operativegascalm/ai-agent-tool-calling)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/operativegascalm/ai-agent-tool-calling)

Production-ready AI coding agent skills for **Ai Agent Tool Calling** (`ai`, `claude`, `openai`, `gemini`, `llm`, `mcp`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install

Install any individual skill with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx skills add operativegascalm/ai-agent-tool-calling@ai
```

Or install the complete repository pack:

```bash
npx skills add operativegascalm/ai-agent-tool-calling
npx skills add operativegascalm/ai-agent-tool-calling --skill ai --skill claude
```

## Included Skills (6)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`ai`](./skills/ai/SKILL.md)** | AI Engineering Core | [`check-ai.mjs`](./skills/ai/scripts/check-ai.mjs) | `npx skills add operativegascalm/ai-agent-tool-calling@ai` | Production AI engineering architecture covering provider-agnostic model routing, sliding-window circuit breakers, p... |
| 2 | **[`claude`](./skills/claude/SKILL.md)** | Frontier Model Providers | [`check-claude.mjs`](./skills/claude/scripts/check-claude.mjs) | `npx skills add operativegascalm/ai-agent-tool-calling@claude` | Production Claude Python architecture covering extended thinking budget configuration, preserving signed thinking b... |
| 3 | **[`openai`](./skills/openai/SKILL.md)** | Frontier Model Providers | [`check-openai.mjs`](./skills/openai/scripts/check-openai.mjs) | `npx skills add operativegascalm/ai-agent-tool-calling@openai` | Production OpenAI API architecture using the official Responses API, strict JSON Schema / Zod Structured Outputs, r... |
| 4 | **[`gemini`](./skills/gemini/SKILL.md)** | Frontier Model Providers | [`check-gemini.mjs`](./skills/gemini/scripts/check-gemini.mjs) | `npx skills add operativegascalm/ai-agent-tool-calling@gemini` | Production Google Gemini API architecture using the unified `@google/genai` SDK, strict JSON `responseSchema` enfor... |
| 5 | **[`llm`](./skills/llm/SKILL.md)** | AI Engineering Core | [`check-llm.mjs`](./skills/llm/scripts/check-llm.mjs) | `npx skills add operativegascalm/ai-agent-tool-calling@llm` | Production LLM engineering patterns covering golden evaluation datasets, exact schema conformance grading, grounded... |
| 6 | **[`mcp`](./skills/mcp/SKILL.md)** | Model Context Protocol | [`check-mcp.mjs`](./skills/mcp/scripts/check-mcp.mjs) | `npx skills add operativegascalm/ai-agent-tool-calling@mcp` | Production Model Context Protocol (MCP) client and transport patterns covering capability negotiation, stdio/Stream... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/ai/scripts/check-ai.mjs --json
node skills/ai/scripts/check-ai.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
