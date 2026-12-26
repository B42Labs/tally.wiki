<!-- planwerk-agent: captured from b42labs/tally#290 -->

# The cost of a running month is a cost snapshot, not a run

**Summary**: The hourly tick rates the running month to date with the metering and rating chain of a run and stores the result in the `cost_snapshot*` tables, never as a `runs` row or a run's records, so nothing finalizes, exports, corrects or lists it.

The budget and cost anomaly alerts need an amount while the month is still open. `runs.RateToDate` (`internal/engine/runs/todate.go`) produces it.

## Why it is not a run

- `tally-engine run` on a running month bills live resources to the month's end and counts as the month's completed run ([[the-tick-takes-its-months-from-stored-state]]).
- A month forecast as the alerted amount was rejected (#290): a fleet deleted the next day would still read as a full month.
- A third run kind was rejected: it would reach finalization, export, the console and the run operations of the API, for an amount that is out of date an hour later.

## One chain with a run

`RateToDate` calls `meter` and `rateMetered`, the functions a regular run calls, over `[period_from, as_of)`. Put new rating arithmetic inside them, so that the snapshot gets it too. Corrections spell out their own copy of the chain in `correct.go`.

What fails a run in those passes, such as an invariant breach, fails the to-date pass, and the tick exits non-zero. There is no backoff: the failed Job is the signal. The pass stores no stats and no warnings, so unpriced types and unregistered projects show in the month's regular run. It takes no period lock, because it writes none of a run's tables and its insert is idempotent.

## When it rates and what it keeps

A tick rates at most two instants: today's 00:00 UTC, which on the 1st closes the previous month, and the last multiple of `TALLY_ENGINE_TO_DATE_INTERVAL_HOURS` since then. An instant already stored is skipped.

A period keeps its newest snapshot and its midnight snapshots, none for longer than 40 days. A tick never goes back to an earlier day, so a midnight that no tick rated on its day stays missing.

Interval 0 deletes every snapshot. `TallyCostToDateStale` then has no series and stays quiet on a deployment that turned the rating off.

A late event moves its cost into the day it was booked, because a midnight snapshot is not rated again. The closing snapshot of a month can total less than the month's run by what arrived in the grace window. The month is billed by the run.

## What the alerts read

Totals are per statement, so a project whose usage is attributed to another project's statement reads 0 against its own budget.

The Reporting API computes the cost per day and its trend from the midnight snapshots (`costs.Trends`) and exports both. Do not derive the trend in PromQL: the month-to-date gauge resets on the 1st, and an average over its history would mix hours with days. The mean reads only known days above zero, at least four of the seven before the last full day, so that a project that started mid-week does not get a baseline of almost nothing. The anomaly rule fires on a rise only.

The four cost rules wrap every selector in `max`, the per-project gauges in `max by` over their labels, because a second Reporting API replica would turn a one-to-one match into a many-to-many error. `TestTheCostRulesAggregateOverReplicas` pins this.

## Writes and new tables

- Keep a snapshot and all its rows in one transaction. The Reporting API caches what it read of the newest snapshot until `(period_from, as_of, computed_at)` changes, so rows committed after their snapshot would stay unseen until a newer tick.
- A new table under a snapshot references `cost_snapshots` with `ON DELETE CASCADE`, grants `tally_reporting_reader` behind a check that the role exists, and joins the `grep` list of the rollback block in `docs/how-to/engine/migrate-both-databases.md`. That block restores the tables from the dump in one transaction, snapshots first, before the CronJob resumes, because a tick never rates a past instant again ([[servers-run-no-ddl]]).

## A gap that stays

A failed cost refresh keeps the gauges and logs `could not refresh the cost gauges`. After a successful read, `TallyCostToDateStale` catches this, because the as-of gauge stops moving. A Reporting API process that has not read a snapshot since it started, for example against an engine database below migration 6, raises no alert. Review of #290 left a failure metric to be decided.
