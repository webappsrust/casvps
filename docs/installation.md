# Installation

CasVPS server hosts are Linux AMD64 and ARM64 systems with QEMU/KVM and
libvirt. KVM workloads require hardware virtualization and access to
`/dev/kvm`. Windows and macOS may be guest operating systems where their
licensing and platform requirements permit; they are not supported server
hosts.

## Docker Compose

The production Compose file is `docker/docker-compose.yml`. It publishes the
web listener on `172.17.0.1:8006` to container port `80`, and publishes the
guest network services on their protocol ports: DNS UDP/TCP 53, DNS-over-TLS
TCP 853, DHCP UDP 67, and TFTP UDP 69 plus UDP 40000–40099. It also passes
`/dev/kvm` into the container. Docker port publication does not carry layer-2
DHCP broadcasts; directly connected clients need a layer-2-capable deployment,
and routed clients need a DHCP relay.

Keep runtime data outside the source checkout. The Compose file's relative
volume paths resolve to `../volumes` relative to its project directory. One
way to place them under a persistent deployment directory is:

```sh
DEPLOY_DIR=/var/lib/casvps
mkdir -p "$DEPLOY_DIR/compose" "$DEPLOY_DIR/volumes/config" "$DEPLOY_DIR/volumes/data"
cp docker/docker-compose.yml "$DEPLOY_DIR/compose/docker-compose.yml"
docker compose --project-directory "$DEPLOY_DIR/compose" \
  -f "$DEPLOY_DIR/compose/docker-compose.yml" up -d
```

With `compose/` below `DEPLOY_DIR`, the configured `../volumes` binds resolve
to `DEPLOY_DIR/volumes`. Keep that directory persistent and protected, and
include it in the backup plan. The web listener is bound to the Docker bridge;
use a trusted reverse proxy to expose it to clients. To stop the installation,
run `docker compose` with the same `--project-directory` and `-f` options and
replace `up -d` with `down`.

## Linux server binary

Download the matching server binary and checksum manifest from
[GitHub Releases](https://github.com/webappsrust/casvps/releases):

| Host architecture | Server artifact |
|-------------------|-----------------|
| AMD64 / x86_64 | `casvps-linux-amd64` |
| ARM64 / aarch64 | `casvps-linux-arm64` |

Verify the downloaded release against its published `sha256.txt` before
installation. For AMD64, the service installation is:

```sh
sudo install -m 0755 casvps-linux-amd64 /usr/local/bin/casvps
sudo casvps --service --install
sudo systemctl enable --now casvps
```

Use the ARM64 artifact on aarch64. The service installation performs the
required privileged setup; the server binds configured listeners before
dropping privileges to its service identity. For a foreground user-mode run,
execute the binary as the intended service user without `--service`; the
native default listener is selected in the `64000–64999` range. The container
default is port `80`. `PORT`, `LISTEN`, or command-line listener options can
override these defaults. See [Configuration](configuration.md) for paths and
precedence.

## First start and administrator setup

The server starts with default configuration and serves public pages, health,
and API documentation before administrator setup is complete. On first run,
it prints the setup URL. The one-time setup token is shown only on an
interactive operator terminal; it is never written to logs or captured by a
service manager. Use that token to open `/server/{admin_path}/setup`, create
the primary administrator, and finish the setup steps. The default admin path
is `/server/administration` unless configured otherwise.

If startup has no secure interactive terminal, the setup token remains
pending as a hash. A root operator can rotate it later using
`casvps --maintenance setup-token` from an interactive terminal. Do not put
the token in command-line arguments, logs, environment dumps, or URLs.

## Companion CLI

The required client binary is `casvps-cli`; release builds publish it for
Linux, macOS, Windows, and FreeBSD architectures listed in the release
manifest. Install the platform-matching CLI from
[GitHub Releases](https://github.com/webappsrust/casvps/releases). On first
interactive run, it discovers the server when possible and otherwise opens
its built-in setup wizard. See [CLI reference](cli.md) for login, commands,
configuration, and updates.

## Backups and upgrades

Keep configuration, data, and backups on persistent storage. Protect
`server.yml`, `server.d/`, `secrets.yml`, the database, TLS material, and
backup files according to [Security](security.md). Before an upgrade, retain
a verified backup and review the release notes. The server and CLI verify
published SHA-256 checksums before applying updates.
