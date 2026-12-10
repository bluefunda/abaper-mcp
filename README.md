# abaper-mcp

[![Go Reference](https://pkg.go.dev/badge/github.com/bluefunda/abaper-mcp.svg)](https://pkg.go.dev/github.com/bluefunda/abaper-mcp)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Go Report Card](https://goreportcard.com/badge/github.com/bluefunda/abaper-mcp)](https://goreportcard.com/report/github.com/bluefunda/abaper-mcp)

A [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server for SAP ABAP development. Connects AI assistants (Claude, Cursor, Windsurf) to live SAP systems via the ABAP Development Tools (ADT) REST API.

## How it works

```
AI assistant (Claude Code / Claude Desktop / Cursor / Windsurf)
  → MCP protocol (stdio or HTTP/SSE)
    → abaper-mcp  ← this repo
      → abaper REST API
        → SAP system (ADT)
```

`abaper-mcp` does not connect to SAP directly. All ADT calls are delegated to an `abaper` backend instance; configure its URL via `ABAPER_BACKEND_URL`.

## Quick start: Claude Code

One command installs the [abaper](https://github.com/bluefunda/bluefunda-ai/tree/main/abaper) CLI (the ADT
backend) and abaper-mcp, and registers them with [Claude Code](https://claude.com/claude-code) (macOS, Linux, WSL):

```bash
curl -fsSL https://raw.githubusercontent.com/bluefunda/abaper-mcp/main/install-claude-code.sh | sh
abaper system add --host https://my-sap:44300 -u USER -p PASS   # once, if you have no SAP system yet
```

Start Claude Code and run `/mcp`: the `abaper` server should be connected.

The script installs `abaper-mcp-local`, a launcher that Claude Code starts over stdio. It starts
`abaper serve --allow-static-sap` on `127.0.0.1:18080` with your active SAP system (unless a backend is already
running there), runs abaper-mcp against it, and stops the backend when Claude Code exits. The backend log is
`~/.abaper/abaper-mcp-serve.log`.

| Variable | Used by | Description |
|----------|---------|-------------|
| `ABAPER_INSTALL_DIR` | installer | Install directory (default: `/usr/local/bin` if writable, else `~/.local/bin`) |
| `ABAPER_MCP_VERSION` | installer | abaper-mcp version, e.g. `0.13.0` (default: latest release) |
| `ABAPER_MCP_NAME` / `ABAPER_MCP_SCOPE` | installer | Claude Code server name (default `abaper`) and scope (default `user`) |
| `ABAPER_SYSTEM` | launcher | SAP system name or ID (default: the active `abaper system`) |
| `ABAPER_LOCAL_PORT` | launcher | Backend port (default `18080`) |

Set launcher variables at registration, e.g. `claude mcp add --env ABAPER_SYSTEM=DEV abaper -- abaper-mcp-local`.

To wire it up by hand instead, run a backend yourself and point abaper-mcp at it:

```bash
abaper serve --allow-static-sap --port 8080
claude mcp add --env ABAPER_BACKEND_URL=http://localhost:8080 abaper -- abaper-mcp
```

## Installation

Download a binary (macOS, Linux, Windows; `.deb`, `.rpm`, `.apk`) from
[Releases](https://github.com/bluefunda/abaper-mcp/releases), or:

```bash
go install github.com/bluefunda/abaper-mcp@latest
```

Or build from source:

```bash
git clone https://github.com/bluefunda/abaper-mcp.git
cd abaper-mcp
make build
```

## Quick start: Claude Desktop

Add to your Claude Desktop config:

**macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`  
**Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "abaper": {
      "command": "/usr/local/bin/abaper-mcp",
      "env": {
        "ABAPER_BACKEND_URL": "http://localhost:8080"
      }
    }
  }
}
```

Restart Claude Desktop. The server starts automatically via stdio.

stdio mode is local and single-user and sends no SAP identity of its own: run an abaper backend with your own
SAP credentials, e.g. `abaper serve --allow-static-sap` (which uses your active `abaper` system and listens on
`127.0.0.1`).

See [`examples/`](examples/) for Claude Desktop, Cursor, and Docker Compose configs.

## Modes

Set via `ABAPER_MODE` env var:

| Mode | Transport | Use case |
|------|-----------|----------|
| `stdio` (default) | Standard I/O | Claude Desktop, Claude Code CLI |
| `sse` | HTTP/SSE on `:8015` | Orchestrators, programmatic access |

Any other value is refused at startup.

### SAP credentials are per user

In `sse` mode there is no shared SAP login. Each session's user (`X-BF-User-Id`, forwarded by cai-llm-router)
has their own SAP credentials fetched from cai-bff (`CAI_BFF_INTERNAL_URL`, authenticated with
`INTERNAL_SERVICE_SECRET`) and sent to the backend as `X-SAP-*` headers. A session without a user, or whose user
has not connected SAP, gets a tool error ("sign in and connect SAP in Settings") and never reaches SAP. The server
refuses to start in `sse` mode without `CAI_BFF_INTERNAL_URL` and `INTERNAL_SERVICE_SECRET`. abaper-mcp never reads
`SAP_HOST`/`SAP_USERNAME`/`SAP_PASSWORD`/`SAP_CLIENT`.

## Configuration

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `ABAPER_BACKEND_URL` | Yes | `http://localhost:8080` | abaper REST API base URL (reachable directly or via the abaper-bff gateway) |
| `ABAPER_TS_URL` | No | — | Deprecated alias for `ABAPER_BACKEND_URL` (still honored if `ABAPER_BACKEND_URL` is unset) |
| `ABAPER_MODE` | No | `stdio` | `stdio` or `sse` |
| `ABAPER_AUTH_TOKEN` | No | — | If set, SSE requests require `Authorization: Bearer <token>` (`/health` stays public) |
| `CAI_BFF_INTERNAL_URL` | `sse` only | — | cai-bff base URL for per-user SAP credential lookup. Required in `sse` mode; refused in `stdio` mode |
| `INTERNAL_SERVICE_SECRET` | `sse` only | — | Secret for cai-bff's internal endpoint (`X-Internal-Secret`). Required in `sse` mode; refused in `stdio` mode |
| `ABAPER_REQUIRE_PRINCIPAL` | No | `true` | SSE requests without a forwarded principal (`X-BF-User-Id` + `X-BF-Realm` from cai-llm-router) get 401. `false` accepts them, but their SAP tool calls still fail (no shared SAP identity). Every tool call is logged with the principal. |
| `S4_TEMPORAL_URL` | No | — | s4-temporal API URL; enables the `s4-*` batch tools when set |
| `S4_ALLOWED_SCRIPTS` | No | `minio-batch-all.sh,minio-batch-folder.sh,minio-batch-xml.sh` | Comma-separated allowlist of batch scripts `s4-batch-analyze` may run |
| `LOG_LEVEL` | No | `info` | `debug`, `info`, `warn`, `error` |
| `LOG_FORMAT` | No | `json` | `json` or `console` |

## MCP capabilities

### Tools

| Tool | Description |
|------|-------------|
| `get-object` | Retrieve source code for any ABAP object |
| `search-objects` | Search objects by pattern with wildcard support |
| `list-packages` | List all ABAP packages |
| `test-connection` | Verify connectivity to abaper |
| `create-object` | Create a new ABAP object with source |
| `update-object` | Update source code of an existing object |
| `activate-object` | Activate an ABAP object |
| `create-transport` | Create a Workbench transport request |
| `get_transport_request` | Read-only: a transport request's tasks and objects |
| `syntax-check` | Run ABAP syntax check |
| `run-unit-tests` | Execute ABAP Unit tests |
| `format-code` | Format ABAP source code |
| `analyze-s4-remediation` | Analyze S/4HANA compatibility issues |

### Resources

Access ABAP objects by URI:

```
abap://program/{name}
abap://class/{name}
abap://function/{group}/{name}
abap://interface/{name}
abap://table/{name}
abap://structure/{name}
abap://include/{name}
abap://packages
```

### Prompts

Pre-configured AI workflows:

| Prompt | Description |
|--------|-------------|
| `analyze-abap` | Code quality, performance, and security analysis |
| `review-abap` | Detailed code review with best practices |
| `optimize-abap` | Performance optimization suggestions |
| `document-abap` | Generate comprehensive documentation |
| `test-abap` | Generate ABAP Unit test code |
| `refactor-abap` | Refactoring suggestions with examples |
| `explain-abap` | Explain code in simple terms |

## Development

```bash
make build   # Build binary
make test    # Run tests
make fmt     # Format code
make lint    # Run golangci-lint
```

### Project structure

```
main.go                    # Entry point, mode routing
config.go                  # Config struct, validation
handlers.go                # Handlers struct (Config + APIClient)
tools.go                   # All MCP tool definitions and handlers
resources.go               # MCP resource templates
prompts.go                 # MCP prompt definitions
apiclient.go               # HTTP client for abaper REST API
s4_remediation.go          # S/4HANA compatibility analysis
internal/logger/           # Structured logging (zap)
examples/                  # Claude Desktop, Cursor, Docker configs
```

Everything is `package main`. Do not introduce sub-packages.

## License

Apache 2.0 — see [LICENSE](LICENSE).

Authored by Phani Puttabakula, open-sourced under Apache 2.0 by BlueFunda, Inc.
