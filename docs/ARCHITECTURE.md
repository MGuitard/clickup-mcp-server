# ClickUp MCP Server (`clickup-mcp-server`) — Architecture Reference

Comprehensive architectural guide, Model Context Protocol implementation models, and tool definitions for the ClickUp MCP Server.

---

## 1. System Overview & Strategic Purpose

* **What It Is:** An open-source and internal Model Context Protocol (MCP) server (`clickup-mcp-server` v1.12.0) written in TypeScript.
* **Business Role:** Provides a standardized, tool-based RPC interface for LLMs (Claude, Gemini, OpenClaw agents) to interact safely and deterministically with the ClickUp API v2.
* **Ecosystem Placement:** Executes as a stdio-based MCP process (or SSE daemon) connecting AI agents to ClickUp workspaces, tasks, custom fields, comments, and time tracking.

---

## 2. Core Architecture & Component Map

### 2.1 Server Core & Protocol Handlers (`src/`)
* **`src/index.ts`**: Server bootstrap initializing `@modelcontextprotocol/sdk`, registering available tools, resources, and error handlers over `StdioServerTransport`.
* **`src/clickup-client/`**: Axios-based HTTP client managing ClickUp API v2 request signing, authorization headers (`Authorization: Bearer <TOKEN>`), and rate limiting backoff.
* **`src/tools/`**: Declarative tool handlers exposing JSON schema parameters and executing corresponding ClickUp actions:
  * Task operations: create, update, delete, get, filter, and move.
  * Time tracking: log manual time, get tracked time entries.
  * Comments & attachments: post rich comments, inspect activity.
* **`src/resources/`**: MCP resource providers for workspaces, spaces, folders, and lists.

---

## 3. Directory Structure

```text
clickup-mcp-server/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml
│   │   └── feature_request.yml
│   └── PULL_REQUEST_TEMPLATE.md
├── build/                          # Compiled TypeScript output
├── docs/
│   └── ARCHITECTURE.md             # This architecture reference document
├── src/
│   ├── clickup-client/             # ClickUp API client & auth
│   ├── controllers/                # Request validation controllers
│   ├── resources/                  # MCP resource definitions
│   ├── routes/                     # Internal routing
│   ├── services/                   # Business logic & time tracking
│   ├── tools/                      # MCP tool definitions
│   └── index.ts                    # Server bootstrap
├── package.json                    # Dependencies & build scripts
├── tsconfig.json                   # TypeScript configuration
└── README.md                       # Comprehensive MCP setup guide
```
