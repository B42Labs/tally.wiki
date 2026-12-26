<!-- planwerk-agent: captured from b42labs/tally#248 -->

# The console writes nothing and never re-meters or re-rates

**Summary**: Keep `tally-console` a reader: it calls the Reporting API with `GET` only on a `read_all` token and never an admin one, reads the engine database only through `internal/console/store` as the `SELECT`-only role `tally_console`, shows charges as runs stored them, never re-metered or re-rated, and totals a billing period over its `completed` and `finalized` runs.

The console shows what Tally already holds. Projects, resources, lifecycles, stats and refused events come from the Reporting API over HTTP, and the console does not open the Reporting database. Billing periods, runs, statements, pricing versions and correction deltas come from the engine database.

## Why the engine database is read directly

The engine runs as a scheduled job and serves no read API. Issue #124 named one as the durable fix and left it out of scope, and #248 left it out again. `internal/console/store` is the seam where such an API would be swapped in, so keep SQL and `pgx` types inside that package. One `pgx` value crosses it today: `internal/console/httpui/errors.go` tests `errors.Is(err, pgx.ErrNoRows)` to answer a missing row with 404. A replacement store has to keep that answer, or a missing row renders as a 503.

The Reporting API has since gained its own read of the engine database (`internal/reporting/costs`, connected as `tally_reporting`) and serves rated cost under `/api/v1` to `read_all` tokens. The console's API client calls none of those routes. They read only `completed` and `finalized` runs, while the console's period page also lists `running`, `failed` and `superseded` ones, so moving the console onto the API takes more than a new store.

## Credentials that cannot change anything

The API and the database enforce that the console only reads, so a takeover of the process a browser reaches cannot change a project's attribution or a statement. Until #251 the console took an admin token and the database owner's connection, and reading only was a convention in its code.

- The token carries `read_all`. A new route the console reads has to accept `read_all`; do not give the console an admin token for it.
- `GET /api/v1/rejected-events` was the one route that needed an admin token, and it takes `read_all` since #251. The price is that a refused item has no project to be scoped by, so every `read_all` token reads the raw JSON of every collector's refused items. A `project` token is answered 403.

## Writing nothing

- The API client sends only `GET`.
- `internal/console/store/queries.sql` holds only reads. A deployment connects as `tally_console`, a member of `tally_console_reader` (see [[engine-database-logins-are-set-on-every-deploy]] for how the login role is created).
- Engine migration 3 grants that role `SELECT` table by table. A query over another table needs its grant in a new migration. The console store's integration tests connect as `tally_console`, so a missing grant fails there.
- The one `POST` route, `/theme`, only keeps the viewer's theme in a cookie.

## Charging nothing of its own

Every charge comes from a run's records or a stored statement. The console adds stored amounts where a page needs a sum, one sum per currency where currencies can differ. Where the engine owns the arithmetic, the console calls the engine's function: `export.LoadKickbacks` for what a partner is owed (see [[partner-payouts-are-read-through-loadkickbacks]]) and `export.BuildRollup` for a meta-project (see [[a-rollup-reads-membership-when-it-is-asked-for]]). Do not multiply usage by a price in a handler.

## Which runs a period total covers

A period total counts every run that stands: `completed` or `finalized`, the two statuses an export reads (`export.Exportable`). `superseded`, `failed` and `running` runs count for nothing.

- The project page, the period page and the meta-project rollup use `standingStatuses` in `internal/console/httpui/projects.go`. The partner settlement gets the same set from `ListRunsSettlingFor` in `queries.sql`.
- A correction adds to the period and does not replace the run it corrects. Its statement's total is the difference, so the regular run plus the credit notes is what the project is charged.
- A `completed` correction counts although it is not finalized and the next `correct` supersedes it. The total is then provisional. [[correction-diffs-against-the-latest-finalized-run]] says what a month owes from finalized corrections.
- Counting `finalized` runs alone would show an open month, whose regular run is `completed`, as charged nothing.
