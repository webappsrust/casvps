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

### Log Settings in the administrator UI

The Server Admin Logs page (`/server/{admin_path}/logs`) includes a Log Settings
panel. It edits the supported format keys (`access.type`, `access.custom`,
`custom`, `server.type`, `error.type`, `audit.type`, `security.type`, and
`debug.type`), `compress`, and the `syslog` settings. The panel exposes each
log kind's format, custom strings for the access log, compression, and syslog
enablement, debug forwarding, address, transport, app name, facility, TLS peer
verification, and TLS file names. The `log.*` rows in the Configuration
reference below give the configuration keys and their defaults.

Saving uses a CSRF-protected form and validates the submitted values. A format
must be allowed for its log kind, custom formats apply only to access logs,
and an enabled syslog sink needs a valid address. An invalid or unknown key is
rejected with `422 VALIDATION_FAILED` and leaves configuration unchanged. A
successful update is written to the file or configuration source supplying
the values, hot-reloaded without a restart, and recorded as `config.updated`
with changed keys but no secret values. The settings API returns `{ "log":
{ ... }, "allowed_types": { ... } }`; TLS file names are presented relative
to `{config_dir}/ssl/`, without exposing secret file paths.

The remote syslog sink emits RFC 5424 messages over UDP (default port 514),
octet-counted TCP (default port 514), or TLS over TCP (default port 6514,
peer verification enabled by default). An absolute Unix socket path is
supported for UDP and TCP only. An explicit host port overrides the transport
default. TLS uses the operating system trust store plus any configured CA
file; optional client certificate and key files enable mutual TLS, and the
key file must have mode `0600`. The TLS files are resolved inside
`{config_dir}/ssl/`; they remain node-local in Cluster Mode and are included
in backups at the same paths. Debug events are forwarded only when
`log.syslog.forward_debug` is true and debug logging is producing them. Queue
overflow drops the newest event and logs a rate-limited local warning. Remote
delivery retries in the background and never holds up an application request.

## Environment variables

Every-start variables override files for the current process. The following
variables are initialization-only: CasVPS reads them on the first run only;
subsequent changes do not replace saved configuration.

