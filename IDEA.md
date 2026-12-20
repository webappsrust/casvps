## Project description

CasVPS is a Linux-hosted virtualization management platform for homelabs and larger server environments. It gives administrators a web interface and API to manage virtual machines, containers, storage, networking, and the hosts that run them. The project aims to make those capabilities manageable from a small ARM-based Linux server through to a multi-node datacenter, with monitoring, backups, security controls, and recovery features included in the same product.

## Project variables

project_name: casvps
project_org: webappsrust
# STABLE — set at first-time setup; change only on an explicit rename or fork reset
internal_name: casvps
# STABLE — canonical organization confirmed by the project maintainer
internal_org: webappsrust
app_name: CasVPS
resource_label: workload
resource_label_plural: workloads

## Business logic

### Product scope & non-goals

Component: agent

CasVPS manages virtualization hosts and the resources running on them. Its intended users are homelab administrators and operators of larger server environments who need one place to provision and operate virtual machines, containers, and their supporting infrastructure.

The product scope includes:

- Create, inspect, configure, start, stop, restart, and remove virtual machines and containers.
- Manage VM snapshots, migration, images and installation media, and guest lifecycle settings.
- Offer built-in developer workspaces from supported prebuilt Kasm, Coder, Ona/Gitpod, and administrator-approved OCI images, using CasVPS workload ownership, resource limits, lifecycle controls, and browser consoles.
- Organize storage pools and volumes; schedule, retain, and restore backups.
- Create and manage virtual networks, address allocations, and network services used by virtualized workloads, including the network services needed for PXE-based guest installation.
- View host, node, VM, container, storage, and network health and metrics; configure alerts and service checks.
- Operate multiple hosts as a cluster, including node membership, workload placement, high availability, live migration, and rolling maintenance.
- Manage operating-system media and guest templates, including Windows and macOS guests where licensing and platform requirements permit.
- Manage certificates, firewall policy, geographic risk data, intrusion and malware findings, security events, and system compliance profiles relevant to virtualization operations.
- Schedule operational tasks and workload boot order; use resource monitoring and deterministic recovery rules to detect and respond to common host or workload failures.
- Produce operational reports and notifications for workload, host, cluster, security, and backup events.
- Integrate with external identity providers and security event systems when an operator enables those integrations.
- Provide a browser-based management experience and an API suitable for automation. Preserve the documented Proxmox VE API compatibility surface for clients that rely on it.
- Provide operational support information, event and audit history, and recovery actions that help administrators diagnose and recover from failures.

CasVPS is a virtualization management product. It does not promise that every optional enterprise integration or compliance profile is enabled in every deployment. It does not provide public cloud hosting, a general-purpose application marketplace, or a managed service operated on behalf of customers. Its developer-workspace catalog is a focused selection of prebuilt development images, not a general application marketplace or a compatibility layer for the Kasm, Coder, or Ona/Gitpod platforms.

The CasVPS server runs on Linux virtualization hosts only. Windows and macOS are guest operating systems where licensing and platform requirements permit; they are not supported server hosts.

### Developer workspaces

A developer workspace is a user-owned, persistent container workload launched from a prebuilt OCI image. It uses the existing Docker or Incus container backends, resource allocation, storage, host placement, authorization, lifecycle, and audit behavior. It is managed directly by CasVPS and does not require a Kasm, Coder, Ona, or Gitpod control plane.

The built-in image catalog includes Kasm's official workspace registry, administrator-added third-party Kasm registries, the published Coder example images, and published Gitpod/Ona development images. Administrators may also approve public OCI image references from other registries. Catalog entries expose the image's supported architecture, immutable resolved digest, console mode, and required console port. The selected image runs as a container image; it is not converted into a QEMU disk image. Existing VM images and their SPICE/VNC consoles remain available through the VM workflow.

The catalog imports Kasm registry metadata and image references. Kasm `run_config` and `exec_config` are untrusted image configuration: an administrator must review and approve an entry before users can launch it. CasVPS rejects host networking, privileged mode, host filesystem mounts, device access, and added host capabilities. Other supported image options are translated to the existing container configuration; raw host commands are never run by the CasVPS server or agent.

Workspace consoles open through the CasVPS browser session and are authorized against the workspace owner. The console supports KasmVNC for compatible Kasm desktop images, a browser terminal attached to the selected container, and an administrator-declared HTTP/WebSocket IDE port. KasmVNC uses its own browser protocol and is not treated as standard RFB/VNC. A catalog image without a supported console mode can be launched only when an administrator assigns a supported mode and port; CasVPS does not assume that every development image provides a graphical desktop or IDE.

The catalog supplies ready-made images only. CasVPS does not build Dockerfiles, execute repository lifecycle hooks, clone repositories automatically, run Coder Terraform templates, or implement external platform APIs. Users can use the tools included in a workspace image from its terminal or IDE. Registry and image updates affect new workspaces; an existing workspace remains pinned to its selected image digest until the user recreates it.

### Agent

CasVPS requires a companion agent on each managed virtualization host that is not the server's own host. The agent reports host health and metrics and executes the bounded server-authorized workload operations below; the server does not open remote shells or run commands directly on those hosts. The server's local-host operations continue to use its own virtualization integrations without an agent.

Server-to-agent instruction types use AI.md's signed, declarative envelope. The closed project type set and exact `body` schemas are:

| Type | Body schema | Effect |
|------|-------------|--------|
| `host_metrics` | `{"interval_seconds": integer}`; 15–300 inclusive | Set the agent's host-metric collection interval. |
| `workload_lifecycle` | `{"kind":"vm"|"container","id":"UUID","action":"start"|"stop"|"restart"}` | Perform one lifecycle operation on the identified workload assigned to this host. |
| `workspace_create` | `{"workspace_id":"UUID","image_id":"UUID","image_ref":"registry/repository@sha256:<64 lowercase hex>","runtime":"docker"|"incus","cpus":integer,"memory_mb":integer,"disk_gb":integer,"console_mode":"kasmvnc"|"vnc"|"web"|"terminal"|"none","console_port":integer|null}` | Create the assigned user's workspace from the server-approved, digest-pinned OCI image using the selected container runtime, bounded resources, and approved console descriptor. |
| `workspace_delete` | `{"workspace_id":"UUID"}` | Remove the named workspace container and its writable data layer after the server has confirmed the typed deletion. |
| `workspace_console` | `{"workspace_id":"UUID","session_id":"UUID","action":"open"|"close","mode":"kasmvnc"|"vnc"|"terminal"|"web","port":integer|null}` | Open or close the authorized console stream for the assigned workspace through the server-managed session proxy. |

No other instruction type or body field is accepted. The agent never accepts arbitrary create, update, storage, network, migration, filesystem, or host-shell operations over this channel. Workspace instructions are limited to approved images, the assigned workspace ID, the selected Docker or Incus runtime, bounded resources, and the declared console mode. A workload ID must belong to the receiving host; an unknown or foreign workload is rejected and audited without an operation.

`agent_privileges: root`. The host agent needs root privileges to inspect host resources and control the hypervisor, virtual machines, containers, storage, and host networking. The agent performs its startup identity, directory, configuration, and listener checks first, then retains root only for those declared host-management operations.

### Security decisions & exceptions

- The host agent retains root privileges after startup so it can collect host metrics and perform only the declared `workload_lifecycle`, `workspace_create`, `workspace_delete`, and `workspace_console` operations. Workspace creation calls the selected container runtime with the validated image and resource fields; it never runs registry-supplied host commands. Its authenticated instruction channel accepts only the declared signed instruction types and bodies and never exposes a host shell.
- The server drops to the dedicated `casvps` identity and retains only `CAP_NET_ADMIN` for its declared host firewall and network functions. It never retains UID 0; container deployments grant the matching `NET_ADMIN` capability.

#### Network protocol behavior

Network services support guest networking and PXE provisioning. DNS uses Hickory for query processing over UDP/TCP 53, EDNS (RFC 6891), and DNS over TLS (RFC 7858) on TCP 853. Recursive lookups validate DNSSEC (RFCs 4033–4035); configured local zones are signed with an Ed25519 key stored in encrypted server secrets. RFC 2136 UPDATE requires a configured TSIG key explicitly granted to that zone; unsigned and ungranted updates are denied. Update keys use HMAC-SHA256, HMAC-SHA384, or HMAC-SHA512. The zone list is `network.dns.zones`, the encrypted signing secret is `network.dns.dnssec.signing_private_key`, and update grants are in `network.dns.update_keys`. The DoT certificate and private key come from server TLS configuration.

DHCPv4 handles the client lease exchange and INFORM, RELEASE, DECLINE, relay forwarding through `giaddr`, client identifiers, option overload, option-request selection, RFC 3396 concatenation for opaque options, and RFC 3046 relay-agent option echo. Relays that send option 82 must be listed in `network.dhcp.trusted_relays`; untrusted relays are ignored. Additional server options are configured as `network.dhcp.options`, a map from numeric option codes to byte arrays, and are returned only when requested by option 55. Lease state is persisted in server configuration. DHCP uses UDP 67 on the server and UDP 68 for clients; Docker port publication does not carry layer-2 broadcasts, so directly connected clients require a layer-2-capable deployment and routed clients require a DHCP relay.

TFTP serves PXE files and accepts RRQ and WRQ in octet and netascii modes. Uploads are restricted to existing directories beneath the configured TFTP root and are committed only after the final data block arrives. It implements the RFC 2347 option negotiation framework with `blksize` (RFC 2348), `timeout` and `tsize` (RFC 2349), plus RFC 7440 window transfers. `network.tftp.transfer_port_range` defaults to `40000-40099`; UDP 69 and the configured TID range must be published unchanged. TFTP mail mode is unsupported.

Compose production and development files publish DNS UDP/TCP 53, DoT TCP 853, DHCP UDP 67, and TFTP UDP 69 plus UDP 40000-40099. The test Compose file uses a caller-supplied unique `TEST_RUN_NAME` for its project and network names.

#### Browser pages

| Path | Title | Purpose | Data shown or changed |
|------|-------|---------|-----------------------|
| /vms | Virtual machines | View and operate virtual machines available to the caller. | VM inventory, configuration, lifecycle state, snapshots, and migration status. |
| /containers | Containers | View and operate containers available to the caller. | Container inventory, configuration, and lifecycle state. |
| /workspaces | Developer workspaces | Browse approved developer images, create and manage owned workspaces, and open their supported browser console. | Approved image metadata and digest, owned workspace status, resource allocation, and console availability. |
| /server/{admin_path}/workspace-registries | Workspace image sources | Let administrators review the official and third-party Kasm registries, add or remove third-party Kasm feeds, refresh catalog metadata, and approve image entries. | Registry URL and refresh state; image metadata, architecture, digest, console mode, review state, and approval. |
| /server/{admin_path}/networks | Networks | Let administrators inspect and manage virtual networks. | Network configuration, address ranges, and attached workloads. |
| /storage | Storage | Let users manage authorized volumes and let administrators manage pools and backups. | Authorized volumes, pools, backups, restore points, and retention status. |
| /server/{admin_path}/monitoring | Monitoring | Let administrators review health and monitoring information and manage alerts. | Host and node metrics, workload status, service checks, and alerts. |
| /server/{admin_path}/system | System | Review host status and manage installation settings. | System health, capacity, network state, and system settings. |
| /server/{admin_path}/users | Users | Let administrators manage resource-user accounts and permissions. | Account identity, role, enabled state, and assigned access. |
| /server/{admin_path}/nodes | Cluster nodes | Review cluster membership and manage node membership. | Node identity, address, role, health, and join time. |
| /server/{admin_path}/security/tokens | Admin API tokens | Let each administrator list, revoke, and rotate only their own API tokens. Token creation and regeneration happen only through the signed-in administrator's profile-token action. | Own-token metadata only; a rotated token is shown once. |
| /server/{admin_path}/certificates | Certificates | Review and manage certificates used by the installation. | Domain, certificate type, expiry, and renewal state. |
| /server/{admin_path}/backup-jobs | Backup jobs | Create, review, update, and remove scheduled backup jobs. | Job name, schedule, source, destination, and enabled state. |
| /server/{admin_path}/compliance | Compliance | Review and configure supported compliance profiles. | Profile state, settings, and assessment results. |
| /server/{admin_path}/audit-logs | Audit history | Search administrative and workload audit events. | Actor, action, target, outcome, and time. |
| /server/{admin_path}/security/events | Security events | Review detected security events. | Event type, affected host or workload, severity, and time. |

