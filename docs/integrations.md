# Integrations

CasVPS has an API for automation, a documented Proxmox VE compatibility
surface, optional external authentication, and operator-configured external
services. Integrations are not enabled merely because a dependency or route
exists: enable and configure only features used by the installation.

## External identity

Local administrator authentication remains available. OIDC, LDAP, and SAML
providers are configured separately in
`/server/{admin_path}/security/auth/oidc`, `/ldap`, and `/saml`; the provider
detail page supports edit, test, and removal. Provider secrets belong in
`secrets.yml`, not in a public configuration example. A provider assertion
identifies a principal; CasVPS role and permission mapping controls the
resulting access. An external identity does not automatically become a
Server Admin.

The browser login flow is handled by the server. The native CLI starts a
provider flow, opens the returned URL in the system browser, and polls the
matching exchange endpoint. Transactions and their one-time results expire
after five minutes by default and cannot be replayed.

| Provider | Client flow |
|----------|-------------|
| OIDC | `GET /api/{api_version}/server/auth/oidc/{provider}` returns `redirect_url` and `request_id`; open the URL in a browser, then POST `request_id` (and a captured one-time `code`, if available) to `/api/{api_version}/server/auth/oidc/{provider}/callback`. `202 pending` means continue polling; completion returns a token or 2FA challenge. |
| LDAP | `GET /api/{api_version}/server/auth/ldap` lists enabled provider IDs and display names. POST credentials to `/api/{api_version}/server/auth/ldap/{provider}`. A successful returning account receives a token or 2FA challenge. A new account that needs a username returns `202 username_required` with a browser URL and request ID; after browser confirmation, poll `/api/{api_version}/server/auth/ldap/{provider}/exchange`. |
| SAML | `GET /api/{api_version}/server/auth/saml` lists enabled providers. Begin at `/api/{api_version}/server/auth/saml/{provider}`, open its redirect URL, and poll `/api/{api_version}/server/auth/saml/{provider}/exchange` with the request ID. The browser receives the SAML assertion; the CLI never handles it directly. |

For all external providers, a first-login username confirmation happens in
the browser before a session token is issued. The form normalizes the proposed
username and presents collision-safe numeric alternatives. The client stores
the returned token only when the user chooses to save it. OIDC and SAML state,
nonce, PKCE verifier, RelayState, assertions, and one-time codes are bound to
short-lived server transactions; clients must not invent or reuse those
values.

An OIDC provider configured with `backchannel_logout: true` may send a
server-to-server `POST /server/auth/oidc/{provider}/backchannel-logout` with
`Content-Type: application/x-www-form-urlencoded` and one `logout_token`
field. CasVPS verifies the signed token and rejects a repeated `jti`; success
revokes matching local cookie sessions and returns an empty, no-store `200`.
The endpoint is unavailable (`404`) while the provider option is off.

External provider endpoints are mounted only when the corresponding provider
is enabled. MFA follows the normal login contract and may return a partial
token that must be completed with the 2FA endpoint.

## CasVPS API and Proxmox compatibility

The native API is rooted at `/api/{api_version}/`. JSON responses use the
standard `{ "ok": true, "data": ... }` success envelope. Bearer credentials
are sent only in `Authorization: Bearer …`; query-string tokens and alternate
token headers are not accepted. See [API reference](api.md) for endpoint and
error details.

The Proxmox VE compatibility API is rooted at `/api2/json`. It is a client
interoperability surface, not a promise of complete Proxmox behavior. Use the
compatibility API's documented authentication and request forms on those
routes; native API bearer rules do not replace the emulated protocol contract.

## Discovery and protocol endpoints

