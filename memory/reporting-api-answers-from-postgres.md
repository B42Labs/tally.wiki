<!-- planwerk-agent: captured from b42labs/tally#26 -->

# The Reporting API answers from Postgres, and no request queries VictoriaMetrics

**Summary**: The Reporting API never queries VictoriaMetrics while it serves a request; a value that only the metrics store holds is measured by a background pass and stored in Postgres.

Decision D5 of `roadmap/02-phase-2-reporting-dashboards.md` makes the event store the API's truth and puts aggregations over VictoriaMetrics on the dashboards. The resource and event stats endpoints count over `current_resources` and `events` in Postgres. The project summary reads its project's events and folds them in Go with `internal/core/timeline`, and it counts `active_now` from the projection.

The later instance and network reports narrow D5: their answers carry values that come from VictoriaMetrics. What an instance used of its size exists only as samples there. `tally-reporting` measures those samples through `internal/reporting/instanceusage/measure`. On a ticker, the pass measures each cloud's finished UTC days that have no measured row yet, once two hours have passed since the day ended, and writes one row per instance and day to `instance_usage_days`. The instance usage, instance load and network usage reports, and their gauges, read those rows. No API request waits for the metrics store.

## How to apply it

- To put a metric value into an API answer, measure it in a background pass, store it in Postgres, and serve it from there. `httpapi.Options` has no VictoriaMetrics client: its `Metrics` field holds only the Prometheus instruments that `GET /metrics` serves. A handler that queries VictoriaMetrics reverses this decision, so D5 has to be reopened first.
- `TALLY_REPORTING_VM_URL` is optional. Without it the pass does not run, the instance usage and instance load operations answer 404, the two network usage report operations count every bound resource older than `min_days` as `unmeasured`, and the network traffic operation answers `days: []`.
- `tally-reporting-admin measure-instance-usage` measures a range of past finished days through the same package and replaces the days already measured.
- Dashboards and alert rules read VictoriaMetrics and do not query the API. The API exports the values they need from Tally's database as gauges on `/metrics`. A list behind a dashboard row stays in the API, and the panel links to it.
- The stats endpoints take the RBAC of the Phase 1 query endpoints. A project token gets answers for its own projects only.
