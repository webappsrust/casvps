# Configuration

CasVPS creates runtime configuration and data when it starts. These files are
not source files and must not be committed. In Docker, configuration and data
are stored in the mounted `volumes/config` and `volumes/data` directories.

## Listener

The listener honors the `PORT` environment variable. The container image sets
`PORT=80`; native startup currently defaults to port 8006. The Docker Compose
file maps host port 8006 to container port 80.

## Database

The server uses SQLite. The database location is selected by the runtime
configuration. Keep database files and their WAL sidecars on a writable local
filesystem and include them in the deployment's backup plan.

## Secrets

Never commit passwords, API tokens, private keys, or generated runtime
configuration. Restrict access to the host paths and backups that contain them.
