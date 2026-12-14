# 2. The running system

<!-- nav:start -->
[← 1. What ARTEX is](01-what-artex-is.md) · [Contents](README.md#table-of-contents) · [3. How the parts work together →](03-how-the-parts-work-together.md)
<!-- nav:end -->

This chapter names the processes that are already running and the files they share. You need it when a task fails before it does any work, or when you change an environment variable. Chapter 3 is how those processes pass a tool call, a packet, and a finding between them.

The browser talks to one panel. The panel talks to PostgreSQL and, for each task, asks a runner to start a worker and an egress proxy. The worker is where agent commands run. The proxy is what decides whether those commands may open a connection.

## 2.1 The pieces

| Piece | What it is for you | Where to read on |
| --- | --- | --- |
| Panel (`artex`) | The console on port 8787 and the HTTP API. Holds the signing key and the key that seals secrets | [docs/OPS.md](../docs/OPS.md), [docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md) |
| PostgreSQL | The graphs, findings, settings, and sealed credentials. The only database | PostgreSQL 16 documentation. The bundled service is the Compose `postgres` container |
| Runner (`artex-runner`) | The only process that holds the engine socket. Creates and removes per-task containers | [docs/SANDBOX.md](../docs/SANDBOX.md) |
| Worker image | One container per task. Commands run here as a non-root user, with a read-only root filesystem and the task directory mounted as the workspace | [docs/SANDBOX.md](../docs/SANDBOX.md) |
| Egress proxy image | One proxy per task. Deny-by-default allowlist of approved domains and addresses. Writes an audit log the task overview can show | [docs/SANDBOX.md](../docs/SANDBOX.md) |
| Recording proxy | Compose publishes port 8788 on host loopback. Stores eligible HTTP exchanges when capture is on. Worker capture depends on the build and backend (section 2.2) | Chapter 3, Chapter 10, [docs/vulnerability-traffic-evidence.md](../docs/vulnerability-traffic-evidence.md) |
| Language model | Anthropic, OpenAI-compatible, Ollama, or a bearer-token Bedrock gateway. Configured in the console | The provider’s own API docs. Chapter 5 for the profile form |
| MCP servers | Extra tools, remote or local. Optional | Chapter 14, [docs/MCP-CONTAINERS.md](../docs/MCP-CONTAINERS.md), [docs/MCP_SERVER.md](../docs/MCP_SERVER.md) |

Since release 0.7.1 the per-task sandbox is the default (`ARTEX_SANDBOX=required`). The task-start check verifies runner and backend health. Missing worker or proxy images can pass that check and fail later, when the runner tries to create the containers. ARTEX does not fall back to local execution in required mode. `ARTEX_SANDBOX=off` is an explicit degraded mode: commands then run with the panel’s local executor, and the task event log records `sandbox=off`.

`docker-compose.sandbox.yml` is a compatibility file from before that default. Adding it does not change a current Compose stack. `docs/SANDBOX.md` remains the component description. Read it for the trust boundary, and treat the overlay filename as historical.

The panel does not mount the engine socket. The runner does. That split is the point of the sandbox: a prompt that convinces a worker to read a file can read the task workspace, and it cannot read `keys/` or the database.

## 2.2 Docker and Podman, where they differ

Docker and Podman share the same console, API, and task lifecycle for a given build. The command pairs below show the source-build Compose files. If you use published images or an overlay, keep the same files, project name, and rootless or rootful context you used for your deployment. For example, use `docker-compose.ghcr.yml` or `podman/compose.ghcr.yml` if that is the file your stack uses. The [Podman installation guide](../podman/INSTALL.md) covers the rootless lifecycle helpers. The [Podman deployment notes](../podman/README.md) cover the rootful helpers.

**Worker capture depends on the build.** The current Docker and Podman source builds support recording eligible worker HTTP and HTTPS exchanges. The published **0.7.1** images selected by default in the GHCR Compose files predate that feature. The Kubernetes backend also lacks worker capture. A decision on **Task egress** alone does not establish that **Traffic** has a copy. See [the capture limits](../docs/SANDBOX.md#traffic-capture-of-worker-commands).

**Logs for the panel**

```bash
# Docker
docker compose logs artex --tail 100
```

```bash
# Podman
podman compose --env-file .env -f podman/compose.yml logs artex --tail 100
```

The runner and the database have the same service names: `artex-runner` and `postgres`.

**An environment change**

Compose reads `.env` when it creates a container. Editing the file, or restarting a container, leaves the previous environment in place until that service is recreated.

```bash
# Docker — panel only, database and runner keep running
docker compose up -d --force-recreate --no-deps artex
```

```bash
# Podman
podman compose --env-file .env -f podman/compose.yml up -d --force-recreate --no-deps artex
```

`ARTEX_RUNNER_TOKEN` is on both the panel and the runner. After you change it, recreate both. `POSTGRES_PASSWORD` is a special case: recreating the database container does not change the password already stored in the data volume. Recreating the panel does change the password the panel uses to connect. The two have to match.

**The engine socket**

On Docker the runner mounts `/var/run/docker.sock` unless `ARTEX_DOCKER_SOCK` says otherwise. On Podman the Compose files have no default socket. `.env` must set `ARTEX_DOCKER_SOCK` to the socket you enabled (`/run/user/<uid>/podman/podman.sock` for a rootless user, `/run/podman/podman.sock` for rootful). The runner still sees that socket at `/var/run/docker.sock` inside its own container. It speaks the Docker-compatible API. You do not point ARTEX at a different product API.

**Task files on the host**

Task workspaces live under `data/tasks/<id>`. On Docker, with a native Linux bind mount, you can list that directory as the user who owns the checkout, subject to the permissions the server sets. On rootless Podman the worker’s user id is mapped into your subuid range. Listing or deleting those files from the host uses `podman unshare`, for example `podman unshare ls data/tasks`.

**SELinux**

The Podman Compose files label `data` and `skills` as shared (`:z`) and `keys` as private (`:Z`). `data` cannot be private: the runner bind-mounts task directories out of it, and a private label locks the worker out. On Docker with SELinux enforcing, the opt-in overlay is `docker-compose.selinux.yml`. The Podman files already carry their labels.

**Still in development — Podman task runs.** The operations the runner needs (creating a network, creating a read-only container, exec, DNS between containers on an internal network) have been checked against rootless Podman 6.1.4. The project docs do not yet record a full end-to-end task run on Podman. See the [Podman known gaps](../podman/README.md#known-gaps-under-podman) and Chapter 20 for deployment troubleshooting.

## 2.3 Ports you will use

| Port | Who listens | What you use it for |
| --- | --- | --- |
| 8787 | Panel | The console and the API. Bound to `127.0.0.1` unless `ARTEX_BIND_ADDR` says otherwise |
| 8788 | Recording proxy | Compose publishes the port on the host’s loopback interface. Inside the container the listener also serves the internal capture network. The standalone binary defaults to loopback |
| 5432 | PostgreSQL, inside the Compose network | The panel. You do not need to publish it to use the console |

The activity stream is same-origin on 8787. A reverse proxy in front of the panel must not buffer that stream. The nginx shape is in the README’s reverse-proxy section and in [docs/OPS.md](../docs/OPS.md).

## 2.4 Files that matter after install

| Path | What breaks if you lose it |
| --- | --- |
| `keys/jwt.key` | Existing sessions stop verifying. Everyone signs in again. Startup will not overwrite a key that is already there |
| `keys/secret.key`, or `ARTEX_SECRET_KEY` | Sealed values (model keys, MCP environment, task credentials, captured authorization headers) cannot be decrypted. The server refuses to start when sealed data exists and the key is missing or wrong |
| `data/` | Traffic bodies, transcripts, task workspaces, local archives. The database can be healthy while this disk is full |
| `skills/` | The skill files the panel loads. A GHCR install uses the skills baked into the image unless you mount a directory over `/app/skills` |
| `.env` or `config.json` | How the process finds PostgreSQL, the runner token, and the bind address. The database wins over the file for settings you edit in the console |

Back up the database and the key directory together. A database dump without the key directory cannot be read back into a working panel. `scripts/backup.sh` dumps the database. `scripts/backup.sh --with-data` also archives `data/`. The procedure and the restore command are in [docs/OPS.md](../docs/OPS.md).

Schema migrations are forward only. An older binary refuses a database that has a migration it does not ship. Take a dump before you upgrade if you may need the previous release.

## 2.5 Optional pieces you may not have enabled

Leave these off until a chapter tells you to turn them on.

| Piece | Off means | Turn it on when |
| --- | --- | --- |
| Shared browser | **Evidence → Browser** has no shared session to show. The seeded browser MCP is disabled by default | You need to inspect or take over a shared session. Chapter 10 explains the prerequisites |
| Ghidra sidecar | The `ghidra_*` tools report that the service is not configured | A task has a native binary to decompile. The overlay is `docker-compose.ghidra.yml`. The file is analyzed and never executed. [docs/ghidra.md](../docs/ghidra.md) |
| Egress guard | The per-task proxy is still the sandbox boundary. This extra guard is a host firewall in front of the panel network | You want a Linux host firewall that allows outbound panel traffic only toward in-scope names. Rootful only. [egress-guard/README.md](../egress-guard/README.md) |
| Kubernetes runner | The Docker or Podman runner is the path this guide’s procedures use | You are deploying the Helm chart in `deploy/helm/artex`. Chapter 19 notes what that chart still leaves unfinished |
| S3 task archives | Cold task packages stay on local disk | `data/` is filling with archives. [docs/task-archive-storage.md](../docs/task-archive-storage.md) |

## 2.6 What the image already contains

A current panel image includes a scanner toolchain, nuclei templates under `/opt/nuclei-templates`, and four wordlists under `/opt/wordlists` (`common.txt`, `api.txt`, `subdomains.txt`, `params.txt`). The same lists live in `wordlists/` in a checkout. Larger community lists are fetched on demand by `wordlists/fetch-seclists.sh`. The wordlist README describes the tiers.

The knowledge pack baked into the binary gives the agents stable identifiers from MITRE ATT&CK, the OWASP Web Security Testing Guide, and CWE. You do not edit it from the console. Licenses and regeneration are in [knowledge/README.md](../knowledge/README.md).

## 2.7 Accounts

The console has one operator account. The username is `ARTEX`. You set the password at first-time setup, before this guide begins. Sessions last seven days. **Sign out** revokes the current session. Changing the password revokes sessions as well.

**Still in development.** The API checks credentials against user records and ties each new session to its user. There is no screen for inviting other operators or attaching an identity provider. Chapter 19 records that limit. Until it lands, treat the panel as a single-operator console and protect the `ARTEX` password accordingly.

---

<!-- nav:start -->
[← 1. What ARTEX is](01-what-artex-is.md) · [Contents](README.md#table-of-contents) · [3. How the parts work together →](03-how-the-parts-work-together.md)
<!-- nav:end -->
