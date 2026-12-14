# Podman Containerfiles and Compose files

Podman-oriented copies of the image definitions and of the Compose files that
start them. Build context for the four ARTEX images is the **repository root**
(not this directory), so `COPY` paths match upstream. The egress guard is the
exception: its image is built from `../egress-guard`, because that is the context
its Dockerfile copies from.

| File | Image tag (local) | Upstream source |
| --- | --- | --- |
| `Containerfile` | `artex:local` | `../Dockerfile` |
| `Containerfile.runner` | `artex-runner:local` | `../Dockerfile.runner` |
| `Containerfile.worker` | `artex-worker:local` | `../Dockerfile.worker` |
| `Containerfile.egress-proxy` | `artex-egress-proxy:local` | `../Dockerfile.egress-proxy` |
| `compose.yml` | builds all four locally | `../docker-compose.yml` |
| `compose.ghcr.yml` | pulls the published GHCR images | `../docker-compose.ghcr.yml` |
| `compose.egress.yml` | `artex-egress-guard:local`, from `../egress-guard/Dockerfile` | `../docker-compose.egress.yml` |

## Build

```bash
# From the ARTEX repository root
podman build -f podman/Containerfile -t artex:local .
podman build -f podman/Containerfile.runner -t artex-runner:local .
podman build -f podman/Containerfile.worker -t artex-worker:local .
podman build -f podman/Containerfile.egress-proxy -t artex-egress-proxy:local .
```

On Apple Silicon, if the client does not inject `TARGETARCH`, force the Linux ARM
target (several stages otherwise default toward `amd64`):

```bash
podman build --platform linux/arm64 -f podman/Containerfile -t artex:local .
podman build --platform linux/arm64 -f podman/Containerfile.runner -t artex-runner:local .
podman build --platform linux/arm64 -f podman/Containerfile.worker -t artex-worker:local .
podman build --platform linux/arm64 -f podman/Containerfile.egress-proxy -t artex-egress-proxy:local .
```

Optional version labels (same as Compose/`install.sh`):

```bash
podman build -f podman/Containerfile -t artex:local \
  --build-arg ARTEX_VERSION="$(git describe --tags --always --dirty)" \
  --build-arg ARTEX_REVISION="$(git rev-parse HEAD)" \
  .
```

## Packages (AlmaLinux 10)

`podman` pulls in everything the stack needs except a compose provider, which
lives in EPEL. `epel-release` is in Alma's own `extras` repo, so both steps use
`dnf`:

```bash
sudo dnf install -y podman container-selinux git openssl
sudo dnf install -y epel-release
sudo dnf install -y podman-compose
```

| Package | Why |
| --- | --- |
| `podman` | The engine and its Docker-compatible API socket. |
| `container-selinux` | The `container_t`, `container_file_t` and `container_runtime_t` types the Compose files' `:z`, `:Z` and `label=type:` options rely on. |
| `netavark`, `aardvark-dns` | Container networking and the DNS that lets a worker resolve its egress proxy on the task's `internal` network. Installed as `podman` dependencies. |
| `crun`, `containers-common`, `fuse-overlayfs`, `passt`, `shadow-utils` | OCI runtime, registry/storage defaults, rootless storage, rootless networking, and the subuid/subgid ranges rootless containers map into. All `podman` dependencies. |
| `podman-compose` (EPEL) | The compose provider `podman compose` delegates to. |
| `git`, `openssl` | Cloning the repository and generating `ARTEX_RUNNER_TOKEN`. |

`podman-docker` is optional: it adds a `docker` command backed by Podman, but it
also makes `install.sh` and `update.sh` misdetect the engine (see "Known gaps"
below). The other provider Podman accepts is the `docker compose` plugin, which
Alma does not package; it comes from Docker's own repository or a GitHub release.
With neither installed, `podman compose` fails with
`looking up compose provider failed`.

## Run

Three things are needed before the first `up`:

1. **A compose provider**, from the package list above.
2. **The API socket.** The runner drives the engine through it:
   `systemctl --user enable --now podman.socket` for rootless, or
   `sudo systemctl enable --now podman.socket` for rootful. A rootless user
   session, and with it the whole stack, stops at logout unless lingering is on:
   `sudo loginctl enable-linger "$USER"`.
