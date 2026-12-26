<!-- planwerk-agent: captured from b42labs/tally#290 -->

# A gauge of stored state is re-read on a ticker and never reset

**Summary**: Derive a gauge that reports stored state by re-reading that state on a ticker, write the new samples before deleting the vanished label sets (never `Reset`), change no series when a read fails, and declare a gauge without labels as a `GaugeVec` so that it has no series where there is nothing to report.

`tally_current_resources` reports what the projection holds. The refresher derives it by counting `current_resources` on each tick instead of adding to the gauge as events are folded. A value read off the table cannot drift from the resources the API serves, and a restart picks it up without a replay.

`Reset` followed by `Set` leaves a window in which a scrape sees an empty or partial fleet, and alert rules and dashboards read that as real. The first design accepted that window, and review rejected it. The refresher keeps what the last refresh wrote and deletes only the label sets that are gone. The later refreshers in `internal/reporting/metrics` share `writeSamples` for that step.

- Do every read before the first write. A failed refresh returns its error and leaves the gauge at its last values, so an unreachable database does not look like an empty fleet. `Run` logs the error at warn level and tries again on the next tick.
- Give each refresh its own deadline. A count that blocks on a lock on `current_resources` would otherwise never return, and the gauge would keep reporting the fleet from before the stall with nothing logged.
- An empty result is an answer and not a failure. An empty table leaves the gauge without series.
- Declare a gauge without labels as `prometheus.NewGaugeVec(opts, nil)`, not `prometheus.NewGauge`. A plain gauge reads 0 from registration, so `TallyCostToDateStale`, which subtracts the as-of gauge from `time()`, would fire on a deployment that has no cost snapshot. A vector has no series until a refresh writes it, and a refresh can delete it like any other.
- `internal/reporting/metrics/refresher_integration_test.go` gathers while it refreshes and requires the whole fleet in every gather. Restoring `Reset` makes that test fail.