### Page routes

Every POST below is a plain `application/x-www-form-urlencoded` HTML form protected by the frontend CSRF token. Mutations redirect to their owning page unless the response must disclose a one-use activation link or token, or finish account activation. The paired API route is a separate JSON endpoint and does not handle browser form submissions.

| Method | Path | Page/action | Fields | Paired API route |
|--------|------|-------------|--------|------------------|
| GET | `/` | CasVPS homepage | None | N/A |
| GET | `/server` | Redirect to About | None | N/A |
| GET | `/server/auth/login` | Sign in with a user account or server token | None | N/A |
| POST | `/server/auth/login` | Create a browser session | `username`, `password`, optional `realm` or `server_token` | `POST /api/{api_version}/server/auth/login` |
| GET | `/server/auth/external/username` | Confirm a unique username for a newly authenticated external administrator | `request_id` on first entry; subsequent rendering is bound to the HttpOnly pre-auth cookie | N/A |
| POST | `/server/auth/external/username` | Finish external administrator onboarding and show the one-time exchange code | `request_id`, `username` (plus CSRF token and submit ID) | N/A |
| GET | `/server/auth/invite/server/{token}` | Validate an administrator invitation and render account setup | None | `GET /api/{api_version}/server/auth/invite/server/{token}` |
| POST | `/server/auth/invite/server/{token}` | Complete administrator invitation signup | `username`, `email`, `password`, `confirm_password` | `POST /api/{api_version}/server/auth/invite/server/{token}` |
| POST | `/server/auth/logout` | End the current browser session | None besides CSRF and submit ID | `POST /api/{api_version}/server/auth/logout` |
| GET | `/server/about` | About CasVPS | None | `GET /api/{api_version}/server/about` |
| GET | `/server/privacy` | Privacy information | None | `GET /api/{api_version}/server/privacy` |
| GET | `/server/terms` | Terms of service | None | `GET /api/{api_version}/server/terms` |
| GET | `/server/dpo` | Data protection contact | None | `GET /api/{api_version}/server/dpo` |
| GET | `/server/security` | Security overview rendered from the live security contact and encryption metadata; offers only the published vulnerability, abuse, DMCA, and privacy entry points | None | `GET /api/{api_version}/server/security` |
| GET | `/server/security/policy` | Public disclosure policy with scope, exclusions, coordinated disclosure, and safe-harbor terms | None | `GET /api/{api_version}/server/security/policy` |
| GET | `/server/security/thanks` | Public acknowledgments for visible opted-in researchers, newest first | None | `GET /api/{api_version}/server/security/thanks` |
| GET | `/server/{admin_path}/security/policy` | Read and edit the public disclosure policy Markdown | None | `GET /api/{api_version}/server/{admin_path}/security/policy` |
| POST | `/server/{admin_path}/security/policy` | Save the public disclosure policy Markdown | `policy` (Markdown, at most 65,536 bytes) | `PUT /api/{api_version}/server/{admin_path}/security/policy` |
| POST | `/server/{admin_path}/security/policy/reset` | Restore the built-in disclosure policy | None | `DELETE /api/{api_version}/server/{admin_path}/security/policy` |
| GET | `/server/contact` | Noindex report chooser or one type-specific form; valid `security_id` selects the security-report form, while `type` selects `abuse`, `dmca`, or `privacy` | Query `security_id` or `type` | `GET /api/{api_version}/server/contact` |
| POST | `/server/contact` | Validate and review the selected report, then confirm or edit it; submissions use the API's signed two-step flow and origin check | Type-specific fields from the contact descriptor, CAPTCHA proof, `website`, `form_token`; confirm repeats fields with `step=confirm`, `review_token`, `confirmed=true`; edit uses `step=edit` | `POST /api/{api_version}/server/contact` |
| GET | `/server/docs/swagger` | API reference | None | N/A |
| GET | `/server/docs/graphql` | GraphQL endpoint information | None | N/A |
| GET | `/server/preferences` | Browser theme and language preferences | None | N/A |
| POST | `/server/preferences` | Save guest theme, language, consent, and CCPA preferences or reset this browser | `theme`, `lang`, `consent_form`, optional `consent_preferences`, `consent_analytics`, `ccpa_opt_out`, or `action=reset` | `POST /api/{api_version}/server/preferences` |
| GET | `/server/preferences/sync` | Export current guest preferences and render the import form | None | `GET /api/{api_version}/server/preferences/sync` |
| POST | `/server/preferences/sync` | Import a guest preference code or link | `code` | N/A |
| GET | `/server/preferences/sync/import` | Apply guest preferences from a share link when consent permits | `theme`, `lang`, and documented app preference cookies | `GET /api/{api_version}/server/preferences/sync/import` |
| POST | `/server/consent` | Save the cookie banner choice | `choice` (`accept`, `decline`, `save`), optional `consent_preferences`, `consent_analytics` | N/A |
| POST | `/server/ccpa` | Save the CCPA sale and sharing opt-out | Optional `ccpa_opt_out` checkbox | N/A |
| GET | `/server/help` | Help hub | None | N/A |
| GET | `/server/help/mcp` | Machine interface connection guide | None | N/A |
| GET | `/server/healthz` | Public server health page | None | `GET /api/{api_version}/server/healthz` |
| GET | `/users` | Current user's profile | None | `GET /api/{api_version}/users/me` |
| GET | `/users/settings` | Current user's account settings | None | `GET /api/{api_version}/users/settings` |
| GET | `/users/settings/privacy` | Current user's privacy settings | None | `GET /api/{api_version}/users/settings/privacy` |
| GET | `/users/data/export` | Current user's privacy data export and deletion requests | None | `GET /api/{api_version}/users/data/requests/{request_id}` |
| POST | `/users/data/export` | Request an encrypted personal data export | `current_password` and required second factor | `POST /api/{api_version}/users/data/export` |
| GET | `/users/data/export/{export_id}` | Download a ready personal data export | None | `GET /api/{api_version}/users/data/export/{export_id}` |
| GET | `/users/data/requests/{request_id}` | Read the current user's privacy request state | None | `GET /api/{api_version}/users/data/requests/{request_id}` |
| POST | `/users/data/delete` | Request account deletion after a cooling-off period | `current_password`, required second factor, `confirm=true` | `POST /api/{api_version}/users/data/delete` |
| POST | `/users/data/delete/{request_id}/cancel` | Cancel a queued account deletion | `current_password` and required second factor | `POST /api/{api_version}/users/data/delete/{request_id}/cancel` |
| GET | `/users/data/requests/{request_id}/status` | Enter the one-time status capability after account deletion | None | N/A |
| POST | `/users/data/requests/{request_id}/status` | Consume the status capability and show the terminal result once | `status_capability` | N/A |
| GET | `/users/consents` | Review current account consent choices and append-only history | None | `GET /api/{api_version}/users/consents` |
| POST | `/users/consents` | Append updated account consent choices to history | Optional `preferences`, `analytics` checkboxes | `PATCH /api/{api_version}/users/consents` |
| POST | `/users/consents/import` | Import this browser's current cookie consent snapshot | `cookie_consent` (hidden form value) | `POST /api/{api_version}/users/consents/import` |
| GET | `/users/consents` | Current user's consent settings and append-only history | None | `GET /api/{api_version}/users/consents` |
| POST | `/users/consents` | Update account consent preferences | Optional `preferences`, `analytics` checkboxes | `PATCH /api/{api_version}/users/consents` |
| GET | `/users/settings/email` | Account and notification email settings | None | N/A |
| POST | `/users/settings/email/account` | Change account email and send verification link | `email`, `current_password`, and when enabled `totp_code` | N/A |
| POST | `/users/settings/email/notification` | Set notification email and send verification link | `email`, `current_password` | N/A |
| POST | `/users/settings/email/notification/remove` | Remove notification email | No fields besides the CSRF token | N/A |
| POST | `/users/settings/email/use-account` | Use account email for notifications | Optional `use_account_email` checkbox | N/A |
| GET | `/server/auth/verify/{token}` | Validate a pending email change without applying it | None | N/A |
| POST | `/server/auth/verify/{token}` | Apply a pending email change after mailbox confirmation | No fields besides the CSRF token | `POST /api/{api_version}/server/auth/verify` with `{ "token": "{token}" }` |
| GET | `/users/settings/appearance` | Current user's appearance settings | None | `GET /api/{api_version}/users/settings/appearance` |
| GET | `/users/security` | Current user's security settings hub | None | N/A |
| GET | `/users/security/sessions` | Current user's active sessions | None | `GET /api/{api_version}/users/security/sessions` |
| POST | `/users/security/sessions/{session_id}/revoke` | Revoke one of the current user's sessions | No fields besides CSRF token and submit ID | `DELETE /api/{api_version}/users/security/sessions/{session_id}` |
| GET | `/users/security/password` | Change current user's password | None | `N/A` |
| POST | `/users/security/password` | Change current user's password | `current_password`, `new_password`, `confirm_password` | `POST /api/{api_version}/users/security/password` |
| GET | `/users/security/2fa` | Review and configure authenticator-based two-factor authentication | None | `GET /api/{api_version}/users/security/2fa` |
| POST | `/users/security/2fa/start` | Start TOTP enrollment | `current_password` | `POST /api/{api_version}/users/security/2fa/start` |
| POST | `/users/security/2fa/verify` | Verify the pending authenticator code and show recovery keys once | `code` | `POST /api/{api_version}/users/security/2fa/verify` |
| POST | `/users/security/2fa/disable` | Disable two-factor authentication | `current_password` and exactly one of `totp_code` or `recovery_key` | `POST /api/{api_version}/users/security/2fa/disable` |
| GET | `/users/security/recovery` | Review and regenerate recovery keys | None | `GET /api/{api_version}/users/security/recovery` |
| POST | `/users/security/recovery/regenerate` | Regenerate recovery keys and show them once | `current_password` and required second factor | `POST /api/{api_version}/users/security/recovery/regenerate` |
| POST | `/users/security/recovery-keys/ack` | Acknowledge saving newly issued recovery keys | `acknowledgement_id`, `acknowledged=true` | `POST /api/{api_version}/users/security/recovery-keys/ack` |
| GET | `/users/security/passkeys` | Review and manage account passkeys | None | `GET /api/{api_version}/users/security/passkeys` |
| POST | `/users/security/passkeys/registration/start` | Start passkey registration | `current_password` | `POST /api/{api_version}/users/security/passkeys/registration/start` |
| POST | `/users/security/passkeys/registration/complete` | Complete passkey registration and show recovery keys once | `challenge_id`, `credential`, `name` | `POST /api/{api_version}/users/security/passkeys/registration/complete` |
| POST | `/users/security/passkeys/{passkey_id}/revoke` | Revoke one of the current user's passkeys | `current_password` | `DELETE /api/{api_version}/users/security/passkeys/{passkey_id}` |
| GET | `/users/tokens` | Current user's API token list | None | `GET /api/{api_version}/users/tokens` |
| GET | `/vms` | Visible virtual machines and workload forms | None | `GET /api/{api_version}/vms` |
| GET | `/containers` | Visible containers and workload forms | None | `GET /api/{api_version}/containers` |
| GET | `/workspaces` | Approved developer images and the caller's workspaces | None | `GET /api/{api_version}/workspace-images` and `GET /api/{api_version}/workspaces` |
| POST | `/workspaces` | Create a workspace from an approved image | `image_id`, `name`, `runtime` (`docker` or `incus`), `cpus`, `memory_mb`, `disk_gb`, optional `host_id` (registered agent UUID, `agents.id`; empty means unassigned) | `POST /api/{api_version}/workspaces` |
| POST | `/workspaces/{workspace_id}/operations` | Start, stop, or restart an owned workspace | `action` (`start`, `stop`, or `restart`) | `POST /api/{api_version}/workspaces/{workspace_id}/operations` |
| POST | `/workspaces/{workspace_id}/console` | Open the workspace's declared console mode | `mode` is selected from the image's approved console descriptor; the server issues a short-lived session ticket | `POST /api/{api_version}/workspaces/{workspace_id}/console-sessions` |
| GET | `/workspaces/{workspace_id}/console` | Browser WebSocket console session | One-time session ticket; workspace ownership is checked again at upgrade | `GET /api/{api_version}/workspaces/{workspace_id}/console` |
| POST | `/workspaces/{workspace_id}/delete` | Delete an owned workspace and its data | `confirm` (workspace name, typed) | `DELETE /api/{api_version}/workspaces/{workspace_id}` |
| GET | `/server/{admin_path}/workspace-registries` | Review and manage Kasm registry feeds and approved workspace images | None | `GET /api/{api_version}/server/{admin_path}/workspace-registries` |
| POST | `/server/{admin_path}/workspace-registries` | Add a third-party Kasm registry feed | `name`, `url` (HTTPS) | `POST /api/{api_version}/server/{admin_path}/workspace-registries` |
| POST | `/server/{admin_path}/workspace-registries/refresh` | Refresh registry metadata and image digests | `registry_id` or `all=true` | `POST /api/{api_version}/server/{admin_path}/workspace-registries/refresh` |
| POST | `/server/{admin_path}/workspace-registries/approve` | Approve a reviewed image entry for user launch | `image_id`, `approved` | `PATCH /api/{api_version}/server/{admin_path}/workspace-images/{image_id}` |
| POST | `/server/{admin_path}/workspace-registries/delete` | Remove a third-party registry source | `registry_id`, `confirm` (registry name, typed) | `DELETE /api/{api_version}/server/{admin_path}/workspace-registries/{registry_id}` |
| GET | `/storage` | Visible storage resources and forms | None | `GET /api/{api_version}/storage` |
| GET | `/server/{admin_path}` | Admin dashboard | None | `GET /api/{api_version}/server/{admin_path}/system/status` |
| GET | `/server/{admin_path}/system` | Server health and status | None | `GET /api/{api_version}/server/{admin_path}/system/status` |
| GET | `/server/{admin_path}/system/config` | Current non-secret server configuration | None | `GET /api/{api_version}/server/{admin_path}/system/config` |
| GET | `/server/{admin_path}/settings` | Server settings overview | None | `GET /api/{api_version}/server/{admin_path}/system/config` |
| POST | `/server/{admin_path}/settings` | Save server settings and self-healing retry pacing | `port`, `fqdn`, `address`, `mode`, `daemonize`, `pidfile`, `self_healing_retry_interval` (1–86400 seconds), `self_healing_max_attempts` (0 for unlimited) | `PUT /api/{api_version}/server/{admin_path}/system/config` |
| GET | `/server/{admin_path}/branding` | Current branding and theme values | None | N/A |
| GET | `/server/{admin_path}/seo` | Search and social metadata settings | None | `GET /api/{api_version}/server/{admin_path}/seo` |
| POST | `/server/{admin_path}/seo` | Save search and social metadata | `keywords`, `author`, `og_image`, `twitter_handle`, `title_separator`, `canonical`, `meta_tags`, `noindex`, OpenGraph and Twitter fields | `PATCH /api/{api_version}/server/{admin_path}/seo` |
| GET | `/server/{admin_path}/security/settings` | Security policy configuration | None | `GET /api/{api_version}/server/{admin_path}/security/settings` |
| POST | `/server/{admin_path}/security/settings` | Save rate limits, lockout, IP blocking, and browser policy settings | Per-class rate limits, CORS/CSP/HSTS, lockout, IP block, and admin path fields | `PATCH /api/{api_version}/server/{admin_path}/security/settings` |
| GET | `/server/{admin_path}/security/ratelimit` | View read, write, and health request limits | None | `GET /api/{api_version}/server/{admin_path}/security/ratelimit` |
| POST | `/server/{admin_path}/security/ratelimit` | Save per-class request limits and windows | `rate_limit_read_requests`, `rate_limit_read_window`, `rate_limit_write_requests`, `rate_limit_write_window`, `rate_limit_health_requests`, `rate_limit_health_window` | `PATCH /api/{api_version}/server/{admin_path}/security/ratelimit` |
| GET | `/server/{admin_path}/ssl` | TLS settings, certificate inventory, source, expiry, and renewal state | None | `GET /api/{api_version}/server/{admin_path}/ssl` and `/ssl/dns-credentials` |
| POST | `/server/{admin_path}/ssl` | Save TLS listener and Let's Encrypt settings; show restart requirement when listener enablement changes | `ssl_enabled`, `letsencrypt_enabled`, `letsencrypt_email`, `challenge`, `dns_provider`, newline- or comma-separated `domains`, `letsencrypt_staging`, `current_password`, optional `totp_code` or `recovery_key`, `reason` | `PATCH /api/{api_version}/server/{admin_path}/ssl` |
| POST | `/server/{admin_path}/ssl/renew` | Force renewal of an app-managed Let's Encrypt certificate | `domain`, `current_password`, optional `totp_code` or `recovery_key`, `reason` | `POST /api/{api_version}/server/{admin_path}/ssl/renew` |
| POST | `/server/{admin_path}/ssl/dns-credentials` | Set or clear DNS-01 credentials without displaying stored values | Existing `credential_{variable}` write-only fields, `remove_{variable}`, optional `credential_name`/`credential_value`, `clear`, `current_password`, optional `totp_code` or `recovery_key`, `reason` | `PATCH /api/{api_version}/server/{admin_path}/ssl/dns-credentials` |
| GET | `/server/{admin_path}/scheduler` | Scheduled task run-state inventory | None | N/A |
| GET | `/server/{admin_path}/scheduler/{id}` | Scheduled task details and recent run history | None | N/A |
| POST | `/server/{admin_path}/scheduler/{id}` | Change a scheduled task's frequency | `schedule` (preset or cron expression) | `PATCH /api/{api_version}/server/{admin_path}/scheduler/{id}` |
| POST | `/server/{admin_path}/scheduler/{id}/run` | Request a one-time task run | No fields besides CSRF token and submit ID | `POST /api/{api_version}/server/{admin_path}/scheduler/{id}/run` |
| POST | `/server/{admin_path}/scheduler/{id}/enable` | Enable an eligible scheduled task | No fields besides CSRF token and submit ID | `POST /api/{api_version}/server/{admin_path}/scheduler/{id}/enable` |
| POST | `/server/{admin_path}/scheduler/{id}/disable` | Disable an eligible scheduled task | No fields besides CSRF token and submit ID | `POST /api/{api_version}/server/{admin_path}/scheduler/{id}/disable` |
| GET | `/server/{admin_path}/admins` | Signed-in administrator account and aggregate administrator count | None | `GET /api/{api_version}/server/{admin_path}/admins/count` |
| GET | `/server/{admin_path}/admins/invite` | Create invitations and review only invitations created by the signed-in administrator | None | `GET /api/{api_version}/server/{admin_path}/admins/invites` |
| POST | `/server/{admin_path}/admins/invite` | Create an administrator invitation and show its one-time URL | Optional `expires_at` (RFC 3339 UTC), `max_uses` (default 1; 1–100 or 0 for explicit unlimited use) | `POST /api/{api_version}/server/{admin_path}/admins/invite` |
| POST | `/server/{admin_path}/admins/invites/{id}/revoke` | Revoke an invitation created by the signed-in administrator | No fields besides CSRF token and submit ID | `DELETE /api/{api_version}/server/{admin_path}/admins/invites/{id}` |
| POST | `/server/{admin_path}/admins/{username}/disable` | Disable a currently signed-in administrator account | `reason` (10–500 characters) | `POST /api/{api_version}/server/{admin_path}/admins/{username}/disable` |
| POST | `/server/{admin_path}/admins/{username}/enable` | Re-enable a known administrator account | `reason` (10–500 characters) | `POST /api/{api_version}/server/{admin_path}/admins/{username}/enable` |
| POST | `/server/{admin_path}/admins/{username}/delete` | Delete a known non-primary administrator account | `confirm` (the username, typed) | `DELETE /api/{api_version}/server/{admin_path}/admins/{username}` |
| GET | `/server/{admin_path}/maintenance` | Read-only maintenance status and recovery guidance | None | N/A |
| GET | `/server/{admin_path}/metrics` | Current metrics snapshot and endpoint status | None | N/A |
| POST | `/server/{admin_path}/metrics` | Save metrics collection, endpoint, bucket, and authentication settings; rotate selected service tokens | `metrics-enabled`, `metrics-root`, `metrics-system`, `metrics-runtime`, `metrics-unauthenticated`, `confirm_unauthenticated` when enabling unauthenticated access, ordered `duration_buckets` and `size_buckets`, optional `rotate_prometheus_token`, `rotate_grafana_token`, `rotate_loki_token` | N/A |
| GET | `/server/{admin_path}/email` | Review and edit SMTP delivery settings and sender identity without exposing secrets | None | `GET /api/{api_version}/server/{admin_path}/email` |
| POST | `/server/{admin_path}/email` | Save email transport and sender settings; optionally set or clear the write-only SMTP password | `smtp_host`, `smtp_port`, `smtp_username`, `smtp_tls`, `smtp_password` (empty preserves), `clear_smtp_password`, `from_name`, `from_email` | `PATCH /api/{api_version}/server/{admin_path}/email` |
| POST | `/server/{admin_path}/email/test` | Queue a test email to the explicit address or the signed-in administrator's notification/account address | Optional `recipient` | `POST /api/{api_version}/server/{admin_path}/email/test` |
| GET | `/server/{admin_path}/email/templates` | Review available built-in and customized email templates | None | `GET /api/{api_version}/server/{admin_path}/email/templates` |
| GET | `/server/{admin_path}/email/templates` | List and edit one localized template | Optional query `name`, `lang` | N/A |
| POST | `/server/{admin_path}/email/templates/{name}` | Save one validated custom email template | `subject`, `body`, `lang` | `PUT /api/{api_version}/server/{admin_path}/email/templates/{name}` |
| POST | `/server/{admin_path}/email/templates/{name}/reset` | Restore the embedded default template after confirmation | `confirm=RESET`, `lang` | `POST /api/{api_version}/server/{admin_path}/email/templates/{name}/reset` |
| POST | `/server/{admin_path}/email/templates/{name}/preview` | Render unsaved subject and body with sample data | `subject`, `body`, `lang` | `POST /api/{api_version}/server/{admin_path}/email/templates/{name}/preview` |
| POST | `/server/{admin_path}/email/templates/{name}/test` | Send the saved template to one validated address | `recipient`, `lang` | `POST /api/{api_version}/server/{admin_path}/email/templates/{name}/test` |
| GET | `/server/{admin_path}/updates` | Release status and update settings | None | `GET /api/{api_version}/server/{admin_path}/updates` |
| POST | `/server/{admin_path}/updates` | Save update channel, automatic installation, defer period, and minimum client versions | `update.branch`, `update.auto_install`, `update.defer_days`, `update.cli_min_version`, `update.agent_min_version` | `PATCH /api/{api_version}/server/{admin_path}/updates` |
| POST | `/server/{admin_path}/updates/check` | Run a release check | None | `POST /api/{api_version}/server/{admin_path}/updates/check` |
| POST | `/server/{admin_path}/updates/apply` | Stage the verified available update and request a supervised restart | `confirm` must equal `UPDATE`; CSRF token and submit ID | `POST /api/{api_version}/server/{admin_path}/updates/apply` |
| POST | `/server/{admin_path}/updates/dismiss` | Hide the currently available release for the signed-in administrator | `version` | `POST /api/{api_version}/server/{admin_path}/updates/dismiss` |
| GET | `/server/{admin_path}/logs` | Review sanitized access, error, audit, security, or debug events | Optional `type`, `q`, `since`, `until`, `limit`, opaque `cursor`, and `refresh=0|1` | N/A |
| GET | `/server/{admin_path}/logs/{type}` | Review a bounded newest-first log view with text and UTC time filters | Optional `q`, `since`, `until`, `limit`, and opaque `cursor` | N/A |
| GET | `/server/{admin_path}/logs/{type}/download` | Download the configured active log file | None | N/A |
| GET | `/server/{admin_path}/logs/{type}/export` | Download a filtered export as a streamed, no-store attachment; preserve stored lines and record `log.exported` with filters and entry count | Query `format`, optional `since`, `until`, `q`, and `limit` | `GET /api/{api_version}/server/{admin_path}/logs/{type}/export` |
| POST | `/server/{admin_path}/logs/{type}/clear` | Clear a non-audit active log file | `confirm` must equal `CLEAR`; CSRF token and submit ID | N/A |
| GET | `/server/{admin_path}/security` | Security policy overview | None | N/A |
| GET | `/server/{admin_path}/security/keypair` | Review project security-report keypair metadata and export the public key when active | None | N/A |
| GET | `/server/{admin_path}/security/keypair/public` | Download the active public key | None | N/A |
| POST | `/server/{admin_path}/security/keypair/generate` | Generate the project report-signing and encryption keypair when absent | CSRF token and submit ID | N/A |
| POST | `/server/{admin_path}/security/keypair/republish` | Retry pending or failed configured keyserver submissions | CSRF token and submit ID | N/A |
| POST | `/server/{admin_path}/security/keypair/rotate` | Re-encrypt retained reports and rotate the project keypair | `current_password`, optional `second_factor_kind` and `second_factor`, exact `confirmation=ROTATE PGP KEY`, `reason` (10–500 characters) | N/A |
| POST | `/server/{admin_path}/security/keypair/private` | Export the decrypted private key once | `current_password`, optional `second_factor_kind` and `second_factor`, exact `confirmation=EXPORT PGP KEY`, `reason` (10–500 characters) | N/A |
| POST | `/server/{admin_path}/security/keypair/import` | Import a private key after identity validation or explicit mismatch override | `armored_key`, `allow_identity_mismatch`, `current_password`, optional `second_factor_kind` and `second_factor`, exact `confirmation=IMPORT PGP KEY`, `reason` (10–500 characters) | N/A |
| POST | `/server/{admin_path}/security/keypair/delete` | Delete the project keypair after warning that retained encrypted reports become unreadable | `current_password`, optional `second_factor_kind` and `second_factor`, exact `confirmation=DELETE PGP KEY`, `reason` (10–500 characters) | N/A |
| GET | `/server/{admin_path}/security/reports` | List security reports by triage status without exposing encrypted report bodies | Optional `status`, `page` (default 1), `limit` (default 250; 1–250) | `GET /api/{api_version}/server/{admin_path}/security/reports` |
| GET | `/server/security/report/{tracking_id}` | Show a private one-use-per-day progress page for the researcher using the emailed token | Query `token` | N/A; calls the one-use token-gated status service |
| GET | `/server/{admin_path}/security/reports/{tracking_id}` | View report metadata and authorized decrypted report details with triage controls | None | `GET /api/{api_version}/server/{admin_path}/security/reports/{tracking_id}` |
| POST | `/server/{admin_path}/security/reports/{tracking_id}` | Update report triage metadata and review state | `status`, `severity`, `researcher_comment`, `disclosure_date`, `cve_id` | `PATCH /api/{api_version}/server/{admin_path}/security/reports/{tracking_id}` |
| GET | `/server/{admin_path}/security/auth/{kind}` | Review non-secret provider status for OIDC, LDAP, or SAML | None | `GET /api/{api_version}/server/{admin_path}/security/auth/{kind}/providers` |
| GET | `/server/{admin_path}/security/auth/{kind}/new` | Provider setup entry page for OIDC, LDAP, or SAML | None | `GET /api/{api_version}/server/{admin_path}/security/auth/{kind}/providers` |
| GET | `/server/{admin_path}/security/auth/{kind}/{provider}` | Review and edit non-secret provider settings and credential presence | None | `GET /api/{api_version}/server/{admin_path}/security/auth/{kind}/providers/{provider}` |
| POST | `/server/{admin_path}/security/auth/{kind}/new` | Create an OIDC, LDAP, or SAML provider using validated provider settings; `candidate=true` tests without saving | `provider_name`, `display_name`, `settings` (non-secret YAML), `enabled`, and OIDC `secret_value` or LDAP `secret_value` (write-only) | `POST /api/{api_version}/server/{admin_path}/security/auth/{kind}/providers` |
| POST | `/server/{admin_path}/security/auth/{kind}/{provider}` | Update provider settings; blank secret fields preserve existing credentials; `candidate=true` tests without saving | `provider_name` (fixed), `display_name`, `settings` (non-secret YAML), `enabled`, optional write-only `secret_value` or `clear_secret` (provider must be disabled) | `PATCH /api/{api_version}/server/{admin_path}/security/auth/{kind}/providers/{provider}` |
| POST | `/server/{admin_path}/security/auth/{kind}/{provider}/enabled` | Enable or disable one identity provider | `enabled` (`0` or `1`) | `PATCH /api/{api_version}/server/{admin_path}/security/auth/{kind}/providers/{provider}` |
| POST | `/server/{admin_path}/security/auth/{kind}/{provider}/test` | Test one configured identity provider or test candidate form settings without saving | No fields for saved configuration; candidate submission includes `candidate=true`, `provider_name`, `display_name`, `settings`, `enabled`, and write-only secret fields | `POST /api/{api_version}/server/{admin_path}/security/auth/{kind}/providers/{provider}/test` |
| POST | `/server/{admin_path}/security/auth/{kind}/{provider}/group-test` | Evaluate configured group-to-role mapping without saving | `groups` (one group per line) | N/A |
| POST | `/server/{admin_path}/security/auth/{kind}/{provider}/remove` | Remove a provider after typed confirmation | `confirm` (provider name) | `DELETE /api/{api_version}/server/{admin_path}/security/auth/{kind}/providers/{provider}` |
| GET | `/server/{admin_path}/security/auth/saml/{provider}/metadata` | Download the provider's service-provider metadata XML | None | `GET /api/{api_version}/server/{admin_path}/security/auth/saml/providers/{provider}/metadata` |
| POST | `/server/{admin_path}/security/auth/saml/{provider}/certificate` | Generate or rotate the provider certificate, or install an operator-supplied matching PEM certificate and private key | `mode` (`generate` or `upload`); upload mode includes `certificate` and `private_key` PEM text fields; CSRF and submit ID | `POST /api/{api_version}/server/{admin_path}/security/auth/saml/providers/{provider}/certificate` |
| GET | `/server/{admin_path}/security/firewall` | Security and firewall policy overview | None | N/A |
| GET | `/server/{admin_path}/security/allowlist` | Trusted IP and CIDR allowlist | None | `GET /api/{api_version}/server/{admin_path}/security/allowlist` |
| POST | `/server/{admin_path}/security/allowlist` | Add a trusted IP or network | `cidr`, optional `note` | `POST /api/{api_version}/server/{admin_path}/security/allowlist` |
| POST | `/server/{admin_path}/security/allowlist/{id}/delete` | Remove a trusted IP or network | No fields besides CSRF token and submit ID | `DELETE /api/{api_version}/server/{admin_path}/security/allowlist/{id}` |
| GET | `/server/{admin_path}/security/locked-accounts` | Locked user and administrator accounts | None | `GET /api/{api_version}/server/{admin_path}/security/locked-accounts` |
| POST | `/server/{admin_path}/security/locked-accounts/{kind}/{id}/unlock` | Unlock a locked account | No fields besides CSRF token and submit ID | `DELETE /api/{api_version}/server/{admin_path}/security/locked-accounts/{kind}/{id}` |
| GET | `/server/{admin_path}/security/blocked-ips` | Review active IP blocks and retained history, with manual block forms | None | `GET /api/{api_version}/server/{admin_path}/security/blocked-ips` |
| GET | `/server/{admin_path}/security/blocked-ips/{ip}` | Review one IP block and related audit events | None | `GET /api/{api_version}/server/{admin_path}/security/blocked-ips/{ip}` |
| GET | `/server/{admin_path}/security/blocked-ips/export` | Download active IP blocks as CSV or JSON | Optional query `format=csv|json` | `GET /api/{api_version}/server/{admin_path}/security/blocked-ips/export` |
| POST | `/server/{admin_path}/security/blocked-ips` | Manually block an IP address or CIDR | `ip`, optional `reason`, optional `duration` (empty means permanent) | `POST /api/{api_version}/server/{admin_path}/security/blocked-ips` |
| POST | `/server/{admin_path}/security/blocked-ips/{ip}/delete` | Release an IP block | No fields besides CSRF token and submit ID | `DELETE /api/{api_version}/server/{admin_path}/security/blocked-ips/{ip}` |
| POST | `/server/{admin_path}/security/blocked-ips/{ip}/extend` | Extend an IP block | `duration` (`1m` through `365d`) | `PATCH /api/{api_version}/server/{admin_path}/security/blocked-ips/{ip}` with `{ "extend": "{duration}" }` |
| POST | `/server/{admin_path}/security/blocked-ips/{ip}/permanent` | Make an IP block permanent | No fields besides CSRF token and submit ID | `PATCH /api/{api_version}/server/{admin_path}/security/blocked-ips/{ip}` with `{ "permanent": true }` |
| POST | `/server/{admin_path}/security/blocked-ips/expired/delete` | Delete expired IP block history | No fields besides CSRF token and submit ID | `DELETE /api/{api_version}/server/{admin_path}/security/blocked-ips/expired` |
| POST | `/server/{admin_path}/security/blocked-ips/bulk` | Unblock selected IPs | `action=unblock`, repeated `ip` values (1–500) | `POST /api/{api_version}/server/{admin_path}/security/blocked-ips/bulk` |
| GET | `/server/{admin_path}/network` | Network and listener settings | None | N/A |
| GET | `/server/{admin_path}/{admin_username}/profile` | Signed-in administrator profile and email status | None | N/A |
| POST | `/server/{admin_path}/{admin_username}/profile` | Change the signed-in administrator's account email | `email`, `current_password`, and `totp_code` when enabled | `PATCH /api/{api_version}/server/{admin_path}/{admin_username}/profile` |
| GET | `/server/{admin_path}/{admin_username}/preferences` | Administrator appearance and display preferences | None | `GET /api/{api_version}/server/{admin_path}/{admin_username}/preferences` |
| POST | `/server/{admin_path}/{admin_username}/preferences` | Save administrator appearance and display preferences | `theme`, `font_size`, `reduce_motion`, `date_format`, `time_format` | `PATCH /api/{api_version}/server/{admin_path}/{admin_username}/preferences` |
| GET | `/server/{admin_path}/{admin_username}/notifications` | Administrator personal notification center | None | `GET /api/{api_version}/server/{admin_path}/{admin_username}/notifications` |
| POST | `/server/{admin_path}/{admin_username}/notifications/{notification_id}/read` | Mark one personal notification as read | No fields besides CSRF token and submit ID | `POST /api/{api_version}/server/{admin_path}/{admin_username}/notifications/{notification_id}/read` |
| POST | `/server/{admin_path}/{admin_username}/notifications/read-all` | Mark all personal notifications as read | No fields besides CSRF token and submit ID | `POST /api/{api_version}/server/{admin_path}/{admin_username}/notifications/read-all` |
| POST | `/server/{admin_path}/{admin_username}/notifications/clear` | Clear the signed-in administrator's notification center | `confirm=CLEAR` | `DELETE /api/{api_version}/server/{admin_path}/{admin_username}/notifications` |
| GET | `/server/{admin_path}/{admin_username}/notifications/preferences` | Administrator notification delivery preferences | None | `GET /api/{api_version}/server/{admin_path}/{admin_username}/notifications/preferences` |
| POST | `/server/{admin_path}/{admin_username}/notifications/preferences` | Save administrator notification delivery preferences | Per-event `webui.*` and `email.*` checkboxes; required security events stay enabled | `PATCH /api/{api_version}/server/{admin_path}/{admin_username}/notifications/preferences` |
| POST | `/server/{admin_path}/{admin_username}/profile/notification-email` | Change or align the signed-in administrator's notification email | `email` or `action=use_account_email`, `current_password`, and `totp_code` when enabled | `PATCH /api/{api_version}/server/{admin_path}/{admin_username}/profile` |
| GET | `/server/{admin_path}/{admin_username}/profile/security` | Administrator two-factor and recovery status | None | N/A |
| GET | `/server/{admin_path}/{admin_username}/profile/security/totp/setup` | Begin administrator authenticator enrollment | None | N/A |
| POST | `/server/{admin_path}/{admin_username}/profile/security/totp/setup` | Create a pending authenticator enrollment | `current_password` | `POST /api/{api_version}/server/{admin_path}/{admin_username}/profile/security/totp/setup` |
| POST | `/server/{admin_path}/{admin_username}/profile/security/totp/verify` | Verify authenticator code and show recovery keys once | `code` | `POST /api/{api_version}/server/{admin_path}/{admin_username}/profile/security/totp/verify` |
| POST | `/server/{admin_path}/{admin_username}/profile/security/recovery-keys/ack` | Acknowledge saving administrator recovery keys | `acknowledgement_id`, `acknowledged=true`, confirmation checkbox | `POST /api/{api_version}/server/{admin_path}/{admin_username}/profile/security/recovery-keys/ack` |
| POST | `/server/{admin_path}/{admin_username}/profile/security/totp/disable` | Disable administrator authenticator protection | `current_password` and exactly one `totp_code` or `recovery_key` | `POST /api/{api_version}/server/{admin_path}/{admin_username}/profile/security/totp/disable` |
| POST | `/server/{admin_path}/{admin_username}/profile/security/totp/recovery-keys` | Regenerate administrator recovery keys and show them once | `current_password` and required second factor when configured | `POST /api/{api_version}/server/{admin_path}/{admin_username}/profile/security/totp/recovery-keys` |
| GET | `/server/{admin_path}/{admin_username}/profile/security/passkey/setup` | Begin administrator passkey enrollment | None | N/A |
| POST | `/server/{admin_path}/{admin_username}/profile/security/passkey/setup` | Start a session-bound WebAuthn registration challenge | `current_password` | `POST /api/{api_version}/server/{admin_path}/{admin_username}/profile/security/passkey/setup` |
| POST | `/server/{admin_path}/{admin_username}/profile/security/passkey/register` | Complete passkey registration and show recovery keys once | `challenge_id`, `credential`, `name` | `POST /api/{api_version}/server/{admin_path}/{admin_username}/profile/security/passkey/register` |
| POST | `/server/{admin_path}/{admin_username}/profile/security/passkey/{id}/delete` | Revoke one of the signed-in administrator's passkeys | `current_password` | `DELETE /api/{api_version}/server/{admin_path}/{admin_username}/profile/security/passkey/{id}` |
| GET | `/server/auth/verify/{token}` | Validate a pending administrator email change without applying it | None | N/A |
| POST | `/server/auth/verify/{token}` | Confirm and apply the pending administrator email change | No fields besides CSRF token and submit ID | `POST /api/{api_version}/server/auth/verify` with `{ "token": "{token}" }` |
| GET | `/server/{admin_path}/network/geoip` | GeoIP databases, country policies, and operator-defined presets | None | `GET /api/{api_version}/server/{admin_path}/network/geoip` |
| GET | `/server/{admin_path}/network/blocklists` | Blocklist policy, configured sources, and IP check result | Optional query `ip` | `GET /api/{api_version}/server/{admin_path}/network/blocklists` |
| POST | `/server/{admin_path}/network/blocklists` | Save blocklist enforcement settings | `enabled`, `auto_update`, `action`, `reject_message`, `log_blocked` | `PATCH /api/{api_version}/server/{admin_path}/network/blocklists` |
| POST | `/server/{admin_path}/network/blocklists/update` | Refresh all enabled blocklist sources | No fields besides CSRF token and submit ID | `POST /api/{api_version}/server/{admin_path}/network/blocklists/update` |
| POST | `/server/{admin_path}/network/blocklists/sources` | Add a blocklist source | `id`, `type`, `url`, `format`, `enabled` | `POST /api/{api_version}/server/{admin_path}/network/blocklists/sources` |
| POST | `/server/{admin_path}/network/blocklists/sources/{id}` | Update a blocklist source | `type`, `url`, `format`, `enabled`; source ID is immutable in the path | `PATCH /api/{api_version}/server/{admin_path}/network/blocklists/sources/{id}` |
| POST | `/server/{admin_path}/network/blocklists/sources/{id}/remove` | Remove a blocklist source | `confirm` (source ID typed) | `DELETE /api/{api_version}/server/{admin_path}/network/blocklists/sources/{id}` |
| POST | `/server/{admin_path}/network/geoip` | Save GeoIP country policy, content restrictions, and presets | `deny_countries`, `allow_countries`, `unknown_behavior`, `tor_behavior`, `content_restrictions`, `presets`, optional `preset_name`, `preset_source` | `PATCH /api/{api_version}/server/{admin_path}/network/geoip` |
| POST | `/server/{admin_path}/network/geoip/update` | Update local GeoIP databases | No fields besides CSRF token and submit ID | `POST /api/{api_version}/server/{admin_path}/network/geoip/update` |
| GET | `/server/{admin_path}/network/blocklists` | Blocklist policy, configured sources, and IP check result | Optional query `ip` | `GET /api/{api_version}/server/{admin_path}/network/blocklists` |
| POST | `/server/{admin_path}/network/blocklists` | Save blocklist enforcement settings | `enabled`, `auto_update`, `action`, `reject_message`, `log_blocked` | `PATCH /api/{api_version}/server/{admin_path}/network/blocklists` |
| POST | `/server/{admin_path}/network/blocklists/update` | Refresh all enabled blocklist sources | No fields besides CSRF token and submit ID | `POST /api/{api_version}/server/{admin_path}/network/blocklists/update` |
| POST | `/server/{admin_path}/network/blocklists/sources` | Add a blocklist source | `id`, `type`, `url`, `format`, `enabled` | `POST /api/{api_version}/server/{admin_path}/network/blocklists/sources` |
| POST | `/server/{admin_path}/network/blocklists/sources/{id}` | Update a blocklist source | `type`, `url`, `format`, `enabled`; source ID is immutable in the path | `PATCH /api/{api_version}/server/{admin_path}/network/blocklists/sources/{id}` |
| POST | `/server/{admin_path}/network/blocklists/sources/{id}/remove` | Remove a blocklist source | `confirm` (source ID typed) | `DELETE /api/{api_version}/server/{admin_path}/network/blocklists/sources/{id}` |
| GET | `/server/{admin_path}/network/tor` | Tor hidden-service status and address | None | `GET /api/{api_version}/server/{admin_path}/network/tor` |
| POST | `/server/{admin_path}/network/tor` | Save Tor settings | Tor configuration fields | `PATCH /api/{api_version}/server/{admin_path}/network/tor` |
| POST | `/server/{admin_path}/network/tor/regenerate` | Regenerate the onion address | `confirm=REGENERATE` | `POST /api/{api_version}/server/{admin_path}/network/tor/regenerate` |
| POST | `/server/{admin_path}/network/tor/restart` | Restart Tor | No fields besides CSRF token and submit ID | `POST /api/{api_version}/server/{admin_path}/network/tor/restart` |
| GET | `/server/{admin_path}/network/i2p` | I2P eepsite status, address, and provider | None | `GET /api/{api_version}/server/{admin_path}/network/i2p` |
| POST | `/server/{admin_path}/network/i2p` | Save I2P settings | I2P configuration fields, including `enabled` | `PATCH /api/{api_version}/server/{admin_path}/network/i2p` |
| POST | `/server/{admin_path}/network/i2p/regenerate` | Regenerate the I2P address | `confirm=REGENERATE` | `POST /api/{api_version}/server/{admin_path}/network/i2p/regenerate` |
| POST | `/server/{admin_path}/network/i2p/restart` | Restart I2P | No fields besides CSRF token and submit ID | `POST /api/{api_version}/server/{admin_path}/network/i2p/restart` |
| GET | `/server/{admin_path}/users` | Managed user list and pending activation form | None | `GET /api/{api_version}/server/{admin_path}/users` |
| GET | `/server/{admin_path}/networks` | Virtual networks and network forms | None | `GET /api/{api_version}/server/{admin_path}/networks` |
| GET | `/server/{admin_path}/monitoring` | Monitoring alert rules and alert form | None | `GET /api/{api_version}/server/{admin_path}/monitoring/alerts` |
| GET | `/server/{admin_path}/nodes` | Cluster node inventory | None | `GET /api/{api_version}/server/{admin_path}/nodes` |
| GET | `/server/{admin_path}/security/tokens` | The signed-in administrator's API token inventory | None | `GET /api/{api_version}/server/{admin_path}/security/tokens` |
| GET | `/server/{admin_path}/certificates` | Managed certificate inventory and forms | None | `GET /api/{api_version}/server/{admin_path}/certificates` |
| GET | `/server/{admin_path}/backup-jobs` | Scheduled backup jobs and forms | None | `GET /api/{api_version}/server/{admin_path}/backup-jobs` |
| GET | `/server/{admin_path}/compliance` | Compliance profile inventory and form | None | `GET /api/{api_version}/server/{admin_path}/compliance` |
| GET | `/server/{admin_path}/audit-logs` | Administrative and workload audit history | None | `GET /api/{api_version}/server/{admin_path}/audit-logs` |
| GET | `/server/{admin_path}/security/events` | Security event inventory | None | `GET /api/{api_version}/server/{admin_path}/security/events` |
| POST | `/vms` | Create a virtual machine | `name`, `memory`, `cpus`, `disk_size`, `os_type` | `POST /api/{api_version}/vms` |
| POST | `/vms/update` | Update a virtual machine | `vm_id`, `name`, `memory`, `cpus` | `PUT /api/{api_version}/vms/{vm_id}` |
| POST | `/vms/delete` | Delete a virtual machine | `vm_id`, `confirm` (the VM name, typed) | `DELETE /api/{api_version}/vms/{vm_id}` |
| POST | `/vm-operations` | Start, stop, or restart a virtual machine | `vm_id`, `action` (`start`, `stop`, or `restart`) | `POST /api/{api_version}/vm-operations` |
| POST | `/vms/snapshots` | Create a VM snapshot | `vm_id`, `name` | `POST /api/{api_version}/vms/{vm_id}/snapshots` |
| POST | `/vms/migrations` | Migrate a virtual machine | `vm_id`, `destination_host`, `destination_port` | `POST /api/{api_version}/vms/{vm_id}/migrations` |
| POST | `/containers` | Create a container | `name`, `image`, `memory_mb`, `cpus` | `POST /api/{api_version}/containers` |
| POST | `/containers/update` | Update a container | `container_id`, `name`, `memory_mb`, `cpus` | `PUT /api/{api_version}/containers/{container_id}` |
| POST | `/containers/delete` | Delete a container | `container_id`, `confirm` (the container name, typed) | `DELETE /api/{api_version}/containers/{container_id}` |
| POST | `/container-operations` | Start, stop, or restart a container | `container_id`, `action` (`start`, `stop`, or `restart`) | `POST /api/{api_version}/container-operations` |
| POST | `/users/settings` | Save current user account settings | `display_name`, `bio`, `location`, `website`, `timezone` | `PATCH /api/{api_version}/users/settings` |
| POST | `/users/settings/privacy` | Save current user privacy settings | `visibility`, `show_email` | `PATCH /api/{api_version}/users/settings/privacy` |
| POST | `/users/settings/appearance` | Save current user appearance settings | `theme`, `font_size`, `date_format`, `time_format`, `reduce_motion` | `PATCH /api/{api_version}/users/settings/appearance` |
| GET | `/users/settings/notifications` | Read current user's per-event notification preferences | None | `GET /api/{api_version}/users/notifications/preferences` |
| POST | `/users/settings/notifications` | Save current user's per-event notification preferences | `webui.profile_updated`, `webui.api_token_created`, `webui.api_token_revoked`; required security events are locked on and omitted | `PATCH /api/{api_version}/users/notifications/preferences` |
| GET | `/server/auth/activate/{token}` | Validate an activation link and render the password form without consuming it | None | `GET /api/{api_version}/server/auth/activate/{token}` |
| POST | `/server/auth/activate/{token}` | Set the user's password and consume the activation link | `password`, `confirm_password` | `POST /api/{api_version}/server/auth/activate/{token}` |
| POST | `/server/{admin_path}/networks` | Create a virtual network | `name`, `network_cidr`, `network_type`, `vlan_id` | `POST /api/{api_version}/networks` |
| POST | `/server/{admin_path}/networks/update` | Update a virtual network | `network_id`, `name`, `network_cidr`, `network_type`, `vlan_id` | `PUT /api/{api_version}/networks/{network_id}` |
| POST | `/server/{admin_path}/networks/delete` | Delete a virtual network | `network_id`, `confirm` (the network name, typed) | `DELETE /api/{api_version}/networks/{network_id}` |
| POST | `/storage/pools` | Create a storage pool | `name`, `pool_type` (`directory`) | `POST /api/{api_version}/storage/pools` |
| POST | `/storage/pools/delete` | Delete a storage pool | `pool_id`, `confirm` (the pool name, typed) | `DELETE /api/{api_version}/storage/pools/{pool_id}` |
| POST | `/storage/volumes` | Create a storage volume | `pool_id`, `name`, `size_bytes`, optional `user_id` for administrators | `POST /api/{api_version}/storage/volumes` |
| POST | `/storage/volumes/delete` | Delete a storage volume | `volume_id`, `confirm` (the volume name, typed) | `DELETE /api/{api_version}/storage/volumes/{volume_id}` |
| POST | `/storage/backups` | Create a VM backup | `source_type` (`vm`), `source_id`, optional `password` | `POST /api/{api_version}/storage/backups` |
| POST | `/server/{admin_path}/monitoring/alerts` | Create a monitoring alert | `name`, `metric`, `operator`, `threshold`, `severity`, optional `enabled` | `POST /api/{api_version}/monitoring/alerts` |
| POST | `/server/{admin_path}/users` | Create a pending resource-user account and show an activation link once when email delivery is unavailable | `username`, optional `email`, `role` (default `user`); the user chooses a password from the one-use link | `POST /api/{api_version}/server/{admin_path}/users` |
| POST | `/server/{admin_path}/security/tokens/{token_id}/revoke` | Revoke the signed-in administrator's API token | No fields besides CSRF token and submit ID | `DELETE /api/{api_version}/server/{admin_path}/security/tokens/{token_id}` |
| POST | `/server/{admin_path}/security/tokens/{token_id}/rotate` | Rotate the signed-in administrator's API token and show its replacement once | No fields besides CSRF token and submit ID | `POST /api/{api_version}/server/{admin_path}/security/tokens/{token_id}/rotate` |
| POST | `/server/{admin_path}/certificates` | Request or register a certificate | `domain`, `cert_type`, `auto_renew` | `POST /api/{api_version}/server/{admin_path}/certificates` |
| POST | `/server/{admin_path}/certificates/delete` | Remove a certificate | `cert_id`, `confirm` (the domain, typed) | `DELETE /api/{api_version}/server/{admin_path}/certificates/{cert_id}` |
| POST | `/server/{admin_path}/backup-jobs` | Create a scheduled backup job | `name`, `schedule`, `source_type`, `source_id`, `destination` | `POST /api/{api_version}/server/{admin_path}/backup-jobs` |
| POST | `/server/{admin_path}/backup-jobs/update` | Update a scheduled backup job | `job_id`, `name`, `schedule`, `source_type`, `source_id`, `destination`, `enabled` | `PUT /api/{api_version}/server/{admin_path}/backup-jobs/{job_id}` |
| POST | `/server/{admin_path}/backup-jobs/delete` | Delete a scheduled backup job | `job_id`, `confirm` (the job name, typed) | `DELETE /api/{api_version}/server/{admin_path}/backup-jobs/{job_id}` |
| POST | `/server/{admin_path}/compliance` | Update a compliance profile | `type`, `enabled`, `settings` (JSON object) | `PUT /api/{api_version}/server/{admin_path}/compliance/{type}` |

