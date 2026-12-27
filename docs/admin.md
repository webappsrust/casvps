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

Administrator usernames cannot match a literal server section such as
`agents`, `backup`, `cluster`, `logs`, `nodes`, `security`, or `users`. This
keeps each administrator's own profile routes separate from server controls.

## Dashboard and page map

| Page | Purpose |
|------|---------|
| `/server/{admin_path}` | Health summary, workload/node counts, and quick actions. |
| `/server/{admin_path}/settings` | Server settings and effective configuration values. |
| `/server/{admin_path}/system/config` | Current non-secret server configuration. |
| `/server/{admin_path}/database` | Database connection settings and connection tests. |
| `/server/{admin_path}/url` | Public URL and domain resolution settings. |
| `/server/{admin_path}/branding` | Brand name, logo, favicon, colors, and metadata. |
| `/server/{admin_path}/footer` | Edit custom footer HTML and review sanitized and rendered previews; its CSRF-protected `POST` action pairs with `PATCH /api/{api_version}/server/{admin_path}/footer`. |
| `/server/{admin_path}/seo` | Search and social metadata settings. |
| `/server/{admin_path}/network` | Listener and trusted proxy settings. |
| `/server/{admin_path}/networks` | Virtual network configuration and attached workloads. |
| `/server/{admin_path}/privacy` | Consent, privacy controls, and third-party service disclosures. |
| `/server/{admin_path}/security` | Security overview and policy controls. |
| `/server/{admin_path}/security/policy` | Edit the public disclosure policy as Markdown or restore the built-in default. |
| `POST /server/{admin_path}/security/policy` | Save the Markdown from the policy editor; CSRF protected. |
| `POST /server/{admin_path}/security/policy/reset` | Restore the built-in disclosure policy; a separate CSRF-protected form action with no extra fields. |
| `/server/{admin_path}/security/settings` | Rate limits, account lockout, and IP blocking settings. |
| `/server/{admin_path}/security/encryption` | Show the at-rest encryption-key version and last rotation time, and provide the sensitive-operation form for rotating the key. The form requires the current admin password, the exact confirmation `ROTATE`, and a 10–500 character reason. Rotation is refused while a previous key remains in its 30-day grace period or the server is degraded; successful rotation records `security.encryption_key_rotated` with the reason and request IP. The key itself is never displayed. |
| `POST /server/{admin_path}/security/secrets/encryption_key/rotate` | CSRF-protected encryption-key rotation form action. It rechecks the current admin password, requires `confirm=ROTATE` and a 10–500 character reason, and redirects to the encryption page with success or an error category. |
| `/server/{admin_path}/security/auth` | Password, MFA, sessions, and external identity overview. |
| `/server/{admin_path}/security/auth/{oidc\|ldap\|saml}` | Provider list for one authentication type. Each has `/new` and `/{provider}` pages. |
| `/server/{admin_path}/security/tokens` | Review, revoke, or rotate the signed-in administrator's own tokens. New tokens are issued from the administrator profile. |
| `/server/{admin_path}/security/ratelimit` | Rate-limit detail and controls. |
| `/server/{admin_path}/security/firewall` | Read-only overview of rate limits, blocklists, and GeoIP protections. |
| `/server/{admin_path}/security/allowlist` | Trusted addresses that bypass applicable IP controls. |
| `/server/{admin_path}/security/blocked-ips` | Runtime IP blocks and block actions. |
| `/server/{admin_path}/security/blocked-ips/{ip}` | Review one IP block and related audit events. |
| `/server/{admin_path}/security/locked-accounts` | Locked accounts and unlock actions. |
| `/server/{admin_path}/security/events` | Security event history. |
| `/server/{admin_path}/security/reports` | Researcher report triage. The list shows metadata only; opening `/{tracking_id}` decrypts the report body and researcher contact for that response and records an audit event. The detail page can update triage status, severity, researcher comment, disclosure date, and CVE ID. |
| `/server/{admin_path}/security/keypair` | Security-report PGP key status, rotation, export, import, and removal. Also provides the installation-secret rotation form; it re-prompts for the current admin password, requires the exact confirmation `ROTATE` and a 10–500 character reason, and never displays the secret. A successful rotation re-encrypts the PGP private key, uses the new secret for future HMACs, retains the previous secret for 7 days for in-flight security IDs, and records `security.installation_secret_rotated` with the admin, request IP, and reason. Rotation is refused while a previous value remains in its grace period or the server is degraded. |
| `POST /server/{admin_path}/security/secrets/installation_secret/rotate` | CSRF-protected installation-secret rotation action. It rechecks the current admin password and requires `confirm=ROTATE` plus a 10–500 character reason; success or categorized errors return to the Security Keypair page. |
| `/server/{admin_path}/security/thanks` | Public security acknowledgments. |
| `/server/{admin_path}/ssl` | HTTPS certificates, Let's Encrypt, and DNS challenge providers. |
| `/server/{admin_path}/network/tor` | Tor status and hidden-service address; includes no-JavaScript vanity search controls, current status/progress, saved candidates, and candidate apply actions. The current address stays active during a search, and a ready candidate triggers an administrator notification. |
| `POST /server/{admin_path}/network/tor/vanity` | Start a vanity search with a 1–6 character lowercase base32 prefix (`a-z2-7`); CSRF-protected form paired with the API start operation. |
| `POST /server/{admin_path}/network/tor/vanity/cancel` | Cancel the running search; saved candidates remain available. CSRF-protected form paired with the API DELETE operation. |
| `POST /server/{admin_path}/network/tor/vanity/apply` | Apply the selected saved candidate's hidden `address` value; CSRF-protected form paired with the API apply operation. |
| `/server/{admin_path}/network/i2p` | I2P status, activation, and address. |
| `/server/{admin_path}/network/geoip` | GeoIP database and country policy. |
| `/server/{admin_path}/network/blocklists` | Blocklist sources and update status. |
| `/server/{admin_path}/nodes` | Cluster membership, node health, and node actions. |
| `/server/{admin_path}/nodes/add` | Generate a cluster join token or submit a node join request. |
| `/server/{admin_path}/nodes/settings` | Configure this node's cluster identity and replace or remove the global cluster API key through password-confirmed sensitive operations. |
| `/server/{admin_path}/nodes/remove` | Remove this node only from the cluster after typing `LEAVE`; on success, redirects to the Nodes page with a one-use report of exported row counts and excluded table destinations. |
| `/server/{admin_path}/nodes/{node}` | Review one cluster node and its latest reported health. |
| `/server/{admin_path}/agents` | Registered agents on remote machines, connection state, and reported health (when `Component: agent` is declared in IDEA.md). |
| `/server/{admin_path}/agents/add` | Create a one-time agent enrollment token and display its command once. |
| `/server/{admin_path}/agents/remove` | Select and confirm removal of an agent; this revokes its credential and removes metric history, but does not uninstall agent software. |
| `/server/{admin_path}/agents/{name}` | Review agent identity, health, connection details, recent metrics, update its name/tags, or rotate its credential. |
| `/server/{admin_path}/system` | Machine status, capacity, network state, and installation settings. |
| `/server/{admin_path}/users` | Managed resource-user accounts and assigned access, when this project feature is enabled. |
| `/server/{admin_path}/users/roles` | List custom resource-user roles; available when multi-user is enabled. |
| `/server/{admin_path}/users/roles/{id}` | Inspect or edit one custom resource-user role; available when multi-user is enabled. |
| `/server/{admin_path}/users/invites` | Issue and revoke resource-user invitations; available when multi-user is enabled. |
| `/server/{admin_path}/moderation/users` | Search and review managed-user accounts; detail pages are under `/{id}` and provide account moderation actions. |
| `/server/{admin_path}/moderation/orgs` | Search and review organizations, inspect details, and disable, enable, or soft-delete them. |
| `/server/{admin_path}/moderation/orgs/{slug}` | Review organization details and run available moderation actions. |
| `/server/{admin_path}/moderation/orgs/new` | Create an organization and select an existing active resource user as its owner; shown when creation is not disabled. |
| `/server/{admin_path}/moderation/orgs/invites` | Issue and revoke organization creation codes; available in invite creation mode. |
| `/server/{admin_path}/domains` | Review custom domains across owners and suspend, unsuspend, renew SSL, or force-delete a domain. |
| `/server/{admin_path}/domains/{domain}` | Inspect a custom domain and its verification, status, and SSL state. |
| `/server/{admin_path}/workspace-registries` | Workspace image sources, refresh status, and image approval. |
| `/server/{admin_path}/monitoring` | Review configured monitoring alert rules and create alert rules. Host and node measurements are available through the monitoring API routes. |
| `/server/{admin_path}/metrics` | Metrics dashboard and endpoint status. |
| `/server/{admin_path}/backup` | Backup creation, retention, encryption, and restore. |
| `/server/{admin_path}/backup-jobs` | Review scheduled and completed backup jobs. |
| `/server/{admin_path}/scheduler` | Scheduled tasks. Backup schedules are shared with the Backup page. |
| `/server/{admin_path}/scheduler/{id}` | Scheduled task details and recent run history. |
| `/server/{admin_path}/updates` | Release channel, update checks, apply, and restart actions. |
| `/server/{admin_path}/email` | SMTP settings, endpoint availability, effective sender, and test delivery. |
| `/server/{admin_path}/email/templates` | Localized default/custom notification templates, previews, resets, and test delivery. |
| `/server/{admin_path}/email/templates/{name}` | Edit the selected notification template and its localized content. |
| `/server/{admin_path}/notifications` | Server-wide notification policy, including the `notify.email.events_security_alert` email switch. Critical security alerts still go to enabled admins' personal notification centers; email delivery also requires working SMTP and a verified account email. |
| `/server/{admin_path}/announcements` | Enable or disable site announcement banners and replace the announcement list; its CSRF-protected `POST` action pairs with `PATCH /api/{api_version}/server/{admin_path}/announcements`. |
| `/server/{admin_path}/logs` | Access, server, error, audit, security, and debug log views and downloads. The Logs page also has a Log Settings panel for log formats, access custom formats, compression, and syslog, plus a format-test form that renders one built-in sample without writing a log or contacting a sink. Save settings with its CSRF-protected form; validation errors identify the rejected key. `/logs/audit` is the searchable audit page. |
| `GET /server/{admin_path}/logs/{type}/export` | Download filtered log entries from the Logs page. The form carries the current search and time filters, selects `text`, `json`, or configured security-log `cef`, and caps the export at 100,000 entries. The download is streamed as a no-store attachment and audited as `log.exported`. |
| `POST /server/{admin_path}/logs/settings` | Save the Log Settings panel on the Logs page. The form covers access, server, error, audit, security, and debug formats; access custom-format strings; compression; and remote syslog settings. The syslog sink supports UDP, octet-counted TCP, TLS, and Unix sockets for UDP/TCP; TLS file names resolve under `{config_dir}/ssl/`. Changes are validated, saved, hot-reloaded without a restart, and audited as `config.updated` with changed keys but no secret values. |
| `POST /server/{admin_path}/logs/test-format` | Render a sample entry for the selected log kind and format; the CSRF-protected form returns to the Logs page with the rendered line or a validation error. |
| `/server/{admin_path}/logs/audit` | Search and filter audit events. |
| `/server/{admin_path}/logs/security/fail2ban` | Generate and preview the Fail2ban filter and jail files for the operator to install; the page does not change Fail2ban or the firewall and returns `409` with an explanation when the security log format is not `fail2ban`. |
| `GET /server/{admin_path}/logs/security/fail2ban/download?part=filter\|jail` | Download one generated Fail2ban filter or jail file. |
| `/server/{admin_path}/compliance` | Review supported compliance standards and their enabled states; toggle one standard with a CSRF-protected form, alongside compliance assessments and breach workflows. The form pairs with `PATCH /api/{api_version}/server/{admin_path}/compliance/standards`. |
| `/server/{admin_path}/audit-logs` | Review compliance audit logs. |
| `/server/{admin_path}/certificates` | Review managed certificates. |
| `/server/{admin_path}/tracking` | Not currently mounted. |
| `/server/{admin_path}/web` | Web settings index. |
| `/server/{admin_path}/web/robots` | robots.txt settings and preview. |
| `/server/{admin_path}/web/security` | security.txt settings and preview. |
| `/server/{admin_path}/web/well-known` | Read-only well-known metadata and previews. |
| `/server/{admin_path}/pages` | Index of the five standard public pages. |
| `/server/{admin_path}/pages/{about\|privacy\|contact\|help\|terms}` | Edit the named public content page. |
| `/server/{admin_path}/admins` | The signed-in administrator's account, aggregate admin count, own invitations, and forms to invite or manage a known administrator. Admins cannot enumerate other admin accounts. |
| `POST /server/{admin_path}/admins/invite` | Create an administrator invitation; the one-time invitation URL is shown on the response page. |
| `POST /server/{admin_path}/admins/invites/{id}/revoke` | Revoke an invitation created by the signed-in administrator. |
| `POST /server/{admin_path}/admins/manage` | Manage an administrator by typed username with `disable`, `enable`, or `delete`; deletion requires typing the username again. Unknown and unauthorized targets receive the same generic result. |
| `/server/{admin_path}/{admin_username}/profile` | Own profile, password, and token actions; security is under `/profile/security`. |
| `/server/{admin_path}/{admin_username}/profile/security` | Own administrator two-factor and recovery status. |
| `/server/{admin_path}/{admin_username}/profile/security/totp/setup` | Set up authenticator-based two-factor authentication. |
| `/server/{admin_path}/{admin_username}/profile/security/passkey/setup` | Set up a passkey. |
| `POST /server/{admin_path}/{admin_username}/profile/security/passkey/{id}/rename` | Rename one of the signed-in administrator's passkeys using `name`; CSRF-protected and paired with `PATCH /api/{api_version}/server/{admin_path}/{admin_username}/profile/security/passkey/{id}`. |
| `/server/{admin_path}/{admin_username}/preferences` | Own appearance and notification preferences. |
| `/server/{admin_path}/{admin_username}/notifications` | The signed-in administrator's own notification history, including critical security alerts and ready Tor vanity candidates; supports marking one or all as read and clearing that history after confirmation. Clearing does not remove audit events. |
| `POST /server/{admin_path}/{admin_username}/notifications/{notification_id}/read` | Mark one of the signed-in administrator's notifications as read; CSRF-protected. |
| `POST /server/{admin_path}/{admin_username}/notifications/read-all` | Mark all of the signed-in administrator's notifications as read; CSRF-protected. |
| `POST /server/{admin_path}/{admin_username}/notifications/clear` | Clear the signed-in administrator's notification history after entering `CLEAR`; CSRF-protected. Audit events remain. |
| `/server/{admin_path}/{admin_username}/notifications/preferences` | Own notification delivery preferences. |
| `/server/{admin_path}/maintenance` | Read-only maintenance diagnostics, open deterministic recovery incidents, and links to existing resource controls. |
| `/server/{admin_path}/info` | Version, runtime environment, and dependency information. |

