<!-- planwerk-agent: captured from b42labs/tally#8 -->

# A bad item is refused alone and its batch still answers 200

**Summary**: Report every fault of a single ingest item as a `rejected` entry of a 200 answer and never as a failed request, because a collector clears its buffer only on a 200 and a failed item would hold back every event behind it.

`POST /api/v1/events` answers 200 whenever the batch was readable and stored, whatever its items did. The answer names each refused item by its index, its `event_id` and its reason. An error from `ingest.Pipeline.Ingest` rolls the transaction back and answers 500, so reserve that answer for faults the item did not cause, such as a database failure. Idempotent insertion makes the collector's retry of such a batch safe.

What follows:

- The contract's `EventInput` describes its members and constrains none of them. The request validator applies a schema to the whole batch, so a `type`, `enum` or `maxLength` on a member would turn one bad item into a 400 for every item. Per-item rules go in `(*event.Event).Validate()`.
- The handler answers 413 above 1000 items. A `maxItems` bound in the contract would answer 400 for the whole batch instead.
- The pipeline refuses an item that spells a NUL character before it decodes the item, because PostgreSQL holds a NUL in neither a text column nor a jsonb document.
- `(*event.Event).Validate()` bounds the values that reach an indexed column at 512 bytes each: `platform`, `cloud`, `resource_type`, `resource_id`, `project_id`, `event_type` and `payload.state`. A value past the btree limit fails the insert of the whole batch, and 512 bytes keeps the widest index tuple of these columns under the 2704-byte limit a btree entry may take. The check counts bytes with `len()`, although its error text says characters. `event_type` reports its length before its pattern, because the pattern error quotes the value and the dead-letter `reason` column has no cap.
- A dead-letter row must not fail the batch either. An item over 64 KiB, or one with a NUL character, is stored as `{"not_stored":{"bytes":N}}` in place of its bytes.
- A scope violation is reported as `scope` and audited as `events.scope_violation`. It gets no dead-letter row, which is decision D5 of the roadmap.