### Roles & permissions

- **Server administrator:** configures and operates the CasVPS installation, hosts, cluster, security settings, and all managed resources.
- **Resource user:** uses resources assigned to them and may perform permitted lifecycle and configuration actions on those resources. They must not gain access to another user's resources or host-wide administrative controls.
- **Workspace user:** a resource user may browse approved images and create, inspect, operate, and open a console only for workspaces they own. An administrator may manage all workspaces and approve catalog entries.
- **Automation client:** acts within the permissions granted to its credential and is intended for API-based administration or resource operations.

Administrative actions and resource access must be attributable to the responsible human or automation identity. The product must keep host-wide control distinct from permissions over an individual user's workloads.

### Data model & sensitivity

The product's core entities and relationships are:

- **Hosts and cluster nodes:** each node has an identity, availability, capacity, health, and cluster membership. A workload may be placed on a node; a cluster groups nodes and reports their combined resources and status.
- **Virtual machines and containers:** each workload has a name, type, guest configuration, lifecycle state, assigned resources, owner, and placement. A workload may be associated with storage, networks, images, snapshots, backups, and operational events.
- **Workspace images and developer workspaces:** an image records its source, immutable OCI digest, supported architectures, display metadata, approval state, and declared console mode/port. A workspace records its owner, image, digest, container workload, host placement, resource allocation, persistent writable container filesystem, lifecycle state, and console sessions. Workspaces are CasVPS-owned container workloads, not remote Kasm/Coder/Ona accounts.
- **Storage and backups:** pools contain or provide volumes; workloads may use volumes; snapshots belong to workloads; backup jobs select workloads or storage sources and produce restore points with retention information.
- **Networks and addresses:** virtual networks have network configuration and address ranges; addresses are allocated to workloads or other managed resources.
- **Operating system media and templates:** each catalog item has a source, version, architecture, availability, and local inventory state; workloads may be created from selected media or templates.
- **Workspace registries:** each Kasm feed has an immutable ID, display name, HTTPS source URL, enabled state, and last refresh result. Built-in Coder and Gitpod/Ona image references and administrator-approved generic OCI entries share the workspace image catalog.
- **Monitoring and operations:** metrics and service checks describe hosts, nodes, workloads, storage, and networks; alerts refer to monitored conditions; scheduled work, events, and audit records describe operations and their outcomes.
- **Security and compliance state:** certificates, security findings, policy settings, and compliance results belong to the installation or a managed node.
- **Identity and access information:** administrator and resource-user identities have roles and permissions; API credentials belong to an identity and may carry scopes and expiry metadata.

