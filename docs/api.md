# API Reference

CasVPS exposes a versioned REST API, public discovery and health endpoints, and
a documented Proxmox VE compatibility surface. The versioned API defaults to
`v1`; use the version advertised by the running server's autodiscovery
response.

## Base paths

| Surface | Path | Purpose |
|---------|------|---------|
| Versioned REST API | `/api/{api_version}` | CasVPS resource and administration APIs. |
| API root | `/api/{api_version}` | Public discovery document; matches `/api/autodiscover`. The trailing-slash form redirects to the no-slash path. |
| Proxmox compatibility | `/api2/json` | Documented compatibility operations for existing clients. |
| JSON and text health | `/api/{api_version}/server/healthz`, `/api/{api_version}/server/healthz.txt` | Machine-readable public health as JSON or flat `key: value` text. `Accept: text/plain` also selects text. |
| API discovery | `/api/autodiscover` | API version and server connection metadata. |
| Direct aliases | `/api/swagger`, `/api/swagger.txt`, `/api/graphql`, `/api/healthz`, `/api/mcp` | Direct aliases to the current version's catalog-mounted handlers; no redirect. Swagger `.txt` uses the same JSON handler. `/api/mcp` is the MCP endpoint alias. |
| MCP root alias | `/mcp` | Catalog-mounted direct alias to `/api/{api_version}/server/mcp`; no redirect. |
| Swagger UI | `/server/docs/swagger` | Interactive REST API reference. |
| GraphQL UI | `/server/docs/graphql` | Interactive GraphQL reference, mounted with the server. |
| Public health page | `/server/healthz` | Human-readable server status. |

`/api/autodiscover` is intentionally unversioned so a client can learn the
current API version before making a versioned request. Its discovery document
contains the project name, release version, current API version, public URLs,
published Tor and I2P addresses, and client update versions. It does not expose
the configurable administrator path or server settings. On Tor, public URLs
are omitted and the onion address is returned. Use the discovered current API
version for canonical paths; the compatibility API at `/api2/json` is
intentionally unversioned.

Because IDEA.md declares `Component: agent`, autodiscovery also returns
`agent_versions` by platform (`version` and verified `sha256`) and
`agent_min_version`. The server publishes only provisioned binaries whose
`sha256.txt` entries match the files under `{data_dir}/agent/`.

Use relative API paths in integrations. Do not derive a server URL from project
metadata; replace `YOUR_SERVER` in examples with the address supplied by the
operator.

## Authentication and responses

Versioned resource and administrative routes require a bearer token with the
needed scope and role. Resource ownership is checked for every resource ID.
The public health and discovery routes are unauthenticated. The Proxmox
compatibility API uses its ticket and CSRF-token exchange. Browser forms use
session authentication and CSRF-protected HTML POSTs; they do not call
bearer-only API handlers.

Successful JSON responses use the standard success envelope. Errors include a
stable code, a user-facing message, and structured details where appropriate.
JSON endpoints also support the documented `.txt` suffix and `Accept:
text/plain` negotiation where a text representation is defined. Health checks
are public; the API health route supports JSON and text output. Authenticated
list endpoints use `data` plus `pagination` (`page`, `per_page`, `total`, and
`total_pages`). Machine-only routes and plain-text metrics/report endpoints
document their own response shape. Do not log or publish access tokens,
passwords, or private keys.

MCP is a catalog-mounted, POST-only Streamable HTTP JSON-RPC endpoint at
`/api/{api_version}/server/mcp`, with direct same-handler aliases at
`/api/mcp` and `/mcp`. It requires the same `Authorization: Bearer` token as
the REST API and protocol revision `2026-07-28`; it does not accept cookies or
create sessions. Non-initialize requests require `Mcp-Method` to match the
JSON-RPC method, and `tools/call`, `resources/read`, and `prompts/get` require
`Mcp-Name` to match the corresponding request parameter. Missing or invalid
credentials return `401`; invalid origin or insufficient scope returns
`403`. Non-POST methods such as GET and DELETE return `405`. Responses are
JSON, with `text/event-stream` used only for accepted progress streaming. The
public help JSON route returns the resolved URL, direct aliases, and live
read-scope tool metadata.

## Shared API routes

These routes are provided by the common server API in addition to the CasVPS
resource routes below. `{admin_path}` is configurable and is never discoverable
through autodiscover. All canonical routes use `/api/{api_version}/`; only the
listed discovery and direct aliases are unversioned.

| Method | Path | Access | Contract |
|--------|------|--------|----------|
| GET | `/api/autodiscover` | Public | Discovery document described above; used before version negotiation. |
| GET | `/api/{api_version}` | Public | API root discovery document, identical to `/api/autodiscover`; `/api/{api_version}/` redirects to this path with `301`. |
| GET | `/api/{api_version}.txt` | Public | Plain-text representation of the API root discovery document. |
| GET | `/api/{api_version}/server/healthz` | Public | JSON health by default; `Accept: text/plain` returns the flat machine-readable text representation. Includes release/API version and public cluster health, without secrets or private addresses. |
| GET | `/api/{api_version}/server/healthz.txt` | Public | The same health document as flat `key: value` text with `Content-Type: text/plain; charset=utf-8`. |
| GET | `/api/{api_version}/server/swagger`, `/api/{api_version}/server/swagger.txt` | Public | Catalog-mounted OpenAPI JSON document; both paths use the same handler and return JSON with `Content-Type: application/json`. |
| GET, POST | `/api/{api_version}/server/graphql` | Public query endpoint | Versioned GraphQL transport. GET runs read-only queries from `query` with optional JSON-encoded `variables` and `operationName`; without a non-empty `query`, it returns HTTP 200 with a usage message in `errors`. POST accepts a GraphQL request JSON body. The schema has no mutations or subscriptions. |
| POST | `/api/{api_version}/server/mcp`, `/api/mcp`, `/mcp` | Bearer required on every request | Catalog-mounted Streamable HTTP JSON-RPC endpoint and its direct aliases. Requires protocol revision `2026-07-28`; non-initialize requests require matching `Mcp-Method`, with `Mcp-Name` for `tools/call`, `resources/read`, and `prompts/get`. Other methods return `405`. |
| GET | `/api/{api_version}/server/help/mcp` | Public | Catalog-mounted MCP help JSON with exactly six `data` fields: `enabled`, `url`, `aliases`, `auth`, `tools`, and `project`. The JSON response omits the HTML page's navigation `pages` list. |
| GET | `/api/healthz`, `/api/swagger`, `/api/swagger.txt` | Public | Direct aliases to the current API version's health and OpenAPI handlers; no redirect. `/api/healthz` supports `Accept: text/plain`; both Swagger paths return the same JSON representation. |
| GET, POST | `/api/graphql` | Per GraphQL operation | Catalog-mounted direct alias to the current version's GraphQL handler; same GET usage response when `query` is missing and same POST behavior. No redirect. |
| GET | `/api/{api_version}/server/about` | Public | Localized about content in the `{ok,data}` envelope; `data` has `title`, `content`, and `format` (`markdown`, `html`, or `text`). Content is the configured language entry or built-in Markdown after placeholder substitution, not rendered HTML. |
| GET | `/api/{api_version}/server/help` | Public | Catalog-mounted localized help API. Exact data fields: `{ "title", "content", "format": "markdown", "pages": [{ "title", "path" }] }`. `pages` lists registered help pages in hub order; each item has only `title` and `path` (no per-page `description`). Optional `lang` query selects the resolved language. |
| GET | `/api/{api_version}/server/privacy` | Public | Catalog-mounted privacy policy JSON. The `{ok,data}` response includes cookie categories, data handling, tracking, retention, third-party services, content, and a language-resolved operator extension rendered as sanitized HTML. `data.ccpa` is present only when `data.sold` is `true`. |
| GET | `/api/{api_version}/server/terms` | Public | Localized terms in the `{ok,data}` envelope; `data` has `title`, `content`, and `format` (`markdown`, `html`, or `text`). Uses configured content or built-in Markdown after placeholder substitution; content is not rendered HTML. |
| GET | `/api/{api_version}/server/dpo` | Public | Exact response shape: `{ "ok": true, "data": { "name": "", "email": "", "privacy_url": null } }`. `name` and `email` are always strings with empty-string fallbacks; email falls back from the DPO address to the general contact address. `privacy_url` is the absolute request-resolved `/server/privacy` URL or `null` when no origin resolves. |

Public page APIs return the standard `{ "ok": true, "data": ... }` envelope.
The privacy endpoint returns `summary`, `cookies`, `data`, `tracking`,
`retention`, `third_party`, `content`, and `extension`; `ccpa` is omitted unless
`data.sold` is `true`. When present, `ccpa.applicable` is `true`,
`ccpa.opt_out_url` is `/server/privacy#ccpa-opt-out`, and
`ccpa.user_opted_out` reflects the request's `ccpa_opt_out` cookie. The
language-resolved `extension` is derived from `branding.content.privacy`,
after placeholder substitution, and is sanitized HTML: Markdown is rendered
with raw HTML disabled and sanitized, configured HTML is sanitized, and text
is HTML-escaped inside `<pre>`. Missing, invalid, or oversized content yields
an empty extension. The route is mounted from the API route catalog. About and
terms content use the resolved request language and substitute the documented
page-content variables without rendering the body as HTML.
| GET | `/api/{api_version}/server/contact` | Public | Contact form field limits, captcha challenge, security URL, and abuse contact only. |
| POST | `/api/{api_version}/server/contact` | Public, rate limited | Two-step contact/security report submission; first response is a review and one-use review token, second confirms delivery. Requires the form token and one supported captcha proof. |
| GET | `/api/{api_version}/server/auth/check` | Bearer token | Side-effect-free token validation. Returns `operator` for admin and configured `server.token` credentials, `user` for user credentials, and agent scope where applicable; never echoes the token. |
| POST | `/api/{api_version}/server/reports/{name}` | Public, per-IP rate limited | Append-only browser report intake for `csp`, `nel`, `default`, `deprecation`, `intervention`, `crash`, or `error`; accepts only that route's supported media type and never echoes report fields. |
| GET | `/api/{api_version}/server/security` | Public | `{ok,data}` response with ordered configured reporting contacts, expiry, PGP metadata, and policy/thanks URLs; request-derived URLs are nullable or omitted when no safe origin resolves. |
| GET | `/api/{api_version}/server/security/policy` | Public | `{ok,data:{policy}}`, where `policy` is the disclosure policy Markdown source. |
| GET | `/api/{api_version}/server/security/thanks` | Public | `{ok,data:{entries}}`; visible opted-in researchers are newest first, with `credit`, ISO `date`, and `severity`. |

Unversioned aliases are direct handler aliases, not redirects. The interactive
API pages are `/server/docs/swagger` and `/server/docs/graphql`; these are
browser pages and are not the JSON schema/query routes.

### Authentication routes

