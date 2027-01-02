# Ai Agent Tool Calling

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-operativegascalm%2Fai-agent-tool-calling-0A66C2?logo=github)](https://skills.sh/operativegascalm/ai-agent-tool-calling)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/operativegascalm/ai-agent-tool-calling)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/operativegascalm/ai-agent-tool-calling)

Production-ready AI coding agent skills for **Ai Agent Tool Calling** (`ai`, `claude`, `cursor`, `cursor-rules`, `gemini`, `langchain`, `llm`, `mcp`, `openai`, `python`, `rag`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add operativegascalm/ai-agent-tool-calling@ai -y
node .agents/skills/ai/scripts/check-ai.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add operativegascalm/ai-agent-tool-calling -y
node .agents/skills/ai/scripts/check-ai.mjs --json
```

## Included Skills (11)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`ai`](./skills/ai/SKILL.md)** | AI Engineering Core | [`check-ai.mjs`](./skills/ai/scripts/check-ai.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@ai -y` | Production AI engineering architecture covering provider-agnostic model routing, sliding-window circuit breakers, p... |
| 2 | **[`claude`](./skills/claude/SKILL.md)** | Frontier Model Providers | [`check-claude.mjs`](./skills/claude/scripts/check-claude.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@claude -y` | Production Claude Python architecture covering extended thinking budget configuration, preserving signed thinking b... |
| 3 | **[`cursor`](./skills/cursor/SKILL.md)** | AI Coding IDEs | [`check-cursor.mjs`](./skills/cursor/scripts/check-cursor.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@cursor -y` | Production Cursor IDE agent architecture covering glob-scoped .cursor/rules/*.mdc files, .cursorignore context budg... |
| 4 | **[`cursor-rules`](./skills/cursor-rules/SKILL.md)** | AI Coding IDEs | [`check-cursor-rules.mjs`](./skills/cursor-rules/scripts/check-cursor-rules.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@cursor-rules -y` | Production Cursor Rules engineering covering `.cursor/rules/*.mdc` frontmatter schemas, glob specificity, global ru... |
| 5 | **[`gemini`](./skills/gemini/SKILL.md)** | Frontier Model Providers | [`check-gemini.mjs`](./skills/gemini/scripts/check-gemini.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@gemini -y` | Production Google Gemini API architecture using the unified `@google/genai` SDK, strict JSON `responseSchema` enfor... |
| 6 | **[`langchain`](./skills/langchain/SKILL.md)** | LLM SDKs & Frameworks | [`check-langchain.mjs`](./skills/langchain/scripts/check-langchain.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@langchain -y` | Production LangChain Core (LCEL) architecture covering composable Runnable pipelines, `with_structured_output(inclu... |
| 7 | **[`llm`](./skills/llm/SKILL.md)** | AI Engineering Core | [`check-llm.mjs`](./skills/llm/scripts/check-llm.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@llm -y` | Production LLM engineering patterns covering golden evaluation datasets, exact schema conformance grading, grounded... |
| 8 | **[`mcp`](./skills/mcp/SKILL.md)** | Model Context Protocol | [`check-mcp.mjs`](./skills/mcp/scripts/check-mcp.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@mcp -y` | Production Model Context Protocol (MCP) client and transport patterns covering capability negotiation, stdio/Stream... |
| 9 | **[`openai`](./skills/openai/SKILL.md)** | Frontier Model Providers | [`check-openai.mjs`](./skills/openai/scripts/check-openai.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@openai -y` | Production OpenAI API architecture using the official Responses API, strict JSON Schema / Zod Structured Outputs, r... |
| 10 | **[`python`](./skills/python/SKILL.md)** | Python Backend Engineering | [`check-python.mjs`](./skills/python/scripts/check-python.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@python -y` | Production Python 3.12+ backend architecture covering structured `asyncio.TaskGroup` concurrency, `asyncio.timeout`... |
| 11 | **[`rag`](./skills/rag/SKILL.md)** | Retrieval & Agent Patterns | [`check-rag.mjs`](./skills/rag/scripts/check-rag.mjs) | `npx -y skills add operativegascalm/ai-agent-tool-calling@rag -y` | Production Retrieval-Augmented Generation (RAG) architecture covering structure-aware chunking, tenant ACL pre-filt... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/ai/scripts/check-ai.mjs --json
node skills/ai/scripts/check-ai.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