Host configuration, network topology, guest inventories, workspace image sources, console sessions, credentials, certificates, and security findings are sensitive operational data. VM and container contents may contain customer or personal data and must be treated as untrusted workload data. Logs and monitoring data can reveal infrastructure details and user activity.

### User flows

1. An administrator opens the management interface, completes initial setup, and reviews host capacity and health.
2. The administrator prepares storage, networking, and installation media, then creates a VM or container and assigns its resources and owner.
3. An authorized user or administrator inspects the workload, performs permitted lifecycle actions, and reviews its status and events.
4. An administrator creates snapshots or backup schedules and restores a workload when recovery is needed.
5. For a multi-node installation, an administrator joins hosts to a cluster, reviews placement and node health, and migrates or recovers workloads as required.
6. An automation client uses the API to perform the same authorized resource and operations tasks without relying on browser interaction.
7. A resource user chooses an approved developer image, selects a supported host runtime and resource allocation, and creates a persistent workspace. The user opens the image's supported browser console, works in its desktop, IDE, or terminal, then stops and resumes the workspace without losing its writable container data.
8. An administrator adds or refreshes a third-party Kasm registry, reviews the imported metadata and runtime settings, and approves only entries whose image and console behavior are acceptable.

### Business rules & constraints

- A workload's owner and permissions determine who may inspect or change it; resource users cannot administer the host or access another user's workloads.
- VM and container operations must account for available host capacity and the workload's current lifecycle state.
- A developer workspace is created only from an enabled, administrator-approved image entry and the exact OCI digest recorded for that entry. OCI images use Docker or Incus; VM disk and installer images remain in the existing VM creation flow and are not converted from OCI layers.
- Workspace CPU, memory, disk, host placement, network, ownership, and lifecycle authorization use the existing workload rules. Workspace data persists in the container's writable layer across stop/start and remains separate from the immutable source image. Deleting a workspace removes the container and writable data layer after the user types its name.
- A console is available only when its approved image descriptor declares a supported mode and target port, or the runtime supports a workspace terminal. VM SPICE/VNC remains the VM console path. KasmVNC, standard VNC, browser IDE/HTTP, and terminal sessions use protocol-specific adapters behind the authenticated CasVPS console route.
- Registry refresh changes catalog metadata for future workspaces only. Existing workspaces remain pinned to their image digest. A refresh failure leaves the previous valid catalog intact and reports the failure.
- CasVPS does not execute Dockerfile builds, `devcontainer.json` build steps or lifecycle hooks, Coder Terraform, or third-party platform agent instructions. Coder and Ona/Gitpod images are usable as OCI images under CasVPS's own container and console behavior.
- Destructive operations such as deleting workloads, storage, snapshots, or backups must not silently affect unrelated resources.
- Backup and restore workflows must preserve the workload data needed for recovery and make the selected restore point clear to the administrator.
- Cluster operations must account for node availability and workload placement; a failed node must not be represented as healthy.
- Proxmox VE compatibility is a client interoperability goal for the documented API surface; CasVPS-specific capabilities may extend beyond that surface.
- Security scanners, compliance profiles, and enterprise integrations are product capabilities whose availability and activation may depend on the installation and its configuration.

