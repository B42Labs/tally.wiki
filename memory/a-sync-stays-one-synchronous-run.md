<!-- planwerk-agent: captured from b42labs/tally#294 -->

# A sync stays one synchronous run, and a large cloud gets a larger budget

**Summary**: Keep a sync of a cloud one synchronous request that lists and corrects the cloud in a single run, give a cloud too large for it a larger deployment-wide `TALLY_REPORTING_SYNC_BUDGET_S` (not a listing paged across runs, a 202 to poll or a budget of its own), and hold a listing that sends one request per resource to half of the time the run has left.

A run whose budget ends during the listing books no correction, because the context error aborts it. A failed run does not move the bound the next run starts from, so the next run repeats the same work. A cloud whose listing the budget cuts short fails every run, no drift is corrected, and a resource it deleted keeps billing.

The change chose a configurable budget over paging the enumeration and kept the run synchronous.

## The alternatives that were turned down

- Paging the listing across runs. The missed-delete pass may call a row gone only for a type the run listed to its end (`enumerated` in `internal/reporting/reconciliation/sync.go`, see [[an-incomplete-listing-is-never-read-as-deletion]]). A listing spread over several runs needs persisted state about what earlier runs saw, and a different run model.
- Answering 202 and being polled. Every caller that reads the result from the response would change, and so would the contract of `POST /internal/sync/{cloud}`.
- A budget per cloud in the clouds file. The budget is an upper bound that costs nothing when a run finishes early, so a deployment sets it for its largest cloud.

## A listing that asks once per resource

The bucket listing sends one request per bucket. It runs after the other resource listings, under a child context that ends after half of the time the run has left (`halfOfTheTimeLeft` in `internal/reporting/reconciliation/adapters/rgw.go`). The absence check of buckets gets half of what is left when it starts. An overrun of the listing fails `bucket` alone, and the run still books the corrections of the other types. Give another listing of this kind the last place and a bound of its own. A run whose errors hold `enumerating bucket: ` with `context deadline exceeded` needs the longer budget.

## What a longer budget touches

- `SyncCloud` moves the write deadline of its own response to the budget plus 15 seconds. The server's `writeTimeout` of 60 seconds and its other timeouts keep their values, so a budget past 60 seconds needs no change to them.
- A caller's own timeout has to be longer than the budget plus 15 seconds. See [[a-sync-caller-outwaits-the-sync-budget]] for the value callers use.
- A running sync keeps one connection of `TALLY_REPORTING_DB_MAX_CONNS` checked out for its whole length.
- `shutdownTimeout` stays at 10 seconds, so a rollout can cut a long run.
