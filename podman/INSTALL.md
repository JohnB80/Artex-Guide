# Install ARTEX with Podman

Step-by-step for a rootless Podman install on AlmaLinux 10. Every command is run
from the **repository root**, not from this directory. `install.sh` and
`update.sh` still target Docker; do not use them here.

The stack is PostgreSQL, the panel, and `artex-runner`. The runner starts a
worker and an egress proxy for each task. Compose builds those two images and
does not run them. The optional egress guard is a separate, rootful overlay at
the end.

Background on the SELinux labels, the socket mount, and the tmpfs workaround is
in [README.md](README.md).

## 1. Packages

```bash
sudo dnf install -y podman container-selinux git openssl
sudo dnf install -y epel-release
sudo dnf install -y podman-compose
```

`podman` pulls in `netavark`, `aardvark-dns`, `crun`, `passt`, and
`shadow-utils`. `podman-compose` is the provider `podman compose` calls. Without
it, `podman compose` fails with `looking up compose provider failed`.

Skip `podman-docker`. It provides a `docker` command that makes `install.sh`
misdetect the engine.

## 2. Checkout

```bash
git clone <this repository>
cd Artex-BaaRai
```

## 3. Engine socket

The runner controls Podman through the API socket. Rootless Podman does not
listen until the user socket is started:

```bash
systemctl --user enable --now podman.socket
```

The socket is `/run/user/$(id -u)/podman/podman.sock`. A rootless user session
ends at logout, and the containers with it, unless lingering is on:

```bash
sudo loginctl enable-linger "$USER"
```

## 4. Environment file

```bash
cp .env.example .env
chmod 600 .env
```

Set these three. Compose refuses to start if the password or the token is empty,
and there is no default socket path.

```bash
# replace the change-me value; quote the result if it contains # or $
openssl rand -base64 24
# paste into POSTGRES_PASSWORD=

openssl rand -hex 32
# paste into ARTEX_RUNNER_TOKEN=

# uncomment and set, for this user:
# ARTEX_DOCKER_SOCK=/run/user/$(id -u)/podman/podman.sock
```

`ARTEX_BIND_ADDR=127.0.0.1` publishes the UI on this machine only. To open it to
other machines on an internal network, set `ARTEX_BIND_ADDR=0.0.0.0` and allow
the port through firewalld (step 7). Port 8788, the recording proxy, stays on
`127.0.0.1` either way.

LLM keys can stay empty. The UI starts, and a provider can be added later under
Settings. Until one is set, model-driven tasks stay idle.

## 5. Build

The panel image is large (Playwright, bbot, nuclei templates). The first build
needs several gigabytes of disk and a long download.

```bash
podman compose --env-file .env -f podman/compose.yml build
podman compose --env-file .env -f podman/compose.yml --profile build-only build
```

The second command builds `artex-worker` and `artex-egress-proxy`. A task fails
with `No such image` if those two are missing. The same images, built without
Compose:

```bash
podman build -f podman/Containerfile -t artex:local .
podman build -f podman/Containerfile.runner -t artex-runner:local .
podman build -f podman/Containerfile.worker -t artex-worker:local .
podman build -f podman/Containerfile.egress-proxy -t artex-egress-proxy:local .
```

Postgres is not built. The first `up` pulls
`docker.io/library/postgres:16-alpine` at the digest pinned in `compose.yml`.

## 6. Start

```bash
./podman/run.sh
```

That script is rootless only. It checks `.env` and the user socket, builds
`artex-worker` and `artex-egress-proxy` when those images are missing, and
starts the stack. The same start, without those checks:

```bash
podman compose --env-file .env -f podman/compose.yml up -d
```

Compose creates three containers:

| Container | Role |
| --- | --- |
| `artex-postgres-1` | PostgreSQL. Data is in the `artex_pgdata` volume. |
| `artex-artex-runner-1` | Sandbox runner. The only container that mounts the Podman socket. |
| `artex-artex-1` | Panel and UI. |

```bash
podman compose --env-file .env -f podman/compose.yml ps
podman logs artex-artex-1
```

A healthy start logs `isolation self-test passed` and
`ARTEX_SANDBOX=required: connected to artex-runner`. The first start has no admin
password. The log prints a one-time setup token:

```bash
podman logs artex-artex-1 2>&1 | grep "Setup token"
```

Open `http://127.0.0.1:8787/setup`, enter that token, and set an admin password
of at least 12 characters.

From a different machine, SSH-forward the loopback port instead of changing the
bind address:

```bash
ssh -L 8787:127.0.0.1:8787 user@this-host
```

Then open `http://127.0.0.1:8787/setup` on the machine you are sitting at.

## 7. Reach the UI from another internal machine

Leave this out to keep the UI on this host. With `ARTEX_BIND_ADDR=0.0.0.0` in
`.env`, recreate the panel so the published port changes, then open the firewall.
firewalld's default zone has no ports open, so a listener on `0.0.0.0` is still
dropped.

```bash
podman compose --env-file .env -f podman/compose.yml up -d --force-recreate artex
sudo firewall-cmd --permanent --add-port=8787/tcp
sudo firewall-cmd --reload
```

