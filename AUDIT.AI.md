# Project Audit

Started: 2026-12-06T00:00:00-05:00

## Pass 1: Security
- [x] `src/services/email.rs`: configured and autodetected SMTP now share cached handshake-backed availability, and TLS `auto` follows the connection port with certificate checks.

## Pass 2: Code Quality
- [x] `SecurityManager::send_security_alert` now persists per-enabled-admin notifications and sends the registered security-alert template to verified account emails when the preference and SMTP availability permit; sensitive context is redacted, and caller-visible delivery failures are preserved. Source regressions cover redaction and DDoS address omission; primary verification remains pending in `TODO.AI.md`. The unused no-op `ServiceController::generate_all_configs` and `reload_services` methods were removed. The earlier broad finding naming smart recovery/storage, virtualization/service control, cluster resource discovery, compliance PDF export, and system backup recovery was stale as a TODO/stub claim: the searched files no longer contain TODO/FIXME/HACK/todo!/unimplemented! markers, and compliance PDF export has a concrete PDF writer. Other PART-specific behavior still requires the exhaustive spec review below.

## Pass 3: Logic
- [x] `src/services/email.rs`: runtime availability now retains a successful autodetected endpoint for all send paths.
- [ ] Review report notification callers to confirm every false/error delivery result is surfaced to the relevant caller without queueing or retrying.

## Pass 4: Documentation
- [ ] Reconcile README and operator/developer/API documentation against actual implemented routes, configuration, and runtime behavior after implementation changes land.
- [ ] Setup APIs and no-JavaScript account/token/config/security/services/TOTP/complete actions now exist; review full resume behavior, requirement validation, route parity, session-cookie lifecycle, and the final setup-token removal failure path.

## Pass 5: Spec Compliance
- [ ] Complete exhaustive AI.md PART-by-PART requirements walk and reconcile all findings before reporting compliance.
- [ ] AI.md PART 1 public-page pairing gap: `/server/about`, `/server/privacy`, `/server/terms`, and `/server/dpo` had no public API handlers despite their API contracts and docs; handlers, route registrations, OpenAPI paths, IDEA/docs pairings, and source tests are added, pending primary verification and commit.
- [ ] AI.md PART 4 CLI paths used Linux XDG directories on macOS; platform-specific CLI paths and tests are added, pending primary verification and commit.
- [ ] AI.md PART 17 full wizard is partially implemented across API and web paths; final contract walk and route-by-route verification remain, including complete pending-step responses and recovery after interrupted completion.
- [ ] Verify all server page actions, scheduler task contracts, locale parity, and docs against AI.md/IDEA.md.
- [ ] UI pages: homepage now includes the IDEA.md workspace and networking items, networking is linked, and shared card preservation plus one-row header rules were corrected; the full page/action inventory, shared header child contract, CSS token/class catalog, and responsive page conformance still require an exhaustive PART 16/17 review and primary verification.
- [x] `src/services/email.rs`: all send paths now reject header line breaks, use RFC 5322 Date/Message-ID and `Auto-Submitted`, and send UTF-8 multipart/alternative bodies with base64 transfer encoding.
- [ ] Verify the 998-octet limit and RFC 2047 behavior in the primary test run; source tests cover multipart headers, UTF-8 subject/display-name encoding, and line wrapping.

## Pass 6: Code Flow Trace
- [ ] Trace email availability through all send callers and ensure errors/rejections reach callers without persistence or retries.
- [ ] Trace all scheduler registrations and page actions to their runtime handlers.

## Completed
