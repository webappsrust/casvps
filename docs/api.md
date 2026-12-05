# API

The CasVPS API is versioned under `/api/{api_version}`. The default version is
`v1`; the API root without a trailing slash returns service information, and
the trailing-slash form redirects to that canonical root.

## Core endpoints

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/{api_version}` | API service information. |
| GET | `/api/{api_version}/server/healthz` | Machine-readable health status. |
| GET | `/api/{api_version}/server/swagger` | OpenAPI description. |
| GET/POST | `/api/{api_version}/vms` | List or create VMs. |
| GET/PUT/DELETE | `/api/{api_version}/vms/{vm_id}` | Inspect or change a VM. |
| POST | `/api/{api_version}/vm-operations` | Start, stop, or restart a VM. |
| GET/POST | `/api/{api_version}/containers` | List or create containers. |
| POST | `/api/{api_version}/container-operations` | Start, stop, or restart a container. |
| GET/POST | `/api/{api_version}/networks` | List or create networks. |
| GET | `/api/{api_version}/storage/volumes` | List storage volumes. |
| GET | `/api/{api_version}/monitoring/status` | Read monitoring status. |

The full product route inventory is maintained in [IDEA.md](../IDEA.md). The
live OpenAPI document at `/api/{api_version}/server/swagger` is the source for
the operations currently exposed by the running server.

## Proxmox compatibility

The compatibility API is rooted at `/api2/json`. It includes version, node,
cluster, and access endpoints intended for compatible clients. Compatibility
does not promise complete Proxmox VE behavior.

## Request examples

Replace `YOUR_SERVER` with the server address supplied by its administrator:

```bash
curl -q -LSsf https://YOUR_SERVER/api/v1/server/healthz
```
