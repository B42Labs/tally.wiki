<!-- planwerk-agent: captured from b42labs/tally#287 -->

# An unpaginated read is bounded and refuses instead of truncating

**Summary**: A read that cannot paginate and grows with what collectors write has a hard bound, answers 422 above it instead of a truncated result, never materializes more than one row past it, and also bounds the time window when it aggregates `events`.

An unbounded read is an unbounded memory cost per request, and the number of rows is set by what collectors write, which this service does not control. A silently short history reads as a complete one. The lifecycle view is how a bill is explained later, so a short history would explain the wrong bill. The per-resource history and lifecycle cannot paginate: WP 1.8 fixes them as the full ordered history, and the lifecycle fold needs all of it.

## Bounds

- Per-resource events and lifecycle reads: 10,000 events, `urn:tally:error:history_too_long`. The refusal points the caller at `GET /api/v1/events`.
- Project summary: 100,000 events, `history_too_long`.
- Resource and event statistics: 10,000 grouped rows, `urn:tally:error:result_too_large`.
- Event statistics window: 400 days, `result_too_large`, refused before the count query. It is a year and a month, the longest span a dashboard is expected to ask for. Change that number if longer archive queries are wanted.

The bounds on rows do not bound bytes. Ingestion does not cap a payload's size, so one row can be large. A payload cap is left for a follow-up: it needs a per-item rejection reason and a dead-letter row, not a failed request. A fold that needs no payload leaves the column out, as the project summary does.

## How to apply it

- When the rows are the cost, count first with `SELECT count(*) FROM (SELECT 1 ... LIMIT bound+1)` under the same filters and scope. A sqlc `:many` query materializes every row before the handler sees one, and a plain `count(*)` cannot stop early.
- Count the set the read returns. The project summary reads the whole history of every resource the project touched ([[project-totals-fold-whole-histories]]), so `CountProjectFoldEvents` counts that join. A count of the project's own events bounds nothing: one event after a transfer pulls in a long history.
- Then read with `LIMIT bound+1` and refuse again, because an event can arrive between the two queries.
- A `LIMIT` behind a `GROUP BY` bounds the answer and not the read, because the database aggregates every matching row first. The event statistics therefore bound `to - from`. A bound on the number of buckets was tried and replaced, since it admitted about 27 years at a daily interval. The resource statistics read the whole projection and bound the grouped rows only.
- A refusal names only what lowers the count. The statistics queries can group by more dimensions than the request asks for, and the handler adds the rows up, so a coarser `group_by` does not help. The one exception is `application` on the resource statistics. Only a request that names it runs the query that counts along it, so leaving it out does lower the count. The route therefore has two refusal texts, `largeFleetDetail` and `manyApplicationsDetail`.
- The console answers `history_too_long` and `result_too_large` with 502 `the Reporting API refuses a read this large`, and shows any other 422 as a refusal of the viewer's own request. Give a new bound on a read the console makes one of these two types, or add its type to that case in `failFrom` in `internal/console/httpui/errors.go` ([[console-error-pages-keep-error-text-in-the-log]]).

## A new resource dimension gets its own query

`CountCurrentResourcesGrouped` answers from `idx_current_resources_stats`, which `TestCountCurrentResourcesGroupedNeedsNoSeqScan` guards. The index already holds five columns of up to 512 bytes, 2560 of the 2704 bytes a btree tuple may have, so `application` is in no index. `CountCurrentResourcesGroupedByApplication` reads the table and runs only when the request names `application`. Adding the column to the first query would have cost every caller the index and pushed some over the bound.
