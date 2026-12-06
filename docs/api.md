# API Reference

CasVPS exposes a versioned REST API, public discovery and health endpoints, and
a documented Proxmox VE compatibility surface. The versioned API defaults to
`v1`; use the version advertised by the running server's autodiscovery
response.

## Base paths

| Surface | Path | Purpose |
|---------|------|---------|
| Versioned REST API | `/api/{api_version}` | CasVPS resource and administration APIs. |
| Proxmox compatibility | `/api2/json` | The documented compatibility operations for existing clients. |
| JSON health | `/api/{api_version}/server/healthz` | Machine-readable public health status. |
| API discovery | `/api/autodiscover` | API version and server connection metadata. |
| Swagger UI | `/server/docs/swagger` | Interactive REST API reference. |
| GraphQL UI | `/server/docs/graphql` | Interactive GraphQL reference where enabled. |
| Public health page | `/server/healthz` | Human-readable server status. |

Use relative API paths in integrations. Do not derive a server URL from project
metadata; replace `YOUR_SERVER` in examples with the address supplied by the
operator.

## Authentication and responses

Versioned resource and administrative routes require a bearer token with the
needed scope and role. Resource ownership is checked for every resource ID.
The public health and discovery routes are unauthenticated. The Proxmox
compatibility API uses its documented ticket and CSRF-token exchange. Browser
forms use session authentication and CSRF-protected HTML POSTs; they do not
call bearer-only API handlers.

Successful JSON responses use the standard success envelope. Errors include a
stable code, a user-facing message, and structured details where appropriate.
Do not log or publish access tokens, passwords, or private keys.

## CasVPS route inventory

The table below lists the project API contract, including authentication,
operation purpose, and request/response summary.

