# Security

CasVPS controls host virtualization, storage, networking, and guest workloads.
Keep the management plane on a trusted network or behind a correctly
configured TLS reverse proxy. Restrict host and libvirt access to the service
account. Guests, uploaded/imported images, API input, cluster peers, update
artifacts, and external services are separate trust boundaries.

## Authentication and authorization

The browser uses session cookies. Native API routes use only
`Authorization: Bearer {token}`; bearer tokens in URLs, query parameters, or
alternate headers are ignored. The Proxmox compatibility API follows its own
documented protocol. Missing, invalid, expired, or revoked credentials return
`401`; a valid identity without the needed permission returns `403`.

Server Admin and resource-user identities and permissions are distinct.
External OIDC, LDAP, or SAML identity establishes who authenticated, while
CasVPS role and resource permissions decide what they may do. Object IDs and
request bodies are untrusted; changing an identifier must never grant access
to another workload or account.

Password policy, MFA, passkeys, session timeouts, token rotation, account
lockout, IP blocks, and trusted-address allowlists are managed from the
administrator security pages. See [Integrations](integrations.md#external-identity)
for external login flows. A CLI token revoked or expired by the server is
removed from its cache; the CLI asks the operator to authenticate again.

When `server.security.password.max_age_days` is enabled, an expired local
password requires a change at the next login. The restricted session can only
log out, refresh its CSRF token, or use the CSRF-protected
`/server/auth/password/change-required` form; the corresponding API route is
documented in the [API reference](api.md#additional-shared-api-routes). A
successful change applies the current password policy and history, then
rotates the browser session.

Signed-in users manage their security account address and optional general
notification address at `/users/settings/email`. Changing the account address
requires the current password and an enabled second factor. Changing the
notification address requires the current password. A missing notification
address uses the account address; removing it returns notifications to that
fallback. Email verification is required only when configured and SMTP is
available. While verification is pending, the previous address remains active.
The link opens `/server/auth/verify/{token}`: GET displays a confirmation page,
and its CSRF-protected POST consumes the one-time token and applies the pending
address. Confirmation pages and responses use no-store and no-referrer headers.

Critical security alerts are stored in the personal WebUI notification center
for each enabled Server Admin. Email alerts use the `security_alert` template
and the verified account email; delivery requires the server-wide
`notify.email.events_security_alert` setting and available SMTP. These controls
do not suppress the WebUI notification.

## Browser and HTTP security

All responses use the security headers defined by the server, including
`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, CSP,
Permissions-Policy, request IDs, and the Reporting API headers. HTTPS
responses include HSTS. CSP starts from a same-origin policy and only adds
sources required by enabled features; third-party scripts are not a general
extension point. CORS origin resolution is controlled by `web.cors`, trusted
proxy configuration, and the configured public domains.

Browser mutations use CSRF-protected form posts. HTML pages must remain usable
without JavaScript. Session and one-time tokens are not logged; API
Authorization values are never echoed in errors. Logs, audit records,
security reports, network topology, guest inventories, backups, and
credentials are sensitive operational data.

## Public health and security endpoints

| Endpoint | Access and purpose |
|----------|-------------------|
| `GET /server/healthz` | Public HTML health page with only public-safe status. |
| `GET /api/{api_version}/server/healthz` | Public JSON health response. It exposes operational health and cluster state without credentials or private configuration. |
| `GET /server/security` | Public security overview with reporting instructions and the current security.txt contact channels. |
| `GET /server/privacy` | Public privacy information from the live privacy and tracking settings. The CCPA opt-out control and form are shown only when `privacy.data.sold` is true; configured privacy-page extension content is language-resolved and sanitized before rendering. |
| `GET /server/security/policy` | Public coordinated-disclosure policy. |
| `GET /server/security/thanks` | Public researcher acknowledgments. |
| `GET /server/contact?security_id={id}` | Public vulnerability report form when the short-lived security ID is valid. Without a valid ID, the regular contact form is shown. |
| `GET /server/security/report/{tracking_id}?token=…` | Researcher status page. Its one-time status token is single-use per UTC day and expires 30 days after closure. It never displays report contents. |
| `GET /api/{api_version}/server/security` | Public JSON view of reporting contacts, expiry, policy, thanks, and available PGP key metadata. |
| `GET /api/{api_version}/server/security/policy` | Public JSON disclosure policy. |
| `GET /api/{api_version}/server/security/thanks` | Public JSON acknowledgments. |
| `GET /api/{api_version}/server/privacy` | Catalog-mounted public JSON privacy response. Its `ccpa` object is present only when `data.sold` is true; its `extension` is language-resolved sanitized HTML, never the configured source. |

Repository vulnerabilities should be reported through the repository's
private vulnerability reporting channel. For a deployed CasVPS instance,
researchers should follow the policy at `/server/security/policy` and submit
through the security contact linked from `/server/security` or
`/.well-known/security.txt`. Reports are encrypted at rest; SMTP notifications
contain encrypted report material for maintainers and no vulnerability
details in the researcher's acknowledgment. The acknowledgment contains the
tracking ID and status link only. Researchers may provide their own PGP key to
encrypt that acknowledgment.

## RFC 9116 security.txt

The canonical file is `GET /.well-known/security.txt` with media type
`text/plain; charset=utf-8`. It includes the required `Contact`, `Expires`,
and `Policy` fields. Contact entries are ordered: repository private
vulnerability reporting URL, the instance report form, then the optional
security email. `web.security.report_url` takes precedence; when it is unset
or invalid and the package repository is on GitHub, the URL defaults to that
repository's private vulnerability reporting page. The report form's
`security_id` rotates every
48 hours; the current and previous windows are accepted. The identifier is
never logged or returned outside the intended form flow.

`/.well-known/pgp-key.asc` is available while the security-report PGP keypair
exists. The public security page links to the same key, policy, acknowledgments,
and canonical security.txt file. Security contact and policy URLs are resolved
from the current request and trusted proxy information, not hard-coded from a
startup hostname.

## Well-known namespace

The namespace is reserved for protocol-defined public metadata. It is not a
static file directory, cannot expose uploaded files or secrets, and has no
directory listing. Implemented paths accept `GET` and `HEAD` unless their
protocol contract specifies otherwise. Unknown or unsupported paths return
`404`.

| Path | Availability |
|------|--------------|
| `/.well-known/security.txt` | Always available. |
| `/.well-known/llms.txt` and `/llms.txt` | Always available; generated per request from IDEA/config and current OpenAPI routes. Admin, internal and metrics operations are omitted. Public registration is listed only when multi-user registration is enabled in `open` mode. |
| `/.well-known/pgp-key.asc` | Available while the security-report PGP keypair exists. |
| `/.well-known/acme-challenge/{token}` | Available while HTTP-01 certificate issuance is active. |
| `/.well-known/change-password` | Available with password-auth routes; redirects to the appropriate password page with no-store headers. |

IDEA.md does not define federation, WebFinger/NodeInfo, OAuth authorization
server metadata, Android or Apple app association, MTA-STS, EST, or mail
autoconfiguration. Those optional paths are not enabled and return `404`.
`/security.txt` is not the canonical path; use `/.well-known/security.txt`.

The generated discovery document honors `web.llms.include_endpoints` and
`web.llms.include_schemas`. At most ten `web.llms.custom_sections` are appended;
each section has a title of 1–80 characters and Markdown content up to 4096
characters. An operator can replace the generated body with
`{data_dir}/web/.well-known/llms.txt`; the public endpoints remain available.

## Operational safeguards

- Keep `server.yml`, drop-ins, `secrets.yml`, CLI credentials, and backups
  private. Server configuration files use restrictive permissions; the CLI
  refuses insecure credential files.
- Put credentials in `secrets.yml` or the supported secret mechanism. TLS,
  DNS challenge, SMTP, database, and identity-provider secrets are encrypted
  where specified and are never included in normal API responses.
- Verify update checksums and backup recovery points. An unavailable or
  mismatched external source is not treated as trusted or current.
- In a cluster, trust only configured members. A missing node is degraded or
  unavailable, never reported as healthy.
- Preserve audit history and report suspected vulnerabilities through the
  private channel appropriate to the affected deployment or repository.
