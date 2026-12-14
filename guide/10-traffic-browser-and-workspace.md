# 10. Traffic, the browser, and the workspace

<!-- nav:start -->
[← 9. Findings, evidence, and reports](09-findings-evidence-and-reports.md) · [Contents](README.md#table-of-contents) · [11. Assets, coverage, and sync →](11-assets-coverage-and-sync.md)
<!-- nav:end -->

This chapter is the evidence desk: the recording proxy, the optional shared browser, the files a task writes, and the two history pages that show commands and model calls. Northwind already needed capture. Here is the rest of what those pages do.

## 10.1 Traffic

Open **Traffic**. The page shows HTTP exchanges that ARTEX recorded or ingested. With capture on, eligible requests from WebFetch, HTTP tools configured for recording, and the shared browser can appear here. The browser extension and HAR import can also supply exchanges. The page can filter and mark exchanges the rewrite engine has changed.

With capture on, eligible worker HTTP and HTTPS exchanges can also appear here on supported builds (Chapter 2). **Task egress** shows connection decisions separately. HTTP enrichment uses a different path (Chapter 3). **Sessions** and **Tool Execution** hold the shell call and its result.

Open one exchange to read the request and the response. Replay sends the recorded method, URL, headers, and stored body again. Replay stays disabled while only a preview of the body is loaded. Wait until the full exchange is available.

Recorded bodies under `data/traffic` can fill the disk even when PostgreSQL has space. Task archives and traffic use separate storage. Moving archives to S3 (Chapter 17) leaves the traffic store in place.

**Deleting traffic** permanently removes the original exchanges. Clearing all traffic ignores the current filters. Export any originals you still need, especially exchanges you have yet to bind. Findings keep their bound evidence snapshots in a separate store, even after you clear Traffic.

**System Settings → Traffic retention** controls automatic expiry. The default of `0` keeps traffic indefinitely. With a positive value, ARTEX removes records older than that many days at startup and once an hour. **Prune now** uses the last saved window. Bound snapshots survive pruning too.

### Import and export

The Traffic page has **Import HAR** and **Export HAR**. **Captured from** and **Captured until** use your browser’s local time. Both bounds are inclusive and apply to the list, count, and HAR export.

The same operations are available through the API (`POST /api/traffic/import/har`, `GET /api/traffic/export/har`). The format and the limits are in [docs/traffic-har.md](../docs/traffic-har.md). Use HAR when another tool already recorded a session you want in the same store, or when you need to hand a session to a tool that reads HAR.

### The browser extension

For a target you must sign into yourself (a challenge page, an email code, a second factor), the extension in `extension/` captures the tab you are browsing.

1. Load the unpacked extension in Chrome or Edge (Developer Mode, **Load unpacked**, choose the `extension/` directory).
2. In the popup, set the ARTEX URL and a token, then **Start capture** on the tab.
3. Use the site. Text requests and responses are sent in batches to `POST /api/traffic/ingest`. Binary bodies such as images and fonts are skipped. Bodies are truncated at 256 KiB. A batch holds at most 50 entries.
4. **Stop** when you are done.

The captures land in the same traffic store as the proxy. They are still subject to the finding rules in Chapter 9: a quote has to match a stored body.

### Rewrite rules

Enabled rewrite rules change matching HTTP messages as they pass the capture proxy, on the request phase or the response phase. A rule that fails leaves the message unchanged. Rules are a convenience. They are not a security control.

The proxy applies them. The console does not yet have the management screen. Create, update, and toggle rules through `/api/traffic/rewrite-rules`. The field reference, priorities, and what is recorded on a bound snapshot are in [docs/traffic-rewrite-rules.md](../docs/traffic-rewrite-rules.md).

**Still in development.** That document’s status section says the rule-management web UI is not in this change. The API and the proxy behavior are present. Tamper hooks, a separate opt-in mechanism for small Go hooks on the proxy, are behind `ARTEX_TAMPER_HOOKS_ENABLED`. Their API is `/api/traffic/hooks`. Read [docs/traffic-tamper-hooks.md](../docs/traffic-tamper-hooks.md) before you enable them. Leave them off for Northwind.

SOCKS5 and transparent proxy modes are documented beside the rewrite guide: [docs/traffic-socks5.md](../docs/traffic-socks5.md), [docs/traffic-socks5-udp.md](../docs/traffic-socks5-udp.md), and [docs/traffic-transparent.md](../docs/traffic-transparent.md).

## 10.2 The shared browser

**Evidence → Browser** is the live view of the optional shared browser. Ordinary runs do not automatically start a browser: the seeded browser MCP is disabled by default.

**Adjust.** Set `ARTEX_SHARED_BROWSER=true` (or start the process with `-shared-browser`) and recreate the panel. The lock timeout is `ARTEX_SHARED_BROWSER_LOCK_TIMEOUT`, default `15m`.

When a human challenge appears, acting tools are refused and the agent asks you. **Take over**, complete the challenge in the view, and **Hand back**. The agent continues in the same tab. An idle lock expires on its own.

Profiles are isolated per task or chat session under the data directory’s `browser-profiles` tree. Traffic capture trusts ARTEX’s recording CA. Certificate verification is not disabled to make the browser work.

On Linux the shared browser runs Chromium with `--no-sandbox`, as Playwright does in this image. The image has no setuid sandbox helper, and the container’s default seccomp profile does not give the executor user namespaces. A bug in the renderer is contained by the container and by that user id, which can read task transcripts and workspaces. Open pages you are prepared to expose to that, and keep the image current. The README states this limit next to the feature. This guide repeats it because the button looks harmless.

The browser MCP profile is listed under **AI & Tools → MCP**. With capture on, ARTEX updates the seeded profile’s proxy configuration; an existing browser takes the change on restart. In required mode, a local stdio MCP server does not start as a process in the panel. Chapter 3 explains the shared browser’s separate requirements, and Chapter 14 covers task-scoped MCP containers.

The `playwright-cli` skill is the agent’s command-line driver for browser actions. It is listed in Chapter 13. It is subject to the same scope and approval brakes as any other command.

## 10.3 Workspace

**Workspace** is a file manager over the data directory the agents write. The task header opens `tasks/<id>`. A worker session opens that intent’s folder when it exists.

Open a file and the sheet has an editor and a **Preview** tab. Markdown is rendered. JSON, HTML, and XML are shown with line numbers. PNG, JPEG, GIF, WebP, BMP, ICO, and AVIF images are shown inline, up to 10 MiB, fetched through the download API. SVG is shown as source and is not rendered. Text over 200,000 characters or 5,000 lines is shown as plain text. Text past the server’s 2 MiB read limit shows its last 256 KB. Binary files offer a download.

You can create directories, upload, edit, and delete. The file manager excludes task archives, egress audit records, and the internal directories for the capture CA, traffic index, and traffic bodies. Treat edits as operator actions the next worker will read. Prefer a message on **Sessions** when you want the agent to change its own file. Edit the file when you are supplying an input (a wordlist snippet, a note) and the path is one the description already points at.

## 10.4 Tool execution

**Tool Execution** lists calls that have already run, with aggregate counts per tool. Use it to answer “did anyone run this?” after the session scrollback has moved on. It is a history. It does not approve the next call. Approvals stay on the interception pages.

## 10.5 LLM recording

**LLM Recording** shows model request and response bodies when recording is enabled: filter by session, model, or task, then open a record. Full-body recording is off by default. Token usage is still metered when it is off.

Records can contain target content and secrets that were in the prompt. Restrict who can open the panel. The LLM Recording page reads from PostgreSQL; session transcripts under `data/transcripts/` are a separate store. See Chapter 2 for backups.

Context telemetry for how large those prompts are getting is summarized in [docs/context-telemetry.md](../docs/context-telemetry.md). The experimental noa compactor, off by default, is Chapter 17 and Chapter 19.

---

<!-- nav:start -->
[← 9. Findings, evidence, and reports](09-findings-evidence-and-reports.md) · [Contents](README.md#table-of-contents) · [11. Assets, coverage, and sync →](11-assets-coverage-and-sync.md)
<!-- nav:end -->
