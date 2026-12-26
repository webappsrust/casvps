# CasVPS CLI

`casvps-cli` is the companion client for CasVPS. It talks to the versioned
HTTP API and uses the API's permission checks for every operation.

## Downloads

Release assets are published for these client platforms:

| Platform | Release asset |
| --- | --- |
| Linux x86_64 | `casvps-cli-linux-amd64` |
| Linux aarch64 | `casvps-cli-linux-arm64` |
| macOS x86_64 | `casvps-cli-darwin-amd64` |
| macOS Apple Silicon | `casvps-cli-darwin-arm64` |
| Windows x86_64 | `casvps-cli-windows-amd64.exe` |
| Windows ARM64 | `casvps-cli-windows-arm64.exe` |
| FreeBSD x86_64 | `casvps-cli-freebsd-amd64` |

Download the matching asset from [CasVPS Releases](https://github.com/webappsrust/casvps/releases). The release also includes checksums; verify the downloaded binary before installing it. The [installation guide](installation.md#companion-cli) covers first-run setup.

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

Token sources, in priority order, are `--token`, `--token-file`,
`CASVPS_TOKEN`, `auth.token` in the selected configuration, and the default
`token` file in the CLI configuration directory. The generic `TOKEN`
environment variable is not a credential source. Tokens from environment
variables are never persisted. Configuration and token files
created by the CLI have owner-only permissions on Unix; the client refuses to
read a Unix credential file when group or other permissions are present. On
Windows, the client restricts credential ACLs to the current user, SYSTEM, and
Administrators and refuses access granted to other principals.

The default configuration is `~/.config/webappsrust/casvps/cli.yml` on Linux
and BSD, `~/Library/Application Support/webappsrust/casvps/cli.yml` on macOS,
and `%APPDATA%\webappsrust\casvps\cli.yml` on Windows. The CLI stores data
beside its config on macOS, under `~/.local/share/webappsrust/casvps/` on Linux
and BSD, and under `%LOCALAPPDATA%\webappsrust\casvps\` on Windows. Cache and
log files use the platform cache and log directories. Named profiles resolve
inside the config directory. An absolute custom config path must already exist
and is read-only to the client.

## Commands

The global `--format` option accepts `table`, `json`, or `plain` and overrides
`CASVPS_OUTPUT_FORMAT`, which in turn overrides `output.format` in `cli.yml`.
The format environment variable applies to command output; it is not used for
interactive TUI/GUI screens.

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

`login` supports local credentials and LDAP, OIDC, or SAML providers. External
providers open the system browser, poll the server's one-time exchange route,
and wait for any first-login username confirmation to finish there. The CLI
handles a server 2FA challenge and asks before saving the resulting token.
Use `--token` or `--token-file` with `login` to validate an existing token.
At the provider prompt, choose `ldap`, `oidc`, or `saml`; the native GUI login
screen accepts the same provider IDs as `ldap:id`, `oidc:id`, or `saml:id`.
On the first interactive run,
the client asks for a server URL, optional token, and whether to save it. When
the `gui` feature is built and a local display is available, no-argument
startup opens the native GUI; remote sessions use the terminal interface.
Otherwise a terminal starts the TUI. `TERM=dumb` selects plain command mode.
In a noninteractive run with no configured server, provide `--server` or set
`server.primary` in `cli.yml`.

The native setup form includes a connection test, hidden optional token input,
configuration and default-server choices, and a per-user automatic-startup
checkbox. Linux writes an XDG Autostart entry, macOS writes a LaunchAgent, and
Windows writes the current user's Run key. The entry launches the absolute
binary path without arguments, so normal display detection runs at login.

The first menu section in both the TUI and native GUI has one view for each
CLI subcommand: login, discovery, status, VM/container/network/storage/alert
lists, get/create/update/delete, and arbitrary API request. Resource commands
open an editable request with their HTTP method preselected. Additional route
menus cover common administration and monitoring endpoints; any documented
`/api/` or `/api2/json/` path can be entered manually. Destructive requests
require an interactive confirmation; `--force` confirms them for scripts.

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