3. **`.env` in the repository root**, with `ARTEX_DOCKER_SOCK` pointing at that
   socket (`/run/user/<uid>/podman/podman.sock` rootless,
   `/run/podman/podman.sock` rootful) plus `POSTGRES_PASSWORD` and
   `ARTEX_RUNNER_TOKEN`. Unlike the Docker files, these Compose files have no
   socket default: there is no single correct path under Podman.

```bash
# From the ARTEX repository root
podman compose --env-file .env -f podman/compose.yml build
podman compose --env-file .env -f podman/compose.yml --profile build-only build
podman compose --env-file .env -f podman/compose.yml up -d
```

The `build-only` profile covers `artex-worker` and `artex-egress-proxy`, which
Compose never starts and the runner instantiates per task; without them the first
task fails with `No such image`. For the published images, swap in
`-f podman/compose.ghcr.yml` and use `--profile build-only pull`.

`podman-compose` 1.5 would otherwise put every service in one pod and collapse
`runner-net`. The files set `x-podman.docker_compose_compat` so each service stays
its own container. The Postgres image is spelled `docker.io/library/postgres` so
a non-interactive `up` is not stopped by Podman's short-name prompt.

The Compose files are wired to this directory's Containerfiles, set the project
name to `artex`, and resolve project paths against `../` (so `../data`, `../keys`
and `../skills` are the same directories the Docker files use).

## Changing `.env`

Compose reads `.env` when it creates a container. Editing the file, or restarting
a container, leaves the previous values in place.

`ARTEX_BIND_ADDR` is the host address port 8787 is published on. Recreate the
panel to move it. `--no-deps` leaves Postgres and the runner running. Port 8788
stays on `127.0.0.1`. With `0.0.0.0`, firewalld still drops inbound 8787 until
that port is opened.

```bash
podman compose --env-file .env -f podman/compose.yml up -d --force-recreate --no-deps artex
```

Other values the compose file passes into a service need the same recreate for
that service. LLM keys and `ARTEX_TRUSTED_PROXIES` are on `artex`.
`ARTEX_RUNNER_TOKEN` is on both the panel and the runner, so recreate
`artex-runner` as well. `ARTEX_DOCKER_SOCK` is the runner's socket mount. A plain
`up -d` also picks these changes up, and it restarts the whole stack.

`POSTGRES_PASSWORD` is the exception. Recreating Postgres does not change the
password already stored in the `artex_pgdata` volume. Recreating `artex` does
update the password the panel uses to connect, so the two have to match.

For the rootful overlay, add `-f podman/compose.egress.yml` and run the command
through `sudo podman compose`.

## Notes

- BuildKit-style syntax is kept (`# syntax=docker/dockerfile:1`,
  `FROM --platform=$BUILDPLATFORM`, `RUN --mount=type=cache`). Intended for
  Podman 6 / Buildah.
- Digests and stage body match the upstream Dockerfiles at conversion time unless
  a Podman-specific change is noted in a file header.
- **SELinux labels.** `../data` and `../skills` are mounted `:z` (shared) and
  `../keys` `:Z` (private). `../data` cannot be `:Z`: the runner mounts
  `data/tasks` and `data/egress-audit`, and each per-task worker gets a bind
  mount inside `data/tasks`, so a private label locks those containers out.
  Per-task directories created inside the `:z`-labelled tree inherit
  `container_file_t`, which is why the worker bind mounts the runner creates
  through the API need no label option of their own.
- **The runner's label type.** A rootless API socket under `XDG_RUNTIME_DIR` is
  labelled `user_tmp_t`, which `container_t` may not write, so every engine call
  fails with `permission denied`. The runner therefore runs as
  `label=type:container_runtime_t`, which is the type for container managers and
  keeps it confined; `label=disable` also works but drops confinement entirely.
- **Rootless file ownership.** The runner chowns task directories to uid 10001,
  which maps to a subuid on the host (for example 534288). Inspecting or deleting
  those files from the host needs `podman unshare`, e.g.
  `podman unshare rm -rf data/tasks/<id>`.
