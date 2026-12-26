<!-- planwerk-agent: captured from b42labs/tally#27 -->

# Index builds on ingested tables run outside a transaction

**Summary**: Index an existing table that ingestion writes in a `-- +goose NO TRANSACTION` migration (`WITH (timescaledb.transaction_per_chunk)` on the `events` hypertable, `CONCURRENTLY` on a plain table, no `IF NOT EXISTS` on the build, `IF EXISTS` on the drop, and a drop of each name before its build when a direction runs several statements), and repair stored values too long for the btree before the build.

A plain `CREATE INDEX` takes a SHARE lock on the table for the length of the build, and ingestion writes into that table, so ingestion stops until the index is there. On a hypertable the lock is held on every chunk until the last one is built. The per-chunk form releases each chunk's lock as that chunk finishes.

Neither form is atomic, so plan for a run that dies partway:

- A failed concurrent build leaves an INVALID index, which the planner ignores. A failed per-chunk build leaves the chunks it finished indexed. `IF NOT EXISTS` on the build would record the migration over that leftover, so the statement does not use it. Without it, a rerun of a single build fails loudly, and the fix is to drop the index and rerun.
- The directive covers the whole file, so the Down direction runs outside a transaction too. If the rollback dies after the drop and before goose removes the version row, only `DROP INDEX ... IF EXISTS` lets the rollback run again.

## Several statements in one direction

Migration 0007 builds `idx_current_resources_stats` and then drops `idx_current_resources_fleet`. goose records it only after both, so a run can build and then die, and a bare build fails on every rerun. Each build, in Up and in Down, therefore follows `DROP INDEX CONCURRENTLY IF EXISTS` of the name it builds. A rerun clears an INVALID or finished leftover and builds again, with no operator running DDL. `IF NOT EXISTS` would skip the rebuild of an INVALID index and then drop the old one.

Build the new index before dropping the old one, so a first run leaves no read without an index. A rerun can leave reads without it while it rebuilds, and 0007 accepts that. `migrate_test.go` reruns 0007 in both directions.

## Replace an index rather than add one

`projection.Apply` upserts `current_resources` inside the ingest transaction, so every index over the columns an update touches is maintained per folded event. Migration 0007 therefore built the statistics index as the fleet index's columns plus `project_id` and dropped the fleet index. The fleet gauge groups by a prefix of the new columns and keeps its index-only scan.

No timeout is set on the whole migration session. A session-wide `lock_timeout` would change every migration in the chain, and a timeout on a concurrent build could leave it INVALID.

A length bound in `Validate()` reaches only events validated after it exists. One stored value too long for the 2704-byte btree limit aborts the build, and a value that fitted an older index can be too long for a new one that adds columns in front of it. Migration 0005 therefore truncates long `current_resources.state` values before its build. It cuts to 128 characters for a 512-byte bound, because `left()` counts characters and a UTF-8 character takes at most 4 bytes. The repair changes the projection only. The original event stays in `events`, so a replay writes the long value back.