| Method | Path | Contract |
|--------|------|----------|
| POST | `/api/{api_version}/server/auth/register` | Register an account; returns active or pending-verification status without disclosing whether a name or email was already taken. |
| POST | `/api/{api_version}/server/auth/login` | Local login for users and Server Admins; returns a bearer login response or a 2FA challenge and sets no cookie. |
| POST | `/api/{api_version}/server/auth/logout` | Revoke the authenticated login. |
| POST | `/api/{api_version}/server/auth/2fa` | Complete a pending 2FA challenge. |
| POST | `/api/{api_version}/server/auth/passkey/challenge`, `/api/{api_version}/server/auth/passkey/verify` | Begin and verify WebAuthn authentication. |
| POST | `/api/{api_version}/server/auth/password/forgot` | Public, catalog-mounted. JSON must contain exactly one identifier: `{ "email": "…" }` or `{ "username": "…" }` (email up to 254 characters; username 1–128 characters). Both or neither, or an invalid identifier, returns `400`; rate limits return `429`. Returns `202 { "ok": true, "data": { "message": "If an account matches the information, a message has been sent." } }` whether or not an eligible account matches. |
| POST | `/api/{api_version}/server/auth/password/reset` | Public, catalog-mounted. JSON `{ "token": "…", "password": "…" }`; the one-time reset token is accepted only in the request body, never in the API URL. Success returns `200 { "ok": true, "data": { "message": "Password updated. You can now sign in." } }`; malformed, invalid, expired, or consumed tokens return the same generic `404`; password-policy failures return `422`; rate limits return `429`. |
| POST | `/api/{api_version}/server/auth/username/forgot` | Public, catalog-mounted. JSON `{ "email": "…" }` with a valid email (up to 254 characters). Returns the same generic `202` response as password recovery whether or not a verified account matches; invalid email returns `400`; rate limits return `429`. |
| POST | `/api/{api_version}/server/auth/recovery/use` | Use a recovery key for 2FA recovery. |
| POST | `/api/{api_version}/server/auth/verify` | Public, catalog-mounted canonical JSON verification operation. Body is exactly `{ "token": "…" }` (one-time token in the body, not the path). Success returns raw `{ "verified": true }` after atomically verifying the address and consuming the token. Malformed, invalid, expired, or replayed tokens return the same generic `400 INVALID_VERIFICATION_TOKEN`, without identifying an account. The browser confirmation/form route is `/server/auth/verify/{token}` and is separate from this API path. |
| GET, POST | `/api/{api_version}/server/auth/activate/{token}` | Validate an activation token without consuming it, then atomically set the password and consume it. |
| POST | `/api/{api_version}/server/auth/refresh` | Refresh exactly one valid browser session cookie; bearer tokens are fixed-lifetime and cannot be refreshed. |
| GET, POST | `/api/{api_version}/server/auth/invite/user/{token}` | Validate an invite, then consume it to create the invited user. |
| GET, POST | `/api/{api_version}/server/auth/invite/server/{token}` | Validate a Server Admin invite, then complete it with username, email, and password. |
| GET, POST | `/api/{api_version}/server/auth/oidc/{provider}`, `/api/{api_version}/server/auth/oidc/{provider}/callback` | Conditional on an enabled OIDC provider. Begin browser login (`redirect_url`, `request_id`); POST the request ID and optional one-time code to poll/exchange, receiving pending, token, or 2FA response. |
| GET | `/api/{api_version}/server/auth/ldap` | Public; catalog-mounted only when at least one LDAP provider is enabled. Returns exactly `{ "providers": [{ "id": "…", "display_name": "…" }] }`, containing enabled providers only. If no provider is enabled, the route is not mounted and returns `404`. |
| POST | `/api/{api_version}/server/auth/ldap/{provider}` | Catalog-mounted when LDAP is configured; the `{provider}` must identify an enabled provider. JSON body requires exactly `username` and `password`. Returns a Bearer token response (`200`), a 2FA challenge (`202`), or a username-confirmation handoff (`202`) for first-login onboarding. |
| POST | `/api/{api_version}/server/auth/ldap/{provider}/exchange` | Catalog-mounted when LDAP is configured; the provider must be enabled. JSON body requires `request_id` and accepts optional one-time `code`. Returns `202 { "status": "pending" }` while browser confirmation is pending, then `200` with a Bearer token or 2FA challenge. |
| GET | `/api/{api_version}/server/auth/saml` | Conditional on at least one enabled SAML provider; lists enabled provider IDs and display names. |
| GET | `/api/{api_version}/server/auth/saml/{provider}` | Conditional on enabled provider; begins browser SSO and returns `redirect_url` and `request_id`. |
| POST | `/api/{api_version}/server/auth/saml/{provider}/exchange` | Exchange/poll the browser ACS transaction for token or 2FA response. |
| GET | `/api/{api_version}/server/security` | Public security-reporting overview: ordered contacts, expiry, policy and acknowledgments URLs, and PGP availability/metadata. URLs are omitted or null when no safe request origin is available. |
| GET | `/api/{api_version}/server/security/policy` | Public disclosure policy in `{ok,data:{policy}}`; `policy` is Markdown source. |
| GET | `/api/{api_version}/server/security/thanks` | Public researcher acknowledgments in `{ok,data:{entries}}`, newest first. |

The OIDC back-channel receiver is a server-to-server endpoint outside the
versioned API: `POST /server/auth/oidc/{provider}/backchannel-logout`. When
enabled for that provider, it accepts an 8 KiB maximum
`application/x-www-form-urlencoded` body containing one `logout_token` (up to
4 KiB). It validates the signed token, rejects replays with `400`, and
revokes matching local cookie sessions. Success is an empty `200` with
`Cache-Control: no-store`; unknown providers and providers with the option
disabled return `404`.

OIDC, LDAP, and SAML browser handoffs use short-lived, single-use transaction
IDs and codes (five-minute lifetime). The browser completes first-login
username confirmation before the API exchange can return a token. Pending
exchanges answer `202`; invalid, expired, mismatched, or replayed transaction
values fail with `400 INVALID_REQUEST`. LDAP's provider list route is mounted
only when at least one provider is enabled; otherwise it returns `404` because
the route is absent. LDAP login and exchange operations carry the
`LDAP provider {provider} enabled` mount condition in the catalog and require
the requested provider to be enabled. Invalid provider or credentials return
`401 INVALID_CREDENTIALS`; login rate limits return `429`. The login request
body is `{ "username": "…", "password": "…" }`. A successful login returns
`200` with `{ "token", "token_type": "Bearer", "expires_at", "user": {
"id", "username", "role", "email" } }`. A 2FA challenge returns `202` with
`{ "requires_2fa": true, "partial_token": "…", "expires_in": N }`, where
`N` is the configured `user.auth.partial_session_ttl` in seconds (60–900,
default 300). A first-login username handoff returns `202` with
`{ "status": "username_required", "request_id": "…", "redirect_url":
"…" }`. Exchange accepts `{ "request_id": "…", "code": "…" }`, with `code`
optional, and returns the same token or 2FA response after browser completion.

### User and administrator route families

The user API includes the current profile and settings, notification
preferences, sessions, API tokens, passkeys, SSH keys, custom domains, and user resources. Its base routes are
`/api/{api_version}/users` and `/api/{api_version}/users/*`; identity is taken
from the bearer token rather than a caller-supplied user ID. Account email
changes use the verification flow and are not ordinary profile updates.
The documented root operations are `GET` and `PATCH /api/{api_version}/users`
for the authenticated profile, plus settings routes for `/settings`,
`/settings/privacy`, `/settings/appearance`,
`/notifications/preferences`, and `/settings/email`. Separate routes manage
`/security/sessions`, `/tokens`, `/passkeys`, `/ssh-keys`, `/domains`, and
user-visible workload resources. Email changes require the password (and 2FA
proof when enabled), followed by verification; profile updates reject an
`email` field.

Server Admin token management uses `GET /security/tokens`,
`DELETE /security/tokens/{token_id}`, and
`POST /security/tokens/{token_id}/rotate` beneath the admin API base. An admin
creates or regenerates the single named `profile` token through the signed-in
administrator's profile page; the admin token API does not expose a legacy
`/tokens` collection or a token-create endpoint. User token issuance remains
under `/users/tokens`.

Secret rotation has no REST API operation. The installation-secret browser
action is `POST /server/{admin_path}/security/secrets/installation_secret/rotate`
and is CSRF protected; it rechecks the administrator password and requires
`confirm=ROTATE` plus a 10–500 character reason. The CLI
`casvps --maintenance secret rotate installation_secret` calls the same
rotation service, requires root or `server.token`, a typed confirmation of
`installation_secret`, and a 10–500 character reason, and records the CLI
actor and `source_ip=local` in the audit event.

The Server Admin API is rooted at
`/api/{api_version}/server/{admin_path}`. The project-specific CasVPS
administration routes are listed below. Common server controls also include
system/configuration, logs, users, nodes, certificates, SSL,
metrics, monitoring, backup, scheduler, email templates, pages, Tor, web
security/robots/well-known metadata, and external-auth provider management.
These routes require Server Admin authorization unless a route explicitly
states otherwise. Common API families include `/system`, `/logs`, `/users`,
`/security/tokens`, `/nodes`, `/ssl`, `/metrics`, `/monitoring`, `/backup`,
`/scheduler`, `/email`, `/pages`, `/network/tor`, `/web`, and
`/security/auth/{oidc,ldap,saml}`. Feature-gated provider routes appear in the
router and OpenAPI document only while the matching provider is enabled. The
served OpenAPI document includes catalog metadata for the principal VM,
container, network, storage, monitoring, authentication, user-token, workspace,
agent, organization, custom-domain, and administrator resource routes, plus the Proxmox compatibility
endpoints.
The served OpenAPI document is the canonical machine-readable contract for
catalog-mounted REST operations. This guide adds operator-facing explanations
and request examples; consult the served document for each operation's current
parameters, request and response schemas, and availability metadata.

## OpenAPI and GraphQL

The OpenAPI document is JSON only and is served by catalog-mounted routes
`/api/{api_version}/server/swagger` and `/api/swagger`, which are direct
versioned and unversioned entry points. The same handler is mounted at
`/api/{api_version}/server/swagger.txt` and `/api/swagger.txt`; the suffix
does not change the JSON representation or its `application/json` content
type. There is no YAML representation and neither `.yaml` nor `.json` suffix
is supported. The interactive viewer is `/server/docs/swagger`.

The committed JSON snapshot is generated from the utoipa annotations and the
shared route catalog in `src/swagger/`. Runtime serves the embedded snapshot
and applies configuration-dependent route metadata so disabled optional
operations are omitted. Builds compare a generated candidate with the
committed snapshot and fail on drift. This guide describes important route
contracts in prose; the served OpenAPI document remains the machine-readable
reference for operation schemas and mounted-route metadata.

The catalog-mounted GraphQL transport is served at
`/api/{api_version}/server/graphql` with GET and POST, and at `/api/graphql`
as a direct same-handler alias with GET and POST; the alias does not redirect.
GET accepts `query` plus optional JSON-encoded `variables` and
`operationName`. If `query` is absent or blank, GET returns HTTP 200 with an
`errors` entry explaining how to provide a query. POST accepts the GraphQL
request JSON body. The interactive GraphiQL page is `/server/docs/graphql`;
it is a UI route, not a transport alias. GraphQL is query-only. Its current
public query fields are:

| Field | Description |
|-------|-------------|
| `apiInfo` | Public API discovery information. |
| `health` | Public health document. |
| `status` | Public runtime status. |
| `about(lang)` | Localized public about content. |
| `help(lang)` | Localized public help content. |
| `terms(lang)` | Localized public terms content. |
| `dpo` | Public data-protection contact. |
| `securityPolicy` | Public disclosure policy. |
| `securityThanks` | Public researcher acknowledgments. |
| `mcpHelp` | Public MCP endpoint and tool metadata. |
| `ldapProviders` | Enabled LDAP login choices; present when LDAP is enabled. |

These fields describe the current schema. Mapping every eligible public REST
read to a GraphQL field and completing generated OpenAPI coverage remain
unfinished.

## CasVPS route inventory

The table below lists the project API contract, including authentication,
operation purpose, and request/response summary.

Workspace image, workspace read, and registry-management routes are documented
in the [developer workspace reference](workspaces.md), which tracks their
current mounted methods and behavior.

