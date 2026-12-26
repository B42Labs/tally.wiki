<!-- planwerk-agent: captured from b42labs/tally#293 -->

# The load thresholds are fixed when a day is measured

**Summary**: The two instance load thresholds are applied when a day is measured and stored with it, so a request cannot change them, and after either one changes the earlier days add nothing to the report until `tally-reporting-admin measure-instance-usage` measures them again under the server's values.

The measurement counts the five-minute steps above `TALLY_REPORTING_INSTANCE_LOAD_CPU_PERCENT` and `TALLY_REPORTING_INSTANCE_LOAD_MEMORY_PERCENT` (90 by default). It writes the seconds to `instance_usage_days` and both thresholds to `instance_usage_measured_days`. A day is counted only when both stored values equal the deployment's (`ListInstanceLoad`, `ListInstanceLoadWindows`), so changing one threshold removes the day from the CPU sum and the memory sum.

## Why at measurement

An instance's size is in its event history and its samples are in VictoriaMetrics, so only the measurement joins them, and no request queries the store ([[reporting-api-answers-from-postgres]]). #293 made thresholds per request a non-goal: counting every day against a ladder of thresholds would multiply the queries by the length of the ladder. Storing the thresholds with the day keeps two definitions out of one sum.

The duration (`TALLY_REPORTING_INSTANCE_LOAD_MIN_S`, or `min_seconds`) and the window (`TALLY_REPORTING_INSTANCE_USAGE_DAYS`, or `days`) are applied when the report is read, so a change reaches the report at once.

## Days that do not count

A day has NULL thresholds when it was measured before migration 18, by a pod of the previous release during a rolling upgrade, or by a `Measurer` without `WithLoad`. The hourly pass does not measure such a day again because of that, nor a day measured under old values ([[a-measured-instance-day-is-kept]]).

The I/O ranking reads every measured day of the window, whatever thresholds it carries. The disk and network gauges read only the newest measured day of each cloud, also whatever its thresholds.

## How to apply it

- Set the two thresholds identically for `tally-reporting` and `tally-reporting-admin`. The command counts under its own environment. Run with other values, it replaces the days, instance usage rows included, and the server stops counting them. Nothing warns, because no check compares the two sets of values.
- A day that `measure-instance-usage` skips, because its active instances have too few CPU samples or VictoriaMetrics no longer holds their samples, is left as it was. It counts under the server's thresholds only if it was already measured under them.
- An empty list can mean that nothing was counted. A cloud without a counted day lists nothing, and `tally_instance_load_counted_days` reads 0 for it.
- A new caller of `measure.New` that records days needs `WithLoad`.
- `measure.WithLoad` and `instanceusage.scanThresholds` each convert the float through its shortest text, so that 90 equals the stored 90. Change them together.
