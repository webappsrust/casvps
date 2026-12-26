# CasVPS agent

The CasVPS agent runs directly on each managed remote virtualization machine
except the machine running the server. It reports machine metrics and accepts
only the project's bounded, signed workload instructions. It does not expose
a listener or a remote shell.

## Enroll a remote machine

In the server admin panel, open `/server/{admin_path}/agents/add`, choose an
optional agent name and tags, and select a registration window (`1 hour`,
`24 hours`, `7 days`, or no limit). The add page displays the generated token
and command once. The token can register one agent during that window; after
registration it remains the agent's credential until revoked or rotated.

Run the generated command on the target machine. It supplies the token on standard
input instead of passing it as a command-line argument. You can also enter a
token manually without putting it in shell history:

```bash
read -r -s -p 'Agent enrollment token: ' AGENT_TOKEN
printf '\n'
printf '%s\n' "$AGENT_TOKEN" \
  | casvps-agent --server https://YOUR_SERVER --token-file -
unset AGENT_TOKEN
```

Use the server-issued token as provided. The agent registers its hostname,
operating system, architecture, version, tags, and collection interval. On
successful enrollment it saves the token in `agent.yml` with owner-only
permissions. Keep the configuration directory accessible only to the agent
owner.

The agent accepts only admin (`adm_`) and user (`usr_`) scoped tokens. It
rejects organization-scoped credentials, and this project does not mount
organization-scoped agent routes. Production connections to non-loopback
servers require HTTPS; HTTP is accepted only in development or debug mode.

## Commands

| Command | Purpose |
|---------|---------|
| `casvps-agent` | Enroll when needed, then collect and report machine metrics. |
| `casvps-agent status` or `casvps-agent --status` | Show local registration and heartbeat health; exits nonzero when unregistered or stale. |
| `casvps-agent test` | Verify server connectivity and authenticated policy access. |
| `casvps-agent register` | Register using configured credentials, prompting for a missing server URL or token in an interactive terminal. |
| `casvps-agent --update check` | Check for an eligible agent release without installing it. |
| `casvps-agent --update yes` | Install an eligible release after checksum verification, then exit so an installed service manager can restart it. |

Common options are `--config DIR`, `--data DIR`, `--log DIR`, `--server URL`,
`--token-file PATH`, `--mode production|development|debug`, `--debug`,
`--color auto|on|off`, `--lang CODE`, and `--service ACTION`. There is no
`--token`, `--port`, or `--address` option. `--token-file -` reads one line
from standard input; a file token source must be owned by the agent user and
not readable by group or others.

Default directories are:

| Platform and user | Configuration | Data | Logs |
|---|---|---|---|
| Linux, root | `/etc/webappsrust/casvps` | `/var/lib/webappsrust/casvps` | `/var/log/webappsrust/casvps` |
| Linux, non-root | `~/.config/webappsrust/casvps` | `~/.local/share/webappsrust/casvps` | `~/.local/log/webappsrust/casvps` |
| macOS, root | `/Library/Application Support/webappsrust/casvps` | `/Library/Application Support/webappsrust/casvps/data` | `/Library/Logs/webappsrust/casvps` |
| macOS, non-root | `~/Library/Application Support/webappsrust/casvps` | `~/Library/Application Support/webappsrust/casvps` | `~/Library/Logs/webappsrust/casvps` |
| Windows, system account | `%PROGRAMDATA%\webappsrust\casvps` | `%PROGRAMDATA%\webappsrust\casvps\data` | `%PROGRAMDATA%\webappsrust\casvps\logs` |
| Windows, user account | `%APPDATA%\webappsrust\casvps` | `%LOCALAPPDATA%\webappsrust\casvps` | `%LOCALAPPDATA%\webappsrust\casvps\log` |

Override these directories with the flags above.
Configuration layers are `agent.yml` followed by alphabetically ordered
`agent.d/*.yml` and `agent.d/*.yaml` overrides. Both the files and directory
must be private to the agent owner.