| Method | Path | Auth | Purpose | Request / response summary |
|--------|------|------|---------|----------------------------|
| GET | /api/{api_version}/server/{admin_path}/system/status | Server administrator | Read host and workload summary. | No body; returns version, uptime, node/workload counts, resource use, network state, and up to 100 open recovery incidents (`incident_id`, `error_kind`, optional `subject_id`, `status`, first/last seen, attempt count, outcome, and sanitized operator message). |
| GET | /api/{api_version}/server/{admin_path}/system/config | Server administrator | Read system settings. | No body; returns current system settings. |
| PUT | /api/{api_version}/server/{admin_path}/system/config | Server administrator | Change system settings. | Settings document; returns the resulting settings or operation result. |
| GET | /api/{api_version}/server/{admin_path}/agents | Server administrator | List infrastructure agents. | No body; returns agent status, connection times, health, and host details. |
| POST | /api/{api_version}/server/{admin_path}/agents | Server administrator | Create an agent enrollment token. | Optional name and tags plus registration window; returns the token once with expiry metadata. |
| GET, PATCH, DELETE | /api/{api_version}/server/{admin_path}/agents/{name} | Server administrator | Read, update, or remove an infrastructure agent. | PATCH accepts name and/or tags; DELETE removes the agent and revokes its credential. |
| POST | /api/{api_version}/server/{admin_path}/agents/{name}/token | Server administrator | Rotate an agent credential. | No body; returns the replacement token once. |
| GET | /api/{api_version}/server/{admin_path}/agents/{name}/metrics | Server administrator | Read agent metric history. | Optional bounded `limit`; returns newest samples first. |
| POST | /api/{api_version}/server/{admin_path}/agents/register | Agent token | Enroll an infrastructure agent. | Hostname, OS, architecture, version, tags, interval, and optional display name; returns agent identity, server time, `kid`, and base64url `public_key` for policy signature verification. |
| POST | /api/{api_version}/server/{admin_path}/agents/heartbeat | Agent token | Update agent liveness and update status. | Uptime, collection interval, version, available/required update values, and `policy_state` (`ok` or `key_unknown`, default `ok`). |
| POST | /api/{api_version}/server/{admin_path}/agents/report | Agent token | Submit host metrics and instruction results. | Required `samples` array (up to 1,000) and optional idempotent `instruction_results`; returns accepted counts. |
| GET | /api/{api_version}/server/{admin_path}/agents/policy | Agent token | Poll signed instructions. | Optional `after_seq`; returns unexpired envelopes oldest first plus the signing public key and `kid`. |
| GET | /api/{api_version}/server/{admin_path}/agents/agent/binaries/{artifact} | Agent token (`Authorization: Bearer`, scope `agent`, admin-owned) | Download a published agent binary. | `{artifact}` must be exactly `{project_name}-agent-{platform}` where platform is `linux-amd64`, `linux-arm64`, `darwin-amd64`, `darwin-arm64`, `windows-amd64`, `windows-arm64`, or `freebsd-amd64`. Streams only a checksum-verified published asset. |
| POST | /api/{api_version}/server/{admin_path}/agents/{agent_id}/instructions | Server administrator | Issue a signed, bounded instruction. | Closed instruction type and validated body; returns sequence and signed envelope. `workspace_create` also requires the persisted workspace to match the receiving agent, owner, approved image, architecture digest, and stored resources. `workspace_delete` and `workspace_console` return `409` on this route because they require their dedicated typed-confirmation or browser-ticket flows. |
| GET, POST | /api/{api_version}/users/agents | User token (multi-user enabled) | List owned agents or create an agent enrollment token. | POST accepts optional name and tags plus registration window; returns the token once. |
| GET, PATCH, DELETE | /api/{api_version}/users/agents/{name} | User token (multi-user enabled) | Read, update, or remove an owned agent. | PATCH accepts name and/or tags; DELETE revokes its credential. |
| POST | /api/{api_version}/users/agents/{name}/token | User token (multi-user enabled) | Rotate an owned agent credential. | No body; returns the replacement token once. |
| GET | /api/{api_version}/users/agents/{name}/metrics | User token (multi-user enabled) | Read metrics for an owned agent. | Optional bounded `limit`; returns newest samples first. |
| POST | /api/{api_version}/users/agents/register, /api/{api_version}/users/agents/heartbeat, /api/{api_version}/users/agents/report | Agent token (multi-user enabled) | Enroll and report for a user-owned agent. | Same bounded protocol as the admin agent routes; registration returns `kid` and `public_key`. |
| GET | /api/{api_version}/users/agents/policy | Agent token (multi-user enabled) | Poll signed instructions for the authenticated user's agent. | Optional `after_seq`; returns unexpired envelopes oldest first plus the signing public key and `kid`. |
| GET | /api/{api_version}/users/agents/agent/binaries/{artifact} | Agent token (`Authorization: Bearer`, scope `agent`, user-owned; multi-user enabled) | Download a published agent binary. | Same exact artifact pattern and platform set as the admin route; streams only a checksum-verified asset for an active user-owned agent. This route is mounted only when the Agent and Users components are enabled. |
| POST | /api/{api_version}/users/agents/{agent_id}/instructions | User token (multi-user enabled) | Issue an authorized signed instruction to an owned agent/workload. | Closed instruction type and validated body; host assignment is required and unresolved assignments fail closed. |

Agent binary downloads require `Authorization: Bearer {agent_token}` with
scope `agent`; a valid token must also match the route's owner type. The
artifact path is the exact `{project_name}-agent-{platform}` stem with no
extension, using one of the seven platform values in the route table. A
successful response streams `application/octet-stream` with an attachment
filename and SHA-256 `ETag` (the Windows filename ends in `.exe`). Missing,
invalid, expired, or unregistered credentials return `401`, owner-type
mismatch returns `403`, and an unavailable or unverified artifact returns
`404`. The user-owned binary route is mounted only when both Agent and Users
are enabled.

Agent management is mounted when IDEA.md declares `Component: agent`; user
agent routes are additionally mounted only when `server.users.enabled` is
true. Organization agent routes are not implemented by CasVPS. Agent
credentials use the owner's `adm_` or `usr_` prefix with scope
`agent`, and are shown only when created or rotated. The registration window
(`1hour`, `24hours` by default, `7days`, or `never`) limits first registration;
after registration the same credential remains valid until rotation or
revocation. A second registration returns `409`.

Registration accepts `hostname`, `os`, `arch`, `version`, `tags`,
`interval_seconds`, and optional `display_name`; it returns the `agent_id`,
server time, and the Ed25519 `kid` and base64url `public_key` used to verify
signed policy envelopes. Heartbeats store `policy_state`; omitting it means
`ok`, while `key_unknown` indicates that the agent has no trusted policy key.
Status is `pending` before registration, `online` for 90 seconds after a
heartbeat or report, and otherwise `offline`. Health is `Error` when offline
or a CPU, memory, or disk metric is at least 95%; it is `Warn` when a metric is
at least 80%, the latest sample is older than three collection intervals, the
agent has no samples, or `policy_state` is `key_unknown`; otherwise it is
`Good`.

Reports require a `samples` array, which may be empty and may contain at most
1,000 samples per request. Each sample has an RFC 3339 UTC `recorded_at`, the
agent metric fields, and optional object-valued `custom_metrics`. Optional
`instruction_results` are accepted only for sequences issued to that agent;
the status/message pairs are `succeeded`/`operation completed` and
`failed`/`operation failed`, with UTC completion timestamps. Results are
idempotent by `(agent_id, seq)`, and the first stored result wins. This
fixed message set prevents command output, filesystem paths, or secrets from
being submitted as instruction results.
Global request-size limits also apply. Agent tokens that have registered
remain valid after their initial registration window expires; pending tokens
are rejected after expiry.

| GET | /api/{api_version}/server/{admin_path}/users | Server administrator (multi-user enabled) | List managed accounts. | No body; returns users visible to server administration. |
| POST | /api/{api_version}/server/{admin_path}/users | Server administrator (multi-user enabled) | Create a pending resource-user account. | Username, optional email, role; creates no password and returns a one-use activation URL only when email delivery is unavailable. |
| GET | /api/{api_version}/server/{admin_path}/moderation/users/{id} | Server administrator (multi-user enabled) | Read a moderated user. | User ID; returns the user view allowed by admin privacy rules. |
| DELETE | /api/{api_version}/server/{admin_path}/moderation/users/{id} | Server administrator (multi-user enabled) | Delete a user. | `{ "confirm": true, "username": "…", "reason": "…" }`; requires explicit confirmation and reason. |
| GET | /api/{api_version}/server/{admin_path}/nodes | Server administrator | List cluster nodes. | No body; returns node identity, address, role, health, and join time. |
| POST | /api/{api_version}/server/{admin_path}/nodes/leave | Server administrator (the cluster API key is also accepted) | Remove this node from its cluster after confirming with the exact value `LEAVE`. | `{ "confirm": "LEAVE" }`; returns the exported SQLite table row counts and excluded table destinations. Returns `409 NOT_CLUSTERED` or `409 LEAVE_IN_PROGRESS`, and `500 SERVER_ERROR` with the failed leave step. |
| PUT | /api/{api_version}/server/{admin_path}/nodes/api-key | Server administrator (the cluster API key is also accepted) | Set or replace the global cluster API key. | `{ "key": "…" }`; 64–512 printable ASCII characters. Only the SHA-256 hash is stored. |
| DELETE | /api/{api_version}/server/{admin_path}/nodes/api-key | Server administrator (the cluster API key is also accepted) | Remove the global cluster API key. | No body; nodes that already joined remain members. |
| GET | /api/{api_version}/server/cluster/identity | Cluster API key only | Read this process and cluster identity for automated join. | Returns the process instance ID, node and cluster IDs, role, primary URL, and complete join URL. |
| GET | /api/{api_version}/server/{admin_path}/certificates | Server administrator | List managed certificates. | No body; returns certificate identity, type, expiry, and renewal state. |
| POST | /api/{api_version}/server/{admin_path}/certificates | Server administrator | Request or register a certificate. | Domain, certificate type, renewal preference; returns certificate summary. |
| DELETE | /api/{api_version}/server/{admin_path}/certificates/{cert_id} | Server administrator | Remove a managed certificate. | Certificate ID; returns operation result. |
| GET | /api/{api_version}/server/{admin_path}/backup-jobs | Server administrator | List scheduled backup jobs. | No body; returns job name, schedule, source, destination, and enabled state. |
| POST | /api/{api_version}/server/{admin_path}/backup-jobs | Server administrator | Create a scheduled backup job. | Name, schedule, source type and ID, destination; returns job summary. |
| PUT | /api/{api_version}/server/{admin_path}/backup-jobs/{job_id} | Server administrator | Update a scheduled backup job. | Job ID and changed job fields; returns updated job summary. |
| DELETE | /api/{api_version}/server/{admin_path}/backup-jobs/{job_id} | Server administrator | Delete a scheduled backup job. | Job ID; returns operation result. |
| GET | /api/{api_version}/server/{admin_path}/compliance | Server administrator | Read compliance status. | No body; returns status and enabled standards. |
| GET | /api/{api_version}/server/{admin_path}/compliance/standards | Server administrator | List supported standards and enabled states. | No body; returns each supported standard as `{ "standard", "enabled" }`. |
| PATCH | /api/{api_version}/server/{admin_path}/compliance/standards | Server administrator | Enable or disable one standard. | Exactly `{ "standard": "…", "enabled": true }`; requires a supported standard and boolean value, updates atomically, and emits `compliance.standard_enabled` or `compliance.standard_disabled` only when the state changes. |
| POST | /api/{api_version}/server/{admin_path}/compliance/report | Server administrator | Generate a compliance report snapshot. | Optional `standard`; returns `202` with `report_id`. |
| GET | /api/{api_version}/server/{admin_path}/compliance/report/{report_id} | Server administrator | Read report status or completed snapshot. | Returns `202` while queued, `200` when ready, or `404` when unknown. |
| GET | /api/{api_version}/server/{admin_path}/compliance/audit | Server administrator | Read the compliance audit log. | Cursor, bounded limit, event type, and time bounds; excludes secrets and submitted personal data. |
| GET, POST | /api/{api_version}/server/{admin_path}/compliance/breaches | Server administrator | List or report a compliance breach. | Create accepts incident dates, severity, type, summary, description, affected categories/count, detection method, and optional containment; returns initial `detected` state. |
| GET, PATCH | /api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id} | Server administrator | Read or update a breach. | Updates status and bounded containment/root-cause/remediation notes; status transitions are forward-only. |
| POST | /api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id}/{action} | Server administrator | Advance breach lifecycle. | `action` is `investigate`, `contain`, `notify`, or `resolve`; transitions to the corresponding state. |
| GET | /api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id}/{affected\|timeline\|report} | Server administrator | Read aggregate affected counts, event timeline, or authority report draft. | Never exposes affected user identities; report is read-only and is not submitted to an authority. |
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
| GET | /api/{api_version}/monitoring | Server administrator | Query a bounded Prometheus-shaped matrix. Optional Unix-second `start` (default `end - 300`), `end` (default current time), and `step` (default 15; valid 1–86,400) are accepted; the range is at most 31 days and `end` cannot be more than 30 seconds in the future. Returns one current sample for CPU usage, memory usage, total memory, and available memory, with the selected range metadata; it does not return stored historical samples. Invalid bounds return `422`. |
| GET | /api/{api_version}/monitoring/prometheus | Monitoring bearer credential | Machine-only Prometheus text exposition. Requires `Authorization: Bearer` matching `metrics.prometheus.token`; missing or invalid credentials return `401`. |
| GET | /api/{api_version}/monitoring/status | Server administrator | Read current system status in `data`: `cpu_usage`, `memory_usage`, `disk_usage`, `network_rx`, `network_tx`, `vm_count`, `container_count`, and `uptime`. Network counters currently return `0`. |
| GET | /api/{api_version}/monitoring/nodes/{node_id}/metrics | Server administrator | Read node metrics in cluster mode. Standalone SQLite deployments return `409`; in cluster mode, an unknown node returns `404` and a registered remote node whose metrics are not locally available returns `503`. |
| GET | /api/{api_version}/monitoring/alerts | Server administrator | List configured alert rules as an array with `alert_id`, `name`, `metric`, `operator`, `threshold`, `severity`, `enabled`, and `created_at`; there are no list filters. |
| POST | /api/{api_version}/monitoring/alerts | Server administrator with write scope | Create an alert with `{ "name", "metric", "operator", "threshold", "severity", "enabled?" }`. Metrics are `cpu_usage_percent`, `memory_usage_percent`, or `disk_usage_percent`; operators are `gt`, `gte`, `lt`, `lte`, or `eq`; severity is `info`, `warning`, or `critical`; `enabled` defaults to `true`. Names must be 1–120 characters without control characters and unique. Success returns the created alert in the standard envelope; duplicate names return `409`, invalid definitions return `422`. |
| GET | /api2/json/version | Compatibility API client | Read compatibility API version information. | Returns version and release identifiers. |
| GET | /api2/json/nodes | Compatibility API credential | List compatibility API nodes. | Returns node summaries and capacity. |
| GET | /api2/json/nodes/{node}/status | Compatibility API credential | Read node status. | Node name; returns uptime and CPU, memory, and swap state. |
| GET | /api2/json/nodes/{node}/qemu | Compatibility API credential | List node virtual machines. | Node name; returns QEMU workload summaries. |
| GET | /api2/json/nodes/{node}/lxc | Compatibility API credential | List node containers. | Node name; returns LXC workload summaries. |
| GET | /api2/json/nodes/{node}/storage | Compatibility API credential | List node storage. | Node name; returns storage capacity and availability. |
| GET | /api2/json/cluster/status | Compatibility API credential | Read compatibility cluster status. | Returns node and cluster status summaries. |
| GET | /api2/json/cluster/resources | Compatibility API credential | List cluster resources. | Returns resource identity, capacity, and status. |
| POST | /api2/json/access/ticket | Anonymous credential exchange | Create a compatibility authentication ticket. | Username and password; returns ticket and CSRF token. |
| GET | /api2/json/access/users | Compatibility API credential | List compatibility access users. | Returns user identity and enabled/expiry metadata. |

