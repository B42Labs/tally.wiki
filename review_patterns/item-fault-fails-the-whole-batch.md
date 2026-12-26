<!-- planwerk-agent: captured from b42labs/tally#288 -->

# Review Pattern: Item Fault That Fails the Whole Batch

**Review-Area**: reliability
**Detection-Hint**: A `type`, `enum`, `maxLength` or `maxItems` on a batch request schema; a new event member that reaches a `text`, `jsonb` or indexed column with no bound in `Validate()`; a per-item step that returns an `error` for something the item itself caused; a write of a refused item that the database can refuse; a background pass or backfill that works through stored rows in batched transactions and returns at the first error; a one-by-one retry behind a failed batch that treats every failure alike
**Severity**: CRITICAL
**Category**: reliability
**Applies-When**: A change touches batch ingestion, the event schema or its validation, adds a column or index fed by event data, or adds a background pass that processes stored rows in batches
**Sources**: b42labs/tally#4, b42labs/tally#17, b42labs/tally#288

## What to check

- Does each new rule about an item run per item? A constraint in the request schema rejects the whole batch.
- Can the database store every value that passes validation? Look for NUL characters, invalid encoding, and strings longer than the btree limit on an indexed column.
- When a new index covers an existing event field, does `Validate()` bound that field?
- Can the dead-letter write store what it is given, and is its size bounded?
- Does a test send the bad item with valid siblings and assert a 200, the stored siblings and one `rejected` entry?
- Does a background pass go on past a row that fails? Retry a failed batch one row at a time, and page by cursor so that a row left behind neither ends the pass nor makes it loop.
- Does that retry tell the database's failure from the row's? Classify by the error, not by how many rows failed. The rows a pass leaves behind are mostly the ones that always fail, so a batch of nothing but failures is normal. `isDatabaseFailure` in `internal/reporting/projection` does this.
- Is the number of errors the pass keeps and logs bounded?
- Does a test cover a bad row inside a batch, a whole batch of bad rows ahead of a good one, and a database that refuses every write?

## Why it matters

The batch answers 400 or 500, the collector keeps it and offers it again, and the same item fails again. The events behind it do not reach the database until an operator intervenes.

A background pass has the same shape. Review of the `state_since` backfill found that it stopped at the first key it could not replay, on every hourly pass, so the rows after that key were never filled. The first fix retried every key and kept one error for each, even when the database refused every write. The next fix took a batch of keys with broken histories for a refusing database and ended the pass there.
