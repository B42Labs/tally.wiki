<!-- planwerk-agent: captured from b42labs/tally#288 -->

# Reporting migrations bound their lock waits and add columns the previous release can write

**Summary**: A reporting migration adds each new column nullable or with a default, never `NOT NULL` without one (0011 is the only exception), sets `SET LOCAL lock_timeout = '3s'` in both Up and Down when it alters a table, and adds a CHECK or foreign key to a large table as `NOT VALID` once a preflight has shown its rows are clean.

`tally-reporting-admin migrate` runs first in a deploy. Readiness refuses a database older than the build and accepts a newer one, so the previous release keeps reading and writing the schema until the rollout ends.

## New columns

The previous release's upsert does not name a column added after it was built. An insert from that release gets the column's default or NULL, and an update leaves the column as it was. A new column therefore takes a constant default, as migration 0016 uses, or stays nullable. Migration 0014 is nullable and adds a trigger that sets `state_since` to NULL on an update that changes `state` and leaves the column as it was.

That trigger does not catch every stale value. An old-release write that ends in the state the row already had, such as one batch that takes a volume from `available` to `in-use` and back, keeps the older instant. The background pass skips the row because the value is not NULL. A projection rebuild repairs it. The review of #288 left this open.

A `NOT NULL` column without a default breaks every upsert of the old release, updates of existing rows included, because Postgres checks `NOT NULL` on the proposed row before it resolves `ON CONFLICT`. Ingestion inserts events and folds them into `current_resources` in one transaction, so a batch that stores a new event fails as a whole on the old pods.

Migration 0011 is the one exception, and it is not a model for a new column. It adds `current_resources.first_event_at`, backfills it and sets it `NOT NULL` with no default and no trigger. A pod from before 0011 therefore cannot fold any event into the projection once the migration has run, whether it is waiting for the rollout to end or was rolled back onto a schema that keeps the column.

`internal/reporting/store/migrate_test.go` runs the previous release's upsert against the new schema for the columns of 0014 and 0016.

## Locks

`ALTER TABLE` takes `ACCESS EXCLUSIVE`, and Postgres queues every later request for the table behind a waiting one. A metering run reads `projects` inside one `REPEATABLE READ` transaction that lasts the whole run. A migration that waits without a bound therefore stalls every request that reads the table for as long as that run holds its reader. With `lock_timeout`, the statement fails with SQLSTATE `55P03`, and the operator reruns the migration.

`SET LOCAL` ends with its transaction, and goose runs each direction in its own transaction, so Down sets it again. Set it in each migration rather than for the whole session. A session-wide timeout would also reach the concurrent index builds of the chain, and a timeout that interrupts one of those can leave an INVALID index. See `memory/index-migrations-do-not-block-ingestion.md`.

The timeout bounds the wait, not the hold. Once the lock is granted, a CHECK or foreign key added without `NOT VALID` scans the whole table while the lock is held. Migration 0010 adds `current_resources_virtual_key` as `NOT VALID`, because its preflight has already counted the offending rows. The lock then covers the catalog write alone, and Postgres still enforces the constraint on every later insert and update. It adds `projects_virtual_key` without `NOT VALID`, because `projects` holds one row per project and validates at once.

Migration 0011 rewrites rows to backfill a column and sets it `NOT NULL` under the lock. It accepts that cost, because filling the column means writing every row.

## Tightening a value that was free text

Migration 0010 reserves `meta` and `partner`, which deployments could already hold in `platform`, `cloud` and `resource_types`. Before it takes any lock stronger than `ACCESS SHARE`, it counts the offending rows and fails with the count. Only the `projects` error carries a hint with the query that lists the rows. The hint for `current_resources` says that renaming those rows lets the chain through, and that a projection rebuild then leaves the affected keys stale and names them until their events are gone. Only the operator knows which real cloud a row belongs to, so the chain refuses to run rather than rewrite them.

A count alone guarantees nothing. The old release keeps writing during the rollout, and a projection rebuild replays old events, so the constraint enforces the rule on every later write.

The constraint binds the previous release too. An ingest batch that holds an event under a virtual literal fails as a whole on the old binary, because the projection write behind that event is refused, and the collector offers the batch again. From the migration on, the database refuses such a write from every binary.

## Rollback

Down sets `lock_timeout` again and drops with `IF EXISTS`. An operator may have dropped a constraint or column by hand. A bare `DROP` would then fail, leave the version recorded as applied, and force an edit of `goose_db_version`.
