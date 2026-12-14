# CasVPS host agent

The CasVPS agent runs directly on each managed Linux virtualization host other
than the server's own host. It reports host metrics and accepts only the
project's bounded, signed workload instructions. It does not expose a listener
or a remote shell.

## Enroll a host

Create an agent token from the server's agent administration flow, then run
the generated command on the target host. The token is supplied on standard
input and is never a command-line argument:

```sh
printf '%s\n' 'adm_REPLACE_WITH_SERVER_TOKEN' \
  | casvps-agent --server https://YOUR_SERVER --token-file -
```

Use the server-issued token as provided. The agent registers its hostname,
operating system, architecture, version, tags, and collection interval. On
successful enrollment it saves the token in `agent.yml` with owner-only
permissions. Keep the configuration directory accessible only to the agent
owner.

The agent accepts admin (`adm_`) and user (`usr_`) scoped tokens. Organization
tokens and organization routes are not enabled by this project. Production
connections to non-loopback servers require HTTPS; HTTP is accepted only in
development or debug mode.

## Commands

| Command | Purpose |
|---------|---------|
| `casvps-agent` | Enroll when needed, then collect and report host metrics. |
| `casvps-agent status` or `casvps-agent --status` | Show local registration and heartbeat health; exits nonzero when unregistered or stale. |
| `casvps-agent test` | Verify server connectivity and authenticated policy access. |
| `casvps-agent register` | Register with the server using the configured token. |
| `casvps-agent --update check` | Check for an eligible agent release without installing it. |
| `casvps-agent --update yes` | Install an eligible release and restart through the service manager. |

Common options are `--config DIR`, `--data DIR`, `--log DIR`, `--server URL`,
`--token-file PATH`, `--mode production|development|debug`, `--debug`,
`--color auto|on|off`, `--lang CODE`, and `--service ACTION`. There is no
`--token`, `--port`, or `--address` option. `--token-file -` reads one line
from standard input; a file token source must be owned by the agent user and
not readable by group or others.

The root defaults are `/etc/webappsrust/casvps` for configuration,
`/var/lib/webappsrust/casvps` for data, and `/var/log/webappsrust/casvps` for
logs. A non-root invocation uses the corresponding directories under the
user's home directory. Override these directories with the flags above.
Configuration layers are `agent.yml` followed by alphabetically ordered
`agent.d/*.yml` and `agent.d/*.yaml` overrides. Both the files and directory
must be private to the agent owner.

Logs use plain text in `{log_dir}/agent.log` unless `log.file` selects another
path. A configured size threshold rotates an oversized log when the agent
starts; the service manager should also rotate logs for long-running processes.
`status` reports when the policy signing key is unknown and returns an
unhealthy result until enrollment restores a trusted key.

## Server communication

The agent polls the authenticated policy endpoint and verifies each Ed25519
envelope against a public key pinned at registration. It persists its last
applied sequence and signing-key set in `{data_dir}/db/agent.db`. Replayed, expired, malformed, unsigned,
or foreign-agent instructions are rejected. Key rotation and revocation are
accepted only through signed policy instructions.

Supported instruction types are `host_metrics`, `workload_lifecycle`,
`workspace_create`, `workspace_delete`, and `workspace_console`, with their
closed body schemas defined in [IDEA.md](../IDEA.md#agent). Workload and
workspace instructions are checked again on the host. Their exact schemas are
declared in the project `IDEA.md` under `Agent`. They never accept arbitrary
command strings or host paths. Workspace console relay support requires the
server-managed authenticated stream and fails closed when that transport is
unavailable.

The agent buffers metric samples while the server is unavailable and reports
them after reconnecting. Automatic updates are disabled by default. When
enabled, updates are fetched from the authenticated server endpoint and
installed only after the downloaded binary matches the server-published
SHA-256 digest.