### Trust boundaries & external services

- Administrators, resource users, automation clients, unauthenticated network callers, managed guests, and cluster peers are separate trust domains. A caller must not gain more access by changing an object identifier, node name, or request payload.
- VM and container guests are untrusted, including guests created from operator-supplied or externally sourced media. Guest activity must not grant access to the host, management plane, another workload, or cluster credentials.
- Network requests, uploaded media, templates, imported images, and data returned by external services are untrusted inputs. They may be malformed, oversized, malicious, stale, or crafted to exhaust host resources.
- Cluster peers are trusted only as configured members. A compromised or unreachable peer must not silently authorize administrative changes, report false health, or corrupt unrelated workload state.
- Public ISO and operating-system image sources, update release services, security-data publishers, and remote backup destinations are external dependencies. Their content is not trusted solely because it came from a listed or popular source. An unavailable or invalid source must not be treated as proof that an update, image, backup, or security feed is valid.
- Kasm workspace registries and OCI registries are untrusted external sources. Registry URLs are administrator supplied, fetched through SSRF-safe egress validation, and never used as filesystem paths. Imported configuration and image contents are untrusted executable inputs; only reviewed catalog entries can be launched.
- Workspace console targets are derived from the owned workspace, selected host, and approved image descriptor. Callers cannot provide a URL, host, address, or arbitrary port to the console proxy.
- LDAP, OIDC, and SAML identity providers may be used for enterprise authentication when enabled. They are authoritative only for the identity assertions they provide; their availability or compromise must not grant host-wide rights beyond the CasVPS role and permissions assigned to that identity.
- Proxmox-compatible clients are external callers and receive only the documented compatibility operations under the permissions granted to their credentials.

