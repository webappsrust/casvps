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
casvps-cli login
casvps-cli --update [check|yes|no]
casvps-cli --shell completions [bash|zsh|fish|powershell]
casvps-cli --shell init [bash|zsh|fish|powershell|sh|dash|ksh]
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

`login` prompts for a token without echoing it, checks it with the server, and
saves it to the selected user configuration. On the first interactive run,
the client asks for a server URL, optional token, and whether to save it. When
the `gui` feature is built and a local display is available, no-argument
startup opens the native GUI; remote sessions use the terminal interface.
Otherwise a terminal starts the TUI. `TERM=dumb` selects plain command mode.
In a noninteractive run with no configured server, provide `--server` or set
`server.primary` in `cli.yml`.

The TUI and native GUI expose the same API request screen as `request`, so
routes not listed in the quick menu remain available by entering their
documented `/api/` or `/api2/json/` path. Destructive requests require an
interactive confirmation; `--force` confirms them for scripts.

The CLI checks the server's published binary version during each invocation.
Interactive runs prompt before installing an available update; noninteractive
runs install it only when `update.auto: true`. Use `--update check` to inspect,
`--update yes` to install immediately, or `--update no` to skip. Downloads
require HTTPS and a matching published SHA-256 before the binary is replaced
and restarted. Update events are written to the per-user `cli.log` and stderr.

Cluster health is read at startup and refreshed during interactive sessions.
On connection failure, the client tries the health-published node URLs and
uses the first working node for the rest of the process. A recovered cluster
node can be promoted in the saved configuration after five minutes of primary
failure.

Shell completion scripts are generated at runtime, so they match the installed
CLI version. For example:

```sh
eval "$(casvps-cli --shell completions bash)"
casvps-cli --shell init zsh
```

`--shell init sh`, `dash`, or `ksh` prints a safe no-op because those shells
do not have a supported completion generator.

## API use

CasVPS project API operations and authorization requirements are listed in
[`api.md`](api.md). Users with permission can list and manage VMs and
containers, while host-level administration routes require an administrator.
Proxmox VE compatibility endpoints can be called through `request`; they use
their native compatibility response shape.
