<!-- planwerk-agent: captured from b42labs/tally#9 -->

# A notification the mapping cannot fill still becomes an event

**Summary**: Emit the event for a mapped notification type even when its resource id or project is missing, and let the Reporting API dead-letter it, so that a payload the table did not understand leaves a record.

Payload members differ per OpenStack release. A drop inside the collector would be silent. A dead-lettered event is readable at `GET /api/v1/rejected-events` with the rule it broke, which is the place to look after a release upgrade.

For a new entry in the mapping table:

- Read payload values through the shared helpers. A missing or wrongly typed value comes back empty or is left out of the size. `MapNotification` returns no error.
- Take the project from the payload first, then `_context_project_id`, then `_context_tenant_id`.
- Use a skip rule only for a notification that has nothing to record yet or would book wrong data. The `image.create` without a positive size is the example: the later `image.upload` carries the size. Do not use a skip rule for a missing id or project.
- Every event except a delete needs a state, so a status rule carries the fallback the event type implies (`volumeStatusOr`).

This applies to mapped types only. A type absent from the table is counted as skipped and recorded nowhere.
