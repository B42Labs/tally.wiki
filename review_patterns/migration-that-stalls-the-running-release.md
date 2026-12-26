<!-- planwerk-agent: captured from b42labs/tally#293 -->

# Review Pattern: Migration That Stalls or Breaks the Running Release

**Review-Area**: reliability
**Detection-Hint**: In a reporting migration: an `ALTER TABLE` whose Up or Down sets no `SET LOCAL lock_timeout`; a `CHECK` or foreign key added without `NOT VALID` to a large table; a `DROP` in Down without `IF EXISTS`; a new constraint that stored rows, stored events or the previous release's writes can violate; a row count that is the only guard of an invariant; two or more tables altered in one direction in an order other than the one the running writers lock them in
**Severity**: CRITICAL
**Category**: reliability
**Applies-When**: A change adds or edits a schema migration of a table that a running service reads or writes
**Sources**: b42labs/tally#54, b42labs/tally#293

## What to check

- Do both directions bound the lock wait? `SET LOCAL` in Up does not reach Down, which runs in its own transaction.
- How long is `ACCESS EXCLUSIVE` held once granted? `lock_timeout` does not bound a validation scan. If a preflight has shown the rows to be clean, add the constraint `NOT VALID`.
- Can the previous release still write a row the constraint refuses? Does that fail one item or a whole ingest batch?
- Can stored events fold into a row the constraint refuses? A projection rebuild must not abandon the other keys because of it.
- Can Down run after an operator dropped the object by hand?
- Does a test hold a reader open and expect `55P03` in each direction?
- Does a direction that alters several tables take them in the order the writers lock them, usually parent before child? Check Up and Down. Migration 0018 alters `instance_usage_measured_days` before `instance_usage_days`, the order of a measure pass and of the retention delete. A reader that names them the other way round, as `ListInstanceUsageTrend` does, can still deadlock with it. A migration cancelled that way changes nothing and is rerun.

## Why it matters

A waiting `ACCESS EXCLUSIVE` queues every later lock request behind it, so one long read stalls the API for as long as it lasts. Review of the migration that reserved `meta` and `partner` found no timeout on Up, then a full scan under the lock and no timeout on Down. It also found a Down that could not get past a hand-dropped constraint, a row count that did not stop the old release from writing refused rows, and a rebuild that one old event aborted for the keys after it. A migration that locks two tables against the writers' order can deadlock with them, and Postgres then cancels one side. Review of migration 0018 found its Up altering the child table first.
