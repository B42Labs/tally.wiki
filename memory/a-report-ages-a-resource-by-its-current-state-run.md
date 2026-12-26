<!-- planwerk-agent: captured from b42labs/tally#288 -->

# A report ages a resource by its current state run

**Summary**: A report measures a resource's age as how long its current state has held (`current_resources.state_since`), not how long it has been unused, and keeps the platform, resource type and state names that give a state its meaning in the report's own package, never in the projection's fold or the schema.

The core treats `state` as an opaque provider string (`roadmap/00-conventions.md`, section 4.1). The projection can therefore record since when a state has held, but not since when a volume has been detached. #288 chose this generic column over teaching the fold the states of cinder.

`internal/reporting/unattached` is the one place that knows `openstack`, `volume` and `in-use`. `in-use` is cinder's word for attached, and no other platform has stated which of its states means attached, so the report covers no other platform.

## What the clock measures

A resize or a transfer inside one state keeps the run. A change of state restarts it, and so does a delete followed by a create. A deleted row's `state_since` is its `deleted_at`. The author accepted the following as the limits of #288:

- A change between two unattached states, such as `available` to `error` or `awaiting-transfer` to `available`, restarts the clock. The report does not say when a volume was last attached.
- A transfer keeps the age, so the report under the new owner counts the time the volume already spent in that state under the old one.

## How the column is filled

Both write paths of `internal/reporting/projection` compute `state_since`: the incremental fold and `Replay`, and they must agree. Migration 0014 has no SQL backfill, and an upgrade needs no operator step. `tally-reporting` replays the rows without a value (`projection.FillStateSince`) at start and once an hour. The unattached-volume report leaves such a row out until then. See [[events-are-the-source-of-truth]] for why replay is the reference.

The engine applies the same run rule to its metering drafts (`trailingStateRuns` in `internal/engine/runs/staterun.go`). The cost of a volume ignores a snapshot row whose state run began before `state_since`. Change the two rules together.