Feature-dependent pages appear only when their feature is enabled. CasVPS
workload pages such as `/vms`, `/containers`, and `/storage` are outside the
admin path and enforce resource ownership and role permissions.

The metrics service is separate from the administrator dashboard. Scrapers use
`/server/metrics` or `/server/metrics/prometheus`; Grafana imports the JSON from
`/server/metrics/grafana`; `/server/metrics/loki` returns only the Loki delivery
state. Each service requires its own bearer token from `secrets.yml`:
`metrics.prometheus.token`, `metrics.grafana.token`, or
`metrics.loki.token.pull`. Tokens are accepted only in the `Authorization`
header. `/api/{api_version}/server/metrics/{service}` and
`/api/metrics/{service}` are equivalent API aliases. The `/metrics[/{service}]`
root aliases are controlled by `metrics.root.enabled` (enabled by default);
none of these aliases redirects.
Cache hit/miss/error counters are grouped by bounded cache purpose and backend.
Memory cache size and bytes describe live entries. Redis and Valkey metrics use
one bounded `INFO` response: size comes from the selected database's keyspace
entry, while bytes and evictions come from the backend server's memory and
stats sections. Shared backends therefore report server-wide memory and
eviction totals. The scrape skips cache metrics if Redis does not answer within
two seconds.
Runtime memory gauges use the process resident and virtual memory values from
the platform process snapshot; they do not expose allocator internals.

