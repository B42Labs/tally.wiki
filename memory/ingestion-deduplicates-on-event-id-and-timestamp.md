<!-- planwerk-agent: captured from b42labs/tally@f48a94c341162c8a72c6c405845f3d1195f79720 -->

# Ingestion is idempotent on (event_id, timestamp)

**Summary**: Deduplicate events on `(event_id, timestamp)`, never reuse an `event_id` with a different timestamp, and keep `event_id` unique across all clouds.

Delivery is at-least-once. A collector buffers events and retries until the API answers. The API drops a duplicate with `ON CONFLICT (event_id, timestamp) DO NOTHING`, so replaying a batch is safe.

The timestamp is part of the key because TimescaleDB requires the partitioning column in every unique constraint. A duplicate carries the same `event_id` and the same timestamp. Reusing an `event_id` with a different timestamp is a provider bug. The API cannot detect it cheaply, so the event is stored as a second row.

Use the platform's native event ID where one exists, such as the oslo.messaging `message_id`. Without one, use `ids.DeterministicEventID`, which hashes the cloud, resource ID, event type and UTC timestamp. A reconciliation run uses `ids.SyntheticEventID`. Its IDs are deterministic per sync run, so re-posting a run creates no new events.

Do not rely on arrival order. A late event makes the projection replay the resource's history, so a collector may drain its buffer in any order.

The OpenStack collector writes each mapped event to its outbox before it acknowledges the message on the bus. It deletes a batch from the outbox only after the API answers 200.
