# Developer workspaces

The workspace catalog currently imports Kasm registry 1.1 feeds. Administrators
can add public HTTPS feeds, refresh them, approve images, and disable or remove
sources. Feed refresh validates public DNS addresses, bounds redirects and
response size, resolves platform-specific OCI manifest digests, and preserves
the last valid catalog when a refresh fails.

The database also seeds official Coder and Gitpod source records. Their bounded
catalog parsers are present, but the registry refresh handler currently only
processes Kasm feeds, so those built-in sources do not yet populate launchable
images.

Only approved images from enabled sources appear in the user catalog. The
catalog records image metadata, available tags, supported architectures,
console mode, and resolved digests. Tags identify catalog updates; workspace
creation must use the stored platform digest rather than a mutable tag.

## Current API routes

Use the API version advertised by `/api/autodiscover`. All routes below are
under `/api/{api_version}`. They require a bearer token with the appropriate
read or administrator scope and return the standard success envelope.

| Method | Path | Access | Behavior |
|---|---|---|---|
| GET | `/workspace-images` | Read scope | List approved images from enabled sources. Optional filters: `source`, `architecture`, and `q`. |
| GET | `/workspace-images/{image_id}` | Read scope | Read one approved image. |
| GET | `/workspaces` | Read scope | List workspaces. Resource users see only their own; administrators may filter by `owner`, `host`, `runtime`, and `state`. |
| GET | `/workspaces/{workspace_id}` | Read scope | Read one workspace, with ownership enforced for resource users. |
| GET | `/server/{admin_path}/workspace-registries` | Administrator | List workspace registry sources and refresh status. |
| POST | `/workspaces` | User or administrator | Create a workspace from an approved image using `image_id`, `name`, `runtime`, `cpus`, `memory_mb`, `disk_gb`, and optional agent UUID `host_id`. The selected image is pinned to its stored platform digest. |
| POST | `/workspaces/{workspace_id}/operations` | Owner or administrator | Start, stop, or restart an owned workspace using JSON `action`. |
| DELETE | `/workspaces/{workspace_id}` | Owner or administrator | Delete an owned workspace and its writable container layer using typed workspace-name confirmation. |
| POST | `/workspaces/{workspace_id}/console-sessions` | Owner or administrator | Issue a 30-second, single-use ticket bound to the authenticated browser session and workspace. The ticket is used as a WebSocket subprotocol, never placed in a URL. |
| POST | `/server/{admin_path}/workspace-registries` | Administrator | Add a public Kasm feed with JSON `name` and `url` fields. |
| PUT | `/server/{admin_path}/workspace-registries/{registry_id}` | Administrator | Rename or enable/disable a source using JSON `name` and/or `enabled`. |
| DELETE | `/server/{admin_path}/workspace-registries/{registry_id}` | Administrator | Remove a source and disable its catalog entries; existing workspaces are retained. |
| POST | `/server/{admin_path}/workspace-registries/refresh` | Administrator | Refresh one enabled `registry_id`, or all enabled sources with `{"all":true}`. |
| PATCH | `/server/{admin_path}/workspace-images/{image_id}` | Administrator | Set JSON `approval` to `approved`, `pending`, `rejected`, or `disabled`. |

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

Workspace creation, lifecycle, deletion, and console-session APIs are mounted.
The authenticated browser WebSocket relay and the workspace console adapters
are still incomplete; a console-session ticket cannot yet establish a working
console stream.

When present, a workspace `host_id` is the UUID of its registered host agent
(`agents.id`). Signed remote operations require that assignment to match the
receiving agent; an unassigned or foreign workspace is rejected.
