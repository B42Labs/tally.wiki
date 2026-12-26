<!-- planwerk-agent: captured from b42labs/tally#178 -->

# The tick takes its months from stored state

**Summary**: `tally-engine tick` walks the ended months from the earliest `billing_periods` row, or from the first month a stored pricing model prices if that is later, at most 36 months back, and meters a month only while it has no completed or finalized regular run (a run made while the month was still running counts), so re-metering, or billing a month outside the walk, takes `tally-engine run --period`.

The horizon comes from the engine database, not from a new setting and not from the Reporting database. A CronJob that was down for months catches up by itself. A first tick on an empty table walks at most the month before the current one. An older month joins the walk once `tally-engine run --period` has written its row and a stored model prices it, and every ended month after it joins with it.

## The bounds

- No month before the first one a stored pricing model prices. A model is selected by `valid_from <= period_from`, so a model valid from the 15th prices the following month first. `runs.Execute` refuses an unpriced month before a run row exists, and the retry backoff counts run rows. Without this bound, such a month would fail every hourly tick. Importing a model that prices the month puts it back in reach of the walk, which still starts no earlier than the earliest stored row.
- At most `maxTickMonths` (36), counted back from the last ended month. A mistyped `--period` can write a row centuries back that no subcommand removes, and a cap counted forward from that row would keep the walk away from every real month. The tick counts the dropped months in `MonthReport.SkippedBefore` and prints them. The pricing bound is applied before the cap, so while a model is stored, the count names no month before the first one a model prices.
- With no pricing model at all, a due month fails, which tells the operator that no price list is imported.

## Failures

A failed month does not stop the walk, and the joined errors set the exit status. From the second failure in a row, the month waits 2 hours, doubling up to 24. The count comes from the run rows, because each tick is a new process.

The tick does not fail on a state that an operator cannot remove, such as the row behind the skipped months, because the hourly CronJob would stay red for good. A run that committed but could not release its lock is a warning, because the month is billed.

## What the pricing bound leaves out

A month before the first priced one stays out whether or not it has events, and the tick prints nothing about it. Its period row, if it has one, stays `open` or `grace` in `periods list`. Usage from before the first price list is billed once a model valid at that month's first instant is imported.

A tick line for such a month was considered and not added. It would need a `Report` that carries a note for a month the walk never reached. The CLI reference documents the behavior in its "Which months a tick walks" subsection instead.

## A run of the running month

`tally-engine run --period` accepts a month that has not ended. It bills every resource that is still alive to the end of the month and records the warning `period_not_ended`, so its numbers are a forecast.

The tick asks only whether the month has a completed or finalized regular run (`HasCompleteRegularRun`). A completed forecast is such a run, so the tick does not meter the month again. With `TALLY_ENGINE_AUTO_FINALIZE` on, the tick finalizes the forecast once the grace window has passed.

A run of the month made after it has ended replaces the forecast, because a completed run supersedes the completed regular runs of its period. That holds while the period is not finalized, so with auto-finalization on, the replacing run has to come before the tick finalizes the forecast. A finalized period refuses `tally-engine run --period` and changes only through `tally-engine correct`.