- The panel `Containerfile` is large (Playwright, bbot, nuclei templates). A
  small Podman Machine may OOM or run out of disk; raise VM memory/disk before
  a full panel build if needed.

## Egress guard

`compose.egress.yml` is an opt-in overlay, same as `docker-compose.egress.yml`.
It builds `../egress-guard/Dockerfile` as-is and runs that container in the host
network namespace with `NET_ADMIN` and `NET_RAW`. No Podman Containerfile is
needed: the image only installs dnsmasq, iptables and ipset.

It has to run **rootful**, and the rest of the stack has to run rootful with it.
The guard binds the bridge gateway (`172.31.250.1`) and matches forwarded packets
from `172.31.250.0/24`. Rootless bridges never appear on the host, and rootless
egress leaves through slirp, so those rules would match nothing.

```bash
sudo systemctl enable --now podman.socket
# ARTEX_DOCKER_SOCK=/run/podman/podman.sock in .env
./podman/run-rootful.sh
```

`./podman/stop-rootful.sh` removes the containers and networks and leaves images
and the database volume. `./podman/destroy-rootful.sh` also removes those.
Stopping the guard removes the rules. The same start, by hand:

```bash
sudo podman compose --env-file .env \
  -f podman/compose.yml -f podman/compose.egress.yml up -d
```

The entrypoint creates the `DOCKER-USER` chain when Docker has not. On Alma 10
with netavark, an iptables rule in `FORWARD` does filter rootful bridge egress,
and `container_t` is allowed to run iptables and ipset when the container holds
`NET_ADMIN`. A custom bridge gateway (`--gateway 172.31.250.1`) is accepted.
Stopping the service removes the rules.

## Known gaps under Podman

- **Worker tmpfs mounts are mode-only.** Podman's compat API rejects the tmpfs
  `uid=`/`gid=` options the worker spec used (`unknown mount option
  "uid=10001": invalid mount option`) and mounts every tmpfs `root:root`
  whatever the spec asks, so the mode is the only way to admit uid 10001.
  `sandbox/docker.go` detects Podman from `/version` and emits `mode=1777` for
  `/home/exec` and the pycache prefix there, keeping `uid=`/`gid=`/`mode=0700`
  on Docker. Inside the worker that grants nothing extra: it runs a single uid,
  drops all capabilities, sets no-new-privileges and has no setuid file. A full
  task run through the stack has not been exercised yet.
- **`install.sh` / `update.sh` do not detect Podman 6.** They match the engine on
  `docker version --format '{{.Server.Platform.Name}}'`, which the compat API
  answers with the host platform (for example `linux/amd64/almalinux-10.3`) and
  the `podman-docker` shim rejects outright. Detection falls back to
  `/var/run/docker.sock` and the scripts stop. Set `ARTEX_DOCKER_SOCK` by hand.
- The sandbox end-to-end tests (`ARTEX_SANDBOX_DOCKER_TEST=1`) hardcode
  `/var/run/docker.sock`, so they cannot target a rootless socket as written.

Verified working against the compat API (rootless Podman 6.1.4, cgroup v2,
SELinux enforcing): network create/inspect with `Internal` and labels, subnet and
gateway reporting for the proxy never-list, container create with
`ReadonlyRootfs`, `CapDrop`, `SecurityOpt`, `PidsLimit`, `Memory`, `NanoCpus`,
`NetworkMode` and `Binds`, exec with Docker's 8-byte stream framing, self-inspect
by hostname, mount-source reporting, DNS between containers on an `internal`
network, and `host.docker.internal:host-gateway`.

## Out of scope here

- `install.sh` / `update.sh` / `docker-compose*.yml` changes
- The remaining overlays: `docker-compose.sandbox.yml` (a no-op compatibility
  file since 0.7.1), `docker-compose.selinux.yml` (folded into the files above),
  `docker-compose.desktop.yml` (Docker Desktop only), and the independent
  `docker-compose.bench.yml` and `docker-compose.ghidra.yml`.