## Request examples

```bash
curl -q -LSsf https://YOUR_SERVER/api/v1/server/healthz
curl -q -LSsf \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer YOUR_API_TOKEN' \
  https://YOUR_SERVER/api/v1/vms
```

Use `casvps-cli` for interactive connection discovery, authentication, and
resource operations; see the [client guide](cli.md).

## Additional shared API routes

The route rows below complete the CasVPS-specific inventory with shared
authentication, user, and administration routes. A route is
conditional when its feature or provider is enabled. The served OpenAPI
document remains the machine-readable contract for request and response
schemas. Unless a row states otherwise, resource routes require a bearer
token with access to the target resource, and `/server/{admin_path}` routes
require Server Admin authorization. Public discovery, health, security,
documentation, contact, and report routes are unauthenticated. Provider routes
are mounted only when that provider is enabled.

| Method | Path | Auth | Purpose and contract summary |
|--------|------|------|------------------------------|
| POST | `/api/{api_version}/server/auth/password/change-required` | Catalog-mounted; restricted Bearer token issued at login when password change is required | JSON `{ "new_password": "…" }`. Success is the raw JSON object `{ "changed": true }` (not the standard `ok/data` envelope); the same token remains valid after its restriction is cleared. `401` covers missing, invalid, expired, unrestricted, or ineligible tokens; `422` means the password failed current policy or history requirements. |
| POST | `/api/{api_version}/users/data/export` | Authenticated user | Request the authenticated user's export; requires fresh identity verification. |
| GET | `/api/{api_version}/users/data/export/{export_id}` | Authenticated user | Download export. |
| GET | `/api/{api_version}/users/data/requests/{request_id}` | Authenticated user | Read the authenticated user's request state. |
| POST | `/api/{api_version}/users/data/delete` | Authenticated user | Request deletion of the authenticated account; requires fresh identity verification and `confirm: true`. |
| POST | `/api/{api_version}/users/data/delete/{request_id}/cancel` | Authenticated user | Cancel the authenticated user's queued deletion request; requires fresh identity verification. |
| GET | `/api/{api_version}/users/consents` | Authenticated user | Get consents. |
| PATCH | `/api/{api_version}/users/consents` | Authenticated user | Update consents. |
| POST | `/api/{api_version}/users/consents/import` | Authenticated user | Import the caller’s current cookie consent snapshot. |
| POST | `/api/{api_version}/users/reauthenticate` | Authenticated user | Verify password and any required second factor for a fresh, session-bound proof. |
| POST | `/api/{api_version}/users/reauthenticate/passkey/challenge` | Authenticated user | Issue the short-lived WebAuthn assertion challenge for reauthentication. |
| GET | `/api/{api_version}/server/{admin_path}/security/blocked-ips` | Server Admin | List blocked IPs. |
| POST | `/api/{api_version}/server/{admin_path}/security/blocked-ips` | Server Admin | Manually block an address or CIDR. Body: `ip` (required, a valid address or CIDR, normalized), `reason` (optional, at most 500 characters, default `manual`) and `duration` (optional, from `1m` to `365d`). |
| GET | `/api/{api_version}/server/{admin_path}/security/blocked-ips/{ip}` | Server Admin | Get block details (`{ip}` is an address, or a CIDR written with `_` in place of `/`, for example `192.0.2.0_24`; the POST body carries the plain CIDR). |
| DELETE | `/api/{api_version}/server/{admin_path}/security/blocked-ips/{ip}` | Server Admin | Unblock IP. |
| PATCH | `/api/{api_version}/server/{admin_path}/security/blocked-ips/{ip}` | Server Admin | Extend or make permanent, exactly one key (otherwise `422`): `{ "extend": "24h" }` (a duration of 1 minute to 365 days written with `m`, `h` or `d`) sets `expires_at` to the later of now and the current expiry. |
| POST | `/api/{api_version}/server/{admin_path}/security/blocked-ips/bulk` | Server Admin | `{ "action": "unblock", "ips": ["…"] }` (1–500 plain addresses or CIDRs) unblocks each one; returns `{ "unblocked": 0, "not_found": [] }`. Unknown entries do not fail the batch, and every unblock is recorded in the audit log. |
| GET | `/api/{api_version}/server/{admin_path}/security/blocked-ips/export` | Server Admin | Download the current blocks as CSV (`?format=csv`, the default) or JSON. Exports include `ip`, `cidr`, `type`, `reason`, `blocked_at`, `expires_at`, `offense_count`, `auto_blocked`, and `blocked_by`. |
| DELETE | `/api/{api_version}/server/{admin_path}/security/blocked-ips/expired` | Server Admin | Immediately purge only blocks with a non-null `expires_at` at or before the current UTC time; active and permanent blocks and manually released history are untouched. Returns the deleted count. |
| GET | `/api/{api_version}/server/{admin_path}/security/allowlist` | Server Admin | List allowlisted IPs/CIDRs with `id` equal to unpadded base64url of each normalized CIDR (see Allowlist section). |
| POST | `/api/{api_version}/server/{admin_path}/security/allowlist` | Server Admin | Add IP/CIDR to allowlist; reject a duplicate normalized CIDR with `409` so its canonical ID identifies exactly one entry. |
| DELETE | `/api/{api_version}/server/{admin_path}/security/allowlist/{id}` | Server Admin | Remove the entry whose `id` is base64url (no padding) of its normalized CIDR string; decode, normalize, and compare exact CIDR values. |
| GET | `/api/{api_version}/server/{admin_path}/security/allowlist/check/{ip}` | Server Admin | Check if IP is allowlisted. |
| GET | `/api/{api_version}/server/{admin_path}/security/locked-accounts` | Server Admin | List locked accounts (each entry has `kind`, `id`, `locked_until`). |
| DELETE | `/api/{api_version}/server/{admin_path}/security/locked-accounts/{kind}/{id}` | Server Admin | Unlock an account (`{kind}` is `user` or `admin`; `{id}` is `users.id` or `admins.id`, both integers, written in decimal in the path). |
| GET | `/api/{api_version}/server/{admin_path}/security/settings` | Server Admin | Get the security settings ("Security settings API contract"). |
| PATCH | `/api/{api_version}/server/{admin_path}/security/settings` | Server Admin | Update the security settings (partial body; unknown key `400`, invalid value `422`; returns the updated `settings`). |
| GET | `/api/{api_version}/server/{admin_path}/security/auth` | Server Admin | Get auth settings (password policy, provider summaries, etc.). |
| PATCH | `/api/{api_version}/server/{admin_path}/security/auth` | Server Admin | Update shared auth settings. |
| GET | `/api/{api_version}/server/{admin_path}/security/auth/oidc/providers` | Server Admin | List configured OIDC providers. |
| POST | `/api/{api_version}/server/{admin_path}/security/auth/oidc/providers` | Server Admin | Create OIDC provider. |
| GET | `/api/{api_version}/server/{admin_path}/security/auth/oidc/providers/{provider}` | Server Admin | Get one OIDC provider. |
| PATCH | `/api/{api_version}/server/{admin_path}/security/auth/oidc/providers/{provider}` | Server Admin | Update one OIDC provider. |
| DELETE | `/api/{api_version}/server/{admin_path}/security/auth/oidc/providers/{provider}` | Server Admin | Remove one OIDC provider. |
| POST | `/api/{api_version}/server/{admin_path}/security/auth/oidc/providers/{provider}/test` | Server Admin | Test one OIDC provider. |
| GET | `/api/{api_version}/server/{admin_path}/security/auth/ldap/providers` | Server Admin | List configured LDAP providers. |
| POST | `/api/{api_version}/server/{admin_path}/security/auth/ldap/providers` | Server Admin | Create LDAP provider. |
| GET | `/api/{api_version}/server/{admin_path}/security/auth/ldap/providers/{provider}` | Server Admin | Get one LDAP provider. |
| PATCH | `/api/{api_version}/server/{admin_path}/security/auth/ldap/providers/{provider}` | Server Admin | Update one LDAP provider. |
| DELETE | `/api/{api_version}/server/{admin_path}/security/auth/ldap/providers/{provider}` | Server Admin | Remove one LDAP provider. |
| POST | `/api/{api_version}/server/{admin_path}/security/auth/ldap/providers/{provider}/test` | Server Admin | Test one LDAP provider. |
| GET | `/api/{api_version}/server/{admin_path}/security/auth/saml/providers` | Server Admin | List configured SAML providers. |
| POST | `/api/{api_version}/server/{admin_path}/security/auth/saml/providers` | Server Admin | Create SAML provider (auto-generates a self-signed SP keypair unless certs are supplied). |
| GET | `/api/{api_version}/server/{admin_path}/security/auth/saml/providers/{provider}` | Server Admin | Get one SAML provider. |
| PATCH | `/api/{api_version}/server/{admin_path}/security/auth/saml/providers/{provider}` | Server Admin | Update one SAML provider. |
| DELETE | `/api/{api_version}/server/{admin_path}/security/auth/saml/providers/{provider}` | Server Admin | Remove one SAML provider (invalidates active sessions for that provider). |
| POST | `/api/{api_version}/server/{admin_path}/security/auth/saml/providers/{provider}/test` | Server Admin | Test one SAML provider (fetch/parse IdP metadata, validate SP cert, dry-run AuthnRequest). |
| GET | `/api/{api_version}/server/{admin_path}/security/auth/saml/providers/{provider}/metadata` | Server Admin | Download this provider's SP metadata XML (admin convenience; same document served publicly at `/server/auth/saml/{provider}/metadata`). |
| POST | `/api/{api_version}/server/{admin_path}/security/auth/saml/providers/{provider}/certificate` | Server Admin | Regenerate the self-signed SP keypair (`{ "mode": "generate" }`) or upload an admin-supplied PEM certificate and private key (`multipart/form-data` with `mode=upload` and file parts `certificate` and `private_key`). |
| GET | `/api/{api_version}/server/{admin_path}/security/ratelimit` | Server Admin | Get rate limit settings. |
| PATCH | `/api/{api_version}/server/{admin_path}/security/ratelimit` | Server Admin | Update rate limit settings. |
| GET | `/api/{api_version}/server/{admin_path}/security/tokens` | Server Admin | List only the authenticated Server Admin's API tokens. |
| DELETE | `/api/{api_version}/server/{admin_path}/security/tokens/{token_id}` | Server Admin | Revoke one of the authenticated Server Admin's API tokens. |
| POST | `/api/{api_version}/server/{admin_path}/security/tokens/{token_id}/rotate` | Server Admin | Rotate one of the authenticated Server Admin's API tokens. |
| POST | `/api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id}/investigate` | Server Admin | Start investigation. |
| POST | `/api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id}/contain` | Server Admin | Mark as contained. |
| POST | `/api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id}/notify` | Server Admin | Send notifications. |
| POST | `/api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id}/resolve` | Server Admin | Mark as resolved. |
| GET | `/api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id}/affected` | Server Admin | Aggregate affected summary, never identities: `{ "affected_count": 0, "affected_data": ["email"], "notifications": { "queued": 0, "sent": 0, "failed": 0 } }`. |
| GET | `/api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id}/timeline` | Server Admin | Breach timeline/events. |
| GET | `/api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id}/report` | Server Admin | Authority report draft for `?authority={standard}&format=json\|md` (see "Authority reports"); read-only, nothing is sent anywhere. |
| GET | `/api/{api_version}/users` | Authenticated user | Current user's profile. |
| PATCH | `/api/{api_version}/users` | Authenticated user | Update current user's profile. It never changes the account email: an `email` field answers `422`, because that change needs the proof flow (`POST /users/settings/email/account`: current password, the 2FA code when. |
| GET | `/api/{api_version}/users/tokens` | Authenticated user | Current user's API tokens. |
| GET | `/api/{api_version}/users/security` | Authenticated user | Current user's security settings. |
| GET | `/api/{api_version}/users/settings` | Authenticated user | Current user's account settings ("Account settings contract"). |
| PATCH | `/api/{api_version}/users/settings` | Authenticated user | Update the account settings ("Account settings contract"). |
| GET | `/api/{api_version}/users/settings/privacy` | Authenticated user | Current user's privacy settings. |
| PATCH | `/api/{api_version}/users/settings/privacy` | Authenticated user | Update the privacy settings. |
| GET | `/api/{api_version}/users/settings/appearance` | Authenticated user | Current user's appearance settings. |
| PATCH | `/api/{api_version}/users/settings/appearance` | Authenticated user | Update the appearance settings. |
| JSON | `/api/{api_version}/*` | Bearer token with route permission | JSON. |
| JSON | `/api/{api_version}/jokes/random` | Bearer token with route permission | Text. |
| Text | `/api/{api_version}/server/healthz.txt` | Public | Flat `key: value` health fields; the JSON route also negotiates this format with `Accept: text/plain`. |
| JSON | `/api/{api_version}/users/{username}` | Authenticated user | Text. |
| GET | `/api/metrics[/{service}]` | Bearer token with route permission | Same per-service token. |
| GET | `/api/{api_version}` | Bearer token with route permission | None. |
| GET | `/api/swagger` | Bearer token with route permission | None. |
| POST | `/api/mcp` | Bearer token with route permission | Bearer (required). |
| GET | `/api/healthz` | Bearer token with route permission | None. |
| GET, POST | `/api/{api_version}/server/preferences` | Bearer token with route permission | None. |
| GET | `/api/{api_version}/server/preferences/sync` | Bearer token with route permission | None. |
| GET | `/api/{api_version}/server/preferences/sync/import` | Bearer token with route permission | None. |
| ALL | `/api/{api_version}/server/{admin_path}/*` | Server Admin | Bearer. |
| GET | `/api/{api_version}/server/help/mcp` | Public | MCP help JSON in the `{ok,data}` envelope. `data` has exactly `enabled` (true), resolved `url`, the two `aliases`, `auth` (`{ "scheme": "Bearer" }`), the standard non-operator `tools` list (`name`, `description`), and non-empty project Markdown. The API response does not include the HTML help page's `pages` navigation list. |
| GET | `/api/{api_version}/server/{admin_path}/updates` | Server Admin | The updates object of "Updates API contract" below. |
| PATCH | `/api/{api_version}/server/{admin_path}/updates` | Server Admin | Update the settings of the Update table with a partial `{ "update": { ... } }` body (see "Updates API contract" below; unknown keys `400`, invalid values `422`); returns the updated `settings` object. |
| POST | `/api/{api_version}/server/{admin_path}/updates/check` | Server Admin | Run the update check: `200 { "current", "latest", "channel", "update_available" }`. |
| POST | `/api/{api_version}/server/{admin_path}/updates/apply` | Server Admin | Stage the release as in "Update Flow" and restart; `409 NOT_ELEVATED` (with the manual command) only when neither install path is allowed: the server was not started elevated AND the user-installed path of "Automatic. |
| POST | `/api/{api_version}/server/{admin_path}/updates/dismiss` | Server Admin | Body `{ "version": "x.y.z" }`: hide the banner for this admin and that version. |
| GET | `/api/{api_version}/server/{admin_path}/network/blocklists` | Server Admin | List all blocklist sources with stats. |
| PATCH | `/api/{api_version}/server/{admin_path}/network/blocklists` | Server Admin | Update blocklist settings (enabled, action, etc.). |
| POST | `/api/{api_version}/server/{admin_path}/network/blocklists/sources` | Server Admin | Add a blocklist source: required `id`, `type` and HTTPS `url`; optional `format` (default `auto`) and `enabled` (default `true`). |
| PATCH | `/api/{api_version}/server/{admin_path}/network/blocklists/sources/{id}` | Server Admin | Update a source: any of `url`, `type`, `format`, `enabled`; an `id` in the body answers `422` (the id is immutable). |
| DELETE | `/api/{api_version}/server/{admin_path}/network/blocklists/sources/{id}` | Server Admin | Remove blocklist source. |
| POST | `/api/{api_version}/server/{admin_path}/network/blocklists/update` | Server Admin | Trigger immediate update of all enabled sources. |
| POST | `/api/{api_version}/server/{admin_path}/network/blocklists/update/{id}` | Server Admin | Trigger update of specific source. |
| GET | `/api/{api_version}/server/{admin_path}/network/blocklists/stats` | Server Admin | Get aggregate blocklist statistics. |
| GET | `/api/{api_version}/server/{admin_path}/network/blocklists/check/{ip}` | Server Admin | Check if an IP is in any blocklist. |
| GET | `/api/{api_version}/server/{admin_path}/setup` | Setup Bearer token | Return each wizard step as `done` or `pending`. |
| POST | `/api/{api_version}/server/{admin_path}/setup/verify` | Setup Bearer token | Verify the setup token. |
| POST | `/api/{api_version}/server/{admin_path}/setup/account` | Setup Bearer token | Create the pending primary admin; body includes `username`, `email`, `password`, and `confirm_password`. |
| POST | `/api/{api_version}/server/{admin_path}/setup/token` | Setup Bearer token | Replace any unacknowledged token and disclose the new API token once; API disclosure acknowledges it. |
| POST | `/api/{api_version}/server/{admin_path}/setup/config` | Setup Bearer token | Save application name, FQDN, and mode to `server.yml`. |
| POST | `/api/{api_version}/server/{admin_path}/setup/security` | Setup Bearer token | Save an optional backup encryption password and the two-factor choice. |
| POST | `/api/{api_version}/server/{admin_path}/setup/totp/setup` | Setup Bearer token | Start pending TOTP enrollment and return the secret and provisioning payload. |
| POST | `/api/{api_version}/server/{admin_path}/setup/totp/verify` | Setup Bearer token | Verify the TOTP code and disclose recovery keys plus an acknowledgement ID once. |
| POST | `/api/{api_version}/server/{admin_path}/setup/totp/recovery-keys/ack` | Setup Bearer token | Acknowledge recovery-key storage and activate pending TOTP. |
| POST | `/api/{api_version}/server/{admin_path}/setup/services` | Setup Bearer token | Save the Multi-User setting. |
| POST | `/api/{api_version}/server/{admin_path}/setup/complete` | Setup Bearer token | Atomically activate the admin and complete setup when all steps are acknowledged. |

