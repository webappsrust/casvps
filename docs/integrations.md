# Integrations

## Virtualization host

CasVPS requires a Linux host with QEMU/KVM and libvirt. Guests are isolated
workloads and remain untrusted inputs to the management plane.

## Proxmox-compatible clients

The compatibility API is rooted at `/api2/json`. Only the routes documented by
the live API description are part of the compatibility surface.

## External identity and security systems

IDEA.md describes optional LDAP, OIDC, SAML, and security event integrations.
An external identity assertion does not grant CasVPS administrator rights by
itself; CasVPS roles and permissions remain authoritative. Operators should
enable and configure integrations only after reviewing the trust and
availability requirements in the security guide.
