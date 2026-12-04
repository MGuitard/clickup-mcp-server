# ClickUp MCP Server (`clickup-mcp-server`)

> For full architectural breakdowns, tool schemas, and directory maps, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## 1. Mental Model
`clickup-mcp-server` is a TypeScript Model Context Protocol server that exposes ClickUp API v2 capabilities (tasks, spaces, lists, custom fields, comments, and time tracking) to AI assistants via standardized MCP tool calls.

## 2. Key Entry Points
- `src/index.ts` — MCP server bootstrap and stdio transport initialization.
- `src/clickup-client/` — Axios HTTP wrapper managing ClickUp API tokens and error payloads.
- `src/tools/` — MCP tool implementations and JSON schema validators.
- `build/index.js` — Compiled runtime execution binary.

## 3. Hard Constraints & Gotchas
- **Stdio Integrity**: Never write arbitrary `console.log()` to stdout; stdio is reserved exclusively for JSON-RPC MCP messages. Use `console.error()` for diagnostics.
- **ClickUp Rate Limits**: ClickUp enforces 100 requests/min on personal tokens; ensure tool handlers handle 429 throttling gracefully.
- **Token Security**: `CLICKUP_API_TOKEN` must be supplied via process environment variables; never hardcode credentials.

## 4. Verification & Dev Commands
- Build project: `npm run build`
- Lint check: `npm run lint`
- Dev mode: `npm run dev`

## 5. Operational & Git Guidelines
- **Git Commit Standards**: Follow Conventional Commits (`<type>(<scope>): <description>`) and `[[tech-git-standards]]`.
- **Subagent Iteration Standard**: Autonomous tasks must follow `[[ops-subagent-iteration-loop]]`.
- **Branch Naming**: Feature branches must follow `feat/<task-id>-<description>` or `feat/<description>`.
- **Target Remote**: Default upstream remote origin is `git@github.com:MGuitard/clickup-mcp-server.git` on branch `main`.
