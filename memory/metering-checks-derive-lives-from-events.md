<!-- planwerk-agent: captured from b42labs/tally#35 -->

# Metering checks derive a resource's lives from its events

**Summary**: Check usage drafts against lives derived from the events' categories (not from `timeline.Build` or one created-to-deleted span) and fail the whole run on any breach; a delete followed by a create leaves a legal gap, an overlap is always a breach, and billed time is compared as durations.

`internal/engine/invariants` checks each resource's usage drafts before metering keeps them, and a breach fails the whole run. It reads the event history itself (`livesOf`): the first event opens a life whatever its category, a delete closes it, a create after a delete opens the next one, and an update opens nothing.

An expectation taken from the interval bounds that the drafts were clipped from restates the clipping and cannot fail. The Phase 1 slice (`cmd/tally-vertical-slice`) had such a coverage check. Its review found that the check could never fire, and the slice dropped it. `Timeline.CreatedAt` and `DeletedAt` could not replace it: `CreatedAt` is the first create ever, a later create clears `DeletedAt`, and a later update does not.

A resource can be deleted and created again. Roadmap WP 3.3 writes coverage against one lifetime, `[timeline start, deleted_at or ∞)`, which fails such a resource for a gap its drafts are right to leave. Do not change the code to match that formula.

An update after a delete reopens an interval in `timeline.Build` but opens no life in the check, so billing that interval fails the run on coverage.

An overlap is reported wherever it falls. A gap is reported only when the resource was alive at the instant the earlier draft ends. One guard for both directions, tried during the slice's review, let overlapping records at the end of a life pass.

Event timestamps can carry sub-second parts, and each draft truncates its `Seconds`, so each split can lose up to a second. Coverage therefore compares summed durations, and separately holds each draft's `Seconds` to its own duration.

## A breach fails the whole run

A gap or an overlap is silent lost revenue or double billing in every later statement, so `Meter` returns no drafts when any resource breaches a check. It keeps walking after the first breach, so the `*ViolationError` lists every resource to fix, and the run records them in `runs.stats.violations`.

The cost is that one defective resource blocks the bill for all others in the same run. Review raised this and left it open: quarantining the resource would change what roadmap WP 3.3 states (run `failed`, no partial output kept), so it needs a roadmap decision first. For the same reason `Meter` holds every draft until it returns. A callback that hands drafts out early would give a caller output from a pass that fails later.

Do not remove a coverage failure by making `livesOf` reopen a life on an update, as the fold does. The check would then repeat the fold and could not catch its bugs.
