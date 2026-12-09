# Configuration

CasVPS reads one merged server configuration. Built-in defaults supply
omitted settings; a fresh install creates `server.yml` and `secrets.yml`.
`server.d/` is for operator-created overrides and is not populated with a
template.

## Files and locations

| Location | Purpose |
|----------|---------|
| `{config_dir}/server.yml` | Base configuration, created at first run. |
| `{config_dir}/server.d/*.yml` and `*.yaml` | Optional overrides. Files are applied in byte-wise filename order. |
| `{config_dir}/server.d/cluster.yml` | Generated last in Cluster Mode; shared settings cache. Do not edit it. |
| `{config_dir}/secrets.yml` | The single credentials file. Credentials take precedence over ordinary configuration. |

The companion CLI keeps its own per-user files: Linux and BSD use the home
configuration, data, cache, and log directories; macOS uses `Library/Application
Support`, `Library/Caches`, and `Library/Logs`; Windows uses `%APPDATA%` for
configuration and `%LOCALAPPDATA%` for data, cache, and logs. See the [CLI
guide](cli.md) for the exact paths.

On Linux system installs, configuration is under
`/etc/webappsrust/casvps/`, data and SQLite databases under
`/var/lib/webappsrust/casvps/`, cache under `/var/cache/webappsrust/casvps/`,
logs under `/var/log/webappsrust/casvps/`, and backups under
`/mnt/Backups/webappsrust/casvps/`. User-mode installs use the invoking
user's XDG directories, including `~/.config/webappsrust/casvps/` and
`~/.local/share/webappsrust/casvps/`. The server is supported on Linux only.
Inside the container, config is `/config/casvps/` and data is
`/data/casvps/`; SQLite files use `/data/db/sqlite/`. The container image
sets these paths and the internal HTTP port to `80`. Keep the configuration,
data, and backup mounts persistent.

The server selects platform paths automatically; `CONFIG_DIR`, `DATA_DIR`,
`DATABASE_DIR`, `CACHE_DIR`, `LOG_DIR`, and `BACKUP_DIR` override their
respective paths on every startup. The matching `--config`, `--data`,
`--backup`, and `--log` flags take precedence where defined. `DATABASE_DIR`
defaults to `{data_dir}/db`; the container sets it to `/data/db/sqlite`.

Only `*.yml` and `*.yaml` files directly in `server.d/` are loaded. Hidden
files, backup files, other extensions, and subdirectories are ignored. The
legacy `yaml.d/` directory is renamed to `server.d/` once when the latter is
absent. If both exist, `server.d/` wins and one warning is logged. Legacy
configuration keys are renamed in place and a restrictive `.bak` copy is
kept beside the changed file.

Configuration files and drop-ins use mode `0600`; `server.d/` uses `0700`.
The server repairs permissions when possible. A writable-by-group/world file
that cannot be secured is refused; an unusable `server.yml` or `secrets.yml`
stops startup with an actionable error. Do not make secrets available through
shared mounts or backups.

## Precedence

Values are merged from lowest to highest priority:

1. Built-in defaults.
2. `server.yml`.
3. `server.d/` files in byte-wise filename order.
4. Generated `server.d/cluster.yml` in Cluster Mode.
5. `secrets.yml` for credential keys.
6. Environment variables read on every start.
7. Command-line flags.

Maps merge recursively by key. A higher scalar or list replaces the lower
value. The OIDC, LDAP, and SAML provider lists merge entries by provider name,
so secrets can be kept in `secrets.yml` while provider settings remain in a
drop-in.

For example, if `server.yml` sets `server.port` to `8006`, `20-network.yml`
sets it to `8080`, and `PORT=8090` is present at startup, the listener uses
`8090`. Removing `PORT` exposes `8080`; removing the drop-in exposes `8006`.

## Missing, empty, and invalid values

Missing and `null` values do not set a key. Empty values also fall through to
the next lower layer except where a setting explicitly defines empty as a
meaningful value. Invalid types, ranges, or values are ignored with one
warning naming the file, line, and key; the next lower value applies. A file
that cannot be parsed contributes no values. A bad database connection puts
the service into maintenance mode rather than silently substituting another
connection.

Meaningful empty values include `web.cors: ""` (disable CORS),
`server.update.cli_min_version: ""` and `server.update.agent_min_version: ""`
(no minimum version), and an empty public-key list (publish to no keyservers).
For other keys, use the documented default or omit the key. Empty lists and
maps are not a general way to clear inherited settings.

## Saving changes and cluster configuration

Changes made through setup, the administrator UI, the API, or the CLI are
written to the file that currently supplies the setting: its drop-in,
`server.yml` when that file supplies it, or `server.yml` when only a built-in
default applies. Credentials always go to `secrets.yml`. A read-only source
file causes the change to fail; CasVPS does not silently write the value to a
different file. Updates are atomic and preserve unrelated keys, order, and
comments. The server never splits or merges configuration files.

