# 17. Configuration after install

<!-- nav:start -->
[← 16. Administration](16-administration.md) · [Contents](README.md#table-of-contents) · [18. The HTTP API →](18-the-http-api.md)
<!-- nav:end -->

This chapter is the settings that still change behavior after the panel is up. Database connection, bind address, sandbox mode, budgets, and the shared browser are process settings. They live in `.env` or `config.json` and take effect when the process starts. Console settings live in PostgreSQL and take effect as each page describes.

Precedence, backup, and key rotation are written up as operations in [docs/OPS.md](../docs/OPS.md). This chapter says what you change and what you should see. Recreate commands are in Chapter 2.

## 17.1 What the console owns

These are edited in the browser and stored in the database. A restart is not required unless the card says so.

| You want to | Where |
| --- | --- |
| Change model, key, or base URL | **AI & Tools → LLM**. Saving the active profile takes effect for later calls. In-flight calls finish on the provider they started with |
| Fail over when an unpinned agent’s profile is down | **AI & Tools → LLM**, the **LLM Pool · Failover** sheet. **Enable pool** is off by default. Off, only the active profile is used. On, an agent without a pinned model moves to the next config on balance, key, rate-limit, and service errors. **Also fall back when a pinned config fails** is a second switch, also off by default. Recover clears a tripped breaker |
| Retry policy | The retry panel on the same LLM page |
| Worker parallelism | **System Settings**, worker count. Tasks started after the save |
| Traffic capture and retention, global proxy, noise, constraints, noa, web search, Python, chat send key, DNSLog and SSRF verification | **System Settings**. Chapter 16 |
| Prompts, skills, tools, MCP | Chapters 13 and 14 |
| Rules and exemptions | Chapter 15 |
| Notification channels and the chat bot | Chapters 16 and 12 |

The task’s own chain (Chapter 6) is separate from the pool. The chain is that task’s ordered profiles, with optional worker rotation. The pool is the panel-level failover for agents that are not pinned. A content-policy refusal fails over along a task chain to the next profile. It does not, by itself, trip the pool’s health breaker.

## 17.2 What the process owns

The table covers both Compose settings and variables read by ARTEX processes. In Compose, `.env` supplies values for substitution. Each service definition determines which values reach the container. For example, the supplied panel service passes separate PostgreSQL fields and does not forward `ARTEX_PG_DSN` from `.env`. See the service definitions in [Docker Compose](https://github.com/BaaRai/ARTEX/blob/194bd10cc7b4669d9d6468367651219f160f54b1/docker-compose.yml) and `podman/compose.yml` (in the Podman-enabled application checkout).

A binary installation reads its process environment directly. Changes take effect when the affected process starts. For Compose this means recreating the affected services.

| Variable | Default in a normal install | What you change |
| --- | --- | --- |
| `ARTEX_BIND_ADDR` | `127.0.0.1` | Set `0.0.0.0` only when another machine must open the console, and put a firewall or a TLS proxy in front. The host mapping for port 8788 stays on loopback |
| `ARTEX_PG_*` or `ARTEX_PG_DSN` | The bundled database | Point at external PostgreSQL 16 or newer. There is no runtime switch. When present in the panel process environment, `ARTEX_PG_DSN` takes precedence over the parts. The parts percent-encode the password. A DSN leaves encoding to you |
| `ARTEX_SANDBOX` | `required` | `off` is the degraded mode. Tasks log `sandbox=off`. Leave `required` |
| `ARTEX_SANDBOX_INTERACTIVE_SHELL` | Unset, off | `1`, `true`, `on`, or `yes` lets agents with the interactive-shell switch open persistent shell sessions in the task worker. Never for the planner. Bash-only argv rules do not inspect what is typed into a session. Chapter 13 |
| `ARTEX_DOCKER_SOCK` | Docker: `/var/run/docker.sock`. Podman: none, you set it | The socket the runner mounts |
| `ARTEX_RUNNER_TOKEN` | Generated at install | Shared secret between panel and runner. Recreate both after a change |
| `ARTEX_LLM_PRIVATE_ENDPOINTS` | Empty | Comma-separated `host:port` exceptions for eligible private model servers. Does not allow metadata or link-local addresses. The built-in Ollama endpoint at `127.0.0.1:11434` is a separate exception |
| `ARTEX_NOTIFY_PRIVATE_ENDPOINTS` | Empty | Separate policy for notifications and the Telegram bridge. Protected management networks are blocked by default. See [SECURITY.md](../SECURITY.md#management-network-destinations) |
| `ARTEX_SHARED_BROWSER` | Off | `true` enables the live browser. Chapter 10 |
| `ARTEX_SHARED_BROWSER_LOCK_TIMEOUT` | `15m` | How long an idle take-over lasts |
| `ARTEX_NOISE_PROFILE` | Off | `quiet`, `balanced`, or `aggressive`. The **Target noise** card overrides this once you save it |
| `ARTEX_UNTRUSTED_BOUNDARY` | On | `0`, `false`, `off`, or `no` disables the framing around tool output. Leave it on |
| `ARTEX_TASK_BUDGET_TOKENS` and `ARTEX_TASK_BUDGET_TURNS` | Unset, unlimited | Cap the whole task. Below 50,000 tokens no worker starts. 50,000 to 70,000 typically allows one worker and then wrap-up. Pick well above 70,000 for a real exploration. `0` means unlimited |
| `ARTEX_INTENT_BUDGET_TOKENS` and `ARTEX_INTENT_BUDGET_TURNS` | Unset, unlimited | Cap one worker run |
| `ARTEX_DNS_RESOLVERS` | The system resolver | `off` disables DNS enrichment. A list restricts which resolvers are used |
| `ARTEX_TASK_DNS` | The engine’s resolver | Addresses the per-task egress proxy uses to resolve target names |
| `ARTEX_ARCHIVE_STORAGE` | Local disk | `s3` for cold task packages. [docs/task-archive-storage.md](../docs/task-archive-storage.md) |
| `ARTEX_GHIDRA_URL` | Unset | Set by the Ghidra overlay. [docs/ghidra.md](../docs/ghidra.md) |
| `ARTEX_TAMPER_HOOKS_ENABLED` | Off | Opt-in proxy hooks. [docs/traffic-tamper-hooks.md](../docs/traffic-tamper-hooks.md) |
| `ARTEX_TRUSTED_PROXIES` | Empty, trust nobody | Addresses of reverse proxies whose `X-Forwarded-For` you accept for login rate limits |
| `ARTEX_RSI_LESSONS` | Off | `shadow` or `inject`. Chapter 19 |
| Unisolated startup override (`ARTEX_ALLOW_UNISOLATED` or `-dev-insecure-no-isolation`) | Off | If active, the panel can start in a degraded state despite a failed isolation self-test. A banner identifies this state. See Chapter 16 for diagnosis |

`ARTEX_LLM_PROVIDER`, `ARTEX_LLM_MODEL`, `ARTEX_LLM_BASE_URL`, `ARTEX_LLM_API_KEY`, and `ARTEX_LLM_PROXY` seed a provider from the environment. The console profiles are the way you will edit this day to day. A profile saved in the console is checked against the same private-address rules as a connection test.

The startup log line `[config] snapshot` is the effective configuration with secrets redacted. When a variable seems ignored, read that line from the panel logs (Chapter 2) and confirm the process you recreated is the one you edited.

## 17.3 Budgets, in practice

Leave budgets unset while you are learning Northwind. Turn them on when a task should die spending rather than wander.

Near the reserve (the larger of 5% and 20,000 tokens, and 2 turns) the task wraps up: the planner writes a summary and a final judgment, and workers may only write back. Past the budget plus the reserve, the final judgment is skipped and the task ends timed out. Spend already recorded is restored after a restart, so a revived task that was already inside the reserve wraps up. It does not get a fresh worker budget.

Chat, goal decomposition, and side questions are not counted. The per-worker estimate starts from 50,000 tokens and 10 turns until a worker finishes in this process.

An operator resume from the console or the chat bot still works when you ask for it. Automatic revival from agent tools refuses a task that is timed out, settling, or budget-exhausted.

## 17.4 Keys

Two files, both outside the browsable data directory:

**`jwt.key`** signs session tokens. Replace it and every session dies. Startup will not overwrite an existing file.

**`secret.key`** (or `ARTEX_SECRET_KEY`) seals credentials. Startup will not overwrite it. If you lose it, sealed fields cannot be decrypted and the server refuses to start when those fields exist. Re-enter secrets in the console, or restore the key file. Rotation that re-encrypts in place is `artex -rotate-secrets` and `scripts/rotate-secrets.sh`. It also bumps the password version, which revokes sessions. Plan a short window. The procedure is in [docs/OPS.md](../docs/OPS.md).

## 17.5 Scanner user agent

`ARTEX_TARGET_USER_AGENT`, and the per-task opt-in described in [docs/scanner-user-agent.md](../docs/scanner-user-agent.md), adds a stable User-Agent so a defender can correlate your traffic with an approved assessment. Turn it on when the authorization asks for that attribution. It does not change scope.

## 17.6 A checklist before a real engagement

1. Isolation banner absent. Sandbox required. Runner up. Worker and egress-proxy images present.
2. Capture on. One tested model profile. Pool and task chain match the providers you are allowed to send target text to.
3. Company scope equals the written authorization. Task egress card matches it after you link the company. Unapproved discoveries left unapproved.
4. Turbo off until you have seen the approval path, then on only if the authorization allows unattended accepts.
5. Noise profile matches the rate the program asked for.
6. A backup of the database and of `keys/` from before the engagement, if you may need to roll back.

Chapter 18 is the same product from a shell, for the calls you will repeat.

---

<!-- nav:start -->
[← 16. Administration](16-administration.md) · [Contents](README.md#table-of-contents) · [18. The HTTP API →](18-the-http-api.md)
<!-- nav:end -->