Browse to `http://<this-host>:8787`, using this machine's address on the internal NIC.

## 8. Rebuild one image

Rebuild the image, then recreate the container that runs it. `up -d` alone can
leave the old container in place.

```bash
podman compose --env-file .env -f podman/compose.yml build artex
podman compose --env-file .env -f podman/compose.yml up -d --force-recreate --no-deps artex
```

| What changed | Build | Recreate |
| --- | --- | --- |
| Panel (`podman/Containerfile`, `web/`, `server/`) | `build artex` | `up -d --force-recreate --no-deps artex` |
| Runner (`podman/Containerfile.runner`, `sandbox/`, `cmd/artex-runner/`) | `build artex-runner` | `up -d --force-recreate --no-deps artex-runner` |
| Worker (`podman/Containerfile.worker`) | `--profile build-only build artex-worker` | none |
| Egress proxy (`podman/Containerfile.egress-proxy`) | `--profile build-only build artex-egress-proxy` | none |
| Postgres image digest | `podman pull docker.io/library/postgres:16-alpine@sha256:f2f98726820d0342055351c6e9d36e705f5bfffb3dd53ff556325114b08afb6d` | `up -d --force-recreate --no-deps postgres` |

Prefix every `build` and `up` with
`podman compose --env-file .env -f podman/compose.yml`.

The worker and the proxy are not Compose services that stay running. The runner
creates `artex-worker-<task>` and `artex-egress-<task>` on the next task. A task
that already has a worker keeps that container until the runner replaces it.

Recreating Postgres keeps the database. The data is the `artex_pgdata` volume,
which `up` does not delete. Changing `POSTGRES_PASSWORD` in `.env` does not
change the password inside an existing volume.

Equivalent image builds, if you would rather not go through Compose:

```bash
podman build -f podman/Containerfile.runner -t artex-runner:local .
podman compose --env-file .env -f podman/compose.yml up -d --force-recreate --no-deps artex-runner
```

## 9. Tear down

Stop the stack and remove its containers and networks. The database volume, the
images, and the host `data/` and `keys/` directories stay.

```bash
./podman/stop.sh
```

That removes Compose containers and also the per-task containers and networks
the runner created. The same Compose step, which does not see those task
containers, is:

```bash
podman compose --env-file .env -f podman/compose.yml down
```

`down` does not see task containers, or `egress-net` and `capture-net` while a
task proxy is still attached, because the runner created those attachments.
`stop.sh` removes those first, then runs `down`.

### Volume, images, and host files as well

```bash
./podman/destroy.sh
```

That does the tear down above, then deletes `artex_pgdata`, the local images,
the Postgres image, and `data/` and `keys/`. The next start is a new, empty
database. It leaves `.env` and any firewall port. The pieces of that, by hand:

### Database as well

`down -v` deletes `artex_pgdata`. The next start is a new, empty database. Admin
users, tasks, and stored secrets are gone. `keys/secret.key` from the old
database can no longer decrypt anything.

```bash
podman compose --env-file .env -f podman/compose.yml down -v
```

### Images as well

```bash
podman rmi localhost/artex:local localhost/artex-runner:local \
  localhost/artex-worker:local localhost/artex-egress-proxy:local
podman rmi docker.io/library/postgres:16-alpine
```

### Host files as well

`data/` holds task workspaces, transcripts, and the traffic index. `keys/` holds
`jwt.key` and `secret.key`. The runner chowns task directories to uid 10001
inside the container, which is a subuid on the host, so a normal `rm` hits
permission errors. `podman unshare` runs the remove in that mapping:

```bash
podman unshare rm -rf data keys
```

That does not remove `.env`. Delete `.env` separately when you want the
generated password and runner token gone.

### Firewall port

If step 7 opened 8787:

```bash
sudo firewall-cmd --permanent --remove-port=8787/tcp
sudo firewall-cmd --reload
```

## Optional: egress guard

`compose.egress.yml` is not part of the rootless scripts. The guard edits the
host firewall and binds the bridge gateway, so the whole stack has to be
rootful and `ARTEX_DOCKER_SOCK` has to be `/run/podman/podman.sock`. See
[README.md](README.md) before enabling it. Stop the rootless stack first; both
publish the same ports and share `data/` and `keys/`.

```bash
./podman/run-rootful.sh
./podman/stop-rootful.sh
./podman/destroy-rootful.sh
```

`run-rootful.sh` calls `sudo` and starts PostgreSQL, the panel, the runner, and
the guard. `stop-rootful.sh` removes containers and networks. The guard drops
its firewall rules when it is stopped. Images, the rootful database volume,
`data/`, and `keys/` stay. `destroy-rootful.sh` also deletes that volume, the
images (including the guard), and `data/` and `keys/`. It leaves those two
directories in place when a rootless stack still has containers or a database
volume. `.env` and any firewall port stay either way.

The same start, by hand:

```bash
sudo systemctl enable --now podman.socket
sudo podman compose --env-file .env \
  -f podman/compose.yml -f podman/compose.egress.yml up -d
```