### Threat model & abuse cases

**Primary assets:** host and cluster control, guest workloads and their contents, storage volumes and backups, network topology and address allocations, administrator and user identities, API credentials, certificates and private keys, security findings, and audit history.

**Attacker goals:** gain host or cluster control, access or alter another party's workload, steal credentials or guest data, disrupt workload availability, exhaust host capacity, persist through a compromised guest, or conceal destructive activity.

**Relevant threats and required product outcomes:**

- Credential theft, credential stuffing, and token misuse must not let a caller exceed the permissions of the authenticated identity.
- Object-ID substitution and malformed requests must not cross workload, storage, or tenant boundaries or trigger actions against unrelated resources.
- Malicious guests must not reach host control or other guests; guest compromise is treated as a possible event, not as proof that the host remains trustworthy.
- Malicious or oversized uploads, imported images, and API requests must not be allowed to execute as trusted host content or exhaust resources without bounds.
- A malicious workspace image, Kasm run/exec configuration, or console endpoint must not gain host privileges, access host paths or devices, bypass workspace ownership, or reach another workload through the console broker.
- A forged, replayed, expired, or cross-workspace console ticket must not open a console. Console tickets are short lived, single use, same-origin, and scoped to one authenticated owner and workspace.
- Forged, replayed, or malicious cluster messages must not authorize membership or workload changes. Loss of a peer must be visible as degraded or unavailable state rather than healthy state.
- Tampered, incomplete, or unavailable backup sources must not be represented as verified recovery points. Recovery must make the chosen source and affected workload clear.
- Unauthorized changes or tampering attempts must not be silently erased from the operational record.
- External identity, image, update, security-data, and backup services may be unavailable or compromised. Their failures must be visible and must not silently weaken access controls or validate untrusted content.

