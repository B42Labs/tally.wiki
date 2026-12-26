<!-- planwerk-agent: captured from b42labs/tally#39 -->

# A run writes all of its output in one transaction or none of it

**Summary**: Write everything a run produces, together with the supersede of the run it replaces and its completion, inside the one `write` transaction in `internal/engine/runs/runs.go`, so that a failed run leaves the previous completed run standing.

A period's numbers stay valid until the new ones are complete. A broken pricing model or a violated invariant costs a failed run and not a month of billing. A reader never sees a completed run with half its records, or two completed runs of one kind for a period.

## The shape of a run

1. Check what can refuse the whole run, such as the period status and the pricing model, before the run row exists. A period that nothing prices leaves no run behind.
2. Insert the `running` row and commit it alone, so that a killed process leaves a row to reclaim.
3. Meter, rate, attribute and render in memory. Build the rows and run their range checks.
4. In `write`: `LockRun`, the records and statements, `SupersedeCompletedRuns` for the run's kind, `CompleteRun`, commit.

## Ending a run

`CompleteRun` and `FailRun` move a row only from `status = 'running'` and return the row count. Keep that filter. `trg_runs_immutable` fires only when the old status is `finalized`, so the database would let a `failed` run become `completed`. When `CompleteRun` moves no row, `write` rolls the records back. When `FailRun` moves none, the error says only that the run is no longer `running`, because a reclaim and a lost commit acknowledgement both lead there.

A failed run keeps its `stats`, with `error` and what the passes counted up to the failure.

## Cancellation

The failure record, the period unlock, and the rollbacks of the write transaction and the reporting snapshot run on `context.WithoutCancel` with the 10-second `bookkeepingTimeout`. Without the detached context a canceled run stays `running`. Without the timeout, a rollback against a host that stopped answering can outlast the pod's termination grace period before the failure is recorded.
