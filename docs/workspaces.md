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

Workspace read routes and the two server-rendered GET pages are available.
Workspace creation, lifecycle, deletion, and console APIs and browser actions
are not available yet; a catalog entry is not a provisioned workspace.

When present, a workspace `host_id` is the UUID of its registered host agent
(`agents.id`). Signed remote operations require that assignment to match the
receiving agent; an unassigned or foreign workspace is rejected.