### Security decisions & exceptions

- CasVPS intentionally manages host-level virtualization, networking, storage, and security functions. This powerful control is the product's purpose and is reserved for server administrators; resource users receive only workload-scoped access.
- Developer image execution is intentionally enabled for approved OCI images inside the existing container isolation boundary. Kasm's remote-control plane is not installed or required; its registry metadata and KasmVNC console protocol are consumed by CasVPS. Elevated host settings in imported Kasm configuration are rejected, and user consoles are proxied through CasVPS rather than exposing container ports directly.
- The project intentionally includes a Proxmox VE compatibility API for interoperability. Compatibility is limited to the documented surface; it does not promise complete behavioral parity with Proxmox VE.
- The product may retrieve operating-system media, update metadata, security data, and backups from external sources because these are part of its management and recovery workflows. Those sources remain untrusted inputs, and their failure must be surfaced rather than silently accepted.
- Enterprise identity providers are an optional integration. An external identity assertion does not itself grant CasVPS administrative privileges; CasVPS permissions remain authoritative.
- No security exception authorizes a guest, external service, or compatibility client to bypass CasVPS authorization or access another workload.

### Homepage

- `title`: Virtualization Management
- `description`: Managing Linux virtualization hosts.
- `actions`:
  - `id`: `help`
    - `label`: Help and Quick Start
    - `url`: `/server/help` (primary)
  - `id`: `api`
    - `label`: API reference
    - `url`: `/server/docs/swagger`
- `stats`:
  - `api-version`: API version, value from `server.api_version`
  - `host-platform`: Host platform, Linux
- `sections`:
  - `workloads` (title: Workloads, feature cards):
    - `id`: `virtual-machines`
      - `label`: Virtual machines
      - `description`: Create and manage virtual machine workloads.
      - `url`: `/vms`
    - `id`: `containers`
      - `label`: Containers
      - `description`: Create and manage container workloads.
      - `url`: `/containers`
    - `id`: `workspaces`
      - `label`: Developer workspaces
      - `description`: Launch and open consoles for approved developer images.
      - `url`: `/workspaces`
    - `id`: `storage`
      - `label`: Storage
      - `description`: Review and manage host storage.
      - `url`: `/storage`
    - `id`: `networking`
      - `label`: Networking
      - `description`: Create isolated virtual networks and manage addresses.
    - `id`: `operations`
      - `label`: Operations and monitoring
      - `description`: Review installation health and service availability.
      - `url`: `/server/healthz`
  - `quick-start` (title: Quick Start):
    - `id`: `cli-help`
      - `lang`: bash
      - `command`: `casvps-cli --help`

### API routes

These are the project-defined API operations for CasVPS. The template's own authentication, health, documentation, and generic server-administration routes are not repeated here. Resource routes require an authenticated caller with permission for the target resource; administrative routes require a server administrator. Request and response summaries state the product contract at the level supported by project history.

