<!-- planwerk-agent: captured from b42labs/tally#136 -->

# A partner's payout is read through the export package

**Summary**: Read what a run owes its partners through `export.Load`, `export.LoadKickbacks` or `export.LoadIndex`, never with a SQL sum over `adjustment_records`.

`adjustment_records` holds one row per applied adjustment, and a row of type `kickback` names the partner in `beneficiary`. A regular run owes those rows as they stand. A correction applies every adjustment to the whole month again under its own `run_id`, so its kickback rows are not what it owes. `loadKickbacks` in `internal/engine/export/kickbacks.go` reads the rows of the correction and of `corrects_run_id` in one snapshot and returns `DiffKickbacks(old, current)`, which is new minus old. All three loaders go through it.

A `SUM(amount) ... GROUP BY beneficiary` across runs pays a corrected month more than once. It also counts superseded runs, whose rows stay in the table. Decision D8 of `roadmap/05-phase-5-commercial-pricing.md` put kickbacks in a table so that reporting has a queryable source. The engine sums them in Go over `ListAdjustmentRecords` instead, so a regular run and a correction share one code path. The `kickbacks` subcommand, the JSON and CSV exports, the Reporting API and the console read the settlement this way. A new consumer does the same, because a second implementation of what a partner is paid would drift from the first.

For one run's total per partner and currency, the console's run page reads `kickback_total` and `projects` off the rendered `kickbacks.json` (`readSettlement` in `internal/console/httpui/runexport.go`) and does not add up the rows again.

## What a month owes

- A month owes the regular run's settlement plus the differences of its finalized corrections. Each correction diffs against the run it names in `corrects_run_id`, which is the latest finalized run ([[correction-diffs-against-the-latest-finalized-run]]), so the differences add up without double counting.
- `export.PeriodRun` resolves a month to its regular run: the finalized one, or the completed one while the month is open. Name a correction with `--run` to report its differences.
- Only `amount` adds up across runs. A key whose amount did not move is left out even where its `base` moved, so summed bases can differ from the corrected base.
- Collect a partner's kickbacks from every completed or finalized run of the period, not only from the runs that hold a row for that partner. A correction stores only the kickbacks it still settles, so a kickback it takes away leaves no row behind.

## The diff follows the credit note

`DiffKickbacks` keys on the statement key, relation, scope and six-place rate, which is `corrections.AdjustmentKey` without the type. It drops a zero amount difference as `corrections.DiffAdjustments` does, and it adds or takes back whole a kickback that only one side holds. Change the two diffs together, so that a partner's settlement keeps following the customer's credit note.
