---
name: mcp-specialist
description: Builds, configures and debugs Model Context Protocol (MCP) servers and Antigravity mcp_config.json integrations (stdio and streamable HTTP, OAuth/variables, tool schemas, security). Use when creating or wiring MCP servers. Don't use for Gemini model SDK calls (gemini-specialist) or general REST APIs (api-design-reviewer).
---

# mcp-specialist

## Goal
Small, focused, schema-strict MCP servers with safe credential handling and minimal tool-budget footprint.

## Use when
- Writing an MCP server (TypeScript `@modelcontextprotocol/sdk` or Python `mcp`).
- Configuring `mcp_config.json` (remote streamable HTTP, local stdio, OAuth or `variables`).
- Debugging tool schemas, transport errors or Antigravity's 20k customization token budget.

## Don't use when
- Calling Gemini API / AI SDK directly -> `gemini-specialist`.
- Designing product REST/GraphQL APIs -> `api-design-reviewer`.

## Triggers
`mcp_config.json`, `McpServer`, `StdioServerTransport`, `StreamableHTTPServerTransport`, "MCP server", "MCP tools".

## Checklist
1. **Tool budget**: keep exposed tools few and high-leverage (every tool schema consumes context); combine tiny CRUD variations via clean enum parameters when sensible.
2. **Strict schemas**: define zod/JSON schemas with concise descriptions and constraints; return structured errors with actionable hints (`isError: true`).
3. **Transports**: prefer streamable HTTP for remote servers; stdio for local CLI tools. Never write debug logs to `stdout` in stdio servers (use `stderr`).
4. **Antigravity config**: in plugins use `mcp_config.json` with `${PLUGIN_ROOT}`, `${PLUGIN_DATA}`, and `mcpServers.<name>.variables` for secrets (never hardcode keys). For OAuth allowlist `https://antigravity.google.com/oauth/callback`.
5. **Security**: validate all tool inputs, enforce least-privilege scopes, block path traversal / SSRF in file or fetch tools, set timeouts on outbound calls.
6. **Test**: exercise tools via MCP Inspector or headless client script before declaring ready.

## Example
```json
{
  "mcpServers": {
    "acme-api": {
      "url": "https://mcp.acme.example.com/mcp",
      "headers": { "Authorization": "Bearer ${ACME_TOKEN}" },
      "variables": [{ "name": "ACME_TOKEN", "title": "Acme API Token" }]
    }
  }
}
```

## Anti-patterns
- `console.log()` in a stdio MCP server (corrupts JSON-RPC framing).
- Exposing 40+ overlapping tools that exhaust the customization token budget.
- Returning giant raw payloads instead of summarized/paginated results.

## Quality bar
Server passes Inspector/client tool call test; zero secrets in repo; stderr-only logging for stdio; tight tool count.
