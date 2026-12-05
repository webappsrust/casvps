# Browser and administrator guide

The browser interface is served from `/`. The landing page links to login,
help, API documentation, and workload views. The server health page is
`/server/healthz`; the Swagger interface is `/server/docs/swagger`.

## Workload pages

| Page | Purpose |
|------|---------|
| `/vms` | Inspect and operate virtual machines. |
| `/containers` | Inspect and operate containers. |
| `/storage` | Review storage resources. |
| `/server/{admin_path}` | Server administration dashboard. |
| `/server/{admin_path}/networks` | Review virtual networks. |
| `/server/{admin_path}/monitoring` | Review host and workload health. |
| `/server/{admin_path}/system` | Review host status and installation settings. |
| `/server/{admin_path}/users` | Manage resource-user accounts and access. |
| `/server/{admin_path}/nodes` | Review cluster node membership and health. |
| `/server/{admin_path}/tokens` | Manage API credentials. |
| `/server/{admin_path}/certificates` | Review certificates and renewal state. |
| `/server/{admin_path}/backup-jobs` | Manage scheduled backup jobs. |
| `/server/{admin_path}/compliance` | Review supported compliance profiles. |
| `/server/{admin_path}/audit-logs` | Search administrative and workload events. |
| `/server/{admin_path}/security/events` | Review security findings. |

The admin path is configurable. Obtain its value from the server configuration;
do not assume the default path when constructing links.

Administrative and resource actions require the appropriate server identity
and authorization. Resource users may only operate on workloads assigned to
them; host-wide controls are reserved for server administrators.
