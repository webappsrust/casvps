# AI.md Alignment Tasks

This file tracks unfinished project work required by `AI.md`. Remove each item
in the same change that completes it.

## Application Runtime

- [ ] Implement AI.md configuration loading, application startup, listener binding, cancellation, and graceful shutdown.
- [ ] Finish the root startup sequence: early config peek, create/repair the service identity and paths before reads, bind all configured privileged listeners, then drop privileges as the final root action.
- [ ] Complete the general scheduler registry and handlers; persist all task state and history, recover missed runs, coordinate global tasks with cluster leases, and apply configured timeout/retry policy.
- [ ] Propagate live merged configuration to each active service consumer and reload mutable service configuration without restarting the process.
- [ ] Complete startup setup token, server banner, readiness, health, status, and CLI maintenance behavior.
- [ ] Implement all enabled product features and versioned/compatibility API routes against `IDEA.md` and `AI.md`.

## Data and Security

- [ ] Implement database migrations, separate authentication state, sessions, CSRF, password hashing, token lifecycle, and authorization.
- [ ] Complete backup archives, encryption, manifests, incremental behavior, retention, verification, and safe restore.
- [ ] Complete networking, virtualization, monitoring, certificates, clustering, services, and compliance integrations required by the specs.

## Server Pages and Documentation

- [ ] Complete server-rendered pages, theme/error handling, no-JavaScript forms, and every page action with matching protected handlers.
- [ ] Bring README, MkDocs pages, API reference, and operator/developer guidance in line with implemented behavior.
- [ ] Add or reconcile the required project instruction loaders and remaining AI.md-required project files.

## Delivery and Verification

- [ ] Complete production, development, and test container behavior and all required provider CI/release workflows.
- [ ] Implement AI.md-required unit, route, Docker, Incus, and browser test coverage and supporting scripts.
- [ ] Pass all required build, lint, security, test, coverage, container, and CI checks; fix each failure.
- [ ] Prepare `.git/COMMIT_MESS`, commit all completed work on `main`, push through `gitcommit`, and resolve the resulting CI run.
