# Security model

CasVPS manages host-level virtualization, storage, networking, and security
controls. Treat this as privileged infrastructure software and restrict access
to trusted administrators.

## Trust boundaries

- Guests and their contents are untrusted and must not gain access to the host,
  management plane, other workloads, or cluster credentials.
- API callers and browser users receive only the permissions of their
  authenticated identity.
- Resource identifiers and request bodies are untrusted input; changing an ID
  must not grant access to another user's resources.
- External identity providers, image sources, update services, security feeds,
  cluster peers, and backup destinations may be unavailable or compromised.
- Security findings and logs may reveal infrastructure details and user
  activity; protect them as sensitive operational data.

## Exposure

Use a trusted network or a correctly configured TLS reverse proxy. Do not expose
the management interface directly to untrusted networks. Keep QEMU/KVM and
libvirt permissions scoped to the service and maintain independent backups.

## Health and API documentation

`/server/healthz` is a public health page. The JSON endpoint is
`/api/{api_version}/server/healthz`; it must expose only public-safe status
fields. Swagger documentation is available at `/server/docs/swagger`.

Report suspected vulnerabilities through the repository's GitHub security
reporting feature. Do not include credentials or private workload data in
public reports.
