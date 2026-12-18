# GUS 2.0.0 — Roadmap

Status: planned — 9 December 2026. Development branch: develop-2.0.

## Primary objective

Reduce the cost of collecting audience statistics without sacrificing the quality, completeness or usefulness of the collected information, or the quality of its presentation. Optimize the collection pipeline first, not the amount of useful information collected. GUS must remain a standalone, local audience analytics plugin, suitable for shared hosting and Geeklog multisite installations, without mandatory external services, Ban, Monitor or GUS-specific infrastructure.

## 1. Baseline and measurable acceptance criteria (P0)

- [ ] Benchmark GUS 1.7.6.3 against Geeklog with GUS disabled, then compare GUS 2.0 under identical traffic, database, PHP and cache conditions.
- [ ] Measure SQL queries and writes per request, median and p95 latency, CPU, memory, database size, lock contention, throughput and report generation time, including cold and warm caches and robot bursts.
- [ ] Inventory every existing report, filter, drill-down, exclusion and data field; define its semantics and create reproducible anonymized reference fixtures.
- [ ] Require exact parity for equivalent deterministic counts and reports on the same eligible events; document intentional corrections, privacy exclusions and estimation methodology separately. Never silently sample, drop, duplicate or truncate useful events.
- [ ] Proposed initial performance targets, subject to baseline measurements: at least 50% fewer collector SQL operations on the warm path and 30% lower incremental p95 collection overhead; zero synchronous DNS or external network requests on ordinary page views. No regression in report responsiveness or accuracy. Publish actual results rather than claiming unmeasured gains.

## 2. Security and privacy (P0)

- [ ] Audit database queries, input validation, administrative permissions, POST/CSRF, output escaping and cache access. Handle potential vulnerabilities privately until remediated.
- [ ] Remove shell-based hostname lookups; validate and normalize IPv4/IPv6, trust forwarded addresses only through explicitly configured trusted proxies.
- [ ] Minimize personal data, filter confidential URL parameters and referrers before persistence, offer configurable IP pseudonymization and retention; preserve useful aggregate dimensions.
- [ ] Move report caches outside the public document root, isolate by site and authorization, use safe cache keys and invalidate correctly.
- [ ] Review privacy documentation; local storage alone does not establish legal compliance.

## 3. Lightweight collection pipeline (P1)

- [ ] Audit the GUS() startup hook and choose a suitable Geeklog lifecycle hook to capture each eligible request exactly once, with correct route, response status and exclusion semantics.
- [ ] Cache site-scoped settings and exclusion rules with explicit invalidation; avoid repeated queries for each exclusion category while preserving wildcard behavior and existing configuration.
- [ ] Normalize and classify request data once; reuse browser/OS/device classification via bounded caches and safe atomic lookup/insert instead of broad table locks.
- [ ] Remove synchronous reverse DNS from the hot path; optional deferred enrichment with cache, timeout and freshness policy, without losing the original event.
- [ ] Aim for a minimal durable write path; evaluate direct inserts versus optional bounded durable batching. Prefer simple shared-hosting-compatible operation; no mandatory Redis, daemon or external queue.
- [ ] If deferred processing is selected, use site-scoped durable events, atomic claiming, idempotent replay, bounded retries, backpressure, queue age and explicit loss/error counters. A successful enqueue must survive worker interruption; never silently discard events or double-count during recovery.
- [ ] Keep data collection independent of report rendering; disable collection on explicitly excluded requests without preventing access to reports. Avoid database or analytics work on requests already denied by Ban/WAF where possible.
- [ ] Make failures fail open for the public site, with bounded diagnostics and visible collection health; protect against high-cardinality inputs and resource exhaustion.

## 4. Storage and processing (P1)

- [ ] Modernize schema, IP storage, URL dimensions and timestamps; prevent silent truncation, use appropriate indexes and portable SQL for MySQL/MariaDB and PostgreSQL.
- [ ] Evaluate normalized dimensions and hourly/daily aggregate tables, avoiding unnecessary duplication and preserving detailed drill-downs within the configured retention period.
- [ ] Use Geeklog cron for optional enrichment, aggregation, cleanup and reconciliation, with bounded batches, locking, checkpoints and safe reruns. Expose freshness and processing lag.
- [ ] Preserve existing data and reports during migration from 1.7.6.3; provide backup, restartable migration and rollback. Do not purge detailed history until configured retention and aggregate verification permit it.
- [ ] Calculate unique visitors for the requested period correctly; never add daily unique counts to obtain monthly uniques. Clearly label estimates and methodology changes.

### 4.1 Optional archives for historical reports (18 December 2026)

