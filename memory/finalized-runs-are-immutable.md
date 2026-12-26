<!-- planwerk-agent: captured from b42labs/tally#287 -->

# A finalized billing run is immutable and late data becomes a correction

**Summary**: Database triggers refuse inserts, updates and deletes of a finalized run's records and updates and deletes of its `runs` row, so give each new run-scoped record table the `forbid_finalized_mutation` trigger on all three operations, add a column to such a table with a constant default rather than a backfill, lock the run `FOR NO KEY UPDATE` before writing its records, and settle late events through a correction run.

Finalized records may already sit in a billing or ERP system, and editing them would leave two versions of one invoice. The rule is enforced in the database, not only in application code, so a script run by hand cannot change a finalized run's records with an ordinary write.

## What the triggers cover

`forbid_finalized_mutation`, defined in `migrations/engine/0001_init.sql`, guards `usage_records`, `rated_records`, `project_statements`, `correction_deltas` and `adjustment_records`. Each of these triggers is `BEFORE INSERT OR UPDATE OR DELETE`, which is wider than the roadmap's `UPDATE OR DELETE`. A run bills the sum over its records, so an added row moves the total as much as a changed one. No legitimate flow needs inserts open, because a correction writes under its own `run_id`, which is not finalized while it writes.

`trg_runs_immutable` guards the `runs` row with `WHEN (OLD.status = 'finalized')`. The guard tests the status the row has before the update, so it refuses changes to a finalized run and nothing else. Updates and deletes of a run in any other status pass, including the finalizing update that moves a `completed` run to `finalized`. The run trigger has its own function because `runs` has no `run_id` column.

## Keep these when you change the record function

- It reads both `OLD.run_id` and `NEW.run_id`, so an update cannot move a record into a finalized run.
- It does not read `corrects_run_id`, and it must not. A later correction names a finalized run there on the rows it writes under its own run. `finalize_integration_test.go` pins that this write goes through.
- It locks the run rows `FOR SHARE`, filters on the ids alone, and reads the status off the locked row. A status filter in the `WHERE` clause applies below the lock: a run this transaction still sees as `completed` would stay unlocked, and a concurrent finalize could commit before the write. `TestFinalizeDuringARecordWrite` pins this.
- It names `public.runs` and pins `search_path` with `pg_temp` last, so a temporary table called `runs` cannot replace the real one (CVE-2018-1058).

`FOR SHARE` conflicts with the `FOR NO KEY UPDATE` that a plain update of `runs` takes. A transaction that writes a run's records and also updates its row calls `LockRun` first, as `write` in `internal/engine/runs/runs.go` does. Taking the stronger lock later deadlocks two writers of one run.

## Adding a column to a record table

The triggers refuse an `UPDATE` of a finalized run's rows, so a migration cannot backfill them. Give a new column a constant default that is right for the rows already there, as `migrations/engine/0010_application.sql` does with `application TEXT NOT NULL DEFAULT 'untagged'`. Adding such a column rewrites no row and fires no row trigger.

- A run writes with `COPY`, which evaluates no default for a column it names, so `usageRows` and `deltaRows` in `internal/engine/runs/store.go` set the value themselves.
- Migration 10 alters `usage_records` before `correction_deltas`, the order a run writes them, so the migration and a correction in progress wait for each other in one order.
- Migration 10 sets no `lock_timeout` and waits for a run that is writing its records, so the upgrade guide has the operator apply it off the hour.
- A rollback drops the column with the values of finalized runs. The next `migrate` adds it back with the default, and those rows cannot be written again, so only a restore of the whole dump brings the values back.

## Limits

The triggers are row-level, so `TRUNCATE` fires none of them. `billing_periods` has no trigger. A check constraint lets a period read `finalized` exactly when `finalized_run_id` and `finalized_at` are both set, and `tally-engine run` refuses a finalized period.

## Period lifecycle

A period moves from `open` to `grace` to `finalized`. The grace period defaults to 72 hours (`TALLY_ENGINE_GRACE_HOURS`), so buffered and reconciled events can arrive first. A person finalizes the run unless `TALLY_ENGINE_AUTO_FINALIZE` is set. A completed run supersedes the previous completed run of its kind for the period. Superseded records stay in the database for audit, and no export includes them. A regular run refuses a finalized period.

`tally-engine correct` meters the whole period again and stores the differences to the latest finalized run as deltas, with one credit note per affected project. The design re-meters in full rather than diffing incrementally, because a full re-meter is deterministic and incremental diffing adds no correctness. A correction run can be finalized and corrected in turn. See [[correction-diffs-against-the-latest-finalized-run]] for what it diffs against and stores, and [[a-correction-keeps-prices-and-clouds-and-measures-again]] for what it reads.
