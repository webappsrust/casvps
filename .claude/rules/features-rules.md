# Feature Rules (PART 18–23)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never silently discard notification delivery failures or persist sensitive message content in logs.
- Never run scheduled work without bounded execution, persisted state, and the specified cluster coordination.
- Never delete backup data or replace an update binary before integrity checks succeed.

## CRITICAL - ALWAYS DO

- Implement email and notification delivery, scheduler policy, GeoIP, metrics, backup/restore, and update behavior per their PART contracts.
- Preserve backup manifests, encryption, checksums, retention rules, and safe restore boundaries.
- Keep update channels, published checksums, and CLI/server update behavior consistent.

## Key rules

- Notification and SMTP behavior must surface errors to callers and follow the required message format.
- Scheduler tasks obey persisted leases, timeouts, retries, cancellation, and shutdown behavior.
- GeoIP data provenance and licensing are documented; metrics use the specified scrape format.
- Backup jobs, complete-server archives, workload archives, and restore operations keep their separate source and safety contracts.

For complete details, see AI.md PART 18–23.
