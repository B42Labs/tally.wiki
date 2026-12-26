<!-- planwerk-agent: captured from b42labs/tally#5 -->

# A project token reads only its own part of a resource

**Summary**: Gate a project token's read of one resource on the `(cloud, project_id)` its projection row names today, filter the events it is served by the token's pairs, and answer a resource outside the scope with the same 404 bytes as an unknown one.

A transfer moves a resource to another project, so "may this token see the resource" and "which of its events may it see" are two questions. `loadScopedResource` answers the first from the current projection row. `resourceHistory` answers the second with a pair filter on each event. The gate alone is not enough: the new owner would read the old owner's events and fold them into billable intervals. The first version did that, and review rated it critical.

The change documents these consequences in `openapi.yaml`:

- After a transfer, the old project gets 404 on the resource's `/events` and `/lifecycle`. It keeps reading the events it carried through `GET /api/v1/events`, which is scoped per event.
- The new project folds a history that starts mid-life, and `warnings` says `history_starts_without_create`. Issue #5 argued against filtering per event because a partial history can mislead the fold. Closing the leak mattered more.
- The `resource` member of the lifecycle answer is the unscoped projection row, so its `created_at` can predate the reader's ownership. Bill from `intervals`, never from `created_at` and `deleted_at`. Nulling it per token was rejected: one resource would then render differently to different callers, and differently from `GET /api/v1/resources`.

For a new read:

- Send "out of scope" and "unknown" through one `problem.Write` call, as `loadScopedResource` does, so a caller cannot map another project's resources one id at a time.
- A list filtered by a `project_id` the token does not hold answers 403, as the roadmap asks for attempts to query outside scope.
- The projection replay passes no scope and reads every event, as an unfiltered principal does.