In Cluster Mode, node-local listener, database, cache, TLS, and trusted-proxy
settings stay local. Other settings are shared through the database and
materialized in generated `server.d/cluster.yml`; credentials use the
separate encrypted secrets sync. Editing a shared setting in `server.yml` or
a hand-written drop-in has no effect while the database supplies that value.
The generated cluster file is overwritten during synchronization.

The first node seeds an empty remote configuration table once from its merged
shared settings. Thereafter, a row revision is the compare-and-swap precondition
for each change, and the database-wide version advances in the same transaction
as a successful write. Nodes regenerate `cluster.yml` at startup, after a
setting change, and during five-minute drift reconciliation. If the database is
unavailable, a node uses its last generated file in read-only/degraded mode;
shared setting writes remain unavailable until the database returns.

## Environment variables

Every-start variables override files for the current process. The following
variables are initialization-only: CasVPS reads them on the first run only;
subsequent changes do not replace saved configuration.

| Class | Variables or effect |
|-------|---------------------|
| Every start | `NO_COLOR`, `TERM`, `DOMAIN`, `HOSTNAME` (OS/container fallback only), `PORT`, `LISTEN`, `MODE`, `DEBUG`, `PID_FILE`, `TZ`, `{PROJECT_NAME}_OUTPUT_COLOR`, `{PROJECT_NAME}_OUTPUT_EMOJI`, and the directory variables below. |
| Directory variables | `CONFIG_DIR`, `DATA_DIR`, `DATABASE_DIR`, `CACHE_DIR`, `LOG_DIR`, and `BACKUP_DIR`. These locate files and are never stored in `server.yml`. |
| First run only | `APPLICATION_NAME`, `APPLICATION_TAGLINE`, `DATABASE_URL`, `DB_TYPE`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_TOKEN`, `CACHE_URL`, `CACHE_TYPE`, `CACHE_HOST`, `CACHE_PORT`, `CACHE_DB`, `CACHE_USER`, `CACHE_PASSWORD`, `I2P_ENABLED`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_TLS`, `SMTP_PASSWORD`, `SMTP_FROM_NAME`, and `SMTP_FROM_EMAIL`. They seed configuration once. Credentials are stored in `secrets.yml`. |
| Until cluster join | `CLUSTER_API_KEY` and `CLUSTER_API_SERVER`; these are intended for automated cluster join and are ignored after a successful join. |
| Command-scoped | `{PROJECT_NAME}_BACKUP_PASSWORD` and `{PROJECT_NAME}_BACKUP_PASSWORD_NEW` are read only by the named maintenance backup/restore commands; they are never logged. `{PROJECT_NAME}_UPDATE_ATTEMPT` is an internal self-update marker, not an operator setting. |

Example:

```sh
PORT=8080 DOMAIN=casvps.example.net casvps
```

`PORT` may contain one port or an HTTP/HTTPS pair such as `80,443`. The
container listens on port `80`; native ports follow the platform defaults and
privileged-port rules. Changing bind settings requires a restart. `HOSTNAME`
is read only as a fallback after the OS hostname; set `DOMAIN` to configure
public hostnames. Do not put credentials in command history or unprotected
environment dumps. No undeclared generic `{PROJECT_NAME}_*` variable is read.

## Configuration reference

All settings have built-in defaults and are optional unless noted. Restart
means restart the server process; reload means the file watcher applies the
change without restart. Secrets are masked in logs, the administrator UI,
and configuration output.

