# CasVPS CLI

`casvps-cli` is the companion client for CasVPS. It talks to the versioned
HTTP API and uses the API's permission checks for every operation.

## Connect

The client verifies each server with `GET /api/autodiscover` and accepts it
only when the standard `{ "ok": true, "data": ... }` envelope identifies
`casvps` and includes the API version. Server selection is:

1. `--server`
2. `CASVPS_SERVER_PRIMARY`
3. `DOMAIN` (plus `PORT` when it is a host, not a URL)
4. `server.primary` in the selected configuration
5. configured `server.cluster` URLs
6. an embedded official site, if one is configured and identifies itself as
   CasVPS

Explicit URLs that fail discovery are errors. Invalid saved/default candidates
are skipped. The client does not infer a server URL from the project name or
repository.

```sh
casvps-cli --server https://casvps.example.test --token-file ~/.config/token vms
casvps-cli --config staging vms
CASVPS_SERVER_PRIMARY=https://casvps.example.test casvps-cli status
```

Use `--token TOKEN`, `--token-file FILE`, `CASVPS_TOKEN`, `TOKEN`, saved
`auth.token`, `auth.token_file`, or the default `token` file. Tokens from
environment variables are never persisted. Configuration and token files
created by the CLI have owner-only permissions on Unix; the client refuses to
read a Unix credential file when group or other permissions are present.

The default configuration is
`~/.config/webappsrust/casvps/cli.yml` on Unix and
`%APPDATA%\webappsrust\casvps\cli.yml` on Windows. Named profiles resolve
inside the same directory. An absolute custom config path must already exist
and is read-only to the client.

## Commands

```text
casvps-cli discover
casvps-cli status
casvps-cli vms
casvps-cli containers
casvps-cli networks
casvps-cli volumes
casvps-cli alerts
casvps-cli get RESOURCE ID
casvps-cli create RESOURCE --data '{"name":"example"}'
casvps-cli update RESOURCE ID --data '{"name":"updated"}'
casvps-cli delete RESOURCE ID
casvps-cli request METHOD /api/v1/PATH [--data JSON]
```

The `get`, `create`, `update`, and `delete` commands accept CasVPS resource
route families. `request` supports additional project API routes while
restricting requests to `/api/` and `/api2/json/` paths. Resource path
segments are percent encoded. Requests carry bearer authorization when a
token is configured and JSON content negotiation for JSON routes. The
Prometheus scrape route requests plain text.

Responses are printed as JSON, including successful API envelope data. A
connection or server error tries configured cluster nodes in order; an
authorization or other client error is returned without failover. A revoked
or expired token is cleared from the active config and default token file.

## API use

CasVPS project API operations and authorization requirements are listed in
[`api.md`](api.md). Users with permission can list and manage VMs and
containers, while host-level administration routes require an administrator.
Proxmox VE compatibility endpoints can be called through `request`; they use
their native compatibility response shape.
