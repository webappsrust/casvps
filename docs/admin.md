# Administrator guide

The web interface provides server-wide administration. Its configured path is
`/server/{admin_path}`; the default is `/server/administration`. Use the
configured path in links and reverse-proxy rules. Unauthenticated requests to
an admin page go to `/server/auth/login`. Admin pages use an admin session;
mutating forms are ordinary URL-encoded POSTs protected by CSRF and return
`303` to the owning page. JavaScript is not required.

The admin path is a single segment with 2–32 lowercase letters, digits, or
internal hyphens. Leading and trailing hyphens and reserved route names are
rejected. Invalid values loaded from configuration fall back to
`administration`.

## Dashboard and page map

| Page | Purpose |
|------|---------|
| `/server/{admin_path}` | Health summary, workload/node counts, and quick actions. |
| `/server/{admin_path}/settings` | Server settings and effective configuration values. |
| `/server/{admin_path}/branding` | Brand name, logo, favicon, colors, and metadata. |
| `/server/{admin_path}/network` | Listener and trusted proxy settings. |
| `/server/{admin_path}/networks` | Virtual network configuration and attached workloads. |
| `/server/{admin_path}/privacy` | Consent, privacy controls, and third-party service disclosures. |
| `/server/{admin_path}/security` | Security overview and policy controls. |
| `/server/{admin_path}/security/settings` | Rate limits, account lockout, and IP blocking settings. |
| `/server/{admin_path}/security/auth` | Password, MFA, sessions, and external identity overview. |
| `/server/{admin_path}/security/auth/{oidc\|ldap\|saml}` | Provider list for one authentication type. Each has `/new` and `/{provider}` pages. |
| `/server/{admin_path}/security/tokens` | Review, revoke, or rotate the signed-in administrator's own tokens. New tokens are issued from the administrator profile. |
| `/server/{admin_path}/security/ratelimit` | Rate-limit detail and controls. |
| `/server/{admin_path}/security/firewall` | Read-only overview of rate limits, blocklists, and GeoIP protections. |
| `/server/{admin_path}/security/allowlist` | Trusted addresses that bypass applicable IP controls. |
| `/server/{admin_path}/security/blocked-ips` | Runtime IP blocks and block actions. |
| `/server/{admin_path}/security/locked-accounts` | Locked accounts and unlock actions. |
| `/server/{admin_path}/security/reports` | Security researcher report triage; detail pages are under `/{tracking_id}`. |
| `/server/{admin_path}/security/keypair` | Security-report PGP key status, rotation, export, import, and removal. |
| `/server/{admin_path}/security/thanks` | Public security acknowledgments. |
| `/server/{admin_path}/ssl` | HTTPS certificates, Let's Encrypt, and DNS challenge providers. |
| `/server/{admin_path}/network/tor` | Tor status and hidden-service address. |
| `/server/{admin_path}/network/i2p` | I2P status, activation, and address. |
| `/server/{admin_path}/network/geoip` | GeoIP database and country policy. |
| `/server/{admin_path}/network/blocklists` | Blocklist sources and update status. |
| `/server/{admin_path}/nodes` | Cluster membership, node health, and node actions. |
| `/server/{admin_path}/system` | Host status, capacity, network state, and installation settings. |
| `/server/{admin_path}/users` | Managed resource-user accounts and assigned access, when this project feature is enabled. |
| `/server/{admin_path}/workspace-registries` | Workspace image sources, refresh status, and image approval. |
| `/server/{admin_path}/tokens` | Managed API credentials and expiry. |
| `/server/{admin_path}/monitoring` | Host, node, and workload status, metrics, checks, and alerts. |
| `/server/{admin_path}/metrics` | Metrics dashboard and endpoint status. |
| `/server/{admin_path}/backup` | Backup creation, retention, encryption, and restore. |
| `/server/{admin_path}/scheduler` | Scheduled tasks. Backup schedules are shared with the Backup page. |
| `/server/{admin_path}/updates` | Release channel, update checks, apply, and restart actions. |
| `/server/{admin_path}/email` | SMTP settings, endpoint availability, effective sender, and test delivery. |
| `/server/{admin_path}/email/templates` | Localized default/custom notification templates, previews, resets, and test delivery. |
| `/server/{admin_path}/notifications` | Server-wide notification policy. |
| `/server/{admin_path}/logs` | Access, error, and audit log views and downloads. `/logs/audit` is the searchable audit page. |
| `/server/{admin_path}/compliance` | Compliance profiles, assessments, and breach workflows. |
| `/server/{admin_path}/tracking` | Analytics provider settings and consent-aware tracking. |
| `/server/{admin_path}/web` | Web settings index. |
| `/server/{admin_path}/web/robots` | robots.txt settings and preview. |
| `/server/{admin_path}/web/security` | security.txt settings and preview. |
| `/server/{admin_path}/web/well-known` | Read-only well-known metadata and previews. |
| `/server/{admin_path}/pages` | Index of the five standard public pages. |
| `/server/{admin_path}/pages/{about\|privacy\|contact\|help\|terms}` | Edit the named public content page. |
| `/server/{admin_path}/admins` | The signed-in administrator's account and aggregate admin count. Admins cannot enumerate other admin accounts. |
| `/server/{admin_path}/admins/invite` | Invite a server administrator. |
| `/server/{admin_path}/{admin_username}/profile` | Own profile, password, and token actions; security is under `/profile/security`. |
| `/server/{admin_path}/{admin_username}/preferences` | Own appearance and notification preferences. |
| `/server/{admin_path}/{admin_username}/notifications` | Own notification center. |
| `/server/{admin_path}/maintenance` | Read-only maintenance diagnostics, open deterministic recovery incidents, and links to existing resource controls. |
| `/server/{admin_path}/info` | Version, runtime environment, and dependency information. |