| Method | Path | Auth | Purpose | Request / response summary |
|--------|------|------|---------|----------------------------|
| GET | /api/{api_version}/server/{admin_path}/system/status | Server administrator | Read host and workload summary. | No body; returns version, uptime, node/workload counts, resource use, and network state. |
| GET | /api/{api_version}/server/{admin_path}/system/config | Server administrator | Read system settings. | No body; returns current system settings. |
| PUT | /api/{api_version}/server/{admin_path}/system/config | Server administrator | Change system settings. | Settings document; returns the resulting settings or operation result. |
| GET | /api/{api_version}/server/{admin_path}/users | Server administrator | List managed accounts. | No body; returns account identity, role, enabled state, and creation time. |
| POST | /api/{api_version}/server/{admin_path}/users | Server administrator | Create a managed account. | Username, optional email, role, and initial credential; returns account summary. |
| GET | /api/{api_version}/server/{admin_path}/users/{user_id} | Server administrator | Read an account. | User ID; returns account summary. |
| PUT | /api/{api_version}/server/{admin_path}/users/{user_id} | Server administrator | Change account settings or permissions. | User ID and changed account fields; returns updated account summary. |
| DELETE | /api/{api_version}/server/{admin_path}/users/{user_id} | Server administrator | Remove an account. | User ID; returns operation result. |
| GET | /api/{api_version}/server/{admin_path}/nodes | Server administrator | List cluster nodes. | No body; returns node identity, address, role, health, and join time. |
| DELETE | /api/{api_version}/server/{admin_path}/nodes/{node_id} | Server administrator | Remove a cluster node. | Node ID; returns operation result. |
| GET | /api/{api_version}/server/{admin_path}/tokens | Server administrator | List managed API tokens. | No body; returns token owner, scopes, creation, and expiry metadata. |
| POST | /api/{api_version}/server/{admin_path}/tokens | Server administrator | Create an API token. | Name, scopes, optional lifetime; returns token and metadata. |
| DELETE | /api/{api_version}/server/{admin_path}/tokens/{token_id} | Server administrator | Revoke an API token. | Token ID; returns operation result. |
| GET | /api/{api_version}/server/{admin_path}/certificates | Server administrator | List managed certificates. | No body; returns certificate identity, type, expiry, and renewal state. |
| POST | /api/{api_version}/server/{admin_path}/certificates | Server administrator | Request or register a certificate. | Domain, certificate type, renewal preference; returns certificate summary. |
| DELETE | /api/{api_version}/server/{admin_path}/certificates/{cert_id} | Server administrator | Remove a managed certificate. | Certificate ID; returns operation result. |
| GET | /api/{api_version}/server/{admin_path}/backup-jobs | Server administrator | List scheduled backup jobs. | No body; returns job name, schedule, source, destination, and enabled state. |
| POST | /api/{api_version}/server/{admin_path}/backup-jobs | Server administrator | Create a scheduled backup job. | Name, schedule, source type and ID, destination; returns job summary. |
| PUT | /api/{api_version}/server/{admin_path}/backup-jobs/{job_id} | Server administrator | Update a scheduled backup job. | Job ID and changed job fields; returns updated job summary. |
| DELETE | /api/{api_version}/server/{admin_path}/backup-jobs/{job_id} | Server administrator | Delete a scheduled backup job. | Job ID; returns operation result. |
| GET | /api/{api_version}/server/{admin_path}/compliance | Server administrator | Read compliance profile state. | No body; returns profile status and enabled state. |
| PUT | /api/{api_version}/server/{admin_path}/compliance/{type} | Server administrator | Change a compliance profile. | Profile type and settings; returns resulting profile state. |
| GET | /api/{api_version}/server/{admin_path}/audit-logs | Server administrator | Search administrative audit history. | Optional time range, user, action, and result limit; returns matching audit events. |
| GET | /api/{api_version}/server/{admin_path}/security/events | Server administrator | Review security events. | No body; returns security event summaries. |
| GET | /api/{api_version}/vms | Authorized resource user or administrator | List visible virtual machines. | Optional filters; returns VM identity, state, allocation, placement, and creation time. |
| POST | /api/{api_version}/vms | Authorized user or administrator | Create a virtual machine. | Name, memory, CPU count, disk size, and OS type; returns VM summary. |
| GET | /api/{api_version}/vms/{vm_id} | Authorized resource user or administrator | Read a virtual machine. | VM ID; returns VM configuration and status. |
| PUT | /api/{api_version}/vms/{vm_id} | Authorized resource user or administrator | Update permitted VM settings. | VM ID and changed settings; returns updated VM summary. |
| DELETE | /api/{api_version}/vms/{vm_id} | Authorized resource user or administrator | Delete a virtual machine. | VM ID; returns operation result. |
| GET | /api/{api_version}/vms/{vm_id}/status | Authorized resource user or administrator | Read VM lifecycle status. | VM ID; returns current state. |
| GET | /api/{api_version}/vms/{vm_id}/snapshots | Authorized resource user or administrator | List VM snapshots. | VM ID; returns snapshot summaries. |
| POST | /api/{api_version}/vms/{vm_id}/snapshots | Authorized resource user or administrator | Create a VM snapshot. | VM ID and snapshot options; returns snapshot summary. |
| POST | /api/{api_version}/vms/{vm_id}/migrations | Server administrator | Request migration of a VM to another node. | Destination node and migration options; returns migration operation summary. |
| POST | /api/{api_version}/vm-operations | Authorized resource user or administrator | Request a VM lifecycle operation. | VM ID and action (start, stop, or restart); returns operation summary and resulting state. |
| GET | /api/{api_version}/containers | Authorized resource user or administrator | List visible containers. | Optional filters; returns container summaries. |
| POST | /api/{api_version}/containers | Authorized user or administrator | Create a container. | Container configuration; returns container summary. |
| GET | /api/{api_version}/containers/{container_id} | Authorized resource user or administrator | Read a container. | Container ID; returns container configuration and state. |
| PUT | /api/{api_version}/containers/{container_id} | Authorized resource user or administrator | Update permitted container settings. | Container ID and changed settings; returns updated summary. |
| DELETE | /api/{api_version}/containers/{container_id} | Authorized resource user or administrator | Delete a container. | Container ID; returns operation result. |
| POST | /api/{api_version}/container-operations | Authorized resource user or administrator | Request a container lifecycle operation. | Container ID and action (start, stop, or restart); returns operation summary and resulting state. |
| GET | /api/{api_version}/networks | Server administrator | List virtual networks. | No body; returns network summaries. |
| POST | /api/{api_version}/networks | Server administrator | Create a virtual network. | Network configuration; returns network summary. |
| GET | /api/{api_version}/networks/{network_id} | Server administrator | Read a virtual network. | Network ID; returns network configuration and status. |
| PUT | /api/{api_version}/networks/{network_id} | Server administrator | Update a virtual network. | Network ID and changed settings; returns updated network summary. |
| DELETE | /api/{api_version}/networks/{network_id} | Server administrator | Delete a virtual network. | Network ID; returns operation result. |
| GET | /api/{api_version}/storage/pools | Server administrator | List storage pools. | No body; returns pool summaries and capacity. |
| POST | /api/{api_version}/storage/pools | Server administrator | Create a storage pool. | Pool configuration; returns pool summary. |
| GET | /api/{api_version}/storage/pools/{pool_id} | Server administrator | Read a storage pool. | Pool ID; returns pool configuration and capacity. |
| DELETE | /api/{api_version}/storage/pools/{pool_id} | Server administrator | Delete a storage pool. | Pool ID; returns operation result. |
| GET | /api/{api_version}/storage/volumes | Authorized resource user or administrator | List visible storage volumes. | Optional filters; returns volume summaries. |
| POST | /api/{api_version}/storage/volumes | Authorized user or administrator | Create a storage volume. | Volume configuration; returns volume summary. |
| GET | /api/{api_version}/storage/volumes/{volume_id} | Authorized resource user or administrator | Read a storage volume. | Volume ID; returns volume details and status. |
| DELETE | /api/{api_version}/storage/volumes/{volume_id} | Authorized resource user or administrator | Delete an authorized storage volume. | Volume ID; returns operation result. |
| GET | /api/{api_version}/storage/backups | Server administrator | List available backups. | Optional filters; returns backup and restore-point summaries. |
| POST | /api/{api_version}/storage/backups | Server administrator | Create a backup operation. | Source and backup options; returns operation or backup summary. |
| GET | /api/{api_version}/monitoring | Server administrator | Query monitoring data. | Time range and resolution filters; returns time-series results. |
| GET | /api/{api_version}/monitoring/prometheus | Monitoring bearer credential | Machine-only metrics scrape. | No body; returns Prometheus text exposition. |
| GET | /api/{api_version}/monitoring/status | Server administrator | Read current system status. | No body; returns host resource use, network totals, workload counts, and uptime. |
| GET | /api/{api_version}/monitoring/nodes/{node_id}/metrics | Server administrator | Read metrics for a node. | Node ID; returns node metrics. |
| GET | /api/{api_version}/monitoring/alerts | Server administrator | List alerts. | Optional filters; returns alert summaries. |
| POST | /api/{api_version}/monitoring/alerts | Server administrator | Create an alert. | Alert definition; returns created alert summary. |
| GET | /api2/json/version | Compatibility API client | Machine-only: read compatibility API version information. | No body; returns version and release identifiers. |
| GET | /api2/json/nodes | Compatibility API credential | Machine-only: list compatibility API nodes. | No body; returns node summaries and capacity. |
| GET | /api2/json/nodes/{node}/status | Compatibility API credential | Machine-only: read node status. | Node name; returns uptime and CPU, memory, and swap state. |
| GET | /api2/json/nodes/{node}/qemu | Compatibility API credential | Machine-only: list node virtual machines. | Node name; returns QEMU workload summaries. |
| GET | /api2/json/nodes/{node}/lxc | Compatibility API credential | Machine-only: list node containers. | Node name; returns LXC workload summaries. |
| GET | /api2/json/nodes/{node}/storage | Compatibility API credential | Machine-only: list node storage. | Node name; returns storage capacity and availability. |
| GET | /api2/json/cluster/status | Compatibility API credential | Machine-only: read compatibility cluster status. | No body; returns node and cluster status summaries. |
| GET | /api2/json/cluster/resources | Compatibility API credential | Machine-only: list cluster resources. | No body; returns resource identity, capacity, and status. |
| POST | /api2/json/access/ticket | Anonymous credential exchange | Machine-only: create a compatibility authentication ticket. | Username, password, and any protocol-defined challenge response; returns the ticket and CSRF token in the native compatibility response. |
| GET | /api2/json/access/users | Compatibility API credential | Machine-only: list compatibility access users. | No body; returns user identity and enabled/expiry metadata. |

## Request examples

```bash
curl --fail --silent --show-error https://YOUR_SERVER/api/v1/server/healthz
curl --fail --silent --show-error \
  -H 'Authorization: Bearer YOUR_API_TOKEN' \
  https://YOUR_SERVER/api/v1/vms
```

Use `casvps-cli` for interactive connection discovery, authentication, and
resource operations; see the [client guide](cli.md).