| Section | Keys and behavior |
|---------|-------------------|
| Server and listener | `server.name`, `server.description`, `server.fqdn`, `server.address`, `server.port`, `server.baseurl`, `server.admin_path`, `server.mode`, `server.api_version`, `server.timeout`, `server.pidfile`, and `server.daemonize`. `server.admin_path` is one URL segment of 2–32 lowercase letters, digits, or internal hyphens; reserved route names are rejected, and invalid loaded values fall back to `administration`. `PORT` overrides the configured port. Listener and process binding changes require restart. |
| Paths | `server.config_dir`, `server.data_dir`, `server.cache_dir`, `server.log_dir`, `server.backup_dir`, and `server.ssl.dir`; command-line directory overrides and matching environment variables take precedence. Paths are normalized and traversal is rejected. |
| Database and cache | `server.database.driver`, `url`, `host`, `port`, `name`, `username`, `password`, and TLS options; `server.cache.driver`, connection, credentials, and database options. A rejected database connection enters maintenance mode. Credentials belong in `secrets.yml` or a secret manager. |
| Limits and timeouts | `server.limits.max_body_size`, `max_active_requests`, `read_timeout`, `write_timeout`, and `idle_timeout`; defaults are selected by the server and CPU capacity. Invalid settings fall through to defaults. |
| Cluster | `server.cluster.*` defines cluster identity, node membership, heartbeat/health timing, and retention. Shared settings are database-backed; listener and other node-local settings are not synchronized. |
| TLS and certificates | `server.ssl.enabled`, `cert`, `key`, `min_version`, and `server.ssl.letsencrypt.*`. HTTPS is active when `server.ssl.enabled` is true, the listener uses dual ports, or the single port is 443. Existing certificates are checked in order: `/etc/letsencrypt/live/domain/`, `/etc/letsencrypt/live/{fqdn}/`, `{config_dir}/ssl/letsencrypt/{fqdn}/`, then `{config_dir}/ssl/local/{fqdn}/`. System certificates are renewed by the system, app-managed Let's Encrypt certificates by CasVPS, and local certificates by the operator. No self-signed fallback or HTTP downgrade occurs when an active HTTPS listener has no valid certificate. The setup wizard reviews this effective state and lookup order without changing TLS values. Let's Encrypt supports HTTP-01, TLS-ALPN-01, and DNS-01. DNS credentials are encrypted in `secrets.yml`; supported provider names and fields are listed in [Integrations](integrations.md#tls-and-dns-providers). TLS listener changes require restart. |
| Authentication | `server.auth.*` configures local credentials, sessions, password policy, MFA, and OIDC/LDAP/SAML provider lists. Provider secrets are stored in `secrets.yml`. See [Integrations](integrations.md#external-identity) for provider setup and flows. |
| Security | `server.security.*`, `server.csrf.*`, `server.rate_limit.*`, `server.ip_block.*`, `server.allowlist.*`, `server.blocklist.*`, and `web.headers.*` control encryption, request protection, rate limiting, IP controls, and response headers. Security headers use the defaults in [Security](security.md#browser-and-http-security). |
| Privacy and contact | `server.privacy.*`, `server.contact.*`, and `server.notifications.*` configure privacy signals, consent, third-party service disclosure, security contacts, email, and notifications. Email credentials are secret values. |
| Workloads | `virtualization.*`, `containers.*`, `storage.*`, and `network.*` configure host virtualization, container support, storage, address allocation, DNS, DHCP, SDN, and TFTP/PXE services. Raw network services use their protocol ports and are not remapped as HTTP ports. |
| Monitoring and operations | `monitoring.*`, `server.metrics.*`, `server.scheduler.*`, `server.geoip.*`, `server.audit.*`, and `server.logs.*` configure collection, metrics, scheduled jobs, GeoIP data, audit retention, and log output/rotation. |
| Backup and restore | `server.backup.*`, `server.import.*`, and scheduler backup tasks configure encryption, schedules, retention, archive-size limits, and restore safeguards. Backup encryption is enabled by setting the password; its status is derived and not independently writable. |
| Updates and downloads | `server.update.*` selects the stable, beta, or devel channel and update policy. `server.update.cli_min_version` and `server.update.agent_min_version` are optional minimums in the active channel's version format. `cli.binary_download.dir` defaults to `{data_dir}/cli`; `cli.binary_download.require_auth` defaults to `false`. |
| Overlay networking | `server.tor.*` and `server.i2p.*` control overlay operation and address exposure. Published public addresses appear only when the respective `expose` setting is true. |
| Client | The companion CLI has its own user-scope `cli.yml`; it is not read from server configuration. Its `server`, `auth`, `output`, `tui`, `logging`, `cache`, `debug`, and `update` sections are described in [CLI](cli.md). |

Project-defined settings are listed by dotted key in their respective feature
tables above and in the dedicated guides. For a value's effective source,
use the merged configuration output or the source indicator in the admin UI.

Email checks the configured SMTP endpoint at startup and whenever the runtime
configuration changes. When `server.notifications.email.smtp.host` is empty,
the server probes local SMTP endpoints in this order: loopback, the Docker
bridge gateway, the default gateway, the detected FQDN, a global IPv4 address,
`mail.{fqdn}`, and `smtp.{fqdn}`. It tries ports 25, 465, and 587, and keeps a
successful autodetected endpoint in memory only. A restart repeats discovery.
If no endpoint is reachable, email-dependent features are unavailable; failed
messages are reported and are not queued or retried.

All outbound notifications use RFC 5322 messages with a generated Date and
unique Message-ID, an `Auto-Submitted: auto-generated` header, and UTF-8
`multipart/alternative` bodies. The text/plain part comes first and is never
empty; text and HTML parts use base64 transfer encoding. SMTP header values
from recipients, subjects, reply addresses, and display names reject CR/LF.
Delivery errors are returned to the sending feature and are not queued.

With `tls: auto`, port 465 uses implicit TLS. Other ports connect in plaintext,
then use STARTTLS when the relay offers it. If SMTP authentication is
configured, STARTTLS is required before credentials can be sent. The explicit
`starttls`, `tls`, and `none` modes respectively require STARTTLS, use implicit
TLS, or use plaintext; plaintext mode cannot be combined with SMTP credentials.
