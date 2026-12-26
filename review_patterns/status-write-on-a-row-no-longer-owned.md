<!-- planwerk-agent: captured from b42labs/tally#39 -->

# Review Pattern: Status Write on a Row the Process May No Longer Own

**Review-Area**: reliability
**Detection-Hint**: An `UPDATE` that ends or takes over an in-progress row with `WHERE id = $1` alone or without reading the row count; a cleanup that declares a worker dead from a status or an age alone; a reclaim called outside the lock the worker holds
**Severity**: CRITICAL
**Category**: correctness
**Applies-When**: A change adds or edits a status column that a long-running process owns, a statement that ends such a row, or a cleanup that fails or takes over rows left in progress
**Sources**: b42labs/tally#39

## What to check

- Does each update that ends an in-progress row name the status it moves from, such as `AND status = 'running'`, and return the row count? On zero rows, does the caller roll back the output written with it?
- Would the database refuse the wrong transition without that filter? A trigger that fires on one old status lets every other transition through.
- What shows that the worker is gone? A status alone shows nothing. A lock can be lost while the process runs. An age bounds only the callers that have a deadline, so check every entry point, including commands run by hand.
- Does every caller of the cleanup take the worker's lock, including a scheduler that cleans up before it decides whether to start a worker?
- When zero rows move, does the message state only what was observed? A reclaim and a lost commit acknowledgement both leave the row in another status.
- Does a test run the cleanup while a live worker holds the lock, and try to end a row that was already failed?

## Why it matters

A live run loses its work, or a dead one comes back and replaces newer numbers. Review of the engine's run lifecycle found that `CompleteRun` and `FailRun` wrote over any status, and that the reclaim inferred a dead process from the `running` status alone. A later fix had the scheduler reclaim without the period lock, where the two-hour age did not protect a manual run: a long one would be failed while still metering, and its whole write rolled back.
