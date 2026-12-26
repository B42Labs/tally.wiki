<!-- planwerk-agent: captured from b42labs/tally#39 -->

# An amount past its column is refused before the first insert, and the error names its source

**Summary**: Check every amount a run writes into a `NUMERIC(14,2)` column against 999999999999.99 before the first insert, and fail with an error that names where it came from: the statement key, the resource and dimension, or the adjustment relation.

A usage value reported in the wrong unit can rate into an amount the column cannot hold. The database then refuses the row with a numeric overflow against the column, and that error names neither what was rated nor the event the amount came from. The event is immutable, so every re-run of the period fails the same way until someone finds the source by hand.

## Where the checks are

- `ratedRows`, `deltaRows` and `adjustmentRows` in `internal/engine/runs/store.go` check while they build the rows, before the write transaction. `deltaRows` checks the old amount, the new amount and the difference, because the difference of two amounts that fit need not fit.
- `statements.CheckTotals` checks statement totals. `statements.Persist` runs it before its first insert, and `RateToDate` runs it before it stores a cost snapshot.

`Persist` checks every total first because a caller without a transaction would keep the statements written ahead of the oversized one. Its retry would then fail on the unique key over `(run_id, project_id)` instead of on the range.

No check caps an amount or skips a row. A new money column of a run gets the same check.
