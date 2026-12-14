# 19. Still in development

<!-- nav:start -->
[← 18. The HTTP API](18-the-http-api.md) · [Contents](README.md#table-of-contents) · [20. When something looks wrong →](20-when-something-looks-wrong.md)
<!-- nav:end -->

This chapter lists work this tree has started and not finished, work that is off by default because it is experimental, and documents whose filenames sound like features and are not. The Northwind path in Chapters 5 through 9 does not depend on anything in this list.

The source for “shipped in 0.7.1” versus “in this tree and not yet in a release” is [CHANGELOG.md](../CHANGELOG.md). The **Unreleased** section is part of the behavior this guide describes. When a release is cut, re-read that section. Items will move from here into the release notes.

## 19.1 Experimental, and off unless you opt in

**noa context compaction.** **System Settings → Experimental features.** Off, the built-in compactor runs. On, noa compresses context for the main agent, the planner, the worker, and chat, for runs that start after you save. If noa fails, the run falls back to the built-in compactor. Archives of the original context are under the data directory’s `noa` tree, owner-only. Leave it off until you have a reason to compare compaction, and treat the archives as sensitive. They contain prompts.

**RSI lessons.** `ARTEX_RSI_LESSONS` defaults to off. `shadow` selects evidence-gated lessons from closed tasks and logs what would have been shown. `inject` appends a code-owned block after the planner and worker prompts. Lesson status stays `candidate`. The block is framed as data. It does not edit the prompt you saved in **AI & Tools → Agent**. Extraction runs when a task reaches `done`, `failed`, or `timeout`, and you can re-run it with `POST /api/tasks/{id}/lessons/extract`. Read [docs/rsi-lessons.md](../docs/rsi-lessons.md) before you set `inject`.

**Harness changes that rewrite prompts, skills, or tool text from benchmark results are not built.** [RSI.md](../RSI.md) is the contract a future change would have to meet: held-out benchmarks, an owner approving each adoption, and no path that edits scope checks or the untrusted-output boundary. There is no switch that turns that loop on, because the loop is not in the product.

**Tamper hooks** on the capture proxy are opt-in with `ARTEX_TAMPER_HOOKS_ENABLED`. The API exists. The console does not offer them as a default card. [docs/traffic-tamper-hooks.md](../docs/traffic-tamper-hooks.md).

## 19.2 Present, and incomplete

**Proxy pool.** The API can store labelled proxy URLs (`/api/proxy-pool`) and activate one as the global proxy (`POST /api/proxy-pool/{id}/activate`). The unreleased changelog describes that as part 2 of a 4-part change. There is no **Proxy pool** page in the sidebar. Health fields on a row (`egress_ip`, `last_check_at`, `last_check_ok`) stay empty until a check exists. Use **System Settings → Global proxy** for the address you want today. Treat the pool API as unfinished operational surface: activating an entry does change the global proxy, and the surrounding workflow (a screen, a health check) is not in this tree as a finished feature.

**Accounts.** The API authenticates against the `users` table and checks that each current session belongs to the user named in its token. The web console still uses a read-only `ARTEX` username. There is no user administration or identity-provider setup in the sidebar. Chapter 16 covers account access.

**Traffic rewrite rules.** The capture proxy applies enabled rules. Creating them is `/api/traffic/rewrite-rules`. The management screen is not in the console. [docs/traffic-rewrite-rules.md](../docs/traffic-rewrite-rules.md) says so in its status section.

**Retarget** is an API (`POST /api/tasks/{id}/retarget`). The console has no retarget button. Extending time is a header button. Chapter 11.

**Company reattribution** is `POST /api/companies/reattribute`. The assets page does not expose it.

**Podman.** The project documents checks of the runner’s engine calls against Podman 6’s Docker-compatible API, but not a full end-to-end task run. Worker tmpfs mounts under Podman are mode-only. The Docker-oriented `install.sh` and `update.sh` can miss Podman when the Docker command or compatibility API does not report it as expected. Check the [Podman deployment notes](../podman/README.md#known-gaps-under-podman) for the socket and lifecycle procedure that applies to your installation.

**Kubernetes and Helm.** `ARTEX_RUNNER_BACKEND=kubernetes` and the chart under `deploy/helm/artex` are in this tree. The unreleased changelog says the chart’s remaining checks, the k3d end-to-end test, and the install docs follow in a separate change. This guide’s procedures are the Docker and Podman Compose path. Use the chart when you are ready to read the templates and supply the cluster CIDRs the runner requires. Do not expect this guide’s recreate commands to apply there.

**Task-scoped stdio MCP** runs on the Docker runner. The Kubernetes backend returns an error for that path and does not start the process on the panel. [docs/MCP-CONTAINERS.md](../docs/MCP-CONTAINERS.md).

**Chat bot transports.** Telegram is the inbound transport the console configures. Other chat products appear as outbound notification channels (Chapter 16), which do not accept `/task` or approval buttons.

## 19.3 Documents that are not unfinished features

[docs/bubblewrap-backend-plan.md](../docs/bubblewrap-backend-plan.md) records a decision: the container sandbox superseded a bubblewrap design. The filename remains so older links work. It is not a backend you can select.

`docker-compose.sandbox.yml` is a compatibility file. The sandbox is already the default. Adding the file does not enable an extra mode.

`docs/SANDBOX.md` describes the panel, the runner, the worker, and the egress proxy. Read it for the trust boundary. Where it still mentions the overlay as the way you turn the sandbox on, prefer the 0.7.1 behavior in the changelog and in Chapter 2: required is the default.

## 19.4 Known limits that are not scheduled work

These behave as designed in this tree, and they surprise people who meet them once.

The shared browser and Playwright on Linux run with `--no-sandbox`. Chapter 10.

A command the argv matcher cannot fully read, against a deny rule, becomes an approval that times out to deny. Chapter 8.

Images in rendered Markdown load only from this panel. Chapter 9.

DNS enrichment does not travel through the recording proxy. A global HTTP proxy does not hide those lookups. Chapter 11.

Web search leaves through its own path, not through the task egress proxy. Chapter 13.

An empty egress allowlist denies every worker connection. Chapter 8. That is the sandbox working.

## 19.5 How to tell a gap from a bug

If the changelog’s unreleased section or a doc’s status line describes the behavior, it belongs in this chapter. If a documented button is absent, check this list before you file it as a regression. If a documented button is present and does something else, that is a bug. Report it the way [CONTRIBUTING.md](../CONTRIBUTING.md) describes, and report a vulnerability in ARTEX itself the way [SECURITY.md](../SECURITY.md) describes, in private.

---

<!-- nav:start -->
[← 18. The HTTP API](18-the-http-api.md) · [Contents](README.md#table-of-contents) · [20. When something looks wrong →](20-when-something-looks-wrong.md)
<!-- nav:end -->