| Class | Variables or effect |
|-------|---------------------|
| Every start | `NO_COLOR`, `TERM`, `DOMAIN`, `HOSTNAME` (OS/container fallback only), `PUBLIC_ORIGIN`, `PORT`, `LISTEN`, `MODE`, `DEBUG`, `PID_FILE`, `TZ`, `{PROJECT_NAME}_OUTPUT_COLOR`, `{PROJECT_NAME}_OUTPUT_EMOJI`, and the directory variables below. |
| Directory variables | `CONFIG_DIR`, `DATA_DIR`, `DATABASE_DIR`, `CACHE_DIR`, `LOG_DIR`, and `BACKUP_DIR`. These locate files and are never stored in `server.yml`. |
| First run only | `APPLICATION_NAME`, `APPLICATION_TAGLINE`, `DATABASE_URL`, `DB_TYPE` (`DATABASE_DRIVER` is its deprecated alias; `DB_TYPE` wins if both differ), `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_TOKEN`, `CACHE_URL`, `CACHE_TYPE`, `CACHE_HOST`, `CACHE_PORT`, `CACHE_DB`, `CACHE_USER`, `CACHE_PASSWORD`, `I2P_ENABLED`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_TLS`, `SMTP_PASSWORD`, `SMTP_FROM_NAME`, and `SMTP_FROM_EMAIL`. They seed configuration once. Credentials are stored in `secrets.yml`. |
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

The table below inventories the configuration keys in AI.md PART 5. Types follow
the key's value contract; placeholder syntax such as `{data_dir}` does not make
a path a list. `Yes` means the key takes effect after restart under AI.md's
Smart Config Reload rules; `No` means it is live-reloadable. Credential values
belong in `secrets.yml`; credential policy settings remain in ordinary
configuration files. Provider entries have additional nested keys documented
below. A default marked `Not defined in AI.md` is a specification gap, not a
recommended value.

| Key | Type | Default | Restart | Meaning |
|-----|------|---------|:-------:|---------|
| `server.port` | integer | `{random}` | Yes | Listen port; empty picks a free port in the 64xxx range at first run, then keeps it |
| `server.address` | string | `"[::]"` | Yes | Listen address; quote it, a bare `[::]` is a YAML list (default dual-stack) |
| `server.mode` | string | `production` | Yes | `production`, `development` or `debug` (explicit opt-in) |
| `server.fqdn` | string | `{hostname}` | No | Host name detected at first run, informational: `DOMAIN` fixes the public host |
| `server.public_origin` | string | `""` | No | Fixed origin for links that must not follow the request host; empty uses the first `DOMAIN` host |
| `server.admin_path` | string | `administration` | No | URL path of the admin panel |
| `server.api_version` | string | `v1` | No | API version prefix of `/api/{api_version}/` routes |
| `server.pid` | boolean | `true` | Yes | Create and check the PID file at start (false: none outside containers) |
| `server.daemonize` | boolean | `false` | Yes | Detach from the terminal at start (a service manager is the normal way) |
| `server.token` | derived | (generated) | No | Operator token (secret): generated at first run when empty, kept in `secrets.yml` |
| `server.baseurl` | string | `/` | No | Path prefix when served below a sub-path; empty or `/` serves from the root |
| `config.dir` | path | `{config_dir}` | Yes | Configuration directory (`--config`, then `CONFIG_DIR`, then the platform default; the file locates itself through these, so the app never writes this key to the file, and a value an operator writes here is accepted but informational and never used to find the file) |
| `data.dir` | path | `{data_dir}` | Yes | Data directory (`--data`, then `DATA_DIR`, then this key) |
| `data.cve.source` | string | `"https://services.nvd.nist.gov/rest/json/cves/2.0"` | No | NVD (NIST National Vulnerability Database) |
| `data.cve.api_key` | string | `""` | No | Optional NVD API key (secret) |
| `data.trivy.enabled` | boolean | `false` | No | Aqua Trivy vulnerability database (optional, for container scanning) |
| `data.trivy.source` | string | `"ghcr.io/aquasecurity/trivy-db:2"` | No | Trivy database source (OCI layer, schema version 2) |
| `cache.dir` | path | `{cache_dir}` | Yes | Cache directory (`--cache`, then `CACHE_DIR`, then this key) |
| `cache.type` | string | `memory` | No | `none`, `memory`, `valkey` or `redis` (use valkey or redis for cluster mode) |
| `cache.url` | string | `""` | No | Connection URL; when set it wins over host, port, password and db |
| `cache.host` | string | `localhost` | No | Individual connection settings (alternative to url) |
| `cache.port` | integer | `6379` | No | Cache port |
| `cache.username` | string | `""` | No | ACL username (Redis 6+) |
| `cache.password` | string | `""` | No | Cache password (secret) |
| `cache.db` | integer | `0` | No | Cache database number |
| `cache.tls` | boolean | `false` | No | TLS settings (for secure connections) |
| `cache.tls_skip_verify` | boolean | `true` | No | true = accept any certificate (self-signed); a set `cache.tls_ca` with no mode stated verifies the certificate instead ("TLS", `verify-full`) |
| `cache.tls_ca` | string | `""` | No | Private CA and client certificate |
| `cache.tls_cert` | string | `""` | No | Client certificate for TLS |
| `cache.tls_key` | string | `""` | No | Client key for TLS |
| `cache.pool_size` | integer | `10` | No | Connection pool |
| `cache.min_idle` | integer | `2` | No | Minimum idle connections |
| `cache.timeout` | duration | `5s` | No | Operation timeout |
| `cache.prefix` | string | `"{project_name}:"` | No | Key prefix to avoid collisions (use unique prefix per app) |
| `cache.ttl` | duration | `1h` | No | TTL of an entry a project writes without naming its own; every content type of "Cache TTL Defaults" keeps its own fixed TTL, which this key never changes |
| `cache.cluster` | boolean | `false` | No | Cluster settings (when using Valkey/Redis Cluster) |
| `cache.cluster_nodes` | list | `[]` | No | e.g., ["node1:6379", "node2:6379", "node3:6379"] |
| `db.driver` | string | `sqlite` | Yes | `sqlite`, `libsql`, `postgres`, `mysql` (`mariadb`) or `mssql`; empty keeps the SQLite default (MongoDB is only a project-specific block, never `db.driver`) |
| `db.url` | string | `""` | Yes | Full connection URL; empty uses SQLite at `{db_dir}/server.db`; when set it wins over host, port, name, username and password; `${DATABASE_URL}` ties it to the environment |
| `db.token` | string | `""` | Yes | libSQL auth token (secret, kept in `secrets.yml`; "Secrets File") |
| `db.host` | string | `localhost` | Yes | Database host (remote drivers) |
| `db.port` | string | `""` | Yes | Database port; empty uses the driver default (PostgreSQL `5432`, MySQL and MariaDB `3306`, SQL Server `1433`) |
| `db.name` | string | `{project_name}` | Yes | Database name |
| `db.username` | string | `{project_name}` | Yes | Database user |
| `db.password` | string | `""` | Yes | Database password (secret); `${DB_PASSWORD}` ties it to the environment |
| `db.sslmode` | string | `""` | Yes | `disable`, `prefer`, `require`, `verify-ca` or `verify-full`; empty: TLS only when the connection string asks for it ("TLS") |
| `db.cache.path` | path | `{data_dir}/db/cache.db` | Yes | Local SQLite mirror file kept beside a remote primary database |
| `db.cache.sync_interval` | duration | `30s` | Yes | How often the mirror pulls changes from the remote |
| `db.cache.max_age` | duration | `1h` | Yes | Mirror age after which a read goes to the remote while it is reachable |
| `db.replicas` | list | `[]` | Yes | Downstream replicas (optional); each entry has `name`, `driver`, `url` and `read_only` ("Downstream replicas") |
| `db.sync.enabled` | boolean | `true` | Yes | Auto-sync between all databases |
| `db.sync.interval` | duration | `5s` | Yes | Sync check interval |
| `db.pool.max_open` | integer | `25` | Yes | Max open connections |
| `db.pool.max_idle` | integer | `5` | Yes | Max idle connections |
| `db.pool.max_lifetime` | duration | `5m` | Yes | Max connection lifetime |
| `db.pool.max_idle_time` | duration | `1m` | Yes | Max idle time before close |
| `db.ssl_ca` | string | `""` | Yes | Private CA (not used by `libsql`) |
| `db.ssl_cert` | string | `""` | Yes | Client certificate path (mutual TLS; not used by `libsql`) |
| `db.ssl_key` | string | `""` | Yes | Client key path (mutual TLS; not used by `libsql`) |
| `log.dir` | path | `{log_dir}` | Yes | Log directory (`--log`, then `LOG_DIR`, then this key) |
| `log.level` | string | `""` | No | `debug`, `info`, `warn` or `error`; empty follows the mode |
| `log.access.type` | string | `apache` | No | Access log layout: `apache`, `nginx`, `json` or `custom` |
| `log.access.file` | string | `access.log` | No | Access log file name inside `log.dir` |
| `log.error.file` | string | `error.log` | No | Error log file name inside `log.dir` |
| `log.custom` | string | `""` | No | Format string of the ACCESS log when `log.access.type` is `custom` (`custom` is accepted for the access log only; every other kind keeps the formats of its own row in "Log Files", and a `type: custom` set on another kind is invalid and ignored with one warning, the kind keeping its default). `log.access.custom` wins over this key. When the type is `custom` and both are empty, the access log uses its default layout, `apache`, with ONE warning; a configuration is never rejected for it ("Startup Never Fails") |
| `log.access.custom` | string | `""` | No | The access log's own format string, used when `log.access.type` is `custom`; it wins over `log.custom`; an empty value falls back to `log.custom`, and when both are empty the access log uses `apache` with ONE warning |
| `log.rotate` | string | `weekly,50MB` | No | Rotation policy for every log: any combination the "Rotation Options" table lists (`never`, `daily`, `weekly`, `monthly`, `yearly`, a size alone such as `50MB` or `1GB`, or a time and a size joined by a comma, whichever comes first) |
| `log.keep` | string | `none` | No | Rotated files kept: `none` deletes each file right after rotation, `N` keeps N files, `Nd`, `Nw` and `Nm` keep files for N days, weeks or months, `forever` never deletes ("Retention Options") |
| `log.compress` | boolean | `false` | No | Compress rotated files of every log kind with gzip (only useful when `log.keep` is not `none`); `log.audit.compress` is the only per-kind override (when it is `true` or `false` it wins for the audit log; the other kinds always follow `log.compress`) |
| `log.access.rotate` | string | `monthly` | No | Rotation policy of the access log, overriding `log.rotate` |
| `log.server.type` | string | `text` | No | Server log format |
| `log.error.type` | string | `text` | No | Error log format |
| `log.audit.enabled` | boolean | `true` | No | Write the audit log |
| `log.audit.type` | string | `json` | No | Audit log format |
| `log.audit.rotate` | string | `daily` | No | Rotation policy of the audit log |
| `log.audit.compress` | string | `""` | No | `true` or `false` for the audit log; empty follows `log.compress` (only useful when `log.audit.keep` is not `none`) |
| `log.security.type` | string | `fail2ban` | No | Security log format |
| `log.debug.enabled` | boolean | `false` | No | Debug log has an enabled flag since it's for troubleshooting only |
| `log.debug.type` | string | `text` | No | Debug log format |
| `log.syslog.enabled` | boolean | `false` | No | requires a valid address when enabled |
| `log.syslog.forward_debug` | boolean | `false` | No | true also forwards the debug stream to this sink only |
| `log.syslog.address` | string | `""` | No | Syslog target: `host`, `host:port` (an IPv6 literal in brackets, `[::1]:514`) or an absolute Unix socket path; a missing port takes the default of `log.syslog.transport` (UDP and TCP 514, TLS 6514); empty = no syslog |
| `log.syslog.transport` | string | `udp` | No | `udp`, `tcp` or `tls` |
| `log.syslog.app_name` | string | `"{project_name}"` | No | Syslog APP-NAME |
| `log.syslog.facility` | string | `user` | No | Syslog facility |
| `log.syslog.tls_verify_peer` | boolean | `true` | No | Verify the syslog server certificate (TLS only) |
| `log.syslog.tls_ca_file` | string | `""` | No | CA bundle for the syslog server |
| `log.syslog.tls_client_cert_file` | string | `""` | No | Client certificate for mutual TLS to syslog |
| `log.syslog.tls_client_key_file` | string | `""` | No | Client key for mutual TLS to syslog |
| `log.audit.file` | string | `audit.log` | Yes | Audit log file name inside `log.dir`: 1–64 characters of `[A-Za-z0-9._-]`; a name that ends in `.anchor` or equals another log file of the server (`server.log`, `access.log`, `error.log`, `security.log`, `debug.log`) is invalid, because the anchor `{stem}.anchor` or the other stream would share the file |
| `log.audit.keep` | string | `none` | No | none, N, Nd, Nw, Nm, or `forever` (never deleted) ("Audit Log Retention") |
| `log.audit.group` | string | `""` | Yes | System mode: an existing group that may read the audit log; empty = none |
| `log.audit.mask_usernames` | boolean | `false` | No | Mask user names in logs (e-mail addresses are always masked) |
| `log.audit.include_user_agent` | boolean | `true` | No | Add `actor.user_agent` to audit entries that come from a request ("Audit Log Format") |
| `output.color` | string | `auto` | No | Color of the server's own terminal output: `auto`, or any truthy or falsey value (`--color`, `{PROJECT_NAME}_OUTPUT_COLOR`); a non-empty `NO_COLOR` overrides it (PART 8) |
| `output.emoji` | string | unset | No | Truthy or falsey forces emojis on or off; unset is automatic (`{PROJECT_NAME}_OUTPUT_EMOJI`); a non-empty `NO_COLOR` overrides it (PART 8) |
| `metrics.loki.url` | string | `""` | No | Full Loki push URL, which MUST end in `/loki/api/v1/push` ("Loki sink"); empty = no Loki forwarding |
| `metrics.loki.token.push` | string | `""` | No | Bearer token sent to Loki on every push (secret, set by the operator, never generated) |
| `metrics.loki.token.pull` | string | `""` | No | Token that protects `/server/metrics/loki` (secret, generated into `secrets.yml` when unset) |
| `metrics.loki.enabled` | boolean | `false` | No | Forward logs to Loki; requires a valid `metrics.loki.url` |
| `metrics.loki.debug` | boolean | `false` | No | true also forwards the debug stream to this sink only |
| `metrics.loki.tenant` | string | `""` | No | Loki tenant ID (`X-Scope-OrgID`) |
| `metrics.loki.username` | string | `""` | No | secret for Basic authentication |
| `metrics.loki.password` | string | `""` | No | secret for Basic authentication |
| `metrics.loki.environment` | string | `""` | No | Value of the `environment` label |
| `metrics.enabled` | boolean | `true` | No | Serve the metrics endpoint |
| `metrics.root.enabled` | boolean | `true` | No | Also serve metrics at the root path |
| `metrics.allow_unauthenticated` | boolean | `false` | No | Skip metrics token checks, for firewalled internal networks only |
| `metrics.prometheus.token` | string | `""` | No | Per-service bearer tokens - generated into secrets.yml when unset |
| `metrics.grafana.token` | string | `""` | No | Bearer token for Grafana scrapes (secret) |
| `metrics.include_system` | boolean | `true` | No | Include system metrics (CPU, memory, disk) |
| `metrics.include_runtime` | boolean | `true` | No | Include runtime metrics |
| `metrics.duration_buckets` | list | `[0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]` | No | Histogram buckets for request duration (seconds) |
| `metrics.size_buckets` | list | `[100, 1000, 10000, 100000, 1000000, 10000000]` | No | Histogram buckets for request size (bytes) |
| `ssl.enabled` | boolean | `false` | Yes | Serve HTTPS directly (false: plain HTTP behind a reverse proxy) |
| `ssl.letsencrypt.enabled` | boolean | `false` | No | Obtain and renew certificates from Let's Encrypt |
| `ssl.cert` | string | `""` | Yes | Manual certificate path (PEM, full chain; user managed, no auto-renewal); when set and loadable the pair is used INSTEAD of auto-detection |
| `ssl.key` | string | `""` | Yes | Manual private-key path (PEM); empty means the key is in the `ssl.cert` file; a key without `ssl.cert` is ignored with ONE warning; a pair that cannot be loaded is ONE warning and auto-detection applies ("Startup Never Fails") |
| `ssl.min_version` | string | `"TLS1.2"` | Yes | TLS1.2, TLS1.3 |
| `ssl.letsencrypt.email` | string | `""` | No | ACME account e-mail; empty uses `contact.admin.email` |
| `ssl.letsencrypt.challenge` | string | `http-01` | No | http-01, tls-alpn-01, dns-01 |
| `ssl.letsencrypt.staging` | boolean | `false` | No | Use staging server for testing |
| `ssl.letsencrypt.domains` | list | `[]` | No | Certificate domains |
| `ssl.letsencrypt.dns_provider` | string | `""` | No | DNS provider ID; used by the `dns-01` challenge only |
| `ssl.letsencrypt.dns_credentials` | map | `{}` | No | ONE flat map of the provider's lego environment variable names to string values (secrets, kept in `secrets.yml`), for example `DNSUPDATE_TSIG_KEY: "acme"` |
| `limit.read.requests` | integer | `120` | No | per minute per IP (per token when authenticated) |
| `limit.read.window` | integer | `60` | No | Window in seconds of the `read` class |
| `limit.write.requests` | integer | `10` | No | per minute per IP (per token when authenticated) |
| `limit.write.window` | integer | `60` | No | Window in seconds of the `write` class |
| `limit.health.requests` | integer | `120` | No | per minute per IP (per token when authenticated) (health/status endpoints) |
| `limit.health.window` | integer | `60` | No | Window in seconds of the `health` class |
| `limit.strict.requests` | integer | `10` | No | Token issue, reveal, rotate and revoke: requests per window |
| `limit.strict.window` | integer | `900` | No | Window in seconds of the `strict` class |
| `limit.auth_failures.requests` | integer | `5` | No | Failed authentications per IP before lockout |
| `limit.auth_failures.window` | integer | `900` | No | Window in seconds of the `auth_failures` class |
| `limit.auth_failures.prefix_requests` | integer | `20` | No | Failed comparisons against one token prefix, all IPs together |
| `limit.auth_failures.global_requests` | integer | `1000` | No | failed attempts server-wide |
| `limit.file_upload.requests` | integer | `10` | No | per hour per IP (per authenticated principal and client IP) |
| `limit.file_upload.window` | integer | `3600` | No | Window in seconds of the `file_upload` class |
| `limit.global_burst` | integer | `240` | No | per minute per IP (per token when authenticated) (absolute ceiling across all endpoint types) |
| `limit.max_body_size` | size | `10MB` | No | Largest accepted request body |
| `limit.max_active_requests` | derived | `CPU-scaled` | No | Optional override; omitted, it is `max(32, min(4096, logical CPUs × 64))` |
| `limit.read_timeout` | duration | `30s` | No | HTTP read timeout |
| `limit.write_timeout` | duration | `30s` | No | HTTP write timeout |
| `limit.idle_timeout` | duration | `120s` | No | HTTP keep-alive idle timeout |
| `compression.enabled` | boolean | `true` | No | Compress responses (gzip, brotli) when the client accepts it |
| `compression.level` | integer | `5` | No | Compression level 1-9 |
| `compression.types` | list | `[text/html, text/css, text/javascript, application/json, application/xml]` | No | MIME types to compress |
| `web.cors` | string | `"*"` | No | `*` (default: origin resolution continues), `fqdn`, `remote`, an origin list or a mix; empty = no CORS |
| `web.hsts.enabled` | boolean | `true` | No | Send the `Strict-Transport-Security` header |
| `web.hsts.max_age_seconds` | integer | `63072000` | No | HSTS lifetime in seconds (2 years, preload-list eligible) |
| `web.hsts.include_subdomains` | boolean | `true` | No | Add `includeSubDomains` to the HSTS header |
| `web.hsts.preload` | boolean | `true` | No | Add `preload` to the HSTS header |
| `web.reports.rate_limit_per_minute` | integer | `60` | No | Public reports endpoints: refill rate per IP |
| `web.reports.rate_limit_per_ip_burst` | integer | `10` | No | Token-bucket capacity per IP |
| `web.headers.coop` | string | `"unsafe-none"` | No | Modern / privacy / cross-origin headers — see subsections below |
| `web.headers.coep` | string | `"unsafe-none"` | No | Cross-Origin-Embedder-Policy |
| `web.headers.corp` | string | `"cross-origin"` | No | Cross-Origin-Resource-Policy |
| `web.headers.origin_agent_cluster` | boolean | `true` | No | Send the `Origin-Agent-Cluster` header |
| `web.headers.cross_domain_policies` | string | `"none"` | No | X-Permitted-Cross-Domain-Policies |
| `web.headers.dns_prefetch_control` | string | `""` | No | "" = omit (browser default) |
| `web.headers.honor_sec_gpc` | boolean | `true` | No | Treat a `Sec-GPC: 1` request as an opt-out of sale and sharing |
| `web.headers.honor_dnt` | boolean | `false` | No | DNT is dead in modern browsers — off by default |
| `web.headers.sec_fetch_validation` | boolean | `true` | No | Reject cross-site state-changing requests on frontend routes only (a CSRF defense layer) |
| `web.headers.server_timing_in_debug_only` | boolean | `true` | No | `true`: Server-Timing is emitted in debug mode only; `false`: it is never emitted, not even in debug mode. The production prohibition is absolute and no value of this key lifts it ("Server-Timing (Debug Mode Only)") |
| `web.headers.clear_site_data_on_logout` | boolean | `true` | No | Send `Clear-Site-Data` on logout |
| `web.headers.clear_site_data_on_account_delete` | boolean | `true` | No | Send `Clear-Site-Data` on the `202` response that queues an account deletion |
| `web.headers.clear_site_data_on_consent_withdrawal` | boolean | `true` | No | Send `Clear-Site-Data` when consent is withdrawn |
| `web.headers.clear_site_data_execution_contexts` | boolean | `false` | No | `true`: token-revocation responses also send `executionContexts`, which reloads open SPA tabs (Forget, which revokes nothing, never does) |
| `web.headers.nel_enabled` | boolean | `true` | No | Send Network Error Logging headers |
| `web.headers.nel_max_age_seconds` | integer | `2592000` | No | NEL `max_age` in seconds (30 days) |
| `web.headers.nel_include_subdomains` | boolean | `true` | No | NEL covers subdomains |
| `web.headers.nel_sample_rate` | number | `1.0` | No | 0.0..1.0 — sample failures to control volume |
| `web.csp.enabled` | boolean | `true` | No | Send the `Content-Security-Policy` header |
| `web.csp.mode` | string | `enforce` | No | enforce \ \| report-only |
| `web.csp.reports_enabled` | boolean | `true` | No | Accept and store CSP violation reports |
| `web.csp.reports_sample_rate` | number | `1.0` | No | Share of CSP violation reports that are stored, `0.0` to `1.0` |
| `web.robots.allow` | list | `- / - /api` | No | `robots.txt` Allow lines |
| `web.robots.deny` | list | `- /server/{admin_path}` | No | `robots.txt` Disallow lines |
| `web.security.report_url` | string | `"https://github.com/{project_org}/{project_name}/security/advisories/new"` | No | Primary contact — GitHub private vulnerability reporting |
| `web.security.keyservers` | list | `- keys.openpgp.org` | No | PGP keyservers the security key is published to |
| `web.security.expires` | string | `"{1year}"` | No | Auto-calculated 1 year from generation |
| `web.security.policy` | string | `""` | No | Disclosure policy page body (Markdown, at most 65,536 bytes); empty (or whitespace only) uses the built-in safe-harbor text ("Disclosure policy storage") |
| `web.llms.include_endpoints` | boolean | `true` | No | Auto-generate endpoint list from routes |
| `web.llms.include_schemas` | boolean | `false` | No | Include request/response schemas (verbose) |
| `web.llms.custom_sections` | list | `[]` | No | Sections appended after the generated ones, in this order |
| `web.ui.theme` | string | `dark` | No | Default theme for visitors without a theme cookie |
| `web.ui.accent` | string | `""` | No | Brand color `#RRGGBB`; empty = built-in |
| `web.announcements.enabled` | boolean | `true` | No | Show announcement banners |
| `web.announcements.messages` | list | `[]` | No | List of announcement messages |
| `web.csrf.enabled` | boolean | `true` | No | CSRF protection; disable only for an API-only deployment with no browser forms |
| `web.csrf.secure` | string | `auto` | No | `Secure` flag of the CSRF cookie: `auto` follows the scheme |
| `web.csrf.exempt_paths` | list | `[]` | No | Frontend paths exempt from CSRF (globs); `/api/**` never needs one |
| `session.admin.cookie_name` | string | `admin_session` | No | Admin session cookie name |
| `session.admin.max_age` | duration | `30d` | No | Absolute admin session lifetime |
| `session.admin.idle_timeout` | duration | `24h` | No | Admin session idle expiry |
| `session.user.cookie_name` | string | `user_session` | No | User session cookie name |
| `session.user.max_age` | duration | `7d` | No | Absolute user session lifetime |
| `session.user.idle_timeout` | duration | `24h` | No | User session idle expiry |
| `session.extend_on_activity` | boolean | `true` | No | Reset the idle timeout on each request |
| `session.secure` | string | `auto` | No | `Secure` flag: `auto` follows the request scheme |
| `session.http_only` | boolean | `true` | No | `HttpOnly` flag of the session cookies |
| `session.same_site` | string | `strict` | No | `strict`, `lax` or `none` |
| `security.blocklists.enabled` | boolean | `true` | No | Master enable/disable for all blocklist enforcement |
| `security.blocklists.extra_sources` | list | `[]` | No | Blocklist sources the operator adds (the built-in firehol_level1 is always on) |
| `security.encryption_key` | string | `""` | No | Base64 key (32 bytes) for data at rest; empty = generated at first run (secret) |
| `security.encryption_key_version` | integer | `1` | No | Version of the at-rest key, raised by each rotation; kept in `secrets.yml` next to the key (not a secret itself) |
| `security.encryption_key_rotated_at` | string | `""` | No | RFC 3339 UTC time of the last encryption key rotation, written with the new version in the same `secrets.yml` write; empty until the first rotation (not a secret itself; the Encryption Key page shows it) |
| `security.account_lockout.soft_lock_attempts` | integer | `5` | No | Failed attempts that start a soft lock |
| `security.account_lockout.soft_lock_window` | duration | `15m` | No | Window in which failures count toward a soft lock |
| `security.account_lockout.soft_lock_duration` | duration | `15m` | No | Soft lock length |
| `security.account_lockout.hard_lock_attempts` | integer | `10` | No | Failed attempts that start a hard lock |
| `security.account_lockout.hard_lock_window` | duration | `1h` | No | Window in which failures count toward a hard lock |
| `security.account_lockout.hard_lock_duration` | duration | `1h` | No | Hard lock length |
| `security.account_lockout.permanent_lock_attempts` | integer | `15` | No | Failed attempts that lead to a permanent lock |
| `security.account_lockout.permanent_lock_window` | duration | `24h` | No | Window in which failures lead to a permanent lock |
| `security.password.min_length` | integer | `8` | No | Minimum 8 chars (auto-upgrades to 12 if HIPAA/SOC2 enabled) |
| `security.password.require_uppercase` | boolean | `false` | No | Complexity requirements (auto-enabled if compliance standards active) |
| `security.password.require_lowercase` | boolean | `false` | No | Require a lowercase letter |
| `security.password.require_number` | boolean | `false` | No | Require a digit |
| `security.password.require_special` | boolean | `false` | No | Require a symbol |
| `security.password.max_age_days` | integer | `0` | No | Password expiry (0 = never, auto-sets to 90 if compliance) |
| `security.password.history_count` | integer | `0` | No | Password history (0 = none, auto-sets to 12 if compliance) |
| `security.tokens.default_expiry` | integer | `0` | No | Expiry given to a new token; `0` = never expires (allowed, and the default) |
| `security.tokens.max_expiry` | duration | `365d` | No | Longest expiry a token may be given when it has one; a token with no expiry (`0`) is not capped |
| `security.tokens.rotation_reminder` | duration | `90d` | No | Remind admin to rotate after 90 days |
| `security.allowlist` | list | `[]` | No | A YAML list of IPs and CIDR ranges that bypass blocklists and country blocking. Each entry is an object with a required `cidr` (an IP or a CIDR) and an optional `description`, as in "Allowlist" of PART 12; a bare string entry is accepted as the `cidr` of an entry with no description. An entry whose `cidr` does not parse is invalid and skipped with one warning. The entries of the configuration example are illustrative, never defaults |
| `security.blocklists.auto_update` | boolean | `true` | No | Auto-update all enabled blocklists on schedule |
| `security.blocklists.action` | string | `reject` | No | Action when a blocked IP connects reject = return 403 Forbidden drop = close connection silently (no response) |
| `security.blocklists.log_blocked` | boolean | `true` | No | Log blocked requests |
| `security.blocklists.reject_message` | string | `""` | No | Custom 403 text; empty uses the translated `errors.forbidden` |
| `security.ip_block.enabled` | boolean | `true` | No | Block abusive IPs |
| `security.ip_block.escalation` | boolean | `true` | No | Lengthen the block of a repeat offender |
| `security.ip_block.first_duration` | duration | `1h` | No | First block length |
| `security.ip_block.max_duration` | duration | `7d` | No | Longest block |
| `security.ip_block.history_retention_days` | integer | `90` | No | Days released and expired blocks stay in the history (1-3650) |
| `security.reports.retention_days` | integer | `365` | No | Days closed security reports are kept |
| `security.mfa.enabled` | boolean | `false` | No | Require two-factor authentication for administrators |
| `security.mfa.methods` | list | `[totp, passkey]` | No | Allowed two-factor methods: a YAML list (a JSON array in the API) of `totp` and `passkey`, at least one; only a listed method can be enrolled and counts toward the requirement of `security.mfa.enabled`; an empty list or another value is invalid |
| `import.max_archive_size` | string | `1G` | No | Largest archive accepted by a user-facing import (only when IDEA.md declares one) |
| `import.max_expanded_size` | string | `4G` | No | Largest total expanded size of an import |
| `import.max_files` | integer | `10000` | No | Most files in an import archive |
| `import.max_file_size` | string | `512M` | No | Largest single extracted file |
| `import.max_ratio` | integer | `100` | No | Largest expanded-to-compressed ratio (100 = 100:1) |
| `restore.max_archive_size` | size | `20GB` | No | Largest disaster-recovery archive file |
| `restore.max_expanded_size` | size | `50GB` | No | Largest total size of the expanded base plus incremental |
| `restore.max_files` | integer | `1000000` | No | Most entries in the expansion |
| `restore.max_path_length` | integer | `4096` | No | Longest entry path in bytes |
| `proxy.trusted` | list | `[]` | No | Additional IPs/CIDRs to trust (the always-trusted ranges are never listed here) |
| `proxy.ip_header` | string | `auto` | No | Header that carries the client IP |
| `url_detection.learning` | boolean | `true` | No | Enable smart domain learning |
| `url_detection.min_samples` | integer | `3` | No | Trusted-proxy requests before a learned host counts (an integer from 1 to 1000; anything else is rejected with `422`) |
| `url_detection.sample_window` | duration | `5m` | No | Time window for pattern analysis (a duration from `1m` to `24h`; anything else is rejected with `422`) |
| `url_detection.log_changes` | boolean | `true` | No | Log domain changes to application log |
| `url_detection.live_reload` | boolean | `true` | No | Allow live reload without restart |
| `user.preferences.use_tor_network` | string | `null` | No | Per-user Tor outbound: empty inherits `tor.use_network` |
| `user.registration.mode` | string | `open` | No | `open` (self-registration) or `private` (admin adds users) |
| `user.registration.require_email_verification` | boolean | `true` | No | Require a verified e-mail; automatic when SMTP is unavailable |
| `user.registration.email_verify_ttl` | duration | `48h` | No | Verification link lifetime, 1h to 7d |
| `user.registration.allowed_domains` | list | `[]` | No | Email domain restrictions (applies to open mode) Empty = all domains allowed |
| `user.registration.blocked_domains` | list | `[]` | No | Block specific domains |
| `user.registration.invite_expiration` | duration | `7d` | No | Invitation link lifetime: 1h, 6h, 24h, 48h or 7d |
| `user.password_reset_ttl` | duration | `1h` | No | Lifetime of a password reset link |
| `user.roles.available` | list | `- admin - moderator - user` | No | Roles offered to administrators |
| `user.roles.default` | string | `user` | No | Role of a new user |
| `user.tokens.enabled` | boolean | `true` | No | Allow users to generate API tokens |
| `user.tokens.max_per_user` | integer | `5` | No | Maximum tokens per user |
| `user.tokens.expiration_days` | integer | `0` | No | Token expiration (0 = never) |
| `user.profile.allow_avatar` | boolean | `true` | No | Allow users to upload avatars |
| `user.profile.allow_display_name` | boolean | `true` | No | Allow users to set display name |
| `user.profile.allow_bio` | boolean | `true` | No | Allow users to set bio |
| `user.auth.require_2fa` | boolean | `false` | No | Require 2FA for all users ("While MFA is required") |
| `user.auth.allow_2fa` | boolean | `true` | No | Allow 2FA (user choice) |
| `user.roles.permissions_readonly` | list | `- read` | No | Permissions of a read-only role |
| `user.username_blocklist_extra` | list | `[]` | No | Extra reserved user names (list) |
| `user.auth.partial_session_ttl` | duration | `5m` | No | Lifetime of the mid-login `Partial-session` before two-factor completes, for the browser cookie and the API `partial_token` alike (1m-15m) |
| `org.creation.mode` | string | `open` | No | `open`, `invite`, `admin_only` or `disabled` |
| `org.profile.default_visibility` | string | `public` | No | Visibility of a new organization profile |
| `org.members.default_role` | string | `member` | No | Role of a new member |
| `org.members.require_2fa` | boolean | `false` | No | Members must use two-factor authentication |
| `org.members.allow_invites` | boolean | `true` | No | Owners may invite members |
| `org.tokens.max_expiry_days` | integer | `365` | No | Longest organization token lifetime in days (1-3650) |
| `org.tokens.expiration_days` | integer | `90` | No | Lifetime of an organization token created without `expires_in` (1 to `org.tokens.max_expiry_days`, never above it) |
| `org.invites.expiration_days` | integer | `7` | No | Organization invitation lifetime in days: 1, 7, 14 or 30 |
| `auth.oidc.enabled` | boolean | `false` | No | OIDC family switch; each provider also has `enabled` |
| `auth.oidc.providers` | list | `[]` | No | OIDC providers (list) (the providers of the configuration example are illustrative) |
| `auth.ldap.enabled` | boolean | `false` | No | LDAP family switch; each provider also has `enabled` |
| `auth.ldap.providers` | list | `[]` | No | LDAP providers (list) (the providers of the configuration example are illustrative) |
| `auth.saml.enabled` | boolean | `false` | No | SAML family switch; each provider also has `enabled` |
| `auth.saml.providers` | list | `[]` | No | SAML providers (list) (the providers of the configuration example are illustrative) |
| `notify.email.smtp_host` | string | `""` | No | SMTP host; empty autodetects a local server |
| `notify.email.smtp_port` | integer | `587` | No | SMTP port |
| `notify.email.smtp_username` | string | `""` | No | SMTP user |
| `notify.email.smtp_password` | string | `""` | No | SMTP password (secret) |
| `notify.email.smtp_tls` | string | `auto` | No | `auto`, `starttls`, `tls` or `none` |
| `notify.email.from_name` | string | `""` | No | Sender name; empty = the application title |
| `notify.email.from_email` | string | `""` | No | Sender address; empty = `no-reply@{fqdn}` |
| `notify.database_error.enabled` | boolean | `true` | No | Notify on repeated database errors |
| `notify.database_error.failures` | integer | `3` | No | Failures before notifying |
| `notify.database_error.repeat` | duration | `24h` | No | Minimum time between repeats |
| `notify.disk_low.enabled` | boolean | `true` | No | Notify when free disk space is low |
| `notify.disk_low.threshold_percent` | integer | `85` | No | Used-space percent that triggers it |
| `notify.disk_low.repeat` | duration | `24h` | No | Minimum time between repeats |
| `notify.webui.position` | string | `top-right` | No | Toast position |
| `notify.webui.warning_duration` | integer | `5` | No | Warning toast seconds (0 = manual) |
| `notify.webui.duration` | integer | `3` | No | Success and info toast seconds (0 = manual) |
| `notify.email.events_startup` | boolean | `false` | No | E-mail on startup |
| `notify.email.events_shutdown` | boolean | `false` | No | E-mail on shutdown |
| `notify.email.events_backup_complete` | boolean | `false` | No | E-mail on backup complete |
| `notify.email.events_backup_failed` | boolean | `true` | No | E-mail on backup failed |
| `notify.email.events_ssl_expiring` | boolean | `true` | No | E-mail on ssl expiring |
| `notify.email.events_ssl_renewed` | boolean | `false` | No | E-mail on ssl renewed |
| `notify.email.events_ssl_renewal_failed` | boolean | `true` | No | E-mail on ssl renewal failed |
| `notify.email.events_login_alert` | boolean | `true` | No | E-mail on login alert |
| `notify.email.events_security_alert` | boolean | `true` | No | E-mail on security alert |
| `notify.email.events_scheduler_error` | boolean | `true` | No | E-mail on scheduler error |
| `notify.email.events_password_changed` | boolean | `true` | No | E-mail on password changed |
| `notify.email.events_token_regenerated` | boolean | `true` | No | E-mail on token regenerated |
| `notify.email.events_update_available` | boolean | `false` | No | E-mail on update available |
| `notify.email.events_update_installed` | boolean | `true` | No | E-mail on update installed |
| `notify.email.events_update_failed` | boolean | `true` | No | E-mail on update failed |
| `notify.email.events_update_staged` | boolean | `true` | No | E-mail on update staged |
| `notify.email.events_welcome` | boolean | `true` | No | E-mail on welcome |
| `notify.retention_days` | integer | `30` | No | Days a notification stays in the center (1-3650) |
| `notify.email.ssl_expiring_days` | integer | `7` | No | Largest urgent rung that is e-mailed: 7, 3 or 1 |
| `contact.admin.email` | string | `"webmaster@{fqdn}"` | No | Server-internal recipient (RFC 2142 role mailbox, never public); empty is the same as unset. The first Server Admin's e-mail replaces it on first install. |
| `contact.admin.webhooks_telegram` | string | `""` | No | Telegram webhook URL for admin contact messages |
| `contact.admin.webhooks_discord` | string | `""` | No | Discord webhook URL for admin contact messages |
| `contact.admin.webhooks_slack` | string | `""` | No | Slack webhook URL for admin contact messages |
| `contact.admin.webhooks_generic` | string | `""` | No | Generic webhook URL for admin contact messages |
| `contact.security.email` | string | `"security@{fqdn}"` | No | RFC 2142 standard role mailbox |
| `contact.security.webhooks_telegram` | string | `""` | No | Telegram webhook URL for security contact messages |
| `contact.security.webhooks_discord` | string | `""` | No | Discord webhook URL for security contact messages |
| `contact.security.webhooks_slack` | string | `""` | No | Slack webhook URL for security contact messages |
| `contact.security.webhooks_generic` | string | `""` | No | Generic webhook URL for security contact messages |
| `contact.abuse.email` | string | `""` | No | RFC 2142 standard role mailbox is abuse@{fqdn} — opt in explicitly |
| `contact.abuse.webhooks_telegram` | string | `""` | No | Telegram webhook URL for abuse contact messages |
| `contact.abuse.webhooks_discord` | string | `""` | No | Discord webhook URL for abuse contact messages |
| `contact.abuse.webhooks_slack` | string | `""` | No | Slack webhook URL for abuse contact messages |
| `contact.abuse.webhooks_generic` | string | `""` | No | Generic webhook URL for abuse contact messages |
| `contact.dpo.name` | string | `""` | No | Data protection officer name |
| `contact.dpo.email` | string | `""` | No | Data protection officer e-mail |
| `contact.general.email` | string | `""` | No | General contact e-mail; empty means there is no PUBLIC general address (`{api_contact}` is omitted and the privacy page's DPO fallback shows no address) while delivery to the `general` recipient still goes to `contact.admin.email` ("Resolution Order Per Role") |
| `contact.general.webhooks_telegram` | string | `""` | No | Telegram webhook URL for general contact messages |
| `contact.general.webhooks_discord` | string | `""` | No | Discord webhook URL for general contact messages |
| `contact.general.webhooks_slack` | string | `""` | No | Slack webhook URL for general contact messages |
| `contact.general.webhooks_generic` | string | `""` | No | Generic webhook URL for general contact messages |
| `scheduler.geoip_update.enabled` | boolean | `true` | No | Run the geoip update task |
| `scheduler.geoip_update.schedule` | string | `"0 3 * * 0"` | No | Cron expression or `@every {duration}` |
| `scheduler.geoip_update.retry_on_fail` | boolean | `true` | No | Retry the geoip update task after a failure |
| `scheduler.geoip_update.retry_delay` | duration | `1h` | No | Wait before the retry |
| `scheduler.blocklist_update.enabled` | boolean | `true` | No | Run the blocklist update task |
| `scheduler.blocklist_update.schedule` | string | `"0 4 * * *"` | No | Cron expression or `@every {duration}` |
| `scheduler.blocklist_update.retry_on_fail` | boolean | `true` | No | Retry the blocklist update task after a failure |
| `scheduler.blocklist_update.retry_delay` | duration | `1h` | No | Wait before the retry |
| `scheduler.cve_update.enabled` | boolean | `true` | No | Run the cve update task |
| `scheduler.cve_update.schedule` | string | `"0 5 * * *"` | No | Cron expression or `@every {duration}` |
| `scheduler.cve_update.retry_on_fail` | boolean | `true` | No | Retry the cve update task after a failure |
| `scheduler.cve_update.retry_delay` | duration | `5m` | No | Wait before the retry |
| `scheduler.log_rotation.enabled` | boolean | `true` | No | Run the log rotation task |
| `scheduler.log_rotation.schedule` | string | `"0 0 * * *"` | No | Cron expression or `@every {duration}` |
| `scheduler.session_cleanup.enabled` | boolean | `true` | No | Run the session cleanup task |
| `scheduler.session_cleanup.schedule` | string | `"@every 15m"` | No | Cron expression or `@every {duration}` |
| `scheduler.token_cleanup.enabled` | boolean | `true` | No | Run the token cleanup task |
| `scheduler.token_cleanup.schedule` | string | `"@every 15m"` | No | Cron expression or `@every {duration}` |
| `scheduler.backup_daily.enabled` | boolean | `true` | No | Run the backup daily task |
| `scheduler.backup_daily.schedule` | string | `"0 2 * * *"` | No | Cron expression or `@every {duration}` |
| `scheduler.ssl_renewal.enabled` | boolean | `true` | No | Run the ssl renewal task |
| `scheduler.ssl_renewal.schedule` | string | `"0 3 * * *"` | No | Cron expression or `@every {duration}` |
| `scheduler.healthcheck_self.enabled` | boolean | `true` | No | Run the healthcheck self task |
| `scheduler.healthcheck_self.schedule` | string | `"@every 5m"` | No | Cron expression or `@every {duration}` |
| `scheduler.tor_health.enabled` | boolean | `true` | No | Run the tor health task |
| `scheduler.tor_health.schedule` | string | `"@every 10m"` | No | Cron expression or `@every {duration}` |
| `scheduler.timezone` | string | `America/New_York` | No | Timezone of scheduled tasks |
| `scheduler.catch_up_window` | duration | `1h` | No | Catch-up window |
| `scheduler.cookie_key_rotation.schedule` | string | `"20 3 * * *"` | No | Cron expression or `@every {duration}` |
| `scheduler.update_check.schedule` | string | `"0 6 * * *"` | No | Cron expression or `@every {duration}` |
| `scheduler.update_check.enabled` | boolean | `true` | No | Run the update check task |
| `scheduler.public_ip_refresh.schedule` | string | `"@every 12h"` | No | Cron expression or `@every {duration}` |
| `scheduler.public_ip_refresh.enabled` | boolean | `true` | No | Run the public ip refresh task |
| `scheduler.keyserver_retry.schedule` | string | `"@every 15m"` | No | Cron expression or `@every {duration}` |
| `scheduler.keyserver_retry.enabled` | boolean | `true` | No | Run the keyserver retry task |
| `scheduler.backup_hourly.schedule` | string | `"@hourly"` | No | Cron expression or `@every {duration}` |
| `scheduler.backup_hourly.enabled` | boolean | `false` | No | Run the backup hourly task |
| `scheduler.custom_domain_verification.enabled` | boolean | `true` | No | Run the custom domain verification task |
| `scheduler.custom_domain_verification.schedule` | string | `"*/15 * * * *"` | No | Cron expression or `@every {duration}` |
| `scheduler.custom_domain_ssl_renewal.enabled` | boolean | `true` | No | Run the custom domain ssl renewal task |
| `scheduler.custom_domain_ssl_renewal.schedule` | string | `"0 4 * * *"` | No | Cron expression or `@every {duration}` |
| `scheduler.custom_domain_cleanup.enabled` | boolean | `true` | No | Run the custom domain cleanup task |
| `scheduler.custom_domain_cleanup.schedule` | string | `"0 5 * * *"` | No | Cron expression or `@every {duration}` |
| `scheduler.database_check.enabled` | boolean | `true` | No | Run the database check task |
| `scheduler.database_check.schedule` | string | `"@every 1m"` | No | Cron expression or `@every {duration}` |
| `scheduler.disk_check.enabled` | boolean | `true` | No | Run the disk check task |
| `scheduler.disk_check.schedule` | string | `"@every 5m"` | No | Cron expression or `@every {duration}` |
| `scheduler.security_cleanup.enabled` | boolean | `true` | No | Run the security cleanup task |
| `scheduler.security_cleanup.schedule` | string | `"30 3 * * *"` | No | Cron expression or `@every {duration}` |
| `scheduler.ip_block_cleanup.enabled` | boolean | `true` | No | Run the ip block cleanup task |
| `scheduler.ip_block_cleanup.schedule` | string | `"@every 1m"` | No | Cron expression or `@every {duration}` |
| `scheduler.health_probe.enabled` | boolean | `true` | No | Run the health probe task |
| `scheduler.health_probe.schedule` | string | `"@every 30s"` | No | Cron expression or `@every {duration}` |
| `scheduler.i2p_health.enabled` | boolean | `true` | No | Run the i2p health task |
| `scheduler.i2p_health.schedule` | string | `"@every 10m"` | No | Cron expression or `@every {duration}` |
| `scheduler.privacy_request_worker.enabled` | boolean | `true` | No | Run the privacy request worker task |
| `scheduler.privacy_request_worker.schedule` | string | `"@every 1m"` | No | Cron expression or `@every {duration}` |
| `scheduler.privacy_request_cleanup.enabled` | boolean | `true` | No | Run the privacy request cleanup task |
| `scheduler.privacy_request_cleanup.schedule` | string | `"45 3 * * *"` | No | Cron expression or `@every {duration}` |
| `scheduler.cluster_heartbeat.enabled` | boolean | `true` | No | Run the cluster heartbeat task (cluster mode only) |
| `scheduler.cluster_heartbeat.schedule` | string | `"@every 30s"` | No | Cron expression or `@every {duration}` |
| `scheduler.cluster_prune.enabled` | boolean | `true` | No | Run the cluster prune task (cluster mode only) |
| `scheduler.cluster_prune.schedule` | string | `"@every 1m"` | No | Cron expression or `@every {duration}` |
| `scheduler.saml_cert_rotation.enabled` | boolean | `true` | No | Run the saml cert rotation task (only with a SAML provider) |
| `scheduler.saml_cert_rotation.schedule` | string | `"30 3 * * *"` | No | Cron expression or `@every {duration}` |
| `maintenance.self_healing.retry_interval` | duration | `30s` | No | Time between recovery attempts |
| `maintenance.self_healing.max_attempts` | integer | `0` | No | Attempts before giving up; 0 = unlimited |
| `maintenance.cleanup.disk_threshold` | integer | `90` | No | Start cleanup above this used-disk percent |
| `maintenance.cleanup.log_retention_days` | integer | `7` | No | Days of logs kept by cleanup |
| `maintenance.notify.on_enter` | boolean | `true` | No | Email when maintenance mode starts (the `maintenance_entered` template, to `contact.admin.email`; needs email configured) |
| `maintenance.notify.on_exit` | boolean | `true` | No | The one switch of the `maintenance_recovered` email, sent to `contact.admin.email` when the server leaves maintenance mode (needs email configured); it gates no other notification, and the `server.maintenance_exited` audit event is written either way |
| `backup.dir` | path | `{backup_dir}` | Yes | Backup directory (`--backup`, then `BACKUP_DIR`, then this key) |
| `backup.encryption.enabled` | boolean | `false` | No | Derived and read-only: `true` exactly when a backup password is set, so it is `false` until the operator sets one (the password is optional) |
| `backup.retention.max_backups` | integer | `1` | No | Most backups kept (1-365) |
| `backup.retention.keep_weekly` | integer | `0` | No | Weekly backups kept (0-52) |
| `backup.retention.keep_monthly` | integer | `0` | No | Monthly backups kept (0-12) |
| `backup.retention.keep_yearly` | integer | `0` | No | Yearly backups kept (0-10) |
| `backup.retention.max_total_size` | string | `"10%"` | No | Hard cap on the total size of all backups |
| `backup.encryption.password` | string | `""` | No | Backup encryption password (secret); setting it turns encryption on |
| `cli.binary_download.dir` | path | `{data_dir}/cli` | Yes | Directory holding the release files the server distributes (a directory: a change needs a restart) |
| `cli.binary_download.require_auth` | boolean | `false` | No | `true`: the CLI binary download needs an `Authorization: Bearer` token; `false`: it is public |
| `update.branch` | string | `stable` | No | Release channel |
| `update.auto_install` | boolean | `false` | No | Install updates the update check finds (false: notify only) |
| `update.defer_days` | integer | `0` | No | Adopt a release only after it is this many days old (0-365) |
| `update.cli_min_version` | string | `""` | No | Lowest CLI version the server accepts; empty = no minimum |
| `update.agent_min_version` | string | `""` | No | Lowest agent version the server accepts; empty = no minimum |
| `tor.enabled` | boolean | `true` | No | Truthy or falsy: start the hidden service when the `tor` binary exists; false never starts Tor |
| `tor.contact_email` | string | `""` | No | E-mail shown on Tor responses; empty = none |
| `tor.binary` | string | `""` | No | Path to Tor binary (auto-detected if empty) Leave empty for auto-detection (recommended) |
| `tor.expose` | boolean | `false` | No | Publish the `.onion` address in `/api/autodiscover` |
| `tor.use_network` | boolean | `false` | No | Send outbound requests through Tor |
| `tor.allow_user_preference` | boolean | `true` | No | Allow users to set their own Tor network preference |
| `i2p.enabled` | boolean | `false` | No | Truthy or falsy; the default is true in an application container and false elsewhere |
| `i2p.expose` | boolean | `false` | No | Publish the `.b32.i2p` address in `/api/autodiscover` |
| `i2p.binary` | string | `""` | No | Path of `i2pd`; empty = detect |
| `i2p.sam_address` | string | `""` | No | External SAM bridge `host:port`, used only when no `i2pd` binary exists |
| `geoip.deny_countries` | list | `[]` | No | Block these ISO country codes |
| `geoip.allow_countries` | list | `[]` | No | Allow only these ISO country codes (wins over deny) |
| `geoip.unknown_behavior` | string | `allow` | No | `allow` or `block` for a request whose successful lookup finds no country (`UNKNOWN`); independent of the country allowlist, so `allow` keeps those requests unrestricted even when an allowlist is set |
| `geoip.tor_behavior` | string | `allow` | No | `allow` or `block` for Tor requests: the requests classified by "Tor Request Detection" (the `Host` matches `tor.onion_address`); no exit-node list is used |
| `geoip.content_restrictions` | map | `{}` | No | Map of ISO country code to restricted content IDs |
| `geoip.presets` | map | `{}` | No | Named country lists reused in allow and deny |
| `privacy.data.sold` | boolean | `false` | No | Declare that user data is sold (true selects the sale notice) |
| `privacy.data.stored_on_server` | boolean | `true` | No | Where is user data stored? All data on this server (not third-party cloud) |
| `privacy.data.sharing` | list | `[{condition: analytics, when: "Tracking configured (tracking.type set) AND user consents", data: "Page views, browser type, country; the provider also receives the visitor's IP address, because the visitor's browser contacts it"}, {condition: email, when: "SMTP configured for sending emails", data: "Email address, message content"}, {condition: user_initiated, when: "User explicitly shares content (social buttons, exports)", data: "Whatever user chooses to share"}]` | No | When data MAY be shared with third parties |
| `privacy.retention.period` | string | `"Account data is retained while your account is active. Upon account deletion, all personal data is permanently deleted within 30 days. Anonymized analytics data may be retained for up to 12 months."` | No | How long user data is kept (shown on privacy page) |
| `privacy.retention.export_available` | boolean | `true` | No | Can users export their data? |
| `privacy.retention.deletion_available` | boolean | `true` | No | Can users delete their account? |
| `privacy.consent.show_until_acknowledged` | boolean | `true` | No | Show the banner until the visitor acts |
| `privacy.consent.message` | string | `"In accordance with the EU GDPR law this message is being displayed. We use cookies for essential site functionality and, with your consent, for preferences and analytics. Your data is stored on our servers and is never sold."` | No | Non-essential cookies and tracking are OPT-IN |
| `privacy.consent.message_if_sold` | string | `"In accordance with the EU GDPR law this message is being displayed. We use cookies for essential site functionality and, with your consent, for preferences and analytics. Your data may be shared with or sold to third parties as described in our Privacy Policy."` | No | Banner message when `privacy.data.sold` is `true` (dynamic) |
| `privacy.consent.policy_text` | string | `"Privacy Policy"` | No | Privacy policy link |
| `privacy.consent.policy_url` | string | `"/server/privacy"` | No | Privacy policy URL |
| `privacy.consent.policy_version` | string | `"1"` | No | Policy version recorded with every consent event |
| `privacy.consent.buttons_decline` | string | `"Decline"` | No | Decline button text |
| `privacy.consent.buttons_accept` | string | `"I Agree"` | No | Accept button text |
| `privacy.consent.show_preferences` | boolean | `true` | No | Show "Manage Preferences" link for granular control |
| `privacy.consent.preferences_text` | string | `"Manage Preferences"` | No | Preferences link text |
| `privacy.cookies.preferences_enabled` | boolean | `true` | No | Offer the preferences cookie category |
| `privacy.cookies.analytics_enabled` | boolean | `true` | No | Offer the analytics cookie category |
| `privacy.third_party.services` | list | `[]` | No | Third-party services declared to visitors (list) |
| `compliance.gdpr` | boolean | `false` | No | All disabled by default - enable individually |
| `compliance.ccpa` | boolean | `false` | No | Declare CCPA compliance |
| `compliance.hipaa` | boolean | `false` | No | Declare HIPAA compliance |
| `compliance.soc2` | boolean | `false` | No | Declare SOC2 compliance |
| `compliance.pci_dss` | boolean | `false` | No | Declare PCI_DSS compliance |
| `compliance.iso27001` | boolean | `false` | No | Declare ISO27001 compliance |
| `compliance.fedramp` | boolean | `false` | No | Declare FEDRAMP compliance |
| `compliance.lgpd` | boolean | `false` | No | Declare LGPD compliance |
| `compliance.pipeda` | boolean | `false` | No | Declare PIPEDA compliance |
| `compliance.appi` | boolean | `false` | No | Declare APPI compliance |
| `compliance.pdpa` | boolean | `false` | No | Declare PDPA compliance |
| `tracking.type` | string | `""` | No | `google`, `matomo`, `piwik`, `owa`, `fathom`, `plausible`, `umami`, `simple`, `cloudflare` or `none` |
| `tracking.id` | string | `""` | No | Tracking/Site ID (format depends on type) |
| `tracking.url` | string | `""` | No | Self-hosted analytics URL (required for matomo, piwik, owa, umami) |
| `third_party.maps.enabled` | boolean | `false` | No | The project's source sets the default |
| `third_party.maps.provider` | string | `openstreetmap` | No | openstreetmap or custom |
| `third_party.maps.tile_url` | string | `"https://tile.openstreetmap.org/{z}/{x}/{y}.png"` | No | Map tile URL template |
| `third_party.maps.attribution` | string | `"© OpenStreetMap contributors"` | No | Map attribution text |
| `third_party.maps.proxy` | boolean | `false` | No | `true`: the server fetches the tiles and no browser contacts the provider (required for Tor and I2P visitors) |
| `third_party.maps.geocoder_url` | string | `"https://nominatim.openstreetmap.org"` | No | Geocoder URL |
| `branding.title` | string | `{app_name}` | No | The application name shown everywhere (brand, page titles, About, email `{app_name}`): the IDEA.md project variable `app_name` (the display name, for example `Jokes API`; `project_name` when `app_name` is absent), never the lowercase slug unless that is the display name; setting the key overrides it |
| `branding.tagline` | string | `""` | No | Short slogan: one string, or a map of language tag to string |
| `branding.description` | string | `""` | No | Longer description for page metadata (meta and OpenGraph description, manifest, `llms.txt`, health); it never replaces the visible About content, which comes from IDEA.md |
| `branding.favicon` | string | `""` | No | https URL, data |
| `branding.logo` | string | `""` | No | https URL, data |
| `branding.content.{name}.format` | string | `md` | No | `md` (default), `html` or `txt`; `header` and `footer` are `html` only. `{name}` is `header`, `about`, `privacy`, `terms` or `footer` ("Page Content") |
| `branding.content.{name}.body` | string | (empty) | No | One string for every language, or a map from language code to string with an optional `default` key (`{ default: ..., fr: ... }`); empty or absent means no entry: the built-in content alone |
| `seo.keywords` | list | `[]` | No | Meta keywords (list) |
| `seo.author` | string | `""` | No | Author/organization name |
| `seo.og_image` | string | `""` | No | OpenGraph image URL for social sharing |
| `seo.twitter_handle` | string | `""` | No | Twitter @handle for cards |
| `seo.title_separator` | string | `" - "` | No | Separator between the title and the tagline in <title> |
| `seo.meta_tags` | map | `{}` | No | Extra <meta name="..." content="..."> tags |
| `seo.canonical` | string | `""` | No | Absolute https URL that replaces the request origin in canonical and og:url links |
| `seo.noindex` | boolean | `false` | No | true = every page is marked noindex,nofollow (a private instance) |
| `seo.opengraph.enabled` | boolean | `true` | No | false = no og:* tags |
| `seo.opengraph.type` | string | `website` | No | og:type |
| `seo.opengraph.site_name` | string | `""` | No | og:site_name |
| `seo.twitter.enabled` | boolean | `true` | No | false = no twitter:* tags |
| `seo.twitter.card` | string | `summary_large_image` | No | summary or summary_large_image |
| `seo.twitter.creator` | string | `""` | No | @handle of the content creator |
| `seo.verification.google` | string | `""` | No | Google Search Console verification code |
| `seo.verification.bing` | string | `""` | No | Bing Webmaster Tools |
| `seo.verification.yandex` | string | `""` | No | Yandex Webmaster |
| `seo.verification.baidu` | string | `""` | No | Baidu Webmaster |
| `seo.verification.pinterest` | string | `""` | No | Pinterest verification |
| `seo.verification.facebook` | string | `""` | No | Facebook domain verification |
| `seo.verification.custom` | list | `[]` | No | Custom meta tags (see below) |
| `seo.sitemap.max_urls` | integer | `50000` | No | Sitemap protocol limit |
| `seo.sitemap.include_images` | boolean | `false` | No | Add <image:image> entries for each page's images (see "Sitemap images") |
| `seo.feed.max_items` | integer | `50` | No | Entries per feed |
| `seo.feed.title` | string | `""` | No | Channel/feed title |
| `page.contact.enabled` | boolean | `true` | No | Enable the report form (security, abuse, DMCA, privacy) |
| `page.contact.captcha` | string | `simple` | No | Captcha type: `simple`, `recaptcha` or `hcaptcha` |
| `page.contact.captcha_site_key` | string | `""` | No | Provider keys, required only for recaptcha and hcaptcha (ignored for simple) |
| `page.contact.captcha_secret_key` | string | `""` | No | Captcha secret (secret) |
| `page.contact.success_message` | string | `"Thank you for your message. We'll respond soon."` | No | Success message after form submission |
| `page.help.content` | string | `""` | No | Help page content (markdown supported) Project-specific - must be defined per application |
| `page.help.mcp` | string | `""` | No | MCP help section (#project), appended after the base MCP help sections |
| `i18n.default_language` | string | `en` | No | Language used when the visitor has no preference |
| `i18n.available_languages` | list | `[en, es, fr, de, it, ar]` | No | Languages offered in the language picker (enabled languages); the shown default is the required minimum, and every extra locale the project embeds and registers is added to it |
| `features.custom_domains.max_domains_per_user` | integer | `5` | No | Domains per user (0 = unlimited) |
| `features.custom_domains.max_domains_per_org` | integer | `20` | No | Domains per organization (0 = unlimited) |
| `features.custom_domains.require_ssl` | boolean | `true` | No | Require TLS on every custom domain |
| `features.custom_domains.allow_apex` | boolean | `true` | No | Allow apex domains |
| `features.custom_domains.allow_subdomain` | boolean | `true` | No | Allow subdomains |
| `features.custom_domains.allow_wildcard` | boolean | `false` | No | Allow wildcard domains |
| `features.custom_domains.verification_ttl` | duration | `24h` | No | Verification token lifetime |
| `features.custom_domains.reserved` | list | `["localhost", "*.local", "*.test", "*.example", "*.invalid"]` | No | Domains that cannot be used (list) |
| `features.custom_domains.blocked_patterns` | list | `- ".*\\.(gov\ | No | mil\ \| edu)$"` \| Domain regexes that cannot be used (list) |
| `debug.log_queries` | boolean | `true` | No | Log SQL queries in debug mode |
| `debug.log_cache` | boolean | `true` | No | Log cache operations in debug mode |
| `debug.log_bodies` | boolean | `false` | No | Log request and response bodies in debug mode |
| `debug.max_body_log_size` | size | `10KB` | No | Largest body logged |
| `debug.runtime_endpoints` | boolean | `true` | No | Serve runtime endpoints in debug mode |
| `debug.profiling` | boolean | `true` | No | Serve the profiling endpoints (flamegraph, tokio-console) in debug mode |
| `healthz.root.enabled` | boolean | `false` | No | Also mount `/healthz` on the same handler as `/server/healthz` |
| `cluster.prune_after` | duration | `1h` | No | Remove a node with no heartbeat for this long; 0 = never |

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


### External identity provider keys

These provider-level settings are nested under each named entry in
auth.oidc.providers, auth.ldap.providers, or auth.saml.providers. They are
live-reloadable (Restart: No). Required values have no default. Empty secrets
are unset and must be supplied before that provider can authenticate.

#### OIDC provider

| Key | Type | Default | Restart | Meaning |
|-----|------|---------|:-------:|---------|
| name | string | Not defined in AI.md | No | Provider name used to identify the provider. |
| display_name | string | Not defined in AI.md | No | Name shown on login UI. |
| enabled | boolean | true | No | Provider switch; the family switch must also be enabled. |
| issuer | string | Not defined in AI.md | No | Issuer URL used for discovery and token validation. |
| client_id | string | Not defined in AI.md | No | OAuth client identifier. |
| client_secret | secret string | Not defined in AI.md | No | OAuth client credential; store only in secrets.yml. |
| scopes | list of strings | Not defined in AI.md | No | OAuth scopes requested. The example includes openid, profile, email, and groups; AI.md does not define whether that example is the default. |
| auto_register | boolean | false | No | Permit automatic account provisioning. |
| claims_mapping.username | string | Not defined in AI.md | No | Claim mapped to username. |
| claims_mapping.email | string | Not defined in AI.md | No | Claim mapped to email. |
| claims_mapping.name | string | Not defined in AI.md | No | Claim mapped to display name. |
| claims_mapping.groups | string | Not defined in AI.md | No | Claim mapped to group memberships. |
| username_resolution.mode | string | prompt_on_first_login | No | prompt_on_first_login or reject_if_conflict; all new accounts complete confirmation. |
| username_resolution.allow_custom_on_first_login | boolean | true | No | Allow the user to edit the proposed username during confirmation. |
| admin_groups | list of strings | Not defined in AI.md | No | External groups that grant server-admin access. |
| role_mapping | map of string to lists of strings | Not defined in AI.md | No | External groups mapped to regular-user roles. |
| pkce | boolean | true | No | Require PKCE with S256 for Authorization Code flow. |
| use_state | boolean | true | No | Require OAuth state validation. |
| use_nonce | boolean | true | No | Require OIDC nonce validation. |
| discovery_cache_ttl | duration | 1h | No | Discovery and JWKS refresh interval. |
| clock_skew | duration | Not defined in AI.md | No | Allowed ID-token clock skew. |
| token_refresh_interval | duration | 15m | No | Refresh cadence for long-lived sessions; 0 disables refresh. |
| rp_initiated_logout | boolean | true | No | End the IdP session on local logout when discovery advertises the endpoint. |
| backchannel_logout | boolean | false | No | Enable the OIDC Back-Channel Logout receiver. |
| revoke_sessions_on_delete | boolean | true | No | Revoke this provider's active sessions when it is deleted. |

AI.md does not define whether name, display_name, issuer, client_id, or
client_secret is required or what default applies. It also does not define the
scopes default; the example's list is not labeled as a default.

#### LDAP provider

| Key | Type | Default | Restart | Meaning |
|-----|------|---------|:-------:|---------|
| name | string | Not defined in AI.md | No | Provider name used to identify the provider. |
| display_name | string | Not defined in AI.md | No | Name shown on login UI. |
| enabled | boolean | true | No | Provider switch; the family switch must also be enabled. |
| server | string | Not defined in AI.md | No | Directory server address; examples use ldap:// or ldaps:// URLs. |
| bind_dn | string | Not defined in AI.md | No | Service-account distinguished name. |
| bind_password | secret string | Not defined in AI.md | No | Service-account credential; store only in secrets.yml. |
| base_dn | string | Not defined in AI.md | No | Search base distinguished name. |
| user_filter | string | Not defined in AI.md | No | Filter used to find a user. |
| auto_register | boolean | false | No | Permit automatic account provisioning. |
| attributes.username | string | Not defined in AI.md | No | Attribute mapped to username. |
| attributes.email | string | Not defined in AI.md | No | Attribute mapped to email. |
| attributes.name | string | Not defined in AI.md | No | Attribute mapped to display name. |
| attributes.groups | string | Not defined in AI.md | No | Attribute mapped to groups. |
| attributes.unique_id | string | empty | No | The immutable per-entry identifier; empty is detected once per provider from RootDSE, and an explicit value always wins. |
| username_resolution.mode | string | prompt_on_first_login | No | prompt_on_first_login or reject_if_conflict; all new accounts complete confirmation. |
| username_resolution.allow_custom_on_first_login | boolean | true | No | Allow editing the proposed username. |
| admin_groups | list of strings | Not defined in AI.md | No | Directory groups that grant server-admin access. |
| role_mapping | map of string to lists of strings | Not defined in AI.md | No | Directory groups mapped to regular-user roles. |
| tls_mode | string | Not defined in AI.md | No | Transport mode: ldaps, starttls, or none. |
| tls_verify | boolean | Not defined in AI.md | No | Verify the directory server certificate. |
| connect_timeout | duration | Not defined in AI.md | No | Connection timeout. |
| request_timeout | duration | Not defined in AI.md | No | Bind/search request timeout. |
| pool.max_conns | integer | Not defined in AI.md | No | Maximum service-account connections. |
| pool.max_idle | integer | Not defined in AI.md | No | Maximum idle pooled connections. |
| pool.reconnect | boolean | Not defined in AI.md | No | Reconnect after connection failure. |
| failover_servers | list of strings | Not defined in AI.md | No | Directory servers tried in order after failure. |
| follow_referrals | boolean | Not defined in AI.md | No | Chase directory referrals. |
| page_size | integer | Not defined in AI.md | No | Page size for large LDAP search results. |
| nested_groups | boolean | Not defined in AI.md | No | Resolve nested group membership. |
| bind_failure_backoff | duration | Not defined in AI.md | No | Service-account bind-failure backoff window. |

AI.md does not specify whether name, display_name, server, bind_dn, or base_dn
is required. It gives examples for the server address but no URL type contract.

#### SAML provider

| Key | Type | Default | Restart | Meaning |
|-----|------|---------|:-------:|---------|
| name | string | Not defined in AI.md | No | Provider name used in SAML routes. |
| display_name | string | Not defined in AI.md | No | Name shown on login UI. |
| enabled | boolean | true | No | Provider switch; the family switch must also be enabled. |
| idp_metadata_url | string | Not defined in AI.md | No | IdP metadata document URL. |
| idp_metadata_xml | XML string | Not defined in AI.md | No | Inline IdP metadata alternative. |
| sp_entity_id | string | Derived from startup URL | No | SP identity advertised to the IdP; AI.md describes the default as derived from startup URL and fixed. |
| acs_url | string | Derived from startup URL | No | Assertion Consumer Service URL; AI.md describes the default as derived from startup URL and fixed. |
| sign_requests | boolean | Not defined in AI.md | No | Sign AuthnRequest and LogoutRequest with the SP key. |
| clock_skew | duration | Not defined in AI.md | No | Allowed assertion clock skew. |
| auto_register | boolean | false | No | Permit automatic account provisioning. |
| attribute_mapping.username | string | Not defined in AI.md | No | Assertion attribute mapped to username. |
| attribute_mapping.email | string | Not defined in AI.md | No | Assertion attribute mapped to email. |
| attribute_mapping.name | string | Not defined in AI.md | No | Assertion attribute mapped to display name. |
| attribute_mapping.groups | string | Not defined in AI.md | No | Assertion attribute mapped to group memberships. |
| attribute_mapping.external_id | string | empty | No | Stable external identifier attribute; empty uses persistent NameID. |
| username_resolution.mode | string | prompt_on_first_login | No | prompt_on_first_login or reject_if_conflict. |
| username_resolution.allow_custom_on_first_login | boolean | true | No | Allow editing the proposed username. |
| admin_groups | list of strings | Not defined in AI.md | No | Assertion group values that grant server-admin access. |
| role_mapping | map of string to lists of strings | Not defined in AI.md | No | Assertion group values mapped to regular-user roles. |
| nameid_format | string | urn:oasis:names:tc:SAML:2.0:nameid-format:persistent | No | Requested NameID format. |
| auto_generate_cert | boolean | true | No | Generate and rotate an SP keypair when enabled. |
| sp_cert_path | path string | empty | No | Operator-supplied certificate path when auto-generation is disabled. |
| sp_key_path | path string | empty | No | Operator-supplied private-key path when auto-generation is disabled. |
| cert_expiry_days | integer | 3650 | No | Generated certificate validity; ignored for operator-managed certificates. |
| slo_enabled | boolean | Not defined in AI.md | No | Enable Single Logout. |
| idp_slo_url | URL string | Not defined in AI.md | No | IdP Single Logout endpoint. |
| allow_idp_initiated | boolean | false | No | Accept unsolicited IdP-initiated responses. |

AI.md does not define whether provider name, display_name, metadata URL/XML,
attribute mappings, or idp_slo_url are required, nor their defaults; sample
values are not presented as defaults. The generated SAML
private-key fields sp_private_key_pem and sp_private_key_pem_next are secrets
stored in secrets.yml. Generated certificate and rotation-state fields are
server-managed configuration, not operator inputs. AI.md specifies their
storage and lifecycle but does not give every generated field a
type/default/reload contract.