Every setup API request uses `Authorization: Bearer <setup-token>`; the token
is never sent in a query, cookie, or JSON body. Setup has no session. The
admin account remains disabled until completion, progress survives restarts,
and incomplete steps resume with the same valid setup token. Completion
invalidates the setup credential. The server-rendered wizard submits
CSRF-protected forms to the matching step routes and works without JavaScript.
| GET | `/api/{api_version}/server/{admin_path}/settings` | Server Admin | Get server settings. |
| PATCH | `/api/{api_version}/server/{admin_path}/settings` | Server Admin | Update server settings. |
| GET | `/api/{api_version}/server/{admin_path}/status` | Server Admin | Server status (detailed). |
| GET | `/api/{api_version}/server/{admin_path}/stats` | Server Admin | Statistics. |
| POST | `/api/{api_version}/server/{admin_path}/restart` | Server Admin | Restart server: body `{ "confirm": "RESTART" }` (the same typed word as the web form; anything else is `422`); answers `202` with the standard envelope `{ "ok": true, "data": { "restarting": true } }` and then exits. |
| GET | `/api/{api_version}/server/{admin_path}/network` | Server Admin | Network overview: listeners (address, port, protocol), TLS state, trusted proxies, Tor and I2P status (the page's data). |
| PATCH | `/api/{api_version}/server/{admin_path}/network` | Server Admin | Update `address`, `port` and `trusted_proxies`. The `additional` proxy list accepts IP or CIDR strings and replaces the existing additional list. |
| GET | `/api/{api_version}/server/{admin_path}/privacy` | Server Admin | The `privacy.*` settings the page edits (consent text, `data.sold`, retention, cookie categories). |
| PATCH | `/api/{api_version}/server/{admin_path}/privacy` | Server Admin | Update those settings (validated; an invalid value is rejected with `400 VALIDATION_FAILED`); the page form is `POST /server/{admin_path}/privacy` with the same fields. |
| GET | `/api/{api_version}/server/{admin_path}/notifications` | Server Admin | The server-wide `notifications.*` policy the page edits. |
| PATCH | `/api/{api_version}/server/{admin_path}/notifications` | Server Admin | Update that policy (validated; the page form is `POST /server/{admin_path}/notifications`). |
| GET | `/api/{api_version}/server/{admin_path}/network/geoip` | Server Admin | Read the GeoIP policy fields `deny_countries`, `allow_countries`, `unknown_behavior`, `tor_behavior`, `content_restrictions` and `presets`, together with the current GeoIP database status. |
| PATCH | `/api/{api_version}/server/{admin_path}/network/geoip` | Server Admin | Update any of the six GeoIP policy fields; omitted fields remain unchanged. Unknown fields return `400`; invalid values return `422`. Country lists use country codes. |
| POST | `/api/{api_version}/server/{admin_path}/network/geoip/update` | Server Admin | Refresh the databases now (`202`, runs the `geoip_update` task once); the page form is `POST /server/{admin_path}/network/geoip/update`. |
| GET | `/api/{api_version}/server/{admin_path}/security/reports` | Server Admin | List security reports newest first, optionally filtered by `status` (`received`, `triaged`, `confirmed`, `patching`, `disclosed`, `wont_fix`). Uses pagination (`page` default 1, `limit` default 250, range 1–250; invalid pagination/status returns `422`). Items contain tracking ID, severity, component, status, researcher comment, disclosure date, CVE ID, and timestamps; encrypted report body and contact content are excluded. |
| GET | `/api/{api_version}/server/{admin_path}/security/reports/{tracking_id}` | Server Admin | Read report metadata plus the decrypted report body and researcher contact for this response only. Viewing appends `security.report_viewed` with tracking ID and administrator identity, never content; unknown IDs return `404`. |
| PATCH | `/api/{api_version}/server/{admin_path}/security/reports/{tracking_id}` | Server Admin | Update triage metadata; `status` and `severity` are required (`status`: `received`, `triaged`, `confirmed`, `patching`, `disclosed`, `wont_fix`; `severity`: `critical`, `high`, `medium`, `low`, `informational`). Optional `researcher_comment` is limited to 2,000 characters; `disclosure_date` is an ISO date or `null`; `cve_id` is `CVE-YYYY-N{4,}` or `null`. The response contains only tracking ID, status, and severity; body/contact are not accepted or returned. The paired page form is `POST /server/{admin_path}/security/reports/{tracking_id}`. Invalid fields return `422`; a backward status transition returns `409`. `security.report_updated` records old/new status without content. Status/CVE notice email is sent only when SMTP and researcher contact are available, and contains no report content. |
| GET | `/api/{api_version}/server/{admin_path}/security/policy` | Server Admin | Read the effective disclosure-policy Markdown source with `{app_name}` and `{fqdn}` filled in; returns `{ "policy", "is_default" }`. It is source Markdown, not rendered HTML. |
| PUT | `/api/{api_version}/server/{admin_path}/security/policy` | Server Admin | Replace the disclosure policy with `{ "policy": "…" }` (maximum 65,536 UTF-8 bytes). Returns the same effective-policy document as GET; oversize input returns `422`. Audit records the key and byte length, not the policy text. |
| DELETE | `/api/{api_version}/server/{admin_path}/security/policy` | Server Admin | Reset the disclosure policy to its built-in default; returns the same document as GET with `is_default: true`. |
| GET | `/api/{api_version}/server/{admin_path}/admins/count` | Server Admin | Total admin count (number only). There is no administrator-list or per-administrator GET route; see Server Admin Privacy. |
| DELETE | `/api/{api_version}/server/{admin_path}/admins/{username}` | Server Admin | Delete admin by username (must know it; non-primary only). |
| POST | `/api/{api_version}/server/{admin_path}/admins/{username}/disable` | Server Admin | Disable admin by username (must know it). |
| POST | `/api/{api_version}/server/{admin_path}/admins/{username}/enable` | Server Admin | Enable admin by username (must know it). |
| POST | `/api/{api_version}/server/{admin_path}/admins/invite` | Server Admin | Generate an anonymous admin invite link: JSON `{ "expires_at": "RFC 3339 timestamp or null", "max_uses": 1 }`, both optional (`max_uses` defaults to 1, `0` = unlimited), with no recipient name or email. Returns the invite ID, code, and link once. |
| GET | `/api/{api_version}/server/{admin_path}/admins/invites` | Server Admin | List the caller's own admin invites (never another admin's; no URL or hash). |
| DELETE | `/api/{api_version}/server/{admin_path}/admins/invites/{id}` | Server Admin | Revoke one of the caller's own admin invites (`404` for another admin's). |
| GET | `/api/{api_version}/server/{admin_path}/{admin_username}/profile` | Server Admin | Get admin profile. |
| PATCH | `/api/{api_version}/server/{admin_path}/{admin_username}/profile` | Server Admin | Update admin profile. |
| POST | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/password` | Server Admin | Change the signed-in admin's password: body `{ "current_password", "new_password" }`; verifies the current password in constant time and applies the password policy and history rules. |
| GET | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/token` | Server Admin | Read the signed-in admin's dedicated `profile` token metadata, including masked credential details, or return `404` if no token exists. This route requires Bearer authentication. |
| POST | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/token` | Server Admin | Create the `profile` token (`201`) or regenerate it (`200`) with its existing scopes and expiry. Requires current-password proof and, when MFA is enabled, one supported second factor. The new credential is shown once and the previous value stops working immediately. |
| GET | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/security` | Server Admin | Get admin MFA status (TOTP enabled, passkey list, recovery keys remaining). |
| POST | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/security/totp/setup` | Server Admin | Start TOTP setup (requires current password; returns secret and QR payload). |
| POST | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/security/totp/verify` | Server Admin | Verify the 6-digit code; returns recovery keys ONCE and leaves TOTP pending acknowledgement. |
| POST | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/security/passkey/setup` | Server Admin | Start WebAuthn registration (requires current password; returns options and server-side challenge ID). |
| POST | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/security/passkey/register` | Server Admin | Complete WebAuthn registration; returns one-time recovery keys plus `acknowledgement_id` and leaves passkey pending acknowledgement. |
| POST | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/security/totp/disable` | Server Admin | Disable TOTP: body `current_password` and exactly one of `totp_code` or `recovery_key` (a used recovery key is consumed); `422` for both or neither. |
| POST | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/security/totp/recovery-keys` | Server Admin | Regenerate recovery keys with `current_password` and one valid second factor: a TOTP code for a TOTP account, or a passkey assertion (`challenge_id` and `credential`) for a passkey-only account. |
| PATCH | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/security/passkey/{id}` | Server Admin | Rename a passkey: body `{ "name": "…" }`, trimmed, 1–64 characters, no control characters (`422` otherwise); `200` with `{ "id", "name", "created_at", "last_used_at" }`, `404` for an unknown id; audit event. |
| DELETE | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/security/passkey/{id}` | Server Admin | Revoke one passkey. |
| GET | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/security/sessions` | Server Admin | List the signed-in admin's own sessions: `id`, `created_at`, `last_seen_at`, `ip`, `user_agent`, `current` (true for the session making the request). |
| DELETE | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/security/sessions/{id}` | Server Admin | End one of the admin's own sessions (not the current one); audit `admin.session_revoked` with revoked by = the admin. |
| POST | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/security/recovery-keys/ack` | Server Admin | Acknowledge with `{ "acknowledgement_id": "…", "acknowledged": true }`; activates only the credential bound to that one-time ID. |
| GET | `/api/{api_version}/server/{admin_path}/{admin_username}/preferences` | Server Admin | Get admin preferences (theme, notifications). |
| PATCH | `/api/{api_version}/server/{admin_path}/{admin_username}/preferences` | Server Admin | Update admin preferences. |
| GET | `/api/{api_version}/server/{admin_path}/branding` | Server Admin | Get branding settings. |
| PATCH | `/api/{api_version}/server/{admin_path}/branding` | Server Admin | Update a partial branding document containing `branding`, `seo`, and `web.ui` settings; returns the saved settings. |
| GET | `/api/{api_version}/server/{admin_path}/ssl` | Server Admin | Get SSL settings. |
| PATCH | `/api/{api_version}/server/{admin_path}/ssl` | Server Admin | Update SSL settings. |
| GET | `/api/{api_version}/server/{admin_path}/metrics` | Server Admin | Get the `server.metrics.*` settings the Metrics page edits. |
| PATCH | `/api/{api_version}/server/{admin_path}/metrics` | Server Admin | Update those settings (validated; `400 VALIDATION_FAILED` otherwise); the page form is `POST /server/{admin_path}/metrics`. |
| POST | `/api/{api_version}/server/{admin_path}/ssl/renew` | Server Admin | Force renewal of an app-managed certificate (`{config_dir}/ssl/letsencrypt/{fqdn}/`); a system-managed (`/etc/letsencrypt`) or user-managed local certificate is not renewed by the app and answers `409 CONFLICT`. |
| GET | `/api/{api_version}/server/{admin_path}/ssl/dns-credentials` | Server Admin | Read DNS-01 credential status, including the provider, required variable names and whether each value is configured, plus the last validation time. Secret values are never returned. |
| PATCH | `/api/{api_version}/server/{admin_path}/ssl/dns-credentials` | Server Admin | Write-only credentials. The request requires `current_password`; omitted credential names are unchanged, and `clear: true` clears configured credentials. Secret values are never returned. |
| GET | `/api/{api_version}/server/{admin_path}/network/tor` | Server Admin | Get Tor status. |
| PATCH | `/api/{api_version}/server/{admin_path}/network/tor` | Server Admin | Update Tor settings. |
| POST | `/api/{api_version}/server/{admin_path}/network/tor/regenerate` | Server Admin | Regenerate .onion address. |
| POST | `/api/{api_version}/server/{admin_path}/network/tor/validate` | Server Admin | Validate the settings without saving them. |
| POST | `/api/{api_version}/server/{admin_path}/network/tor/restart` | Server Admin | Restart the Tor process. |
| GET | `/api/{api_version}/server/{admin_path}/network/tor/vanity` | Server Admin | Read `data` with `{ state, prefix, workers, attempts, rate, elapsed_seconds, candidates }`; `state` is `idle`, `running`, or `found`, counters are approximate, and candidates are persisted addresses. |
| POST | `/api/{api_version}/server/{admin_path}/network/tor/vanity` | Server Admin | Start search with `{ "prefix": "…", "workers": 1 }`; prefix is required, 1–6 lowercase base32 characters (`a-z2-7`). `workers` is optional, defaults to logical CPUs minus one (minimum one), and cannot exceed logical CPUs. The current address stays active while searching. Returns `202`; invalid input returns `422`, an active search returns `409` naming its prefix, and unavailable search service returns `503`. A running search does not survive restart; saved candidates do. A ready candidate triggers an administrator notification. |
| DELETE | `/api/{api_version}/server/{admin_path}/network/tor/vanity` | Server Admin | Cancel the running search; returns current status and keeps candidates already written to disk. |
| POST | `/api/{api_version}/server/{admin_path}/network/tor/vanity/apply` | Server Admin | Apply `{ "address": "…" }` for a stored candidate. Stops Tor, replaces the live key files with the candidate files, restarts Tor, verifies the published hostname, then removes that candidate directory. Returns the applied address; unknown candidates return `404`, publication failure returns `502`. |
| POST | `/api/{api_version}/server/{admin_path}/network/tor/import` | Server Admin | Import external keys. |
| GET | `/api/{api_version}/server/{admin_path}/web` | Server Admin | Get web settings. |
| PATCH | `/api/{api_version}/server/{admin_path}/web` | Server Admin | Update web settings. |
| GET | `/api/{api_version}/server/{admin_path}/announcements` | Server Admin | Get the announcements (`{ "web": { "announcements": { "enabled", "messages" } } }`, "Announcements API contract"). |
| PATCH | `/api/{api_version}/server/{admin_path}/announcements` | Server Admin | Replace `web.announcements` with `{ "web": { "announcements": { "enabled", "messages" } } }`; each message has `id`, `type`, `title`, `message`, ISO 8601 `start` and `end`, and `dismissible`. The list is replaced as a whole. Invalid or duplicate IDs, unsupported types, invalid dates, or `end` not after `start` return `422`; successful saves are audited and take effect live. |
| GET | `/api/{api_version}/server/{admin_path}/footer` | Server Admin | Get the custom footer HTML and its sanitized preview. |
| PATCH | `/api/{api_version}/server/{admin_path}/footer` | Server Admin | Set custom footer HTML with `{ "html": "..." }`. The response returns the configured value and a sanitized preview; an empty string resets to the default. A non-string value or non-empty input that sanitizes to empty returns `422`. |
| GET | `/api/{api_version}/server/{admin_path}/web/robots` | Server Admin | Get robots.txt config. |
| PATCH | `/api/{api_version}/server/{admin_path}/web/robots` | Server Admin | Update robots.txt. |
| GET | `/api/{api_version}/server/{admin_path}/web/robots/preview` | Server Admin | Preview robots.txt. |
| GET | `/api/{api_version}/server/{admin_path}/web/security` | Server Admin | Get security.txt config. |
| PATCH | `/api/{api_version}/server/{admin_path}/web/security` | Server Admin | Update security.txt. |
| GET | `/api/{api_version}/server/{admin_path}/web/security/preview` | Server Admin | Preview security.txt. |
| GET | `/api/{api_version}/server/{admin_path}/web/well-known` | Server Admin | Get the read-only well-known metadata: the supported entries, their source and status (there are no well-known settings). |
| GET | `/api/{api_version}/server/{admin_path}/web/well-known/preview/{name}` | Server Admin | Preview the exact rendered body for one well-known entry. |
| GET | `/api/{api_version}/server/{admin_path}/pages` | Server Admin | Get all page settings. |
| GET | `/api/{api_version}/server/{admin_path}/pages/about` | Server Admin | Get about page content. |
| PATCH | `/api/{api_version}/server/{admin_path}/pages/about` | Server Admin | Update about page. |
| GET | `/api/{api_version}/server/{admin_path}/pages/privacy` | Server Admin | Get privacy policy. |
| PATCH | `/api/{api_version}/server/{admin_path}/pages/privacy` | Server Admin | Update privacy policy. |
| GET | `/api/{api_version}/server/{admin_path}/pages/contact` | Server Admin | Get the contact page settings: `enabled`, `recipient_email` (the `server.contact.general.email` value), `captcha` and `success_message`. |
| PATCH | `/api/{api_version}/server/{admin_path}/pages/contact` | Server Admin | Update the contact page settings: the same four fields, an omitted field is unchanged, an invalid `recipient_email` answers `422`; `recipient_email` sets `server.contact.general.email`. |
| GET | `/api/{api_version}/server/{admin_path}/pages/help` | Server Admin | Get help page content. |
| PATCH | `/api/{api_version}/server/{admin_path}/pages/help` | Server Admin | Update help page. |
| GET | `/api/{api_version}/server/{admin_path}/pages/terms` | Server Admin | Get terms of service. |
| PATCH | `/api/{api_version}/server/{admin_path}/pages/terms` | Server Admin | Update terms of service. |
| DELETE | `/api/{api_version}/server/{admin_path}/pages/{page}` | Server Admin | Reset the page to its default (removes the override entry; `{page}` is `about`, `privacy`, `terms` or `help`). |
| POST | `/api/{api_version}/server/{admin_path}/pages/{page}/preview` | Server Admin | Render the submitted content with the page's sanitizer without saving it (the preview of the admin editor). |
| GET | `/api/{api_version}/server/{admin_path}/email` | Server Admin | Get email settings. |
| PATCH | `/api/{api_version}/server/{admin_path}/email` | Server Admin | Update email settings. |
| POST | `/api/{api_version}/server/{admin_path}/email/test` | Server Admin | Send test email. |
| GET | `/api/{api_version}/server/{admin_path}/email/templates` | Server Admin | List email templates. |
| GET | `/api/{api_version}/server/{admin_path}/email/templates/{name}` | Server Admin | Get the named template (`user_welcome` and `admin_welcome` are separate resources). |
| PUT | `/api/{api_version}/server/{admin_path}/email/templates/{name}` | Server Admin | Update only the named template (`user_welcome` and `admin_welcome` are separate resources). |
| POST | `/api/{api_version}/server/{admin_path}/email/templates/{name}/reset` | Server Admin | Reset to default. |
| POST | `/api/{api_version}/server/{admin_path}/email/templates/{name}/preview` | Server Admin | Preview template. |
| POST | `/api/{api_version}/server/{admin_path}/email/templates/{name}/test` | Server Admin | Send the template rendered with sample data to one address: body `to` (required, valid email), optional `subject` and `body` (unsaved content); the subject is prefixed `[TEST]`; success returns the recipient and template name. |
| GET | `/api/{api_version}/server/{admin_path}/scheduler` | Server Admin | List scheduled tasks. |
| GET | `/api/{api_version}/server/{admin_path}/scheduler/{id}` | Server Admin | Get task details. |
| PATCH | `/api/{api_version}/server/{admin_path}/scheduler/{id}` | Server Admin | Update task. |
| POST | `/api/{api_version}/server/{admin_path}/scheduler/{id}/run` | Server Admin | Run task now. |
| POST | `/api/{api_version}/server/{admin_path}/scheduler/{id}/enable` | Server Admin | Enable task. |
| POST | `/api/{api_version}/server/{admin_path}/scheduler/{id}/disable` | Server Admin | Disable task. |
| GET | `/api/{api_version}/server/{admin_path}/scheduler/{id}/history` | Server Admin | Get execution history (newest first, paginated). |
| GET | `/api/{api_version}/server/{admin_path}/backup` | Server Admin | List backups. |
| POST | `/api/{api_version}/server/{admin_path}/backup` | Server Admin | Create backup. |
| GET | `/api/{api_version}/server/{admin_path}/backup/{id}` | Server Admin | Get backup details. |
| DELETE | `/api/{api_version}/server/{admin_path}/backup/{id}` | Server Admin | Delete a backup. If it is the `base_backup` of a retained incremental, return `409 BACKUP_BASE_IN_USE` and identify the dependent incremental backups. |
| GET | `/api/{api_version}/server/{admin_path}/backup/{id}/download` | Server Admin | Download backup file. |
| POST | `/api/{api_version}/server/{admin_path}/backup/restore` | Server Admin | Restore from backup; body includes `backup_file`, `password` when encrypted, and `scheduled_backup_password` when encrypted (see "Restore Password Handling"); validate before changing live files and never log either. |
| POST | `/api/{api_version}/server/{admin_path}/backup/test` | Server Admin | Verify a backup without restoring it. The request accepts `backup_file`; omitting it tests the default restore set, while naming it tests only that archive. Encrypted backups require a password. |
| GET | `/api/{api_version}/server/{admin_path}/backup/settings` | Server Admin | Read the backup settings ("Backup settings API contract"). |
| PATCH | `/api/{api_version}/server/{admin_path}/backup/settings` | Server Admin | Update the backup settings (partial body; unknown key `400`, invalid value `422`; returns the full `settings`). |
| GET | `/api/{api_version}/server/{admin_path}/logs` | Server Admin | List log files. |
| GET | `/api/{api_version}/server/{admin_path}/logs/{type}` | Server Admin | Get newest-first log entries. Query `limit` (default 100, maximum 500), `cursor` (opaque next-page cursor), and `q` (case-insensitive literal substring over the rendered message and structured non-secret fields). |
| GET | `/api/{api_version}/server/{admin_path}/logs/{type}/download` | Server Admin | Download log file. |
| GET | `/api/{api_version}/server/{admin_path}/logs/settings` | Server Admin | Read log settings. `data` is `{ "log": { ... }, "allowed_types": { ... } }`; `log` contains the supported format, custom-format, compression, and syslog settings in their YAML nesting, with secret file paths omitted (TLS file names are relative to `{config_dir}/ssl/`). `allowed_types` maps each of `access`, `server`, `error`, `audit`, `security`, and `debug` to its accepted `type` values. |
| PATCH | `/api/{api_version}/server/{admin_path}/logs/settings` | Server Admin | Partially update only supported settings using `{ "log": { ... } }`, e.g. `{ "log": { "access": { "type": "json" }, "syslog": { "enabled": true, "address": "logs.example.com:514" } } }`. Unknown keys or invalid values return `422 VALIDATION_FAILED` naming the key and leave configuration unchanged. Format types must be allowed for their log kind; `custom` applies only to access logs, and a syslog address is validated when syslog is enabled. A valid update is saved, hot-reloaded without restart, and audited as `config.updated` with changed keys and no secret values; the response's `data` is the updated GET shape. The browser form is `POST /server/{admin_path}/logs/settings`. |
| GET | `/api/{api_version}/server/{admin_path}/logs/{type}/export` | Server Admin | Download filtered entries from one log. Query `format` is required (`json`, `text`, or `cef`; CEF is valid only for the security log configured as CEF), `since` and `until` are optional UTC RFC 3339 bounds, `q` is an optional case-sensitive raw-line substring, and `limit` is optional (default 100,000; maximum 100,000). Text and CEF preserve stored lines; JSON is NDJSON with timestamps and raw lines, preserving stored JSON fields under `entry`. The no-store attachment is limited to 100 MiB; oversized output returns `413`, invalid filters `422`, and unknown log types `404`. `log.exported` records the type, filters, and entry count. |
| GET | `/api/{api_version}/server/{admin_path}/logs/security/fail2ban` | Server Admin | Generate the Fail2ban filter and jail configuration from the server name and security-log path. The response's `data` contains `filter` and `jail`, each with `file`, `install_to`, and `content`. Optional query `part=filter\|jail` downloads that file as `text/plain`. This endpoint only generates text; the operator installs and configures Fail2ban. Returns `409` unless `log.security.type` is `fail2ban`. |
| POST | `/api/{api_version}/server/{admin_path}/logs/test-format` | Server Admin | Render one fixed sample event in a selected format; nothing is written and no sink is contacted. | `{ "kind": "access\|server\|error\|audit\|security\|debug", "type": "…", "custom": "…" }`; `type` must be allowed for `kind`, and `custom` is accepted only for `access` with type `custom`. Returns `{ "ok": true, "data": { "kind", "type", "line" } }`; invalid combinations or custom variables return `422`. |
| DELETE | `/api/{api_version}/server/{admin_path}/logs/{type}` | Server Admin | Truncate the log file (every type except `audit`; for `audit` it answers `403` with the code `FORBIDDEN`, because the audit log is append-only). |
| GET | `/api/{api_version}/server/{admin_path}/{admin_username}/notifications` | Server Admin | Read only the signed-in administrator's notification history, newest first; optional `unread=true` filters unread records. |
| POST | `/api/{api_version}/server/{admin_path}/{admin_username}/notifications/{notification_id}/read` | Server Admin | Mark one of the signed-in administrator's notifications as read. |
| POST | `/api/{api_version}/server/{admin_path}/{admin_username}/notifications/read-all` | Server Admin | Mark all of the signed-in administrator's notifications as read. |
| GET | `/api/{api_version}/server/{admin_path}/{admin_username}/notifications/preferences` | Server Admin | Read the caller's notification delivery preferences and required always-on security events. |
| PATCH | `/api/{api_version}/server/{admin_path}/{admin_username}/notifications/preferences` | Server Admin | Partially update the caller's preferences; required security events cannot be disabled. |
| DELETE | `/api/{api_version}/server/{admin_path}/{admin_username}/notifications` | Server Admin | Clear the caller's notification-center records; audit events remain. |
| GET | `/api/{api_version}/server/{admin_path}/{admin_username}/notifications/ws` | Server Admin | Live notification channel via WebSocket; Bearer token authentication, scoped to that administrator. |
| GET | `/api/{api_version}/users/notifications` | Authenticated user | User token. |
| POST | `/api/{api_version}/users/notifications/{notification_id}/read` | Authenticated user | User token. |
| POST | `/api/{api_version}/users/notifications/read-all` | Authenticated user | User token. |
| GET | `/api/{api_version}/users/notifications/preferences` | Authenticated user | User token. |
| PATCH | `/api/{api_version}/users/notifications/preferences` | Authenticated user | User token. |
| DELETE | `/api/{api_version}/users/notifications` | Authenticated user | User token. |
| GET | `/api/{api_version}/users/notifications/ws` | Authenticated user | User token (WebSocket upgrade). |
| GET | `/api/{api_version}/{resource}` | Bearer token with route permission | List resources. |
| GET | `/api/{api_version}/server/{admin_path}/network/i2p` | Server Admin | Get I2P status, config, and .b32.i2p address. |
| PATCH | `/api/{api_version}/server/{admin_path}/network/i2p` | Server Admin | Update I2P settings (validates; toggles opt-in). |
| POST | `/api/{api_version}/server/{admin_path}/network/i2p/validate` | Server Admin | Validate config without saving. |
| POST | `/api/{api_version}/server/{admin_path}/network/i2p/regenerate` | Server Admin | Regenerate .b32.i2p address. |
| POST | `/api/{api_version}/server/{admin_path}/network/i2p/restart` | Server Admin | Restart the I2P provider. |
| GET | `/api/{api_version}/cli/binaries/{filename}` | Bearer token with route permission | None (public — CLIs are user-distributed) OR bearer if `cli.binary_download.require_auth: true` is set. |
| GET | `/api/{api_version}/users/avatar` | Authenticated user | Get current user's avatar URL. |
| POST | `/api/{api_version}/users/avatar` | Authenticated user | Upload new avatar. |
| PATCH | `/api/{api_version}/users/avatar` | Authenticated user | Update avatar settings (`type`: `gravatar` or `upload`). |
| DELETE | `/api/{api_version}/users/avatar` | Authenticated user | Reset to Gravatar. |
| POST | `/api/{api_version}/server/reports/csp` | Public | `application/csp-report` (legacy) or `application/reports+json`. |
| POST | `/api/{api_version}/server/reports/nel` | Public | `application/reports+json`. |
| POST | `/api/{api_version}/server/reports/deprecation` | Public | `application/reports+json`. |
| POST | `/api/{api_version}/server/reports/intervention` | Public | `application/reports+json`. |
| POST | `/api/{api_version}/server/reports/crash` | Public | `application/reports+json`. |
| POST | `/api/{api_version}/server/reports/error` | Public | `application/json`. |
| POST | `/api/{api_version}/server/reports/default` | Public | `application/reports+json`. |
| POST | `/api/{api_version}/server/auth/passkey/challenge` | Public login/credential flow or bearer token, as specified | Get WebAuthn challenge. |
| POST | `/api/{api_version}/server/auth/passkey/verify` | Public login/credential flow or bearer token, as specified | Verify WebAuthn response. |
| POST | `/api/{api_version}/server/auth/password/forgot` | Public | Exactly one of `email` or `username`; both/neither or invalid input returns `400`. Generic `202` response does not disclose whether an account matched. |
| POST | `/api/{api_version}/server/auth/password/reset` | Public | JSON `{ "token": "…", "password": "…" }`; token only in the body. Invalid, expired, or consumed token returns generic `404`; password-policy failure returns `422`. |
| POST | `/api/{api_version}/server/auth/username/forgot` | Public | JSON `{ "email": "…" }`; valid email required. Generic `202` response does not disclose whether a verified account matched. |
| GET | `/api/{api_version}/server/auth/oidc/{provider}` | Public login/credential flow or bearer token, as specified | Begin OIDC login: returns `{ redirect_url, request_id }` for the native client to open in a system browser (see "OIDC API-mode flow"). |
| POST | `/api/{api_version}/server/auth/oidc/{provider}/callback` | Public login/credential flow or bearer token, as specified | Exchange `request_id` (+ one-time `code`) for a session token once the browser callback has completed, mapping rules already applied; returns `202 pending` until then. |
| POST | `/api/{api_version}/users/tokens` | Authenticated user | Create API token. |
| GET | `/api/{api_version}/users/tokens/{token_id}` | Authenticated user | Get token details. |
| DELETE | `/api/{api_version}/users/tokens/{token_id}` | Authenticated user | Revoke API token. |
| POST | `/api/{api_version}/users/tokens/{token_id}/rotate` | Authenticated user | Rotate the token in place. The same token ID, name, scope, and expiry are kept; the old value stops working immediately and the new token value is returned once. |
| POST | `/api/{api_version}/users/security/password` | Authenticated user | Change password. |
| GET | `/api/{api_version}/users/security/sessions` | Authenticated user | List active sessions. |
| DELETE | `/api/{api_version}/users/security/sessions/{session_id}` | Authenticated user | Revoke session. |
| GET | `/api/{api_version}/users/security/2fa` | Authenticated user | Get 2FA status. |
| POST | `/api/{api_version}/users/security/2fa/start` | Authenticated user | Start TOTP enrollment (body `current_password`; returns secret and QR payload; expires after 15 minutes). |
| POST | `/api/{api_version}/users/security/2fa/verify` | Authenticated user | Verify pending TOTP code; returns one-time recovery keys plus `acknowledgement_id` and leaves TOTP pending acknowledgement. |
| POST | `/api/{api_version}/users/security/recovery-keys/ack` | Authenticated user | Acknowledge with `{ "acknowledgement_id": "…", "acknowledged": true }`; activates only the credential bound to that one-time ID. |
| POST | `/api/{api_version}/users/security/2fa/disable` | Authenticated user | Disable 2FA: body `current_password` and exactly one of `totp_code` or `recovery_key` (a used recovery key is consumed); `422` for both or neither. |
| GET | `/api/{api_version}/users/security/recovery` | Authenticated user | Get recovery keys status. |
| POST | `/api/{api_version}/users/security/recovery/regenerate` | Authenticated user | Regenerate recovery keys with `current_password` and one valid second factor: a TOTP code for a TOTP account, or a passkey assertion (`challenge_id` and `credential`) for a passkey-only account. |
| GET | `/api/{api_version}/users/security/passkeys` | Authenticated user | List passkeys. |
| POST | `/api/{api_version}/users/security/passkeys/registration/start` | Authenticated user | Start WebAuthn registration (current password required; returns options and server-side challenge ID). |
| POST | `/api/{api_version}/users/security/passkeys/registration/complete` | Authenticated user | Complete WebAuthn registration; returns one-time recovery keys plus `acknowledgement_id` and leaves passkey pending acknowledgement. |
| DELETE | `/api/{api_version}/users/security/passkeys/{passkey_id}` | Authenticated user | Remove passkey. |
| GET | `/api/{api_version}/server/{admin_path}/roles` | Server Admin | List roles. |
| POST | `/api/{api_version}/server/{admin_path}/roles` | Server Admin | Create role. |
| GET | `/api/{api_version}/server/{admin_path}/roles/{id}` | Server Admin | Get role details. |
| PATCH | `/api/{api_version}/server/{admin_path}/roles/{id}` | Server Admin | Update role. |
| DELETE | `/api/{api_version}/server/{admin_path}/roles/{id}` | Server Admin | Delete role. |
| GET | `/api/{api_version}/server/{admin_path}/users/invites` | Server Admin | List user invite codes. |
| POST | `/api/{api_version}/server/{admin_path}/users/invites` | Server Admin | Create a single-use invite bound to the admin-selected username. Accepts `{ "username": "…", "expires_at": "RFC3339 timestamp or null" }` and returns the invite ID, code and bound username. |
| GET | `/api/{api_version}/server/{admin_path}/users/invites/{id}` | Server Admin | Get invite details. |
| DELETE | `/api/{api_version}/server/{admin_path}/users/invites/{id}` | Server Admin | Revoke invite. |
| GET | `/api/{api_version}/server/{admin_path}/moderation/users` | Server Admin | List all users. |
| POST | `/api/{api_version}/server/{admin_path}/moderation/users/{id}/disable` | Server Admin | Disable the identified user; no request body; idempotently set status to `disabled`, revoke all active sessions, and return `{ "id": "…", "status": "disabled" }`. |
| POST | `/api/{api_version}/server/{admin_path}/moderation/users/{id}/enable` | Server Admin | Enable the identified user; no request body; idempotently set status to `active` unless email verification is pending, and return `{ "id": "…", "status": "active|pending_verification" }`. |
| POST | `/api/{api_version}/server/{admin_path}/moderation/users/{id}/sessions/revoke` | Server Admin | End every session of the identified user; `200` with `{ "revoked": n }`. |
| PUT | `/api/{api_version}/server/{admin_path}/moderation/users/{id}/role` | Server Admin | Assign an existing role: `{ "role": "name" }`; audit `user.role_changed`. |
| POST | `/api/{api_version}/server/{admin_path}/moderation/users/{id}/password-reset` | Server Admin | Send the user a password reset link: `{ "reason": "…" }` (10–500 characters); `202 { "sent": true }`; never returns the link or a password; audit `user.password_reset_sent` ("Moderation actions"). |
| GET | `/api/{api_version}/server/{admin_path}/moderation/orgs` | Server Admin | List all organizations. |
| GET | `/api/{api_version}/server/{admin_path}/moderation/orgs/{slug}` | Server Admin | Get organization details. |
| DELETE | `/api/{api_version}/server/{admin_path}/moderation/orgs/{slug}` | Server Admin | Delete organization. |
| POST | `/api/{api_version}/server/{admin_path}/moderation/orgs/{slug}/disable` | Server Admin | Disable organization. |
| POST | `/api/{api_version}/server/{admin_path}/moderation/orgs/{slug}/enable` | Server Admin | Enable organization. |
| POST | `/api/{api_version}/server/{admin_path}/moderation/orgs` | Server Admin | Create an organization (admin creation, every creation mode except `disabled`). |
| GET | `/api/{api_version}/server/{admin_path}/moderation/orgs/invites` | Server Admin | List the creation codes (never the code itself). |
| POST | `/api/{api_version}/server/{admin_path}/moderation/orgs/invites` | Server Admin | Issue a creation code for the `invite` mode. |
| DELETE | `/api/{api_version}/server/{admin_path}/moderation/orgs/invites/{invite_id}` | Server Admin | Revoke a creation code. |
| POST | `/api/{api_version}/server/{admin_path}/nodes/tokens` | Server Admin | Generate join token. |
| POST | `/api/{api_version}/server/{admin_path}/nodes/join` | Server Admin | Join cluster with token. |
| GET | `/api/{api_version}/server/{admin_path}/nodes/{node_id}` | Server Admin | Get node details. |
| GET | `/api/{api_version}/server/{admin_path}/nodes/settings` | Server Admin | Get node identity settings. |
| PATCH | `/api/{api_version}/server/{admin_path}/nodes/settings` | Server Admin | Update node identity. |
| GET | `/api/{api_version}/server/cluster/identity` | Bearer token with route permission | This node's identity for an automated join; answers only the cluster API key ("Automated Join"). |

## Organization moderation

The Server Admin API mounts these organization moderation routes. Organization
membership, per-organization tokens and sessions, member invites, email
preferences, audit events and retention, and custom-domain APIs are also
implemented; see the organization and custom-domain route references below.

- `GET /api/{api_version}/server/{admin_path}/moderation/orgs` lists
  organizations. Optional `cursor` is an opaque ID cursor; `limit` defaults
  to 50 and accepts 1–100; `status` accepts `active`, `disabled`, or
  `deleted`; `q` filters by case-insensitive slug/name prefix. The response
  contains `items` with ID, slug, name, visibility, status, creation time, and
  aggregate member count, plus `next_cursor`. It omits member email and
  profile data.
- `GET .../moderation/orgs/{slug}` returns those summary fields plus
  description, owner ID, and update time.
- `POST .../moderation/orgs` accepts `slug`, `name`, and `owner` (an existing
  active resource user's username), and returns `201` with the created
  organization; that user becomes its owner.
- `POST .../moderation/orgs/{slug}/disable` and `/enable` accept no body and
  return the resulting slug and `disabled` or `active` status.
- `DELETE .../moderation/orgs/{slug}` requires JSON `confirm: true`, the exact
  slug in `slug`, and a `reason` of 10–500 characters. It returns `202` with
  status `deleted` and a `purge_after` timestamp 30 days later.
- `GET .../moderation/orgs/invites` lists creation-code metadata only; the
  code itself is never returned. `POST` issues a code only when organization
  creation mode is `invite`. It accepts optional `label` (up to 80 characters)
  and `expires_in_days` (1–30, default 7), returns `201`, and discloses the
  `ocr_` code once. `DELETE .../moderation/orgs/invites/{invite_id}` revokes an
  active code and returns `204`. Only its SHA-256 hash is stored.

These API routes require a Server Admin bearer token; write operations also
require write scope. Mutations are audited. The browser moderation pages are
documented in the [administrator guide](admin.md#dashboard-and-page-map).

## Organization and custom-domain APIs

Organization routes use `/api/{api_version}/orgs`. The authenticated user's
membership and role determine access; organization-scoped operations also
verify the requested `{slug}`. Public organization profile reads are the
exception. Routes include organization listing/creation and profile, settings,
members, ownership transfer, member invitations, organization tokens and
sessions, email and email preferences, and security audit events, exports, and
retention:

| Method | Path | Purpose |
|---|---|---|
| GET, POST | `/api/{api_version}/orgs` | List the caller's organizations or create an organization. |
| GET, PATCH | `/api/{api_version}/orgs/{slug}` | Read the public organization profile or update organization details with the required organization role. |
| DELETE | `/api/{api_version}/orgs/{slug}` | Delete the organization as its owner after password and typed-slug confirmation; returns `204`. |
| GET, PATCH | `/api/{api_version}/orgs/{slug}/settings` | Read or update organization settings. |
| GET, POST | `/api/{api_version}/orgs/{slug}/members` | List members or add an active user. |
| GET, PATCH, DELETE | `/api/{api_version}/orgs/{slug}/members/{member_id}` | Read, change role, or remove a member. |
| DELETE | `/api/{api_version}/orgs/{slug}/members/me` | Leave the organization. |
| POST | `/api/{api_version}/orgs/{slug}/transfer` | Transfer organization ownership. |
| GET, POST | `/api/{api_version}/orgs/{slug}/invites` | List invitations or invite a member by email. |
| DELETE | `/api/{api_version}/orgs/{slug}/invites/{invite_id}` | Revoke an invitation. |
| POST | `/api/{api_version}/orgs/invite/accept/{token}` | Accept an organization invitation. |
| GET, POST | `/api/{api_version}/orgs/{slug}/tokens` | List or create organization API tokens. |
| GET | `/api/{api_version}/orgs/{slug}/security/sessions` | List organization sessions. |
| DELETE | `/api/{api_version}/orgs/{slug}/security/sessions/{session_id}` | End an organization session. |
| GET, PUT | `/api/{api_version}/orgs/{slug}/email/preferences` | Read or update organization email preferences. |
| GET, PUT | `/api/{api_version}/orgs/{slug}/email` | Read organization email status or start/remove an address; updates use email verification. |
| GET | `/api/{api_version}/orgs/{slug}/security/audit` | List organization audit events. |
| GET, PATCH | `/api/{api_version}/orgs/{slug}/security/audit/retention` | Read or update audit retention. |
| POST | `/api/{api_version}/orgs/{slug}/security/audit/export` | Queue an audit export in `json`, `csv`, or `pdf` format; optional RFC 3339 `from` and `to` bounds. Returns `202` with queued ID and status. |
| GET | `/api/{api_version}/orgs/{slug}/security/audit/export/{export_id}` | Download a ready export as an attachment; available to its requester or an organization owner. |

Organization token detail/revocation uses
`/api/{api_version}/orgs/{slug}/tokens/{token_id}` (GET/DELETE); rotation
uses POST `/api/{api_version}/orgs/{slug}/tokens/{token_id}/rotate`. Tokens
are disclosed only at creation or rotation.

Audit export generation runs in the `token_cleanup` worker every 15 minutes;
ready files are retained for seven days and then cleaned up. A download before
the export is ready, after expiry, or without access returns not found.

Custom-domain management is available to users at `/users/domains`, to
organization owners/admins at `/orgs/{slug}/domains`, and to Server Admins at
`/server/{admin_path}/domains`, beneath the versioned API prefix. User and
organization resources support GET/POST collection, GET/DELETE domain, POST
target, subdomain-covering, and web-use settings, POST verification, GET DNS
instructions, GET/POST SSL configuration, and POST SSL renewal. The
administrator resource supports GET collection, GET/DELETE domain, POST
suspend/unsuspend, and POST SSL renewal.

Domain creation and DNS-instruction responses include the TXT verification
record, the resolved primary FQDN as a CNAME target when available, and cached
or resolved public addresses for A/AAAA routing when available. When the
primary FQDN or public addresses cannot be resolved, the response omits those
values and says routing guidance is not available yet. TXT verification is
separate from traffic routing. Domains under the same owner's verified
covering domain are created verified with no individual token and do not count
toward owner limits. Verification retries run every 15 minutes, custom-domain
SSL renewal runs daily at 04:00, and expired pending-domain cleanup runs daily
at 05:00, using the scheduler's configured timezone.

Custom-domain names cannot use the server's resolved FQDN or any name beneath
it. Reserved PART 16 route names and name patterns are also rejected at
creation and ignored by covered-subdomain resolution, using the same shared
namespace rules as user and organization slugs.
