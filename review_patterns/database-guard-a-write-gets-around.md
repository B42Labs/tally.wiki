<!-- planwerk-agent: captured from b42labs/tally#34 -->

# Review Pattern: Database Guard a Write Gets Around

**Review-Area**: reliability
**Detection-Hint**: A trigger that refuses writes to enforce an invariant: an operation missing from `BEFORE ... ON`, `COALESCE(OLD.x, NEW.x)`, an unqualified table name in the function body, a status filter on a `SELECT ... FOR SHARE`, or no lock on the row the rule reads
**Severity**: CRITICAL
**Category**: correctness
**Applies-When**: A change adds or edits a trigger or trigger function that refuses writes, or adds a table such a trigger has to guard
**Sources**: b42labs/tally#34

## What to check

- Does the trigger fire on every operation that changes the protected value? If the value is a sum over rows, `INSERT` changes it too. A row-level trigger does not fire on `TRUNCATE`.
- On `UPDATE`, does the function check both the old and the new parent? `COALESCE(OLD.run_id, NEW.run_id)` never reads `NEW` when `run_id` is `NOT NULL`.
- Can another transaction change the parent's status between the trigger's read and the write? Lock the parent row by id and test the status on the locked row. A status filter in the locking query applies below the lock, so a row that still has the old status is never locked.
- Does the function schema-qualify its tables and pin `search_path` with `pg_temp` last? An unqualified name resolves in the caller's session, where a temporary table comes first.
- Does the new lock make a writer that later updates the parent escalate its lock? That writer takes the stronger lock before its first guarded write.
- Does a test attempt each refused operation, including a write that runs while the status change is still uncommitted?

## Why it matters

The guard reads as complete while a write goes around it. Review of the engine's first migration found that records could be inserted into a finalized run or moved into one, that a temporary table named `runs` could replace the real one, that a concurrent finalize could commit between the status read and the write, and that the first lock added against this did not lock the row. The tests for update and delete on a finalized run passed before any of these were fixed. The working lock then allowed two writers of one run to deadlock unless they lock the run row first.
