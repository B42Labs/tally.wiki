<!-- planwerk-agent: captured from b42labs/tally#291 -->

# Probes weigh a service's own store, and the console's probes check nothing

**Summary**: The Reporting API and the collector fail `/healthz` only after their own store has been unusable for longer than a threshold (600 s by default), never for a broker outage, and fail `/readyz` at once, the Reporting API's probes never read the engine database, and `tally-console` answers both probes 200 for as long as it serves and checks neither the engine database nor the Reporting API.

Restarting a pod does not bring a database or a broker back. A liveness check that failed after a short outage would restart every replica during that outage. Readiness takes the pod out of the load balancer and leaves it running.

## The Reporting API and the collector

Both weigh the outage with `health.Tracker.Exhausted()` from `internal/core/health`. The Reporting API's `/readyz` also fails when the database schema is older than the build.

- Both probes of the Reporting API run their database check under a 2 s timeout, and both set `timeoutSeconds: 3` in the manifest. The kubelet default of 1 s would fail a probe while the handler still works within its deadline.
- The outage counts from the last successful ping, or from process start when there was none. The tracker takes an injected clock and keeps its start time on the monotonic clock, so a wall-clock step does not count as elapsed time.
- The pool dials lazily, so the server starts and answers probes while TimescaleDB is down.
- `Store.Ready` compares the goose version in `goose_db_version` with the build's `Version` on every probe. A database ahead of the build passes. A database behind it fails.
- After one successful schema check, a failed read of `goose_db_version` is forgiven, because a lock or a revoked grant says nothing about the schema. A successful read of a lower version still fails, so a rollback takes a serving pod out of rotation.

The Reporting API also opens a pool on the engine database for rated cost ([[rated-cost-is-read-from-the-engine-database]]). Neither probe reads it. An engine outage fails the operations that need it and leaves ingest in rotation. That pool connects lazily too, so only a URL that does not parse refuses the start.

The collector's `/healthz` pings the outbox alone and measures the outage against `TALLY_OSC_UNHEALTHY_THRESHOLD_S`. It does not check the broker: during a broker outage the sender still drains the outbox, and a restart would abort that delivery. The collector's `/readyz` fails when the consumer has no broker connection or the outbox does not answer. A consumer paused by a full outbox still counts as connected, because the pause cancels the AMQP consumer and not the connection. The body of a failed probe is generic, because the route has no authentication. The log has the cause.

## The console

Do not add a check of the engine database or the Reporting API to either probe. #250 settled this. Restarting the pod mends neither side. Taking the pod out of the Service would replace the console's error page, which names the failed side, with the Gateway's own 503, and the pages that read the other side would go with it.

`run` binds both ports before either server serves. `/readyz` therefore answers only once both are bound, and a taken port is a startup error.

The probes and `/metrics` have a listener of their own on `TALLY_CONSOLE_OPS_PORT` (8096), at the address the pages bind. A Gateway API route cannot exclude single paths below a prefix. A route without a credential on the page port would be published with the pages, and one behind the sign-in is out of reach for the kubelet and the scraper. The ops listener has no sign-in, access log or security headers, because it serves no page. Put a new console route that takes no credential there. `TestProbesAskTheOpsPort` in `deploy/kubernetes/components/console/manifest_test.go` holds both probes to that port.
