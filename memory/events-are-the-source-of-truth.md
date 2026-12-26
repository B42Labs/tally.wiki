<!-- planwerk-agent: captured from b42labs/tally#7 -->

# The event history is append-only and the only authority

**Summary**: Never update or delete a row in `events`, keep `current_resources` rebuildable from it by replay, and record a correction as a new event that sorts after the resource's newest one.

A number on a statement has to trace back to events, and folding the same events again has to produce the same number. Events are therefore kept without limit and never edited in place. A correction is a new event, or a correction run for a finalized period.

The unit states this as a guardrail for code generation. It names no database trigger or grant for `events`. It does require the database to enforce immutability for finalized run records, so the two rules differ in how they are enforced.

`current_resources` is derived state. `projection.Apply` folds new events onto a row. When a late event arrives, the replay rebuilds the row from the resource's full history (`replay` in roadmap 01, WP 1.7). Both paths must write the same row for the same history, so anything added to a row has to be derivable by replay.

A create that follows a delete revives the resource. `projection.Apply` and `timeline.Build` both clear the deletion on a create, and neither may treat a delete as final on its own. When `Build` kept the delete, a replay undid a resurrection and the next sync run booked it again.

A correction has to sort after the resource's newest event in `timeline.Compare` order, which breaks an equal timestamp on `received_at`. One that sorts before it is stored and counted, changes nothing, and the next sync run books it again under a new `event_id`. Reconciliation dates corrections through `correctedAt`: it takes the platform's instant or poll time, and moves it to one microsecond after the row's `last_event_at` when it would fall before that. The platform's instant is lost in that case, which is the price of a correction that takes effect. Only a resource the projection never held is dated at the platform's `created_at`.

Ingestion does not bound a timestamp against the clock (`Validate()` rejects only a zero one). A collector event dated far ahead therefore drags every later correction of that resource with it.

After a resurrection, `Apply` sets `created_at` from the latest create and `Replay` sets it from the first. The two paths disagree on that column until the roadmap picks one.

Rows in `current_resources` are never deleted. Metering picks its candidate resources from that table by `created_at` and `deleted_at`, then folds each candidate's history from `events`. A missing or wrong row can therefore drop a resource from a bill.

A counter source reads either VictoriaMetrics (`kind: metricsql`) or a count over `events` (`kind: events`), as configured in `counter-sources.yaml`. Reconciliation writes what it observes as `sync.*` events, so a replay includes those observations.
