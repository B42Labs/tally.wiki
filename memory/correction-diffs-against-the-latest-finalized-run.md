<!-- planwerk-agent: captured from b42labs/tally#40 -->

# A correction diffs against the latest finalized run and stores the whole month again

**Summary**: Find a month's latest finalized run with `LatestFinalizedRun`, not `billing_periods.finalized_run_id` (which keeps naming the regular run), and keep each correction storing its full re-metered records beside its deltas, because the next correction diffs against them.

`billing_periods.finalized_run_id` and `finalized_at` say which run closed the month. Finalizing a correction moves its `runs` row to `finalized` and leaves the period row alone, so `periods list` and `export.PeriodRun` still resolve the month to the regular run.

## The baseline

- `LatestFinalizedRun` picks the newest `finalized` run of the period by `started_at`: the regular run for the first correction, the last finalized correction after that. `corrects_run_id` names it on the correction run and on every delta, and `detect-late` measures lateness against it.
- A diff against the regular run would book an earlier correction's changes twice. In `correct_integration_test.go`, a further late power-off credits 14.40 against the first finalized correction, where a diff against the regular run would credit 38.40.
- A completed, unfinalized correction is not a baseline. The next `correct` diffs against the same run, finds the same deltas and supersedes it. `SupersedeCompletedRuns` takes the run kind, so a period holds at most one completed run per kind. A repeated `correct` yields no delta only after the first correction is finalized.
- `Finalize` takes the same period lock as `Correct`, so the baseline cannot move during a correction.

## What a correction stores

A correction writes `usage_records`, `rated_records` and `adjustment_records` for the whole re-metered month under its own `run_id`. Its `correction_deltas` rows hold the differences of the rated amounts. Its `project_statements` rows are the credit notes, and adjustment differences appear only in those credit notes. The full re-rated statement documents are not stored.

- Do not trim a correction to the changed resources. `SumRatedByRun` and `baselineAdjustments` read its records as the next baseline. A key the baseline does not hold reads as 0.00 in `corrections.Diff`, so the next correction would charge those resources again.
- Never add up the rated records of a regular run and its corrections, because each run holds the whole month. A month owes what the regular run's statements say plus the credit notes of its finalized corrections.
- The Reporting API's cost and quantity reads fold in no correction. `BilledQuantities` reads the newest completed or finalized regular run. `WindowCosts` reads that same run and falls back to cost snapshots for a month without one.

## Credit notes

A note is stored under the key of the statement it corrects ([[statements-are-keyed-by-statements-key]]). An attributed project's deltas sit on its root's note, where the root is the one the correction's own attribution resolves.

The diff key carries the project that owned the resource, not the statement that billed it. A relation edited after the close therefore changes no amount the diff compares. It does change where a later credit lands. `Snapshot.Relations` reads every relation that overlaps the period as it stands when the correction runs. A tenant moved to another root by an edit that overlaps the period has its later credits on the new root's note, while its charge sits in the old root's statement from the regular run. An edit that leaves the tenant under the same root moves nothing.

## What detect-late is for

`detect-late` is a report and not the input of `correct`, which re-meters the whole month whatever the report says.

- It lists events dated inside the month whose `received_at` is strictly after the baseline's `stats.snapshot_at`. An ingest transaction that straddles the snapshot stays unlisted. The comparison has no margin, and `correct` still books those events.
- It takes no lock and does not filter by the baseline's clouds. After a `run --clouds`, it can list resources that `correct` leaves alone.
- It names at most 100 resources (`source.LateResourceLimit`) and counts the rest.

See [[a-correction-keeps-prices-and-clouds-and-measures-again]] for what a correction reads.
