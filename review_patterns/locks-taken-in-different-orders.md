<!-- planwerk-agent: captured from b42labs/tally#4 -->

# Review Pattern: Transactions That Lock Shared Keys in Different Orders

**Review-Area**: reliability
**Detection-Hint**: A transaction that takes `pg_advisory_xact_lock` or inserts rows of a unique key in a loop over a map, in submitted order or in query order; a lock order taken from a SQL `ORDER BY` over text while another path sorts in Go
**Severity**: WARNING
**Category**: reliability
**Applies-When**: A change adds or edits a transaction that writes several events or resources, or adds a writer of `current_resources`
**Sources**: b42labs/tally#4, b42labs/tally#17

## What to check

- Are events inserted sorted by `(event_id, timestamp)`, the unique key of `events`? A second inserter of the same key waits for the first transaction.
- Does a transaction that folds several resource keys take them in `projection.CompareKey` order? `projection.Apply` takes one key's lock per call, so the caller sorts the keys first, as the ingest path does. A caller that takes the same keys in the opposite order can deadlock with the ingest path.
- Is the order byte-wise on every path? The database collation sorts case and punctuation differently from `strings.Compare`, so sort in Go even when the query has an `ORDER BY`.
- Does a concurrency test run writers over the same rows in rotated or reversed order and fail on SQLSTATE 40P01?

## Why it matters

Postgres kills one of the two transactions with SQLSTATE 40P01, and its work fails. This happens only when two writers overlap, so a test with one writer passes. Review found a rebuild that locked keys in the database's collation order, and a batch that inserted events in the order they were submitted.
