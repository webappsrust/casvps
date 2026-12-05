# Installation

## Linux server binary

CasVPS supports Linux x86_64 and aarch64 server hosts. The host must provide
QEMU/KVM, libvirt, and access to `/dev/kvm`.

Download the matching artifact from
[GitHub Releases](https://github.com/webappsrust/casvps/releases/latest):

| Architecture | Artifact |
|--------------|----------|
| x86_64 | `casvps-linux-amd64` |
| aarch64 | `casvps-linux-arm64` |

Install the x86_64 binary with:

```bash
curl -q -LSsf https://github.com/webappsrust/casvps/releases/latest/download/casvps-linux-amd64 \
  -o /usr/local/bin/casvps
chmod +x /usr/local/bin/casvps
```

Use the `casvps-linux-arm64` artifact for aarch64.

## Docker Compose

The production Compose definition is `docker/docker-compose.yml`:

```bash
docker compose -f docker/docker-compose.yml up -d
```

It publishes the application at `172.17.0.1:8006`, forwards to the container's
port 80, and requires the host's `/dev/kvm` device. Runtime configuration and
data are mounted under `volumes/` in the project directory.

Stop the service with `docker compose -f docker/docker-compose.yml down`.