Environment overrides are `CASVPS_AGENT_SERVER_PRIMARY`,
`CASVPS_AGENT_TOKEN`, `CASVPS_AGENT_HOSTNAME`,
`CASVPS_AGENT_COLLECTION_INTERVAL`, `CASVPS_OUTPUT_COLOR`,
`CASVPS_OUTPUT_EMOJI`, and `CASVPS_DEBUG`. `TOKEN` is a fallback credential
source when `CASVPS_AGENT_TOKEN` is unset. `DOMAIN` and `PORT` provide a
server URL only when `CASVPS_AGENT_SERVER_PRIMARY` is unset. These values
override the loaded configuration for the current process.

Logs use plain text in `{log_dir}/agent.log` unless `log.file` selects another
path. `log.rotate` supports time periods, size limits, or both; `log.keep`
supports `none`, a count, a day/week/month duration, or `forever`.
`status` reports when the policy signing key is unknown and returns an
unhealthy result until enrollment restores a trusted key.

Service installation supports Linux systemd, Windows Service Control Manager,
and macOS launchd. The Windows service installs with automatic start and
recovery actions, and handles stop and shutdown controls for graceful flushing.
Changes to `log.level`, `log.file`, `log.rotate`, and `log.keep` take effect
when the agent reloads its configuration; an invalid logging configuration
leaves the active settings in place.

## Server communication

The agent polls the authenticated policy endpoint and verifies each Ed25519
envelope against a public key pinned at registration. It persists its last
applied sequence and signing-key set in `{data_dir}/db/agent.db`. Replayed,
expired, malformed, unsigned, or foreign-agent instructions are rejected. Key
rotation and revocation are accepted only through signed policy instructions.

Supported instruction types are `host_metrics`, `workload_lifecycle`,
`workspace_create`, `workspace_delete`, and `workspace_console`, with their
closed body schemas defined under `Agent` in the repository's `IDEA.md`.
Workload and workspace instructions are checked again on the target machine.
They never accept arbitrary command strings or system paths. Workspace console relay
support requires the server-managed authenticated stream and fails closed when
that transport is unavailable.

The agent buffers metric samples while the server is unavailable and reports
them after reconnecting. Automatic updates are disabled by default. When
enabled, updates are fetched from the authenticated server endpoint and
installed only after the downloaded binary matches the server-published
SHA-256 digest.

### Downloaded agent binaries

The server does not build or fetch agent releases. The operator, container
image, or package provisions release assets in `{data_dir}/agent/`: one
`{project_name}-agent-{os}-{arch}[.exe]` file per platform, a shared
`version.txt`, and a standard `sha256.txt` manifest. The server publishes an
asset only when its manifest entry exists and the recomputed SHA-256 matches.
The supported platform values are `linux-amd64`, `linux-arm64`,
`darwin-amd64`, `darwin-arm64`, `windows-amd64`, `windows-arm64`, and
`freebsd-amd64`.

Downloads use `GET /api/{api_version}/server/{admin_path}/agents/agent/binaries/{artifact}`
for an admin-owned agent, or
`GET /api/{api_version}/users/agents/agent/binaries/{artifact}` for a
user-owned agent. Both require `Authorization: Bearer {agent_token}` with
scope `agent` and a matching owner type. User download routing exists only
when both the Agent and Users components are enabled. `{artifact}` is the
exact `{project_name}-agent-{platform}` stem without a filename extension.
Success streams `application/octet-stream` with an attachment
`Content-Disposition` and a SHA-256 `ETag`; the on-disk Windows filename has
the `.exe` extension.

Missing, invalid, expired, or unregistered agent credentials return `401`;
using an agent token with the wrong owner type returns `403`. A disabled user
route, unsupported artifact, absent/unverified binary, or binary changed
since cataloging returns `404`. The client downloads over HTTPS with its
agent token and verifies the digest advertised by autodiscovery before
installing an update.