| Method | Path | Auth | Purpose | Request / response summary |
|--------|------|------|---------|----------------------------|
| GET | /api/{api_version}/server/{admin_path}/system/status | Server administrator | Read host and workload summary. | No body; returns version, uptime, node/workload counts, resource use, and network state. |
| GET | /api/{api_version}/server/{admin_path}/system/config | Server administrator | Read system settings. | No body; returns current system settings. |
| PUT | /api/{api_version}/server/{admin_path}/system/config | Server administrator | Change system settings. | Settings document; returns the resulting settings or operation result. |
| GET | /api/{api_version}/server/{admin_path}/users | Server administrator | List managed accounts. | No body; returns account identity, role, enabled state, and creation time. |
| POST | /api/{api_version}/server/{admin_path}/users | Server administrator | Create a managed account. | Username, optional email, role, and initial credential; returns account summary. |
| GET | /api/{api_version}/server/{admin_path}/users/{user_id} | Server administrator | Read an account. | User ID; returns account summary. |
| PUT | /api/{api_version}/server/{admin_path}/users/{user_id} | Server administrator | Change account settings or permissions. | User ID and changed account fields; returns updated account summary. |
| DELETE | /api/{api_version}/server/{admin_path}/users/{user_id} | Server administrator | Remove an account. | User ID; returns operation result. |
| GET | /api/{api_version}/server/{admin_path}/nodes | Server administrator | List cluster nodes. | No body; returns node identity, address, role, health, and join time. |
| POST | /api/{api_version}/server/{admin_path}/nodes/leave | Server administrator | Remove this node from the cluster. | Typed confirmation; returns operation result. |
| GET | /api/{api_version}/server/{admin_path}/security/tokens | Server administrator | List the authenticated administrator's API tokens. | No body; returns only the caller's token metadata, never plaintext values or another administrator's records. |
| DELETE | /api/{api_version}/server/{admin_path}/security/tokens/{token_id} | Server administrator | Revoke one of the authenticated administrator's API tokens. | Token ID; returns `204`, or the same `404` for a missing or differently owned ID. |
| POST | /api/{api_version}/server/{admin_path}/security/tokens/{token_id}/rotate | Server administrator | Rotate one of the authenticated administrator's API tokens. | Token ID; returns the replacement token once with metadata and preserves its name, scopes, and expiry policy. |
| GET | /api/{api_version}/server/{admin_path}/certificates | Server administrator | List managed certificates. | No body; returns certificate identity, type, expiry, and renewal state. |
| POST | /api/{api_version}/server/{admin_path}/certificates | Server administrator | Request or register a certificate. | Domain, certificate type, renewal preference; returns certificate summary. |
| DELETE | /api/{api_version}/server/{admin_path}/certificates/{cert_id} | Server administrator | Remove a managed certificate. | Certificate ID; returns operation result. |
| GET | /api/{api_version}/server/{admin_path}/backup-jobs | Server administrator | List scheduled backup jobs. | No body; returns job name, schedule, source, destination, and enabled state. |
| POST | /api/{api_version}/server/{admin_path}/backup-jobs | Server administrator | Create a scheduled backup job. | Name, schedule, source type and ID, destination; returns job summary. |
| PUT | /api/{api_version}/server/{admin_path}/backup-jobs/{job_id} | Server administrator | Update a scheduled backup job. | Job ID and changed job fields; returns updated job summary. |
| DELETE | /api/{api_version}/server/{admin_path}/backup-jobs/{job_id} | Server administrator | Delete a scheduled backup job. | Job ID; returns operation result. |
| GET | /api/{api_version}/server/{admin_path}/compliance | Server administrator | Read compliance profile state. | No body; returns profile status and enabled state. |
| PUT | /api/{api_version}/server/{admin_path}/compliance/{type} | Server administrator | Change a compliance profile. | Profile type and settings; returns resulting profile state. |
| GET | /api/{api_version}/server/{admin_path}/audit-logs | Server administrator | Search administrative audit history. | Optional time range, user, action, and result limit; returns matching audit events. |
| GET | /api/{api_version}/server/{admin_path}/security/events | Server administrator | Review security events. | No body; returns security event summaries. |
| GET | /api/{api_version}/vms | Authorized resource user or administrator | List visible virtual machines. | Optional filters; returns VM identity, state, allocation, placement, and creation time. |
| POST | /api/{api_version}/vms | Authorized user or administrator | Create a virtual machine. | Name, memory, CPU count, disk size, and OS type; returns VM summary. |
| GET | /api/{api_version}/vms/{vm_id} | Authorized resource user or administrator | Read a virtual machine. | VM ID; returns VM configuration and status. |
| PUT | /api/{api_version}/vms/{vm_id} | Authorized resource user or administrator | Update permitted VM settings. | VM ID and changed settings; returns updated VM summary. |
| DELETE | /api/{api_version}/vms/{vm_id} | Authorized resource user or administrator | Delete a virtual machine. | VM ID; returns operation result. |
| GET | /api/{api_version}/vms/{vm_id}/status | Authorized resource user or administrator | Read VM lifecycle status. | VM ID; returns current state. |
| GET | /api/{api_version}/vms/{vm_id}/snapshots | Authorized resource user or administrator | List VM snapshots. | VM ID; returns snapshot summaries. |
| POST | /api/{api_version}/vms/{vm_id}/snapshots | Authorized resource user or administrator | Create a VM snapshot. | VM ID and snapshot options; returns snapshot summary. |
| POST | /api/{api_version}/vms/{vm_id}/migrations | Server administrator | Request migration of a VM to another node. | Destination node and migration options; returns migration operation summary. |
| POST | /api/{api_version}/vm-operations | Authorized resource user or administrator | Request a VM lifecycle operation. | VM ID and action (start, stop, or restart); returns operation summary and resulting state. |
| GET | /api/{api_version}/containers | Authorized resource user or administrator | List visible containers. | Optional filters; returns container summaries. |
| POST | /api/{api_version}/containers | Authorized user or administrator | Create a container. | Container configuration; returns container summary. |
| GET | /api/{api_version}/containers/{container_id} | Authorized resource user or administrator | Read a container. | Container ID; returns container configuration and state. |
| PUT | /api/{api_version}/containers/{container_id} | Authorized resource user or administrator | Update permitted container settings. | Container ID and changed settings; returns updated summary. |
| DELETE | /api/{api_version}/containers/{container_id} | Authorized resource user or administrator | Delete a container. | Container ID; returns operation result. |
| POST | /api/{api_version}/container-operations | Authorized resource user or administrator | Request a container lifecycle operation. | Container ID and action (start, stop, or restart); returns operation summary and resulting state. |
| GET | /api/{api_version}/workspace-images | Authenticated resource user or administrator | List enabled, approved workspace images. | Optional source, architecture, and text filters; returns image ID, display metadata, digest, runtime, console mode, and approval state. |
| GET | /api/{api_version}/workspace-images/{image_id} | Authenticated resource user or administrator | Read one approved workspace image. | Image ID; returns its source, digest, architectures, runtime requirements, and console descriptor. |
| GET | /api/{api_version}/workspaces | Authorized resource user or administrator | List visible developer workspaces. | Optional owner, host, runtime, and state filters; resource users receive only their own workspaces. |
| POST | /api/{api_version}/workspaces | Authorized user or administrator | Create a developer workspace. | Approved `image_id`, name, runtime (`docker` or `incus`), CPU, memory, disk, and optional host ID; returns workspace and provisioning state. |
| GET | /api/{api_version}/workspaces/{workspace_id} | Authorized resource user or administrator | Read a workspace. | Workspace ID; returns image digest, owner, host, resources, state, and console availability. |
| POST | /api/{api_version}/workspaces/{workspace_id}/operations | Authorized resource user or administrator | Start, stop, or restart an owned workspace. | Workspace ID and action (`start`, `stop`, or `restart`); returns operation state. |
| DELETE | /api/{api_version}/workspaces/{workspace_id} | Authorized resource user or administrator | Delete an owned workspace and its writable data layer. | Typed workspace name; returns deletion operation state. |
| POST | /api/{api_version}/workspaces/{workspace_id}/console-sessions | Authorized resource user or administrator | Create a short-lived console session. | Workspace ID and declared console mode; returns one-use session metadata. |
| GET | /api/{api_version}/workspaces/{workspace_id}/console | One-use console session ticket and authenticated browser session | Upgrade to the workspace console WebSocket. | Workspace ID and ticket; the server rechecks ownership, origin, expiry, and single use before proxying. |
| GET | /api/{api_version}/server/{admin_path}/workspace-registries | Server administrator | List Kasm registry sources and refresh state. | No body; returns registry metadata and last refresh results. |
| POST | /api/{api_version}/server/{admin_path}/workspace-registries | Server administrator | Add a third-party Kasm workspace registry. | Name and HTTPS feed URL; returns the registry summary. |
| PUT | /api/{api_version}/server/{admin_path}/workspace-registries/{registry_id} | Server administrator | Enable, disable, or rename a third-party registry. | Registry ID and changed name/enabled state; returns updated summary. |
| POST | /api/{api_version}/server/{admin_path}/workspace-registries/refresh | Server administrator | Refresh registry metadata and image digests. | Registry ID or `all=true`; returns per-source refresh outcome. |
| DELETE | /api/{api_version}/server/{admin_path}/workspace-registries/{registry_id} | Server administrator | Remove a third-party registry feed. | Registry ID; returns operation result and preserves existing workspaces. |
| PATCH | /api/{api_version}/server/{admin_path}/workspace-images/{image_id} | Server administrator | Approve, disable, or reject an imported workspace image. | Image ID and approval state; returns updated image status. |
| GET | /api/{api_version}/networks | Server administrator | List virtual networks. | No body; returns network summaries. |
| POST | /api/{api_version}/networks | Server administrator | Create a virtual network. | Network configuration; returns network summary. |
| GET | /api/{api_version}/networks/{network_id} | Server administrator | Read a virtual network. | Network ID; returns network configuration and status. |
| PUT | /api/{api_version}/networks/{network_id} | Server administrator | Update a virtual network. | Network ID and changed settings; returns updated network summary. |
| DELETE | /api/{api_version}/networks/{network_id} | Server administrator | Delete a virtual network. | Network ID; returns operation result. |
| GET | /api/{api_version}/storage/pools | Server administrator | List storage pools. | No body; returns pool summaries and capacity. |
| POST | /api/{api_version}/storage/pools | Server administrator | Create a storage pool. | Pool configuration; returns pool summary. |
| GET | /api/{api_version}/storage/pools/{pool_id} | Server administrator | Read a storage pool. | Pool ID; returns pool configuration and capacity. |
| DELETE | /api/{api_version}/storage/pools/{pool_id} | Server administrator | Delete a storage pool. | Pool ID; returns operation result. |
| GET | /api/{api_version}/storage/volumes | Authorized resource user or administrator | List visible storage volumes. | Optional filters; returns volume summaries. |
| POST | /api/{api_version}/storage/volumes | Authorized user or administrator | Create a storage volume. | Volume configuration; returns volume summary. |
| GET | /api/{api_version}/storage/volumes/{volume_id} | Authorized resource user or administrator | Read a storage volume. | Volume ID; returns volume details and status. |
| DELETE | /api/{api_version}/storage/volumes/{volume_id} | Authorized resource user or administrator | Delete an authorized storage volume. | Volume ID; returns operation result. |
| GET | /api/{api_version}/storage/backups | Server administrator | List available backups. | Optional filters; returns backup and restore-point summaries. |
| POST | /api/{api_version}/storage/backups | Server administrator | Create a backup operation. | Source and backup options; returns operation or backup summary. |
| GET | /api/{api_version}/monitoring | Server administrator | Query monitoring data. | Time range and resolution filters; returns time-series results. |
| GET | /api/{api_version}/monitoring/prometheus | Monitoring bearer credential | Machine-only metrics scrape. | No body; returns Prometheus text exposition. |
| GET | /api/{api_version}/monitoring/status | Server administrator | Read current system status. | No body; returns host resource use, network totals, workload counts, and uptime. |
| GET | /api/{api_version}/monitoring/nodes/{node_id}/metrics | Server administrator | Read metrics for a node. | Node ID; returns node metrics. |
| GET | /api/{api_version}/monitoring/alerts | Server administrator | List alerts. | Optional filters; returns alert summaries. |
| POST | /api/{api_version}/monitoring/alerts | Server administrator | Create an alert. | Alert definition; returns created alert summary. |
| GET | /api2/json/version | Compatibility API client | Machine-only: read compatibility API version information. | No body; returns version and release identifiers. |
| GET | /api2/json/nodes | Compatibility API credential | Machine-only: list compatibility API nodes. | No body; returns node summaries and capacity. |
| GET | /api2/json/nodes/{node}/status | Compatibility API credential | Machine-only: read node status. | Node name; returns uptime and CPU, memory, and swap state. |
| GET | /api2/json/nodes/{node}/qemu | Compatibility API credential | Machine-only: list node virtual machines. | Node name; returns QEMU workload summaries. |
| GET | /api2/json/nodes/{node}/lxc | Compatibility API credential | Machine-only: list node containers. | Node name; returns LXC workload summaries. |
| GET | /api2/json/nodes/{node}/storage | Compatibility API credential | Machine-only: list node storage. | Node name; returns storage capacity and availability. |
| GET | /api2/json/cluster/status | Compatibility API credential | Machine-only: read compatibility cluster status. | No body; returns node and cluster status summaries. |
| GET | /api2/json/cluster/resources | Compatibility API credential | Machine-only: list cluster resources. | No body; returns resource identity, capacity, and status. |
| POST | /api2/json/access/ticket | Anonymous credential exchange | Machine-only: create a compatibility authentication ticket. | Username, password, and any protocol-defined challenge response; returns the ticket and CSRF token in the native compatibility response. |
| GET | /api2/json/access/users | Compatibility API credential | Machine-only: list compatibility access users. | No body; returns user identity and enabled/expiry metadata. |
