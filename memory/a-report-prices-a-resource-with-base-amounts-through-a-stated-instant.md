<!-- planwerk-agent: captured from b42labs/tally#292 -->

# A report prices a resource with base amounts through a stated instant

**Summary**: A report prices one resource with base rated amounts, without adjustments or corrections, month by month from each month's newest ended regular run or else its cost snapshot, over a state run (`costs.StateRunCosts`) or a window cut by time (`costs.WindowCosts`), and stops at the first month neither covers, stating where the amount ends.

`internal/reporting/costs` walks the UTC months this way in two forms that share `priceStateRun`. `StateRunCosts` prices from the start of a resource's current state, and the unattached-volume report uses it. `WindowCosts` prices `[From, To)`, and the instance usage report uses it for the window it judges. Price a new per-resource report through one of the two.

## What a month adds

A month that ended by now and has a completed or finalized regular run adds what its newest such run rated of the resource. The "ended by now" condition leaves out a run of the running month, which bills every live resource to the month's end.

A month without such a run adds the snapshot's rows for the resource, or nothing when the snapshot holds none for it, provided the snapshot lies after the start of the state or window. The walk goes on past that month only when the snapshot is the month's closing one, with `as_of` at the month's end. Otherwise the walk stops there, and `Through` is the snapshot's `as_of`. A month with neither ends the walk too. Adding later months would make `Through` (`cost_through` in the API) claim months that the amount does not cover.

Adjusted amounts and correction deltas are non-goals of #288. A `correction_deltas` row carries no interval, so it cannot be placed before or after the instant the report counts from. A corrected month therefore shows the amounts of its regular run.

## How a window cuts a record

A record inside the window adds its whole amount. A record the window cuts adds its share by time (`money.Div`), and each sum per currency is rounded once (`money.Round2`). `Through` is clipped to `To`, and is nil when the first rated month begins at or after `To`.

## Where the walk starts

The walk starts at the month in which the state or window begins, or at the first month the engine rated if that is later. "Rated" means a completed or finalized regular run, or a cost snapshot (`EarliestRatedPeriod`). Without this floor, a volume idle since before the first billing period gets no cost at all.

A `billing_periods` row is no evidence that a month was rated, because `runs.Execute` writes it before it resolves prices. A failed run and a `running` row left by a killed process are no evidence either. Review of #288 rejected both as floors, one after the other.

One gap is open: a stray completed `tally-engine run --period` of a long-past month moves the floor back, and the walk then ends at the first month after it that nothing covers.

## The running month

Only a period's newest snapshot holds per-resource rows, in two tables with a type list each:

- `cost_snapshot_resources`: one sum per state run, for `TALLY_ENGINE_TO_DATE_RESOURCE_TYPES` (default `volume`).
- `cost_snapshot_records` (engine migration 9): one row per usage draft of each live resource, for `TALLY_ENGINE_TO_DATE_RECORD_TYPES` (default `instance`).

A window cannot be cut out of a state-run sum: #292 rejected that, because an instance shut off inside the window keeps only the sum of its last state run. Storing every type would multiply the snapshot write, so a report on another type adds it to the list it reads. See [[the-cost-of-a-running-month-is-a-snapshot-not-a-run]].

Migration 9 fills nothing in. A closing snapshot stored by the previous release has no record rows and is not rated again, so after the upgrade a window that starts in last month has no cost until that month's run completes.

## The cost follows the resource

The reads filter by cloud, resource type and resource id, not by project, and apply no attribution. A per-project sum that holds a transferred resource therefore includes what was rated under its former owner.

## Without an engine database, and when it fails

Without `TALLY_REPORTING_ENGINE_DB_URL`, the unattached-volume and instance usage reports answer empty costs and run no engine query. When a configured engine database fails, their operations answer 500, and the gauges keep their last values. An engine database below migration 9 fails `WindowCosts` this way. Review of #288 raised answering without costs instead and left it open: a client cannot tell a 200 with empty costs from "nothing rated".
