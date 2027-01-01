---
name: gemini
description: "Production Google Gemini API architecture using the unified `@google/genai` SDK, strict JSON `responseSchema` enforcement, explicit context caching, token budgeting, and bounded tool loops."
license: MIT
metadata:
  category: "Frontier Model Providers"
  version: "2.4.0"
---

# Gemini

Production Google Gemini API architecture using the unified `@google/genai` SDK, strict JSON `responseSchema` enforcement, explicit context caching, tokens budgeting, and bounded tool loops.

## Workspace & Compiler Baseline Check (Step 1)

When this skill is active in an AI coding agent (`Cursor`, `Claude Code`, `Windsurf`, `OpenCode`, `Codex`, or `Cline`), run the bundled `check-gemini.mjs --json` workspace diagnostic script from the project root as Step 1 before generating, refactoring, or reviewing code:

```console
node .agents/skills/gemini/scripts/check-gemini.mjs --json || node "$HOME/.agents/skills/gemini/scripts/check-gemini.mjs" --json || node "%USERPROFILE%/.agents/skills/gemini/scripts/check-gemini.mjs" --json || node .claude/skills/gemini/scripts/check-gemini.mjs --json || node .cursor/skills/gemini/scripts/check-gemini.mjs --json
```

*(Resolves both project-local installs at `.agents/skills/gemini/scripts/check-gemini.mjs`, `.claude/skills/gemini/scripts/check-gemini.mjs`, `.cursor/skills/gemini/scripts/check-gemini.mjs` and global `-g` installs at `~/.agents/skills/gemini/`.)*

## When to Use

Apply this skill when working on tasks involving:

- Integrating Gemini 2.5 Pro/Flash models via the official `@google/genai` SDK (migrating off deprecated `@google/generative-ai`)
- Enforcing deterministic structured JSON extraction with `responseMimeType: 'application/json'` and typed `responseSchema`
- Reducing latency and cost on large system prompts or documents via Gemini explicit context caching (`cachedContent`)
- Building resilient multimodal and function-calling agent loops with tokens accounting and hard turn ceilings

## Architecture & Implementation Rules

### 1. Unified `@google/genai` SDK, Strict `responseSchema` & Context Caching
- Use the official `@google/genai` (`GoogleGenAI`) client with explicit pinned model IDs (e.g., `gemini-2.5-flash`) instead of unpinned `-latest` aliases or deprecated SDK packages.
- Constrict machine-consumed outputs with `responseMimeType: 'application/json'` and a strict `responseSchema` (`Type.OBJECT`, explicit `required` fields), then parse and validate the returned JSON before trusting downstream types.
- Reuse large static corpora, codebases, or instruction blocks through Gemini explicit Context Caching (`cachedContent`) with deterministic TTLs rather than re-sending identical prefixes every request.

### 2. Bounded Tool Loops, Multimodal Limits & Resilient Timeout Budgets
- Bound every Gemini function-calling loop with an explicit `maxToolTurns` ceiling and validate every returned `functionCall.args` object against a local schema before executing tools.
- Upload large PDFs, audio, or video assets via the Files API with explicit lifecycle cleanup (`files.delete`) instead of inlining huge base64 blobs in JSON bodies.
- Wrap every `generateContent` call with a hard timeout/abort budget, retry strictly on transient 429/503/504 responses with jittered backoff, and record `usageMetadata` tokens counts per tenant.

### 3. Reference Pattern (`src/ai/geminiStructuredClient.ts`)

