<!-- planwerk-agent: captured from b42labs/tally#302 -->

# Rated cost is read from the engine database, and the API answers it to `read_all` alone

**Summary**: The Reporting API reads rated cost and the pricing model from the engine database through the SELECT-only login `tally_reporting`, never from a copy; its cost operations answer `read_all` tokens alone with no project-scoped view, its price list and estimates answer any token, and the gauges on `/metrics` carry per-project amounts without a credential.

Roadmap decision D1 in `roadmap/03-phase-3-metering-rating.md` has the engine read the Reporting database directly. The Reporting API reads the engine database the same way. `internal/reporting/costs` opens a second pool on `TALLY_REPORTING_ENGINE_DB_URL`, connected as `tally_reporting`, and nothing is copied into the Reporting database. The author decided this on #291. Every amount comes from the engine's rows and functions, so an answer and the export of the same run hold the same numbers.

A new cost answer is a query in `internal/reporting/costs`. Where the engine already owns the read, the package calls the engine's function over its own pool instead: `export.LoadKickbacks`, and `pricing.ForPeriod` for the pricing model, so that the API applies the rule a run applies. #302 planned a query of the package's own for the model and dropped it as a copy of the engine's. As a result `costs` imports the engine store's `sqlcgen`, which also holds write queries, and the read-only role is what refuses a write.

A table the package newly reads needs a SELECT grant in an engine migration, as [[read-only-database-access-goes-through-a-group-role]] describes. Engine migrations 6 to 9 put each such `GRANT` behind a check of `pg_roles` for `tally_reporting_reader`, so that a server where someone dropped the role still migrates.

## The pool is optional

Without `TALLY_REPORTING_ENGINE_DB_URL`, every rated-cost operation answers 404 `not_found` with the detail `this deployment serves no rated cost`. The pricing operations answer 404 with `this deployment serves no pricing model`. The problem type is the one an unknown run gets, so the detail is the only difference. The probes do not read the engine database ([[liveness-tolerates-a-database-outage]]).

## Who may see it

Each rated-cost operation requires `read_all`, and `admin` passes. A `project` token gets 403. The author decided on #291 that no project-scoped view of cost exists. Lowering the role of a rated-cost operation reverses that decision.

The pricing rates and price estimate operations take a `project` token. They read `pricing_models` and no run. Every token reads the rates of every platform the model prices: the author decided on #302 that a price list has no project to scope it by.

## Billing view and owner view

The per-project costs sum the line items of each stored statement or credit note, related costs included, by platform and resource type. `base` is that sum and `total` is the statement's stored total, so the breakdown adds up to what the statement shows before adjustments. The rated records are the owner view: one row per rated record, as `rated.csv` writes it. A project's billed cost comes from the per-project costs. The rated records show what each resource cost.

## Limits that stay

Each page of rated records sorts the run again, because no index carries the order of `rated_records`: `idx_rated_run` covers `run_id` alone. Correction deltas have their own index, `idx_delta_page` (engine migration 5). An index for rated records would sit on `usage_records`, where a plain build holds a write lock, and it would need a rewritten join. The rated-record and delta lists take at most 1000 items a page, and the per-project list at most 200, because each of its items decodes one stored document. A rated-cost read runs under a 30-second `statement_timeout` on a pool of four connections by default (`TALLY_REPORTING_ENGINE_DB_MAX_CONNS`).

Project tokens share that pool through the pricing operations. Each pricing request reads and validates the stored model again, because a later import can change which version rates a period. Neither the service nor a manifest under `deploy/kubernetes` rate limits these routes. Review of #302 found that project tokens can therefore exhaust the pool that the `read_all` cost operations use. A time-limited cache would serve a stale model after an import, and a semaphore adds a queue and a setting, so review left the choice to a person. It is open.

## The gauges on `/metrics` are the exception

`/metrics` carries no credential, and it exports amounts per project: the budget and cost to date of projects with a budget, the cost per day and its trend of the projects with the highest cost, and the rated cost of unattached volumes and of idle or oversized instances. Whatever can scrape `/metrics` or query the metrics store reads them, Grafana viewers included.

The alert rules of #290 read the budget and cost series, and the issue's acceptance criteria put those series on `/metrics`. The review of #290 flagged the exposure and left the choice open: a credential on `/metrics`, a `NetworkPolicy`, or a decision to accept it. Until a person decides, the exposure is unresolved. The base manifests publish `/api/v1` alone through the Gateway ([[gateway-publishes-only-api-v1-of-the-reporting-api]]). A change that publishes `/metrics`, opens the metrics store or adds a gauge with an amount widens who sees billed cost.
