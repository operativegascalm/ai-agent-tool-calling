# Ai Agent Tool Calling

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-operativegascalm%2Fai-agent-tool-calling-0A66C2?logo=github)](https://skills.sh/operativegascalm/ai-agent-tool-calling)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/operativegascalm/ai-agent-tool-calling)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/operativegascalm/ai-agent-tool-calling)

Production-ready AI coding agent skills for **Ai Agent Tool Calling** (`ai`, `claude`, `openai`, `gemini`, `llm`, `mcp`, `cursor`, `cursor-rules`, `rag`, `langchain`, `python`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add operativegascalm/ai-agent-tool-calling@ai -y && node .agents/skills/ai/scripts/check-ai.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add operativegascalm/ai-agent-tool-calling -y && node .agents/skills/ai/scripts/check-ai.mjs --json
npx -y skills add operativegascalm/ai-agent-tool-calling --skill ai --skill claude -y && node .agents/skills/ai/scripts/check-ai.mjs --json
```

## Included Skills (11)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`ai`](./skills/ai/SKILL.md)** | AI Engineering Core | [`check-ai.mjs`](./skills/ai/scripts/check-ai.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@ai -y && node .agents/skills/ai/scripts/check-ai.mjs --json` | Production AI engineering architecture covering provider-agnostic model routing, sliding-window circuit breakers, p... |
| 2 | **[`claude`](./skills/claude/SKILL.md)** | Frontier Model Providers | [`check-claude.mjs`](./skills/claude/scripts/check-claude.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@claude -y && node .agents/skills/claude/scripts/check-claude.mjs --json` | Production Claude Python architecture covering extended thinking budget configuration, preserving signed thinking b... |
| 3 | **[`openai`](./skills/openai/SKILL.md)** | Frontier Model Providers | [`check-openai.mjs`](./skills/openai/scripts/check-openai.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@openai -y && node .agents/skills/openai/scripts/check-openai.mjs --json` | Production OpenAI API architecture using the official Responses API, strict JSON Schema / Zod Structured Outputs, r... |
| 4 | **[`gemini`](./skills/gemini/SKILL.md)** | Frontier Model Providers | [`check-gemini.mjs`](./skills/gemini/scripts/check-gemini.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@gemini -y && node .agents/skills/gemini/scripts/check-gemini.mjs --json` | Production Google Gemini API architecture using the unified `@google/genai` SDK, strict JSON `responseSchema` enfor... |
| 5 | **[`llm`](./skills/llm/SKILL.md)** | AI Engineering Core | [`check-llm.mjs`](./skills/llm/scripts/check-llm.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@llm -y && node .agents/skills/llm/scripts/check-llm.mjs --json` | Production LLM engineering patterns covering golden evaluation datasets, exact schema conformance grading, grounded... |
| 6 | **[`mcp`](./skills/mcp/SKILL.md)** | Model Context Protocol | [`check-mcp.mjs`](./skills/mcp/scripts/check-mcp.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@mcp -y && node .agents/skills/mcp/scripts/check-mcp.mjs --json` | Production Model Context Protocol (MCP) client and transport patterns covering capability negotiation, stdio/Stream... |
| 7 | **[`cursor`](./skills/cursor/SKILL.md)** | AI Coding IDEs | [`check-cursor.mjs`](./skills/cursor/scripts/check-cursor.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@cursor -y && node .agents/skills/cursor/scripts/check-cursor.mjs --json` | Production Cursor IDE agent architecture covering glob-scoped .cursor/rules/*.mdc files, .cursorignore context budg... |
| 8 | **[`cursor-rules`](./skills/cursor-rules/SKILL.md)** | AI Coding IDEs | [`check-cursor-rules.mjs`](./skills/cursor-rules/scripts/check-cursor-rules.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@cursor-rules -y && node .agents/skills/cursor-rules/scripts/check-cursor-rules.mjs --json` | Production Cursor Rules engineering covering `.cursor/rules/*.mdc` frontmatter schemas, glob specificity, global ru... |
| 9 | **[`rag`](./skills/rag/SKILL.md)** | Retrieval & Agent Patterns | [`check-rag.mjs`](./skills/rag/scripts/check-rag.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@rag -y && node .agents/skills/rag/scripts/check-rag.mjs --json` | Production Retrieval-Augmented Generation (RAG) architecture covering structure-aware chunking, tenant ACL pre-filt... |
| 10 | **[`langchain`](./skills/langchain/SKILL.md)** | LLM SDKs & Frameworks | [`check-langchain.mjs`](./skills/langchain/scripts/check-langchain.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@langchain -y && node .agents/skills/langchain/scripts/check-langchain.mjs --json` | Production LangChain Core (LCEL) architecture covering composable Runnable pipelines, `with_structured_output(inclu... |
| 11 | **[`python`](./skills/python/SKILL.md)** | Python Backend Engineering | [`check-python.mjs`](./skills/python/scripts/check-python.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@python -y && node .agents/skills/python/scripts/check-python.mjs --json` | Production Python 3.12+ backend architecture covering structured `asyncio.TaskGroup` concurrency, `asyncio.timeout`... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/ai/scripts/check-ai.mjs --json
node skills/ai/scripts/check-ai.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