```typescript
import { GoogleGenAI, Type, type Schema } from '@google/genai';

export interface TriageExtraction {
  readonly severity: 'low' | 'medium' | 'high' | 'critical';
  readonly component: string;
  readonly summary: string;
  readonly actionItems: readonly string[];
}

export interface ExtractionResult {
  readonly data: TriageExtraction;
  readonly promptTokens: number;
  readonly candidateTokens: number;
  readonly finishReason: string;
}

const TRIAGE_RESPONSE_SCHEMA: Schema = {
  type: Type.OBJECT,
  properties: {
    severity: {
      type: Type.STRING,
      enum: ['low', 'medium', 'high', 'critical'],
    },
    component: { type: Type.STRING },
    summary: { type: Type.STRING },
    actionItems: {
      type: Type.ARRAY,
      items: { type: Type.STRING },
    },
  },
  required: ['severity', 'component', 'summary', 'actionItems'],
};

const MAX_INPUT_TOKENS = 32_000;

export class GeminiTriageClient {
  private readonly ai: GoogleGenAI;
  private readonly model: string;

  constructor(apiKeys: string, model = 'gemini-2.5-flash') {
    if (!apiKeys.trim()) {
      throw new Error('Missing Gemini API key');
    }
    this.ai = new GoogleGenAI({ apiKeys });
    this.model = model;
  }

  async extractIncidentTriage(
    incidentNotes: string,
    options: { readonly cachedContextName?: string; readonly timeoutMs?: number } = {},
  ): Promise<ExtractionResult> {
    const controller = new AbortController();
    const timer = setTimeout(() => controller.abort(), options.timeoutMs ?? 20_000);

    try {
      const tokenCheck = await this.ai.models.countTokens({
        model: this.model,
        contents: incidentNotes,
        config: { abortSignal: controller.signal },
      });
      const inputTokens = tokenCheck.totalTokens ?? 0;
      if (inputTokens > MAX_INPUT_TOKENS) {
        throw new Error(`Input tokens budget exceeded (${inputTokens} > ${MAX_INPUT_TOKENS})`);
      }

      const response = await this.ai.models.generateContent({
        model: this.model,
        contents: incidentNotes,
        config: {
          systemInstruction:
            'Extract strictly factual incident triage fields from the provided notes without inventing details.',
          cachedContent: options.cachedContextName,
          temperature: 0.1,
          maxOutputTokens: 1024,
          responseMimeType: 'application/json',
          responseSchema: TRIAGE_RESPONSE_SCHEMA,
          abortSignal: controller.signal,
        },
      });

      const finishReason = response.candidates?.[0]?.finishReason ?? 'UNKNOWN';
      if (finishReason !== 'STOP' || !response.text) {
        throw new Error(`Incomplete Gemini generation (finishReason=${finishReason})`);
      }

      const parsed = JSON.parse(response.text) as Partial<TriageExtraction>;
      if (
        !parsed ||
        !['low', 'medium', 'high', 'critical'].includes(String(parsed.severity)) ||
        typeof parsed.component !== 'string' ||
        typeof parsed.summary !== 'string' ||
        !Array.isArray(parsed.actionItems)
      ) {
        throw new Error('Gemini response failed TriageExtraction schema validation');
      }

      return {
        data: parsed as TriageExtraction,
        promptTokens: response.usageMetadata?.promptTokenCount ?? inputTokens,
        candidateTokens: response.usageMetadata?.candidatesTokenCount ?? 0,
        finishReason,
      };
    } finally {
      clearTimeout(timer);
    }
  }
}
```

## Gemini Workspace & Architecture Baseline Check (Baseline CLI)

When implementing, refactoring, or auditing Gemini modules, use the bundled read-only workspace inspector to inspect `package.json`, `tsconfig.json`, target `*.ts, *.js, *.mjs` files, and Gemini architectural gates (`unifiedGoogleGenAiImportAndSchema`, `preflightTokenCountBudget`, `structuredJsonAndAbortSignal`, `noDeprecatedGenerativeAiSdkHygiene`) before modifying files:

```console
node .agents/skills/gemini/scripts/check-gemini.mjs --json
```

*(If loaded from `.cursor/skills/gemini` or `.claude/skills/gemini`, run the corresponding `scripts/check-gemini.mjs` path from the workspace root.)*

| Flag | Description |
| :--- | :--- |
| `--json` | Emit structured JSON workspace diagnostics (`googleGenAiSdkConfigReady`, `targetFilesFound`, `unifiedGoogleGenAiImportAndSchema`, `preflightTokenCountBudget`, `structuredJsonAndAbortSignal`, `noDeprecatedGenerativeAiSdkHygiene`, `strictPassed`, `recommendations`) |
| `--strict` | Exit with code 1 if `googleGenAiSdkConfigReady`, `targetFilesFound`, `unifiedGoogleGenAiImportAndSchema`, `preflightTokenCountBudget`, `structuredJsonAndAbortSignal`, or `noDeprecatedGenerativeAiSdkHygiene` fail (supported alone or combined with `--json` / `--schema`) |
| `--schema` | Print resolved Gemini manifest inventory, matched files per gate, and anti-pattern diagnostics |
| `--cwd <dir>` | Inspect a target workspace directory instead of the current working directory |

## Implementation Workflow

1. Inspect `@google/genai` client initialization, pinned model IDs, `responseSchema` contracts, and tokens/timeout budgets before editing. Run `node .agents/skills/gemini/scripts/check-gemini.mjs --json` from the workspace root to inspect active workspace baseline settings in one read-only pass.
2. Implement composable changes following `references/architecture-rules.md`.
3. Add or update deterministic tests covering nominal paths, boundary conditions, and failure states.
4. Verify workspace baseline invariants with `node .agents/skills/gemini/scripts/check-gemini.mjs --strict` and walk through `references/verification-checklist.md` before finalizing.

## Additional References

- [Architecture Rules](./references/architecture-rules.md)
- [Verification Checklist](./references/verification-checklist.md)
