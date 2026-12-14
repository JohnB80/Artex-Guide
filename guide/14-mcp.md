# 14. MCP

<!-- nav:start -->
[← 13. Agents, skills, and tools](13-agents-skills-and-tools.md) · [Contents](README.md#table-of-contents) · [15. Guardrails →](15-guardrails.md)
<!-- nav:end -->

MCP is how ARTEX gains tools that are not compiled into it, and how an external client can call ARTEX. This chapter is the operator’s view. The protocol itself is specified by the Model Context Protocol project. When you need message shapes, read that specification. When you need ARTEX’s flags, stay here.

## 14.1 Servers you attach

Open **AI & Tools → MCP**.

Each row is a server the agents may call. The seeded **browser** server is disabled until you enable it. A ScopeSentry placeholder may exist disabled, with an empty URL, so a fresh database has the row. Fill it in when you have an instance, or ignore it.

Transports:

| Transport | Use it for | Sandbox-required behavior |
| --- | --- | --- |
| HTTP (streamable HTTP) | A remote server that speaks the current stream | The client runs from the panel, with the existing URL checks |
| SSE | A legacy server. The event stream is usually `GET /sse` and JSON-RPC goes to `/message?sessionId=...`. Put `/sse` in the URL. Send `Authorization: Bearer` if the server requires it | Same as HTTP: remote client, not a local process |
| stdio | A local command whose stdin speaks MCP | The panel does not start the process. Task-scoped containers do, when a runner profile allows that image. [docs/MCP-CONTAINERS.md](../docs/MCP-CONTAINERS.md) |

Save the row, then **Refresh** to pull the tool list. Open the tools list to see what the server offered. Visibility controls which agents may see the server. Environment variables on the row are sealed at rest and shown masked.

Agent requests to create or edit a server require operator approval even in Turbo. A change you save yourself in the console takes effect without a second approval.

**Retry** appears when the page cannot load saved records or visibility settings. It requests those records again. **Refresh** asks the server for its tool list. A failed read can reflect a temporary problem loading the page.

### Task-scoped stdio containers

With the sandbox required, an administrator-owned runner profile names the image, the command, and the memory limit. The task reuses its workspace and its egress scope. The MCP process is a separate container from the worker’s shell. Pause, deletion, and a failed call clean those containers up. Kubernetes is not a backend for this path. The runner returns an error, and it does not fall back to starting the process on the panel.

An optional rea image recipe is in [docs/MCP-CONTAINERS.md](../docs/MCP-CONTAINERS.md). Build it on the same engine the runner uses. The `rea` skill assumes that server. Without the image and the profile, the skill has nothing to call. The agent is instructed to say so and continue with other tools.

### Ghidra

Ghidra is not an MCP server in the default stack. It is an optional HTTP sidecar, internal to Compose, with no host port. The tools are the built-in `ghidra_*` set. [docs/ghidra.md](../docs/ghidra.md) is the trust boundary and the troubleshooting list. If `ghidra_status` says the service is not configured, the sidecar overlay is not running. Enable `docker-compose.ghidra.yml` or leave the skill unused.

### GSC

The `gsc-sast` skill expects a GSC deployment you run, reached as an MCP server. The skill file names the image and the root allowlist. Add the server on this page the same way as any other HTTP MCP server, then refresh.

## 14.2 ARTEX as an MCP server

`cmd/artex-mcp-server` is a small stdio process an external MCP client (an IDE, another agent host) can launch. It calls your panel’s HTTP API with a bearer token.

| Variable | Required | Meaning |
| --- | --- | --- |
| `ARTEX_URL` | Yes | `http://` or `https://` base URL of the panel. Credentials inside the URL are rejected |
| `ARTEX_TOKEN` | Recommended | The operator JWT from Chapter 18. It is not written into logs |

Build:

```bash
go build -trimpath -o artex-mcp-server ./cmd/artex-mcp-server
```

Tools the client can call:

- Read: health, list and get tasks, list findings, task coverage, the coverage frontier, task egress, the task report
- Act: create a task, start a finding retest

Approvals are not exposed. The external client cannot click **Allow** through this server. You still approve in the console or through the chat bot. Redirects are refused so the bearer token cannot be sent to another origin. The tool list and the limits are in [docs/MCP_SERVER.md](../docs/MCP_SERVER.md).

There is also `cmd/artex-mcp-bridge` in the tree. Treat [docs/MCP_SERVER.md](../docs/MCP_SERVER.md) as the operator document for the stdio server above. If you wire a bridge, read that command’s source header and tests before you point it at a panel, and use a token you can revoke by signing out.

## 14.3 What to enable for Northwind

Nothing on this page is required for the assessment in Chapters 5 through 9. Add a server when a skill in Chapter 13 says the engagement needs it, refresh the tool list, and confirm the agent visibility. Then watch the first call in **Tool Execution** to see that it ran in the task you think it did.

---

<!-- nav:start -->
[← 13. Agents, skills, and tools](13-agents-skills-and-tools.md) · [Contents](README.md#table-of-contents) · [15. Guardrails →](15-guardrails.md)
<!-- nav:end -->