## Organization moderation API

Server Admins can use the browser moderation pages and REST API to
list and inspect organizations, create one with an existing active resource
user as its initial owner, disable or re-enable it, soft-delete it, and issue
or revoke organization-creation codes. These endpoints are under
`/api/{api_version}/server/{admin_path}/moderation/orgs`; request fields,
pagination, status codes, and retention behavior are documented in the
[API reference](api.md#organization-moderation). Creation and invitation pages
are shown according to the configured organization-creation mode.

## Accounts and permissions

The first-run setup creates the primary Server Admin. A Server Admin manages
the installation, machine, cluster, security, and all workloads. Resource-user
accounts are scoped to assigned workloads; they cannot use machine-wide controls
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

Agent enrollment and administration are available in the browser at
`/server/{admin_path}/agents` and through the bearer API at
`/api/{api_version}/server/{admin_path}/agents`. The browser pages are mounted
only when `Component: agent` is declared in IDEA.md. The add page shows the
generated credential once; the detail page can rotate it, and removal revokes
it without uninstalling the remote agent. See the [agent guide](agent.md)
for enrollment and remote-machine setup.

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
  Rotate `installation_secret` from the Security Keypair page when needed.
  The CLI command `casvps --maintenance secret rotate installation_secret`
  uses the same rotation service; it requires root or `server.token`, a typed
  secret-name confirmation, and a 10–500 character reason. CLI rotation records
  the actor as `cli:root` or `cli:server.token` with `source_ip=local`.
- **Maintenance:** the page is diagnostic and read-only. It does not toggle
  maintenance mode; self-healing or an operator repair followed by restart
  clears the condition.
- **Recovery incidents:** review the incident type, last observed time,
  bounded automatic VM restart outcome, and sanitized operator guidance on the
  Maintenance page. Use the linked node, VM, or certificate page for follow-up.
  Recovery does not migrate workloads, change guest resources, alter machine
  interfaces, or delete snapshots and disks.

All destructive actions require a deliberate confirmation. Browser mutations
are CSRF-protected POST forms, while API mutations use their documented JSON
method and authorization scope.
