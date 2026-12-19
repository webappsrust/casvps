# Developer workspaces

The workspace catalog currently imports Kasm registry 1.1 feeds. Administrators
can add public HTTPS feeds, refresh them, approve images, and disable or remove
sources. Feed refresh validates public DNS addresses, bounds redirects and
response size, resolves platform-specific OCI manifest digests, and preserves
the last valid catalog when a refresh fails.

The database seeds the official Coder and Gitpod/Ona source records. An
administrator can explicitly refresh those sources; the server uses bounded
published-list parsers, resolves immutable platform digests, and updates each
source atomically. A failed fetch or digest resolution preserves that source's
last valid image rows and records a sanitized refresh failure. No automatic
refresh cadence is configured.

Only approved images from enabled sources appear in the user catalog. The
catalog records image metadata, available tags, supported architectures,
console mode, and resolved digests. Tags identify catalog updates; workspace
creation must use the stored platform digest rather than a mutable tag.

## Current API routes

Use the API version advertised by `/api/autodiscover`. All API routes below
are under `/api/{api_version}`. Resource routes require a bearer token with
the required read or write scope and resource ownership; administrator routes
require the server-administrator role. The browser console WebSocket uses the
authenticated browser session and one-use ticket described below. JSON
responses use the standard success envelope.

| Method | Path | Access | Behavior |
|---|---|---|---|
| GET | `/workspace-images` | Read scope | List approved images from enabled sources. Optional filters: `source`, `architecture`, and `q`. |
| GET | `/workspace-images/{image_id}` | Read scope | Read one approved image. |
| GET | `/workspaces` | Read scope | List workspaces. Resource users see only their own; administrators may filter by `owner`, `host`, `runtime`, and `state`. Resource-user requests specifying a different owner are forbidden. |
| GET | `/workspaces/{workspace_id}` | Read scope | Read one workspace, with ownership enforced for resource users. Unknown and non-owned IDs return not found. |
| GET | `/server/{admin_path}/workspace-registries` | Administrator | List workspace registry sources and refresh status. |
| POST | `/workspaces` | Write scope and authorized user or administrator | Create a workspace from an approved image using `image_id`, `name`, `runtime`, `cpus`, `memory_mb`, `disk_gb`, and optional `host_id`. `host_id` is the registered host agent UUID (`agents.id`); an empty or omitted value leaves the workspace unassigned. The selected image is pinned to its stored platform digest. |
| POST | `/workspaces/{workspace_id}/operations` | Owner or administrator | Start, stop, or restart an owned workspace using JSON `action`. |
| DELETE | `/workspaces/{workspace_id}` | Owner or administrator | Delete an owned workspace and its writable container layer using typed workspace-name confirmation. |
| POST | `/workspaces/{workspace_id}/console-sessions` | Write scope, owner or administrator with browser session | For a running workspace, require the requested mode to match its approved image descriptor. Issue a 30-second, single-use ticket bound to that browser session and workspace; store only its SHA-256 hash. The response includes the ticket, session ID, `console_url`, and WebSocket subprotocol. Send the ticket in the subprotocol, never the URL. |
| GET | `/workspaces/{workspace_id}/console` | Authenticated browser session and workspace owner or administrator | Verify the same-origin request and consume the one-use ticket from `Sec-WebSocket-Protocol`. Open the mode-specific console relay. For web mode, the 101 response sets a Secure, HttpOnly, SameSite=Strict session cookie scoped to `/workspaces/{workspace_id}/proxy/`; the session expires after eight hours and also requires the original console WebSocket to remain connected. |
| POST | `/server/{admin_path}/workspace-registries` | Administrator | Add a public Kasm feed with JSON `name` and `url` fields. |
| PUT | `/server/{admin_path}/workspace-registries/{registry_id}` | Administrator | Rename or enable/disable a source using JSON `name` and/or `enabled`. |
| DELETE | `/server/{admin_path}/workspace-registries/{registry_id}` | Administrator | Remove a source and disable its catalog entries; existing workspaces are retained. |
| POST | `/server/{admin_path}/workspace-registries/refresh` | Administrator | Refresh one enabled `registry_id`, or all enabled sources with `{"all":true}`. |
| PATCH | `/server/{admin_path}/workspace-images/{image_id}` | Administrator | Set JSON `approval` to `approved`, `pending`, `rejected`, or `disabled`. |

