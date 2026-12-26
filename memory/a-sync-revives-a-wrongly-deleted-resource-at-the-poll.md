<!-- planwerk-agent: captured from b42labs/tally#229 -->

# A sync revives a wrongly deleted resource at the poll, and the gap stays unrated

**Summary**: A sync books a live observation of a resource the projection holds `deleted` as a `sync.create` dated at the poll, or just past the row's newest event, never at the delete, so the gap stays unrated.

`diff` in `internal/reporting/reconciliation/sync.go` books a `sync.create` for a live resource whose row is `deleted`. It dates the create at the poll, or just past the row's newest event if that is later, and never at the platform's creation instant. The create sorts after the delete, so the resource is live again.

## Why it is not back-dated

#229 weighed billing the interval between a wrong delete and the revival, and the author rejected it. Dating the revival at the delete would apply to every resource type and platform the framework reconciles, and it would bill tenants retroactively, through correction runs for finalized periods ([[finalized-runs-are-immutable]]).

The fix for the cause needs no repair step to resume billing. The images that earlier versions booked deleted come back at the first sync after the upgrade, counted in that run's `created`. The `## Upgrade` section of PR #237 says so.

## What stays after a wrong delete

The delete itself stays: no later run removes or re-dates it ([[a-sync-never-re-dates-a-delete]]). The resource does come back live once a run observes it, and it is billed again from the revival.