Feature-dependent pages appear only when their feature is enabled. CasVPS
workload pages such as `/vms`, `/containers`, and `/storage` are outside the
admin path and enforce resource ownership and role permissions.

## Accounts and permissions

The first-run setup creates the primary Server Admin. A Server Admin manages
the installation, host, cluster, security, and all workloads. Resource-user
accounts are scoped to assigned workloads; they cannot use host-wide controls
or access another user's resources. The server keeps administrator identities
separate from resource-user identities. Admin privacy rules prevent listing
or viewing other administrator accounts; invitation management is scoped to
the signed-in administrator's own invitations.

### First-run setup

Open `/server/{admin_path}/setup` and enter the one-time setup token from the
interactive operator terminal. The no-JavaScript wizard creates the primary
admin, discloses an API token once, saves the application name/domain/mode,
offers optional backup encryption and two-factor authentication, configures
HTTPS and certificate settings, offers Multi-User, then activates the admin
and signs in. The HTTPS step shows whether TLS is active, the effective
certificate when one is available, and the certificate lookup order; it does
not silently change TLS or certificate settings. Confirm the review to
continue or leave Multi-User disabled. When TOTP is enabled, save the recovery
keys and acknowledge that action before proceeding. Setup progress is durable
across restarts; the pending admin cannot sign in before completion.

## Settings and API

Use the Configuration page to inspect effective settings and their source.
Changes are saved to the file that supplies the value, and credentials are
written only to `secrets.yml`. A shared cluster setting is stored in the
database and synchronized to nodes. Read [Configuration](configuration.md)
before editing files or changing cluster-wide values.

The JSON API is a separate interface rooted at
`/api/{api_version}/server/{admin_path}`. Protected administration routes use
bearer authentication and JSON bodies; they do not use the browser's session
cookie. First-run setup is an exception: its routes require the one-time setup
Bearer token and never accept it in a body or URL. HTML admin forms use the
admin session and CSRF token; setup forms use the setup token and CSRF after
the initial token-entry form. See [API reference](api.md) for routes and
response formats.

## Operations

- **Nodes:** join/remove nodes only through the cluster workflow; inspect node
  health before migration or maintenance.
- **Backups:** configure schedule, retention, and encryption; verify restore
  points before relying on them. Backup password material is never returned
  by the UI or API.
- **Updates:** select the release channel and check the published release
  before applying. Applying an update stages a verified release and restarts
  the service.
- **Security:** review audit events and security findings; use allowlists and
  blocklists deliberately because they affect access to the management plane.
- **Maintenance:** the page is diagnostic and read-only. It does not toggle
  maintenance mode; self-healing or an operator repair followed by restart
  clears the condition.
- **Recovery incidents:** review the incident type, last observed time,
  bounded automatic VM restart outcome, and sanitized operator guidance on the
  Maintenance page. Use the linked node, VM, or certificate page for follow-up.
  Recovery does not migrate workloads, change guest resources, alter host
  interfaces, or delete snapshots and disks.

All destructive actions require a deliberate confirmation. Browser mutations
are CSRF-protected POST forms, while API mutations use their documented JSON
method and authorization scope.