Workspace list and detail responses include `workspace_id`, `owner_id`,
`image_id`, the pinned `image_digest`, runtime and container identifiers,
`host_id` (the registered agent UUID, or null for local placement), resource
allocation, lifecycle state, and the approved console mode and port.
`console_available` is false when the descriptor declares mode `none`.
Remote creation returns the signed `workspace_create` instruction envelope
with its provisioning state; local creation returns a running workspace.

Image refresh is atomic per source. A failed feed or digest resolution leaves
that source's previous image rows intact and records a sanitized failure
status. Registry URL validation is repeated during fetch, with HTTPS-only
requests, same-host redirects, public-address checks, a 15-second timeout, and
a 2 MiB response limit. Registry settings are metadata; imported container
commands are not run by the server.

The user workspace page provides CSRF-protected create, lifecycle, delete, and
console-session forms. The administrator registry page provides CSRF-protected
add, refresh, image-approval, and typed-name source-removal forms. Forms use
server-rendered POST handlers and redirect back to their owning page.

## Console sessions and relay

The browser console derives its mode and target port from the owned workspace
and its currently approved image descriptor. A caller cannot supply a URL,
host, address, or port. The 30-second ticket is bound to the workspace, owner,
and authenticated browser session; it is consumed atomically at the WebSocket
upgrade and is never placed in the URL. The consumed session lasts at most
eight hours. The ticket is stored as a hash, and the session row is removed
when its relay closes. An unused ticket expires after 30 seconds.

For a workspace on the server's own machine, CasVPS connects to the local
Docker or Incus workload with a mode-specific adapter. For a remotely assigned
workspace, the server pairs the browser connection with the outbound agent
connection at
`/api/{api_version}/agents/{agent_id}/workspaces/{workspace_id}/console-sessions/{session_id}`.
That agent-only route requires the agent's scoped bearer token, matching host
assignment, and a signed `workspace_console` open instruction. It is an
internal agent transport, not a public client API.

The adapters attach a PTY to the fixed `/bin/sh` command for `terminal`, bridge
standard RFB over the runtime port for `vnc`, connect to the KasmVNC WebSocket
protocol for `kasmvnc`, and proxy the approved HTTP/WebSocket port for `web`.
The approved descriptor supplies the mode and target port. The current
KasmVNC adapter connects to that endpoint at the root path `/`; KasmVNC is not
treated as standard RFB/VNC. Remote agents make the matching outbound
connection and cannot choose another workload, port, host, or command.

Either relay peer disconnect closes both sides, removes the relay state, and
retires the session record. Stopping, restarting, or deleting a workspace
closes its active relays and removes its outstanding session tickets. The
browser closes its socket, web-proxy sockets, pending requests, and iframe on
page navigation. Expired, replayed, cross-workspace, or browser-session
mismatched tickets are rejected.

## Browser console clients and web proxy

The server-rendered console page uses the static client in `app.js`. It
selects the vendored xterm client for terminal mode, noVNC for standard RFB,
and the KasmVNC browser client for KasmVNC; each opens the authorized console
WebSocket using its issued subprotocol. The `web` mode opens the proxied IDE in
a sandboxed iframe with an opaque origin and no referrer.

For `web`, the server exposes the same-origin path
`/workspaces/{workspace_id}/proxy/*path`. Every HTTP or WebSocket request
requires the normal browser session, workspace authorization, the scoped
console cookie, and a live parent relay. The proxy derives its endpoint from
the approved descriptor and assignment. It bounds request paths, headers,
bodies, and WebSocket frames, and does not allow clients to select a target.
HTML responses are rewritten with an HTML5-aware rewriter, relative and
same-origin URLs are mapped below the workspace proxy path, and the server
injects `/static/js/workspace-proxy-bridge.js`.

The bridge runs inside the sandboxed iframe. It replaces `fetch`,
`XMLHttpRequest`, and `WebSocket` with a `postMessage` bridge to the parent
console page; the parent performs same-origin requests through the protected
CasVPS proxy route. The bridge accepts only same-origin relative targets and
bounded methods, headers, request bodies, and WebSocket frames. Guest cookies
are isolated per workspace and scoped to its proxy path. Closing the parent
console disconnects the bridge and prevents further proxy requests.

Remote agents attach terminal sessions to the fixed `/bin/sh` command inside
the assigned container, bridge standard RFB only for `vnc`, connect to the
KasmVNC WebSocket root path for `kasmvnc`, and tunnel HTTP and WebSocket
requests only to the declared port for `web`. Agents never accept a host,
port, or command from the browser.

Signed remote workspace operations require `host_id` to match the receiving
registered agent. Unassigned or foreign workspaces are rejected. Local
workspaces may have no host agent assignment.
