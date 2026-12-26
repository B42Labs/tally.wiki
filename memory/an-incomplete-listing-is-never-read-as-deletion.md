<!-- planwerk-agent: captured from b42labs/tally#294 -->

# An incomplete listing is never read as deletion

**Summary**: Book a missed delete only for a resource type the adapter enumerated to its end, and where the platform can end a listing early and still report success, only after `AbsenceChecker` confirmed that it holds none of the missing resources.

Reconciliation bounds the drift of a lossy event stream by deleting what the platform no longer lists. The same step can turn a platform outage into mass deletion, which ends billing for a running fleet. The framework in `internal/reporting/reconciliation` enforces the rule, so an adapter has to report honestly what it could not list.

The roadmap (WP 1.10) sketches `Adapter` with `Platform()` and `ListResources` alone. The code adds `ResourceTypes` and `*EnumerationError` on purpose. A type that holds zero live resources still has to have its rows deleted, so the framework needs the set of types the adapter lists as well as the set that failed.

What an adapter does:

- `ResourceTypes(cfg)` names every type the adapter enumerates. The sync never deletes rows of any other type.
- For a type that did not finish, yield `*EnumerationError` and go on with the other types. The resources already observed still count.
- For a failure that is not about one type (such as an expired context), yield any other error. The run aborts with no corrections. Reporting such a failure per type could let a run conclude that a cloud it never reached holds nothing.
- Treat the live stream as complete. `since` bounds only the optional listing of deleted resources.
- For an image, volume snapshot, volume backup or share with no owner, do not observe it. Yield one `*EnumerationError` for the type per run and walk the listing to its end. One error per item would fill the 100 reasons a run keeps and hide later failures. Ending the walk would leave the remaining items unobserved, so their creates and updates would never land, because holding a type back stops only its deletes.
- For a fallback in `ListResources` that leaves the listing whole, log at WARN and yield no error. An `*EnumerationError` is the only error the stream yields that reaches the run's stats, and it costs the type its completeness and fails the run.
- If the platform can end a listing early without an error, implement `AbsenceChecker`. The run then books no missed delete of a type whose absences it could not confirm.

What the framework does:

- An observation it cannot read (no resource id, or a live one without state or project) holds back the deletes of its type. One without a resource type holds back every delete.
- A stream that ends after the context expired aborts the run, even if the adapter yielded no error.
- A run with any error is `failed`. It keeps the corrections it committed and does not move `since` for the next run.
- It calls an `AbsenceChecker` once for each enumerated type that misses a live row, then reads the projection again, so that the settle window sees events that arrived while the platform was asked.

## A listing that ends early with success

The Ceph Object Gateway needs the check. It reads bucket names page by page, and when it cannot read the next page it ends the listing there and still answers 200 ([the loop](https://github.com/ceph/ceph/blob/e00766e80daaed3bf8722531dad198cf400a8b36/src/rgw/driver/rados/rgw_bucket.cc#L1896-L1918)). Every bucket behind the failure would be booked deleted. `CheckAbsent` in `adapters/rgw.go` therefore asks the gateway for each bucket the listing left out. It returns nil for every other type, whose listings are complete once they end without an error.

- One resource the platform still holds, or one request that fails, holds back every missed delete of the type. The other corrections are still booked.
- The check and the listing agree on what counts as held. A bucket answered without `usage` counts as absent, because the listing does not observe it either.
- The check takes at most half of the time the run has left, so that a platform that hangs does not cost the other types their corrections.

A listing that a service narrows to one project passes all of these checks. See [[a-sync-proves-its-account-sees-every-project]]. For the dates of missed deletes, see [[a-sync-never-re-dates-a-delete]].
