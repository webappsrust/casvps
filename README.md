# CasVPS

[![CI](https://github.com/webappsrust/casvps/actions/workflows/ci.yml/badge.svg)](https://github.com/webappsrust/casvps/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/webappsrust/casvps)](https://github.com/webappsrust/casvps/releases)
[![License](https://img.shields.io/github/license/webappsrust/casvps)](LICENSE.md)
[![Documentation](https://img.shields.io/badge/documentation-MkDocs-blue)](https://github.com/webappsrust/casvps/tree/main/docs)

## About

CasVPS is a Linux-based virtualization management platform for homelabs and
larger server environments. It provides a browser interface and API for
managing virtual machines, containers, storage, networking, and the machines
that run them.

## Features

- Create and operate virtual machines and containers.
- Manage VM snapshots, guest images, virtual networks, storage, and backups.
- Review machine, cluster, workload, security, and service health.
- Operate multiple virtualization machines and manage workload placement.
- Create persistent developer workspaces from approved images, manage their
  lifecycle, and open terminal, VNC/KasmVNC, or web IDE consoles through the
  authenticated browser session.
- Review workspace image catalogs and registry sources; administer agents on
  remote machines that report metrics and perform signed, bounded workload
  operations.
- Use the browser interface, versioned API, or companion `casvps-cli` client.
- Connect optional identity providers and operational integrations.
- Use any of the six supported locales: English, Spanish, French, Arabic,
  German, and Italian.

## Production

CasVPS server machines are supported on Linux x86_64 and aarch64. They need
hardware virtualization support and access to `/dev/kvm` for KVM workloads.

### Docker Compose

The production Compose file publishes the web service on host port 8006,
forwarded to port 80 in the container. It also publishes DNS, DNS-over-TLS,
DHCP, and TFTP ports required by the enabled network services. The deployment
machine must run libvirt and grant the container's restricted service account access to its
socket; see the installation guide for the `LIBVIRT_GID` setup. It must also
provide a layer-2-capable deployment for directly connected DHCP clients, or a
DHCP relay for routed clients.

```bash
docker compose -f docker/docker-compose.yml up -d
```

Configuration and application data are stored in `volumes/config` and
`volumes/data`. Review the [installation guide](https://github.com/webappsrust/casvps/blob/main/docs/installation.md)
and [configuration reference](https://github.com/webappsrust/casvps/blob/main/docs/configuration.md)
before exposing the management service. For a single-container option that
bundles PostgreSQL, Valkey, Tor, and I2P, see the
[all-in-one installation guide](https://github.com/webappsrust/casvps/blob/main/docs/installation.md#all-in-one-container).

### Linux binary and system service

Download the server binary for the machine architecture from
[GitHub Releases](https://github.com/webappsrust/casvps/releases). Follow the
installation guide to install the binary and configure the supported Linux
service manager. The standalone server binds its configured listeners and
creates its runtime configuration and data on first start.

## Client

`casvps-cli` is the companion client for managing a CasVPS server. It supports
command-line operation and interactive terminal workflows; builds with the
optional `gui` feature provide the native client interface.

```bash
casvps-cli --help
```

See the [client guide](https://github.com/webappsrust/casvps/blob/main/docs/cli.md)
for installation, server discovery, configuration, authentication, and command usage. Client settings use each
platform's per-user configuration, data, cache, and log directories.

## Configuration

The server creates configuration and runtime state on first start. Docker
Compose mounts configuration at `volumes/config` and application data at
`volumes/data`. Keep these directories writable by the service, protect
`secrets.yml`, and include the data directory in the deployment's backup plan.

See the [configuration reference](https://github.com/webappsrust/casvps/blob/main/docs/configuration.md)
for listener, networking, database, and secret settings.

## API

The versioned API is rooted at `/api/{api_version}`. CasVPS-specific endpoints
manage workloads, storage, networks, monitoring, and server administration.
The documented Proxmox VE compatibility surface is rooted at `/api2/json`.

```bash
curl -q -LSsf https://YOUR_SERVER/server/healthz
curl -q -LSsf https://YOUR_SERVER/api/v1/server/healthz
```

Replace `YOUR_SERVER` with the server address. The browser API documentation is
available at `/server/docs/swagger`; see the
[API guide](https://github.com/webappsrust/casvps/blob/main/docs/api.md)
for route families and the authentication model.

## Other

- [Installation and deployment](https://github.com/webappsrust/casvps/blob/main/docs/installation.md)
- [Developer workspaces](https://github.com/webappsrust/casvps/blob/main/docs/workspaces.md)
- [Remote agent guide](https://github.com/webappsrust/casvps/blob/main/docs/agent.md)
- [Security guidance](https://github.com/webappsrust/casvps/blob/main/docs/security.md)
- [Integrations](https://github.com/webappsrust/casvps/blob/main/docs/integrations.md)
- [Translations](https://github.com/webappsrust/casvps/blob/main/docs/translating.md)
- [Development guide](https://github.com/webappsrust/casvps/blob/main/docs/development.md)

## Development

Development builds, tests, and linting run in the maintained Rust Docker
toolchain. Docker is required.

```bash
make help
make build
make test
```

The project uses `casjaysdev/rust:latest` and stores build output and Cargo
caches in a project-scoped temporary directory. Read the development guide in
the [development guide](https://github.com/webappsrust/casvps/blob/main/docs/development.md)
before running CI-equivalent checks.

## Disclaimer

This software is provided "as is" without warranty of any kind. Use it at your
own risk.

- **No warranty:** The authors are not responsible for damages, data loss, or
  other issues arising from use of this software.
- **Not professional advice:** This software does not provide legal, financial,
  medical, or other professional advice.
- **Third-party services:** External APIs and services are subject to their own
  terms of service.
- **Security:** The project follows security practices, but no software is
  guaranteed to be free of vulnerabilities.
- **Production use:** Evaluate the software thoroughly before deploying it in
  production. Virtualization management can affect machine availability and
  guest data; maintain independent backups and restrict access to trusted
  administrators.

By using this software, you acknowledge that you have read and understood this
disclaimer.

## License

MIT License. See [LICENSE.md](LICENSE.md).
