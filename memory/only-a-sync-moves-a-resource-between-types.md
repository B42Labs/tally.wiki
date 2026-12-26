<!-- planwerk-agent: captured from b42labs/tally#296 -->

# Only a sync moves a resource between types, once and at the poll

**Summary**: A sync moves a resource between two of its adapter's types with a `sync.create` and a `sync.delete` at one instant, the poll time or one microsecond past the newest event of either row when that is later, in one transaction or not at all, so the resource is not billed twice and usage booked before the move stays under the old type.

`diff` and `book` in `internal/reporting/reconciliation/sync.go` do this. The first use is `instance` and `baremetal_server`, but neither function names a type.

## Dating

A create for a resource the projection holds under another type, live or deleted, is dated at poll time and never at the platform's `created_at`. The other type already covers the earlier time, so a back-dated create would bill it twice and reach into finalized periods. Where either row holds a newer event, both corrections go one microsecond past it. The revival case in [[a-sync-revives-a-wrongly-deleted-resource-at-the-poll]] uses the same dating for a different reason: the gap it leaves stays unrated.

Events are append-only, so history is not re-rated ([[events-are-the-source-of-truth]]). A credit for a past month is an adjustment the operator books.

## Both or neither

A create alone holds the resource under both types, and a delete alone under neither. The delete travels with its create instead of being a batch entry of its own, and the pipeline ingests it only after it accepted the create, so no batch boundary falls between the two. A refused create, for example by an operator's size schema, leaves the resource under the old type and fails the run.

A pair is held back whole when the observation is in transition, when the observed change or the newest event of either row falls inside the settle window, or when the run did not reach the end of the type the resource leaves. The first two are the rules of [[a-sync-leaves-a-change-in-flight-to-the-collector]], and the third is the rule of [[an-incomplete-listing-is-never-read-as-deletion]]. Three reasons are specific to a move: the observation carries no size, which the size schema of the new type can refuse; the run could not store its type rules; and, at booking under the lock, the row being left is deleted or holds an event newer than the move.

A held-back pair counts once in `stats.deferred`, and the absence pass leaves the row alone.

## The lock

The advisory lock `type_moves:<cloud>` keeps moves and ingest apart. An ingest batch from a collector takes it shared before it reads the rules. A sync takes it exclusive before it moves a resource or deletes the last rules. Take it ahead of every resource lock. Each batch pays one statement per resource type for it, on clouds without rules too.

## What counts as the same resource

Only a row of a type the adapter lists. A row of another type with the same id is a different resource. A platform whose ids are unique only within one type would break this rule.

## Switching the setting off

The OpenStack adapter lists `baremetal_server` whether or not `include_baremetal` is set, unlike `loadbalancer` or `share`, because #296 requires that listing with the setting off as well. A sync after the setting is switched off therefore moves the servers back to `instance`, and it deletes each `baremetal_server` row the run does not observe, subject to the usual deferrals. That deletion also reaches `baremetal_server` rows booked by another route, on clouds that never set the key. No fix is in place. A fix that lists the type only where the key is set contradicts the listing the issue requires, so the choice is open.
