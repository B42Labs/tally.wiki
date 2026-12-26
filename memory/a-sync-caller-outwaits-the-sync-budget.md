<!-- planwerk-agent: captured from b42labs/tally#51 -->

# A caller of the sync route waits out the run's budget and its closing writes

**Summary**: Give every client of `POST /internal/sync/{cloud}` a timeout of at least `TALLY_REPORTING_SYNC_BUDGET_S` plus 20 seconds (65 by default), because a client that hangs up cancels the run and records it `failed`.

The route runs the sync inside the request. `SyncCloud` derives the run's context from the request's context, so a closed connection stops the run. A failed run does not move the bound the next one starts from (see [[a-sync-never-re-dates-a-delete]]). A client that waits less than a cloud's runs take therefore fails every one of them.

## Where the 20 seconds come from

- The budget bounds the sync itself, 45 seconds by default.
- The two writes that end a run each use a context detached from that budget, bounded by a `completionBudget` of 10 seconds. A run can return 20 seconds past its budget.
- The route sets its own write deadline to the budget plus a `syncAnswerMargin` of 15 seconds (`internal/reporting/httpapi/sync.go`). A run that ends later than that is still recorded in `sync_runs`, but its answer is lost.

## Callers

CronJob `tally-sync` takes its timeout from `SYNC_TIMEOUT_S`. The manifest test beside `sync.yaml` pins it to the default budget plus 20 and under `activeDeadlineSeconds: 540`, which caps a usable budget at 520. A deployment that raises the budget raises `SYNC_TIMEOUT_S` in its overlay too.