| Endpoint | Purpose |
|----------|---------|
| `GET /api/autodiscover` | Unversioned discovery envelope with project/version, API version, public origins, supported CLI binaries and checksums, minimum CLI version, and opted-in Tor/I2P addresses. It does not publish the server configuration schema. |
| `GET /api/{api_version}/server/healthz` | Health information, including cluster primary and node URLs used by the CLI for failover. |
| `/server/docs/swagger` | Interactive OpenAPI documentation. |
| `/server/docs/graphql` | Interactive GraphiQL page mounted with the server. |
| `/server/help/mcp` | Server-rendered MCP connection guide. Its endpoint, aliases, and standard read-scope tool list are generated from the live API metadata; its project section comes from `server.pages.help.mcp`. |
| `/api/{api_version}/server/help/mcp` | JSON form of the MCP help metadata, including the request-resolved endpoint and aliases, Bearer scheme, live tool list, and configured project Markdown. |
| `/api/{api_version}/server/mcp` | Streamable HTTP MCP endpoint. Send a Bearer token and the required `MCP-Protocol-Version` and `Mcp-Method` headers on each JSON-RPC request. The direct aliases are `/api/mcp` and `/mcp`. |
| `/api/{api_version}/cli/binaries/{filename}` | Download a published CLI release. Downloads are public by default; `cli.binary_download.require_auth: true` requires a bearer token. The operator provisions release files under `{data_dir}/cli` (or `cli.binary_download.dir`). |

The native client discovers a server before sending versioned API requests,
negotiates the supported API version, and follows the cluster URLs returned by
health. It will not add arbitrary hosts from an API response to the cluster
list. Published CLI checksums are verified before replacing a binary.

## TLS and DNS providers

Let's Encrypt certificate management is available from the SSL/TLS admin
page. Challenges are HTTP-01, TLS-ALPN-01, or DNS-01. DNS-01 credentials are
encrypted at rest and passed directly to the provider implementation; they
are never placed in process environment variables or returned by the API.

The built-in DNS provider registry supports:

| Provider | Credential fields |
|----------|-------------------|
| `cloudflare` | `CF_DNS_API_TOKEN`, or `CF_API_EMAIL` and `CF_API_KEY` |
| `route53` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` |
| `digitalocean` | `DO_AUTH_TOKEN` |
| `godaddy` | `GODADDY_API_KEY`, `GODADDY_API_SECRET` |
| `namecheap` | `NAMECHEAP_API_USER`, `NAMECHEAP_API_KEY` |
| `rfc2136` (`dnsupdate`) | `DNSUPDATE_NAMESERVER`; optional TSIG key, secret, and algorithm. `RFC2136_*` names are accepted aliases. |

The provider must be registered by name. Unknown names and missing fields are
reported without disclosing credential values. Certificate challenge
listeners use the standard HTTP/HTTPS ports; use DNS-01 when those cannot be
reached by the certificate authority.

## Other external services

| Service | Purpose and data flow | Operator notes |
|---------|----------------------|----------------|
| SMTP | Sends account, security, backup, and notification mail after a configured or auto-detected relay passes its handshake. The sender defaults to `no-reply@{fqdn}` and the app title; an empty or `localhost` FQDN disables email. | Configure and test delivery from the Email admin page. Credentials are secrets; failed delivery is reported to the caller and is not queued. Templates are managed at `/server/{admin_path}/email/templates`. |
| GeoIP data | Supplies country/location risk data for security controls. | Configure/update data through the GeoIP admin page; an unavailable source must not be treated as a successful update. |
| Security feeds | Provide threat/blocklist data for configured protections. | Review each source and its update health; stale data remains distinguishable from current data. |
| Release service | Supplies version metadata and checksums for operator-authorized server/client updates. | Downloads are verified against SHA-256 before installation. |
| Backup destination | Stores operator-selected backup data. | Treat remote storage as an external trust boundary; encrypt backups when configured and verify recovery points. |
| LDAP/OIDC/SAML IdPs | Authenticate users/admins as configured. | IdP availability does not grant privileges beyond CasVPS mappings. |

IDEA.md does not define webhook delivery, federation, WebFinger/NodeInfo,
Android App Links, Apple Universal Links, OAuth authorization-server
metadata, or inbound mail autoconfiguration. Those integrations are not
advertised; their optional well-known endpoints return `404`.
