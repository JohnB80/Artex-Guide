# 16. Administration

<!-- nav:start -->
[← 15. Guardrails](15-guardrails.md) · [Contents](README.md#table-of-contents) · [17. Configuration after install →](17-configuration-after-install.md)
<!-- nav:end -->

This chapter is the rest of **Administration**: notifications, logs, and the settings that are neither models nor guardrails. Chat bot setup is Chapter 12. Configuration that lives in the environment rather than the database is Chapter 17.

## 16.1 Notifications

**Administration → Notifications** pushes finding events outward. Channels are separate from the inbound chat bot. You can notify with no bot, and you can run a bot that does not notify.

The page is a list of channels plus a delivery log. Create a channel, set its filter (which severities or statuses should emit), save, and use the channel’s test action. Deliveries that fail can be retried from the delivery list.

Channels this tree supports:

| Channel | What you paste | Notes |
| --- | --- | --- |
| Email | SMTP settings the form asks for | Credentials are sealed |
| Webhook | An HTTPS endpoint you control | The product’s SSRF checks apply to outbound calls |
| Telegram | Bot credentials for outbound messages | Outbound. The inbound command bot is the other page |
| Slack | An Incoming Webhook URL | Only `https://hooks.slack.com/services/…` and the GovSlack host are accepted. The URL is sealed and masked. Finding text is escaped. Digests stay under the size the changelog records (3,900 characters). Link unfurling is off. The form’s Slack steps are shown in every console language |
| Microsoft Teams | A Teams Workflows webhook URL for a channel or chat | The URL is a secret. Legacy Office 365 connector URLs are unsupported. A successful response confirms that Teams received the request. The workflow can still fail before delivery |
| Feishu, DingTalk, WeCom | The webhook material those products issue | Same sealing as the other channels |

A test that fails is reported on the channel. Fix the URL or the secret before you rely on the delivery log. The log is the record of what was sent after the test. A missing delivery is either a filter that excluded the finding or a failed send you can retry.

Notification text is an export of finding content. Point webhooks at endpoints that are allowed to see that content.

Notifications and the Telegram bridge have their own network policy. By default both refuse protected management-network destinations. Chapter 17 links to the policy.

## 16.2 Logs

**Logs** is the panel’s own log, with a filter and a live stream. Use it for startup failures, sandbox refusals, enrichment skips, and proxy errors. It is not the task activity feed. Task activity is the **Broadcast** tab. Tool calls are **Tool Execution**. Model calls are **LLM Recording**.

The setup token is not written into the log stream the API exposes. If you need the token on a fresh install, read the process output the way Chapter 2 shows (`docker compose logs` or the Podman equivalent) from the host, and only while no password is set. After setup, the token is cleared.

The supplied Docker and Podman Compose files request `json-file` log rotation for PostgreSQL, the panel, and the runner: up to three files of 10 MB per service. Check the effective log driver if your deployment overrides it. **Logs** in the console shows the panel log; the engine’s logs also include startup lines from before the HTTP server was ready.

## 16.3 System settings, the rest of the page

Chapter 5 and Chapter 10 already used traffic capture, the global proxy, noise, and worker concurrency. The remaining cards:

| Card | What saving does |
| --- | --- |
| **Automatic agent traffic binding** | On, agents bind captures as they go, and prompts grow. Off, binding is still possible from the agent’s tools. Applies to later runs |
| **Traffic retention** | `0` keeps recorded exchanges indefinitely. A positive number of days enables pruning at startup and hourly. **Prune now** applies the saved value. Bound finding snapshots survive (Chapter 10) |
| **DNSLog (Interactsh)** | Stores the integration settings. The token field shows **Configured** when a token is saved |
| **SSRF verification** | The saved setting applies globally to new runs, including those for other programs |
| **Operation constraint injection** | Two switches, planner and worker. On, the constraints you typed on the task are inserted into that role. Turn both on if you use constraints as policy |
| **Experimental features** | **noa context compaction**. Off by default. On, noa replaces the built-in compactor for the main agent, the planner, the worker, and chat, for runs started after the save. A failure falls back to the built-in compactor. Originals are archived under the data directory’s `noa` tree. Chapter 19 |
| **Web search** | Chapter 13 |
| **Custom scripts · Python interpreter** | The interpreter custom Python tools use. **Re-detect** after an image change |
| **Chat input send key binding** | How the chat box sends a message |

There is no database switcher in the console. PostgreSQL is chosen at startup. Chapter 17.

## 16.4 Password, theme, and the session

The account menu changes the password. You need the current password. A wrong current password keeps you signed in and refuses the change. A successful password change signs out all users because the password version is shared. Sign in again. The API details are in Chapter 18.

Theme is local to the browser: **Light**, **Dark**, or **System**.

Sign out revokes the session row. Closing the tab does not.

## 16.5 Who else can use this panel

The web console uses the `ARTEX` operator account. The API checks the named user’s record, but the console has no account-management page. Keep the operator password private. For someone who only needs status and approvals, Chapter 12 describes the chat bot’s allowlist.

**Still in development.** Tables for additional users and for identity-provider subjects exist. Nothing in the sidebar manages them. Chapter 19.

## 16.6 Health of the process

`GET /api/health` without a token returns a small `ok` flag. With a valid token it includes the service name, the version, and the build. The console’s about information reads that. `GET /api/ready` is the readiness probe. Use those from a monitor if you already run one. They do not replace the dashboard. The dashboard is the product’s view of tasks and findings. Health is the process’s view of itself.

If the startup isolation self-test fails, ARTEX refuses to start unless an explicit unisolated override is active. The isolation banner means the panel started in that degraded state. Read the failure reason in the startup log and repair the deployment using the [Docker Desktop notes](../ARTEX-README.md) or the [Podman deployment notes](../podman/README.md), as applicable. This startup check is distinct from the per-task runner health check.

---

<!-- nav:start -->
[← 15. Guardrails](15-guardrails.md) · [Contents](README.md#table-of-contents) · [17. Configuration after install →](17-configuration-after-install.md)
<!-- nav:end -->
