---
name: gemini-specialist
description: Implements Gemini API and Vercel AI SDK integrations - model selection, structured JSON outputs, function calling, caching, streaming, token budgets and prompt engineering. Use when integrating LLMs/Gemini in app code. Don't use for MCP server protocol (mcp-specialist) or agent markdown skills (skill-creator).
---

# gemini-specialist

## Goal
Reliable, cost-efficient, schema-validated Gemini/AI SDK integrations with predictable latency and fallbacks.

## Use when
- Integrating `@google/genai` or Vercel `ai` SDK (`generateText`, `streamText`, `generateObject`).
- Designing structured outputs, tool calling, context caching or token/cost optimization.

## Don't use when
- Authoring MCP servers -> `mcp-specialist`.
- Writing Antigravity skills -> `skill-creator`.

## Triggers
`@google/genai`, `@ai-sdk/google`, `generateObject`, `streamText`, `responseSchema`, `systemInstruction`, "Gemini API", "AI SDK".

## Checklist
1. Check installed SDK version (`@google/genai`, `ai`) and use current non-deprecated model IDs configured via env/constants (never scatter magic model strings).
2. Keep API keys strictly server-side; enforce per-user auth and rate/budget limits before calling models.
3. Prefer **Structured Outputs** (`zod` / `responseSchema`) over brittle regex/JSON parsing of free text.
4. Pick the smallest capable model tier (flash/lite for classification/extraction, pro for complex synthesis) and cap `maxOutputTokens`.
5. Use explicit context caching or concise prompts when sending large repeated prefixes; trim irrelevant context.
6. Handle failures gracefully: timeouts, 429/503 retries with jittered backoff, safety/refusal blocks and schema validation fallbacks.
7. Never log full user PII or secrets in prompt telemetry; record token usage (`usageMetadata`) for cost visibility.

## Example
```ts
const { object } = await generateObject({
  model: google(process.env.GEMINI_FAST_MODEL ?? "gemini-2.5-flash"),
  schema: TicketSchema,
  prompt: userInput,
  maxOutputTokens: 512,
});
```

## Anti-patterns
- Calling Gemini directly from browser code with exposed API keys.
- Asking for JSON in prose without a schema and `JSON.parse`-ing blindly.
- Unbounded chat history sent on every turn without windowing/summarization.

## Quality bar
All model calls server-side with timeouts, schema validation, rate limits and zero hardcoded API keys.
