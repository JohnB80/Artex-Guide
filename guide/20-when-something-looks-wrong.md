# 20. When something looks wrong

<!-- nav:start -->
[← 19. Still in development](19-still-in-development.md) · [Contents](README.md#table-of-contents) · [21. Glossary →](21-glossary.md)
<!-- nav:end -->

Match the symptom, then the check. The commands assume the repository root and a source-build Compose deployment. Use the block for your engine, with the Compose files and overlays your stack was started with (Chapter 2).

## 20.1 The panel will not open

Confirm the process is up and read the last lines.

```bash
# Docker
docker compose ps
docker compose logs artex --tail 80
```

```bash
# Podman
podman compose --env-file .env -f podman/compose.yml ps
podman compose --env-file .env -f podman/compose.yml logs artex --tail 80
```

| Log or symptom | What to do |
| --- | --- |
| The isolation self-test failed, or a banner says the process is unisolated | The data, keys, or skills mount is writable by the agent user. On Docker Desktop that is the named-volume overlay in the README. On Podman, read the SELinux label notes in `podman/README.md`. Do not leave `ARTEX_ALLOW_UNISOLATED` set once the mount is fixed |
| Database connection refused, or a redacted DSN error | PostgreSQL is down, or `ARTEX_PG_*` does not match the password in the data volume. Chapter 2 |
| Sealed data cannot be decrypted | `keys/secret.key` is missing or is not the key that sealed this database. Restore the key. Recreating an empty `keys/` volume against an existing database will not start |
| Setup token prompt when you expected a password | Password was never set, or you are on a fresh database. The token is in the panel log from startup, and only while no password is set |
| Browser on another machine cannot connect | The bind address is still `127.0.0.1`. Chapter 17. Opening the port without a firewall is a separate decision |

`GET http://127.0.0.1:8787/api/ready` from the host tells you whether the process answers. `GET /api/health` with your token tells you the version.

## 20.2 A task will not start, or it pauses immediately

A 503 at task creation can mean the runner or its backend is unavailable. A missing worker or egress-proxy image shows up later, when the runner tries to create the container. Check the runner logs to tell the two apart.

```bash
# Docker
docker compose ps artex-runner
docker compose logs artex-runner --tail 80
docker image ls | grep artex
```

```bash
# Podman
podman compose --env-file .env -f podman/compose.yml ps artex-runner
podman compose --env-file .env -f podman/compose.yml logs artex-runner --tail 80
podman images | grep artex
```

The runner needs the worker and egress-proxy images (`artex-worker` and `artex-egress-proxy`). Starting only the long-running Compose services does not prepare those images. If you see `No such image`, use the `build-only` profile to build checkout images or pull published images, as documented in [INSTALL.md](../INSTALL.md) and the [Podman deployment notes](../podman/README.md).

On Podman, `ARTEX_DOCKER_SOCK` must be the socket you enabled, and the runner has to be recreated after you set it. A rootless session dies at logout unless lingering is on. `podman/README.md` has both steps. A full task run on Podman is still marked as not yet exercised (Chapter 19). If the images exist and the runner is healthy and the task still never executes, that gap is the context for the bug report.

To check the panel separately from the runner, use `/api/ready` and the panel logs from section 20.1. A ready panel does not prove the runner can create a worker. Keep the sandbox required while diagnosing the runner.

## 20.3 The worker runs and every connection fails

Open the task’s **Overview** egress card.

| Card says | Meaning |
| --- | --- |
| Allowlist empty | Approve the header banner’s rows, or link an operator-approved company and approve what is still pending. The next command is the one that can connect |
| The lab host is allowed, decisions say deny | The destination was outside the allowlist (another name, or an address the proxy refuses). Read the host on the decision |
| `resolve_failed` | The name was in scope, but DNS returned no usable address. The audit records this separately from a denial |
| `error` | The proxy recorded a connection error, such as a timeout or a refusal by the remote service |
| No decisions yet | The worker has not opened a proxied connection. Look at **Sessions** for a tool error that happened before the connect |
| Allow, and the tool still errors | The target refused, timed out, or the command never used the proxy. Raw scan modes that the bundled nmap wrapper does not implement are reported inconclusive. Rebuild the worker image if you are on a checkout that predates that wrapper and TCP connect scans show every port filtered |

A name the agent discovered is not on the allowlist until you approve it. That looks like a broken scanner. It is the scope brake.

## 20.4 The model never answers

**AI & Tools → LLM**, test the profile. Then read the task’s chain from the header.

| Result | What to do |
| --- | --- |
| Connection test refused because the address is private | Check the model endpoint rules in Chapter 5. Eligible private endpoints require an exact `host:port` entry and panel recreation; metadata and link-local addresses are not eligible |
| Test succeeds, the task still fails | The task chain points at a different profile, or the chain is exhausted. Save the chain again. Saving clears the exhausted state |
| The provider returns a policy refusal | Read the provider error and check the request against the provider’s usage policy. The refusal does not establish that the provider is down |
| Pool is off and the active profile is failing | Either enable **LLM Pool · Failover** or set a task chain with a backup. Chapter 17. They are different switches |
| Tokens climb and sessions stay empty of tool calls | The run is spending on planning. Open **LLM Recording** for that task and read one request. A constraint or a message (Chapter 7) is the correction. A budget (Chapter 17) is the cap |

## 20.5 Approvals never clear, or everything is auto-approved

Pending rows live on the task’s **Interception approval** tab and under **Guardrails → Approval Records**. A target wait is about five minutes, then the call is refused. Denying, or letting a deny-rule ask time out, refuses the call. The worker may pause after the same failure repeats. Send a message (Chapter 7) or change the command the goal is asking for.

If nothing ever asks, check Turbo on **Overview** and the posture banner. Turbo records decisions. It does not skip deny rules or persistent changes. If those still appear, Turbo is behaving as designed.

If a command you allowed yesterday now asks again, an argv allow may have stopped matching because the program is on the denylist that ignores stored allows, or the new command is not the same simple prefix. Read the pending card. Chapter 15.

## 20.6 Findings will not verify

Verification needs a bound proof or verification body, a proof level of at least 3, and quotes that appear in that body. Capture has to have been on when the exchange was recorded. A quote the agent paraphrased stays unverified. Chapter 9. Fix the evidence. Do not lower the check.

A report image that shows as text is an off-panel URL. The console will not fetch it. Chapter 9.

## 20.7 The disk is full

PostgreSQL and `data/` fill independently. Traffic blobs under `data/traffic`, transcripts, and task workspaces are the usual `data/` growth. Task archives can move to S3 (Chapter 17). Export any original exchanges you still need before clearing traffic. **Traffic retention** can limit future growth. Both manual deletion and age-based pruning preserve the evidence snapshots already bound to findings (Chapter 10).

Container logs for the Docker Compose services are capped. A host that is full for another reason will still stop the engine. Free space, then confirm `docker compose ps` or the Podman equivalent shows the panel, the database, and the runner running.

## 20.8 After an upgrade

Take a database dump and a copy of `keys/` before you upgrade. Migrations go forward only. An older binary will not start on a newer database. Restore the dump into an empty database and start the previous binary if you have to go back. [docs/OPS.md](../docs/OPS.md).

Recreate the runner and the worker images together with the panel. An old egress-proxy image ignores newer deny lists the runner passes in. The update script builds them. A manual update that only restarts the panel leaves the old sandbox images in place.

When upgrading from a version that kept the `ARTEX` password hash in settings, the panel moves that hash to the user record at startup. This normally requires no action. A conflicting password migration can invalidate older tokens. Password changes and key rotation can also end sessions early. Chapter 18 explains the limits of logout for legacy tokens. See the [account migration notes](../CHANGELOG.md) before a rollback.

## 20.9 Where to look, in order

1. The task header and the egress card.
2. **Sessions** for the words, **Broadcast** for the event line, **Interception approval** for a held call.
3. **Logs** for the panel, and the runner’s engine logs for container create failures.
4. **LLM Recording** for a turn that spent tokens and produced nothing you can use.
5. This chapter’s table, then Chapter 19 if the behavior is listed as unfinished.
6. [docs/OPS.md](../docs/OPS.md) for backup, restore, and the config snapshot line.

---

<!-- nav:start -->
[← 19. Still in development](19-still-in-development.md) · [Contents](README.md#table-of-contents) · [21. Glossary →](21-glossary.md)
<!-- nav:end -->
