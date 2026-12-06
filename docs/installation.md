# Installation

CasVPS server hosts are supported on Linux x86_64 and aarch64 systems. KVM
workloads require hardware virtualization, QEMU/KVM, libvirt, and access to
`/dev/kvm`. Windows and macOS are supported guest operating systems where
licensing and platform requirements permit; they are not server hosts.

## Docker Compose

The production Compose definition is `docker/docker-compose.yml`:

```bash
docker compose -f docker/docker-compose.yml up -d
```

The web service is published at `172.17.0.1:8006` and forwarded to port 80 in
the container. Compose also publishes DNS over UDP/TCP 53, DNS-over-TLS over
TCP 853, DHCP over UDP 67, and TFTP over UDP 69 and UDP 40000–40099. Docker
port publication does not carry layer-2 DHCP broadcasts; directly connected
clients need a layer-2-capable deployment, and routed clients need a DHCP
relay.

Runtime configuration and data are mounted under `volumes/config` and
`volumes/data` in the project directory. Keep both paths persistent and
protected, and include the data path in the backup plan.

```bash
docker compose -f docker/docker-compose.yml down
```

## Linux server binary

Download the server artifact matching the host architecture from
[GitHub Releases](https://github.com/webappsrust/casvps/releases):

| Host architecture | Artifact |
|-------------------|----------|
| x86_64 | `casvps-linux-amd64` |
| aarch64 | `casvps-linux-arm64` |

For x86_64, install the binary and create the system service:

```bash
curl -q -LSsf https://github.com/webappsrust/casvps/releases/latest/download/casvps-linux-amd64 \
  -o /usr/local/bin/casvps
chmod 0755 /usr/local/bin/casvps
sudo casvps --service --install
sudo systemctl enable --now casvps
```

Use the `casvps-linux-arm64` artifact on aarch64. Service installation
performs the privileged setup once; the service runs under its dedicated
identity after the required setup and listener binding. For a foreground
user-mode run, start the binary without `--service`; the default listener is
an available port in `64000–64999`. In an application container, the default
listener is port 80. A configured or environment-supplied listener overrides
the default.

On first start, follow the setup instructions printed by the server. The
one-time setup token is shown only during initial setup; save it securely and
use the browser setup flow to create the first administrator.

See [configuration](configuration.md) for listener, data, and secret handling.