- [ ] Keep recent detail and indexed hourly/daily aggregates in SQL. Evaluate moving older eligible detail to daily JSON Lines files compressed with gzip, grouped by year and month. Benchmark storage, export and report costs on shared hosting. Configure SQL detail, archive and aggregate retention separately. Apply privacy exclusions before export and enforce expiry across all copies under GUS control.
- [ ] Default to `$_CONF['backup_path'] . 'archives/gus/'` with a configurable private override and a stable, separate namespace for each site on shared storage. Resolve paths, check permissions, quotas and free space, and verify that archives cannot be served over HTTP. Refuse unsafe destinations. Keep archives outside plugin code and separate from SQL dump rotation. Document external cleanup exclusions and independent backup and restore.
- [ ] Use bounded cron jobs, locks and checkpoints. Stream complete records and required lookup data into temporary files. Record the format version, site, covered interval, record counts, byte sizes and SHA-256 checksums in a manifest. Read back and reconcile records and aggregates before publishing a complete archive atomically. Delete only the verified source rows after retention rules permit it. Preserve source data on failure and make retries safe against duplication, concurrent writes and late events.
- [ ] Serve ordinary reports from SQL aggregates. Offer authorized historical detail by streaming selected archives or restoring a selected period into isolated temporary tables with automatic cleanup. Show gaps, prevent overlap with live rows and preserve existing report semantics. Never execute imported content.
- [ ] Keep archives through plugin upgrades and uninstall by default. Provide separate, explicit deletion and document responsibility for remaining files and expiry after uninstall. Evaluate a shared Core archive service or `archive_path` only if other plugins demonstrate the need. No Core change required for the initial design.

## 5. Presentation and analytics (P1)

- [ ] Preserve all useful existing reports and drill-downs: traffic by hour/day/month, pages/articles, referrers, IP/host where permitted, browser/platform, users, links, comments and online visitors.
- [ ] Introduce a responsive dashboard with period comparisons, trends, popular content, acquisition sources, human/robot/unknown categories and device breakdowns; distinguish observed facts from estimates.
- [ ] Serve reports from indexed aggregates or bounded queries and permission-aware cached results, not repeated full-table scans on ordinary public requests.
- [ ] Keep filtering, pagination, sorting and detail views; show data freshness, coverage, exclusions and collection health. Do not remove a report solely to meet a speed target.
- [ ] Improve accessibility, translation coverage and compatibility with Eclipse and standard Geeklog themes; provide useful empty states and mobile layouts.
- [ ] Evaluate UTM campaigns, conversions, entry/exit pages, CSV export and scheduled reports after baseline parity and performance gates pass.

## 6. Independence, configuration and interoperability (P1/P2)

- [ ] Migrate to native Geeklog configuration without silently changing existing settings; keep language files independent of core and other plugin language arrays.
- [ ] Audit PHP/Geeklog compatibility and installation/upgrades; verify PostgreSQL before declaring support.
- [ ] Isolate settings, data, caches, queues, cron locks and reports by active site, including installations sharing plugin files and document root.
- [ ] Keep GUS operational without Ban, Monitor, Hello, Agent or Eclipse. Ban owns protection; Monitor owns technical supervision; GUS owns audience analytics.
- [ ] Coordinate the documented transition away from Ban reads of GUS-private tables. Provide one optional, provider-owned, bounded read-only `traffic.activity.summary` capability (proposed service `traffic_activity_summary`, schema 1) using the existing Geeklog capability convention and `PLG_invokeService`. Start with request count for a bounded recent window from existing indexed data; expose distinct routes or user-agent counts only if already available at acceptable cost. Return window, observation time, coverage/exclusions and freshness or explicit unavailable/denied/unsupported status. No raw logs, arbitrary SQL, cross-site queries or new collector solely for Ban. Privacy-filtered audience data is supplementary evidence, not an authoritative security counter.
- [ ] Define optional read-only analytics and `dashboard.summary` services according to the existing Geeklog capability contract. Restrict sensitive per-client aggregates to authorized in-process use with explicit site policy and validated scope; do not expose a public HTTP endpoint or bypass provider permissions. Reuse collection/storage/aggregation already required for reports; no new registry, broker, queue or consumer-specific infrastructure. If a compatible aggregate cannot be served cheaply or safely, return unavailable. Do not delay standalone GUS modernization for optional consumers.

## 7. Release gates

- [ ] Before enabling archive-based SQL cleanup, test round-trip report parity, interrupted exports and retries, full disks, missing gzip support, corrupt files, concurrent writes, site isolation, denied web access, expiry, uninstall and independent recovery. Any failed verification must block deletion of the affected source rows.
- [ ] Fresh install, upgrade, migration retry, rollback and uninstall tests; preserve existing statistics and configuration.
- [ ] Compare legacy and new collector on identical anonymized traffic fixtures, including anonymous/authenticated users, bots, IPv6, missing headers, rewritten URLs, 404s, exclusions, concurrent requests and date boundaries.
- [ ] Verify report parity and usability across periods, filters, permissions, devices and languages, including detailed reports and aggregate reconciliation.
- [ ] Test queue recovery if applicable, database failures, cache invalidation, cron interruption, retention and two independent sites sharing plugin files.
- [ ] Test optional aggregate parity with existing eligible events, privacy exclusions, permissions, site isolation, disabled providers and bounded query cost. Publish benchmark results with collection and presentation metrics, documented coverage and known limitations. No release if optimization causes unexplained data loss, duplicated counts or material report regressions.
- [ ] Prepare upstream PR, release archive and upgrade documentation only after validation. Do not delay Geeklog 2.2.3 finalization.

All items are planned, not implemented or benchmarked. Numeric targets are proposals to validate against the baseline.
