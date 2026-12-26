<!-- planwerk-agent: captured from b42labs/tally#292 -->

# A measured instance day is kept, and the pass measures it again only for instances booked since

**Summary**: The hourly pass never re-measures a recorded day for late events, late samples, changed settings or new columns, only when more instances that began before the day ended are known than at its measurement; every other correction takes `tally-reporting-admin measure-instance-usage`.

The pass measures the missing days among the last `TALLY_REPORTING_INSTANCE_USAGE_DAYS` full days, each no sooner than two hours after it ended. #292 made measuring a day again for late events or samples a non-goal.

## What follows from it

- A column added to `instance_usage_days` stays NULL on days measured before, until an operator measures them again.
- `measure-instance-usage` replaces what is stored, as far back as VictoriaMetrics holds samples. A day it skips is left as it was.

## The one exception

A reconciliation sync books instances older than a cloud's first notification. A day recorded before that sync has no row for them, and the report judges no instance without a row on a measured day. Each day therefore stores `known_instances`, and the pass measures it again when that number has grown (`ListInstanceUsageDueDays`).

Two other triggers were rejected. Comparing `received_at` with `measured_at` measures days again after every late correction. Filtering on `received_at` decompresses the cloud's old event chunks every hour.

If the second measurement finds an outage, the pass deletes the early record, so the day becomes a gap and does not hide the synced instances. It keeps a record that holds samples when the store has none left for that day, because they cannot be read again.

## Days before the first event

Neither path records a day before the cloud's first instance event: it would be measured with no instance, and a window with that day in it judges none. The pass skips such days. `measure-instance-usage` refuses a `--from` before that day, and a cloud with no known instance.

See [[a-missing-measurement-is-a-gap-never-zero-use]] and [[reporting-api-answers-from-postgres]].
