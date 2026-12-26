<!-- planwerk-agent: captured from b42labs/tally#179 -->

# A sync leaves a change still in flight to the collector

**Summary**: A sync run books no create or update for a resource the platform reports in transition, and no correction for one the platform or the projection dates inside `TALLY_REPORTING_SYNC_SETTLE_S` (60 s by default) before the run; it counts each as deferred and leaves it to a later run.

A run compares the platform at the instant it looks with the events the collector delivered up to then. Nova lists an instance in `building` seconds before it sends `create.end`, so a run under load booked what the collector was about to book. In a 16 hour load run on v0.2.0 the collector booked all 6716 creates and all 6716 deletes, and reconciliation still wrote 100 `sync.create`, 16 `sync.delete` and 19 `sync.update`. That is about 49 corrections per six hours, against a `TallyReconciliationDriftHigh` threshold of 50.

Such corrections also change bills. A `sync.create` dated at nova's `created` starts the lifecycle a build time before the collector's event would, and a state such as `building` that a price list does not name is billed at `1`.

The author chose to defer on evidence the platform gives and rejected a table of open candidates, so a run keeps no list of what it deferred.

## The rules

- `diff` decides per correction, after it found the difference. A create or an update waits if the resource is in transition, or if `ChangedAt` or the row's newest event is inside the window.
- A delete the platform reported waits if `DeletedAt` or the row's newest event is inside the window. A delete by absence has only the row's newest event to go on.
- An instant after the run counts as inside the window. A missing instant does not count.
- A correction that waits for both reasons counts once, as `transitional`.
- `0` turns the window off and leaves the transition rule on. The setting accepts at most 3600; keep it below the sync interval.
- The window is measured from the run's instant, so a told run measures it on the told clock. The dev overlay sets it to `0` ([[a-sync-is-told-its-instant-only-in-development]]).
- A deferral counts in `stats.deferred` and in `tally_sync_resources_deferred_total{cloud, reason}`, so `tally_sync_resources_reconciled_total`, which the drift alert reads, holds only what a run booked.

## Why the row's newest event counts

A run reads the listing before the projection. An instance created after nova answered, whose `create.end` the collector delivered before the run read the rows, is a live row the listing did not name. Without the row's own instant, the absence pass would delete an instance that exists.

## Accepted costs

- A real difference inside the window is corrected one run later, and an update or a delete by absence is then dated at that later poll.
- A delete found by absence can still race its notification, because the platform gives no instant for a resource it no longer lists.
- A resource in transition is deferred with no cap, because the collector books nothing before the `.end` notification either. A sync never creates or updates a resource stuck there, and a load balancer stuck in `PENDING_DELETE` stays billed. The deferred counter shows that something waits but names no resource.

## Open points

Both points are open. The code does not decide them.

- Cinder can rest the volume of a shelve-offloaded server in `reserved`, which the adapter counts as transitional. A sync then neither creates nor updates that volume while it stays so.
- A resource changed inside the window before every run is deferred by every run. A resource that keeps changing can keep its difference from being booked.

See [[an-adapter-keeps-a-resource-in-transition-in-its-listing]].
