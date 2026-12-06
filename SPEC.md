# Project-Specific Overrides

## CasVPS Server Host Platform

The CasVPS server executable and server runtime are supported on Linux hosts only, on the AMD64 and ARM64 architectures. Windows, macOS, and FreeBSD are not supported server hosts. This overrides AI.md PART 3's operating-system support requirements for the CasVPS server executable and runtime.

The server requires host virtualization support through QEMU and libvirt. This override does not change support for Windows or macOS as guest operating systems, and it does not change AI.md platform requirements for a separately built companion client.

## Backup Jobs

IDEA.md defines workload backup jobs but AI.md PART 22 defines only complete-server archives. This contract fills that gap without changing PART 22's archive format, encryption, integrity, or path-safety requirements.

- A job's `source_type` is exactly `vm`, `container`, or `database`. `source_id` is an opaque ID from the corresponding declared database table, except database IDs are exactly `server` or `users`. Job source paths are resolved from the configured `{data_dir}` or the database snapshot API; a request never supplies a filesystem path.
- A VM source must resolve to one `vms` row, be stopped, and have a QEMU disk path that canonicalizes beneath `{data_dir}/instances/`. A container source must resolve to one `containers` row, be stopped, and resolve to `{data_dir}/containers/{container_id}/`; archive traversal rejects symlinks and non-regular entries. Active workloads fail closed until a consistent guest/filesystem snapshot implementation is available.
- A database source is available only for the local SQLite backend. The database snapshot helper captures a transactionally consistent snapshot; only the selected `server.db` or `users.db` file is archived. Remote database contents are never copied into workload archives, consistent with PART 22.
- `destination` is one ASCII slug matching `[a-z0-9][a-z0-9_-]{0,63}`. It selects a directory beneath `{backup_dir}/jobs/{destination}/{job_id}/`; absolute paths, separators, parent components, symlinks and external repository URLs are rejected. The application owns archive files and never writes a job destination elsewhere.
- Each successful run writes one non-overwriting, timestamped full archive using the PART 22 native tar.gz format, manifest and SHA-256 validation. It uses the configured backup encryption password and compliance-mode requirement. It is verified before a `backup_records` restore-point row is written. A failed run leaves existing restore points untouched and removes only its incomplete output.
- Per-job retention uses `server.backup.retention` within that job's destination directory. A restore point identifies exactly one source and archive. Restoring it first verifies manifest, checksum, type and source identity, then restores only that stopped source through a staged same-filesystem replacement; it never restores a workload archive as a complete-server archive. The UI/API must show the selected source and restore point and require the standard typed destructive confirmation.
- Scheduled job execution is separate from the PART 22 `backup_daily` and `backup_hourly` tasks. Those built-in tasks continue to create complete-server full/incremental archives using the global archive directory and retention policy.

## Installation Media Catalog

IDEA.md includes installation media used when provisioning VMs, while AI.md does not define the catalog's storage or database contract.

- Catalog rows are server-owned `iso_library` records with an immutable UUID `id`, distribution, major/minor version, architecture, filename, source URL, local path, auto-update flag, and UTC `created_at` timestamp. The unique catalog identity is `(distro_name, major_version, architecture)`; auto-update may replace only the minor version and file for that identity.
- ISO files are stored beneath `{data_dir}/isos/` in distribution-specific directories. A source URL is an external dependency and is never trusted without validating the downloaded file; when a checksum is supplied, a mismatch rejects the write and removes the incomplete file. Catalog-provided IDs and URLs never become filesystem paths.
- `created_at` is assigned once when a catalog row is first inserted and is preserved during minor-version refreshes. Existing rows missing the field receive a migration timestamp during schema initialization. Catalog reads return the persisted timestamp, never a fabricated empty value.
- Removing a catalog row removes only its managed ISO file after validating that the resolved file is beneath the ISO storage root. It does not remove VM disks, snapshots, backup archives, or unrelated files.

## Deterministic Recovery

IDEA.md requires deterministic detection and response to common host and workload failures. This contract uses explicit error inputs and bounded actions; it does not use AI/ML, infer failures from arbitrary log text, or alter workload resource settings.

- Recovery is invoked only by a health probe or operation that has a typed failure result. Each incident is written to server-owned `recovery_incidents` with an opaque ID, error kind, subject ID when applicable, first/last observed times, attempt count, outcome, and a sanitized operator message. Incident details contain no credentials, secret values, or guest data. Repeated observations of the same active `(error_kind, subject_id)` update that incident; resolving the condition closes it. Closed incidents are retained for 30 days.
- Cluster host failure uses the PART 10 node heartbeat state and thresholds. An offline node creates an incident and administrator notification; recovery never removes a node early, fences it, or starts/migrates its workloads automatically. The existing `cluster_prune` task retains sole authority for automatic node removal.
- A VM crash may receive at most three restart attempts in one hour, spaced at least five minutes apart. The VM must still exist, its managed disk must canonicalize beneath `{data_dir}/instances/`, and the virtualization runtime must confirm it is stopped. The action is a plain restart only: it never changes CPU/memory, deletes snapshots/disks, or migrates the VM. A successful runtime check closes the incident; exhausted or unsafe cases require administrator action through the existing VM controls.
- A managed service failure may receive one restart attempt per incident through the existing service manager, followed by a health check after five seconds. Only services already managed and allowlisted by the application qualify. Recovery never regenerates service configuration. A failed restart remains an incident for administrator action.
- Disk-full handling may run only the log and backup retention cleanup already configured under AI.md PART 5 and PART 22. It never deletes VM snapshots, orphaned disks, or other user-selected data. If those retention policies do not release enough space, recovery stops and reports manual action.
- Network conflicts and out-of-memory events are recorded and reported for administrator action. They never change host interfaces, balloon or stop unrelated VMs, alter guest resource limits, or attempt an unconfigured cluster migration.
- Certificate-expiry events call the existing certificate renewal manager only for an app-managed certificate and domain. Failed renewal is recorded and left to the existing renewal schedule; no temporary replacement certificate is generated.
- Every attempted action is audited with the incident ID, error kind, subject ID, action, result, and timestamp. The admin dashboard exposes open incidents and links to existing resource controls; API and WebUI recovery actions use the same authorization and typed-confirmation rules as their underlying operations. The recovery task runs from the central scheduler and obeys its persisted lease, timeout, retry, and shutdown rules.
