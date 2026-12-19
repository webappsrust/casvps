# CasVPS documentation

CasVPS manages Linux virtualization hosts and the virtual machines,
containers, storage, networks, and operations running on them. It provides a
browser interface, a native API, the documented Proxmox VE compatibility
surface, and a companion CLI for interactive and automated administration.

## Quick start

1. Install CasVPS on a supported Linux host or deploy the production container
   stack using [Installation](installation.md).
2. Open the setup URL printed on first start and use the one-time token from
   the interactive terminal to create the primary administrator.
3. Review listener, storage, and secret locations in
   [Configuration](configuration.md).
4. Install `casvps-cli` and run `casvps-cli --help` for terminal workflows.

## What CasVPS manages

- Virtual machines, containers, snapshots, images, and workload migration.
- Storage pools, volumes, scheduled backups, and restore points.
- Virtual networks, address allocation, DNS, DHCP, and PXE/TFTP services.
- Host and cluster health, monitoring, alerts, and operational schedules.
- Certificates, firewall and IP controls, security events, and compliance
  profiles.

The server runs on Linux hosts with QEMU/KVM and libvirt. Windows and macOS
are supported as guests where licensing and platform requirements permit.

## Guides

- [Installation](installation.md) — server, container, first-run setup, and
  companion CLI.
- [Configuration](configuration.md) — paths, precedence, environment
  variables, cluster behavior, and settings.
- [CLI](cli.md) — commands, TUI/GUI setup, authentication, and updates.
- [Agent](agent.md) — host enrollment, configuration, health reporting, and signed workload instructions.
- [API reference](api.md) — CasVPS REST routes and Proxmox compatibility.
- [Developer workspaces](workspaces.md) — approved image catalogs, persistent
  workspace lifecycle, local and remote console relays, and the authenticated
  web proxy.
- [Administrator guide](admin.md) — administration pages and operations.
- [Security](security.md) — authentication, security reporting, public
  endpoints, and the well-known namespace.
- [Integrations](integrations.md) — identity providers, protocol endpoints,
  and external services.
- [Development](development.md) — containerized builds, checks, and
  contribution workflow.
- [Translating](translating.md) — translation format, workflow, glossary,
  review, and credits.

## Runtime references

The running server exposes `/server/help`, `/server/docs/swagger`, and the
public health page at `/server/healthz`. These are route names, not links to
the ReadTheDocs host. Use the deployment's server address to open them.

## Project links

- [Source repository](https://github.com/webappsrust/casvps)
- [GitHub Releases](https://github.com/webappsrust/casvps/releases)
- [License](https://github.com/webappsrust/casvps/blob/main/LICENSE.md)
