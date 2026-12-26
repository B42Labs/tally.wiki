<!-- planwerk-agent: captured from b42labs/tally#163 -->

# Only the migrate subcommands change a database schema

**Summary**: Only the `migrate` subcommands of `tally-reporting-admin` and `tally-engine` apply schema migrations, each chain books in its own goose version table, and a rollback needs a database dump and stopped writers first, and the table a sync fills and ingest reads comes back before the Reporting API scales up again.

A schema change is an operator's decision, not a side effect of a pod restart or a scheduled run. The Reporting API server runs no DDL, and the other engine subcommands apply no migration. `tally-engine ensure-console-role` and `ensure-reporting-role` do run DDL: they create or update login roles and grant them their reader role, and change no table.

Run the subcommands before a build that needs a new migration. The prod overlay does this on every apply, through the Job `tally-migrate` of the `deploy/kubernetes/components/migrations` component. The dev overlay does not list that component and leaves the step to `make migrate`, which covers both chains.

Each service's `store.Migrate` applies the chain embedded in the binary through `internal/core/dbmigrate`, and the integration tests call the same helper, so they run the same chain. It takes a session advisory lock on a single connection. Without the lock, two concurrent runs read the same version, and one fails with a duplicate-key error.

## Version tables

The reporting chain books in `goose_db_version` and the engine chain in `goose_db_version_engine`. With one shared name, an engine binary pointed at the reporting database would read that chain's version, find it higher than its own, and pass its schema check on a database with none of its tables. The reporting chain keeps goose's default name because deployed databases book there. A rename would make them read as never migrated and re-apply the chain.

## The engine's schema check

Every database-backed engine subcommand except `migrate`, `migrate-status` and `migrate-down-to` runs `CheckSchema` before its first query and refuses a database that is behind the build. Only SQLSTATE `42P01` (the version table does not exist) reads as version 0. Any other failed read is an error, because a check that passes on a read it could not make disables itself where it is needed.

## Adding a migration

- Raise `Version` in the chain's `embed.go`. The engine's check and the Reporting API's readiness compare the database with this constant. Without the raise, a database that lacks the new migration still passes.
- Do not install or upgrade the TimescaleDB extension in a reporting migration. That needs superuser, which the migrating role usually lacks. `0001_init.sql` checks for TimescaleDB 2.13 or newer and fails with an error that names the problem.
- If the down drops a table that a sync fills and ingest reads, add the table to the `--table` lists of the rollback block's `pg_dump` and `pg_restore`.

Both chains ship down migrations. `migrate-down-to <version> --yes` runs them, and `migrate-status` reports which migrations a database carries.

A fresh cluster stays unready until the reporting chain is applied. `make up` runs `make migrate` before it waits for the `reporting-api` rollout.

## Rolling a chain back

A rollback drops data, and neither CLI copies anything first. The down migration of `migrations/engine/0002_adjustment_records.sql` runs `DROP TABLE adjustment_records`. The table's trigger is a row trigger, which does not fire on DDL, so the drop goes through ([[finalized-runs-are-immutable]]). The next `migrate` re-creates the table empty, and `migrate-status` then reports the chain healthy. Nothing after the rollback shows that the rows are gone, so a dump taken first is the only copy.

Stop the writers before the first down migration runs. Readiness does not stop them: a Reporting API pod leaves the Service only after the schema has gone backwards, and until then its writes fail against objects being dropped. An event the API answered 200 has already left the collector's outbox ([[collector-deletes-an-event-only-after-a-200]]), so a rollback that drops such a row leaves no second copy to send again. Suspend the engine's CronJob `tally-engine` and wait out its running Job first ([[the-period-lock-is-tried-and-never-waited-for]]). The down of reporting migration 8 (`migrations/reporting/0008_engine_reader_role.sql`) revokes the `SELECT` the engine reads this database through, so any target below 8 needs the CronJob suspended too.

A table that a sync fills and ingest reads has to be back before the Reporting API answers. The down of reporting migration 12 (`migrations/reporting/0012_size_names.sql`) drops `size_names`, and the next `migrate` re-creates it empty. A sync cannot refill it in time: it runs only once the API is up, and the collectors then deliver their backlog. Those events would be stored with the volume type id, and stored events are never rewritten. The rollback block therefore dumps `size_names` after the API pod is gone, because a sync can store newer rows until then. It restores the rows after `migrate` with `pg_restore --data-only --strict-names`.

The step-by-step procedure, with the dump, the suspend loop and the restores, is in `docs/how-to/engine/migrate-both-databases.md` under "Roll a chain back".
