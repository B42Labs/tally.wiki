<!-- planwerk-agent: captured from b42labs/tally#55 -->

# Review Pattern: Bound Checked After Its Cost Is Paid

**Review-Area**: reliability
**Detection-Hint**: An unpaginated handler that reads a `:many` query with no `LIMIT`; a `LIMIT` behind a `GROUP BY` as the only bound on an aggregate; a bound on output units such as time buckets where the cost is the rows read; a size refusal decided from `len(rows)`; a `count(*)` run only to compare against a maximum; a message or response body from another party decoded or logged with no size limit; a loop that follows another party's cursor until that party ends it; a number from outside turned into a `decimal.Decimal` with no bound on its length and exponent; a hand-written walk over a decoded `yaml.Node` tree or another structure with references; a request-body cap as the only size bound on a document stored as `jsonb` and answered back; an array from a request validated against a JSON Schema with no length check before the walk
**Severity**: WARNING
**Category**: performance
**Applies-When**: A change adds or edits a read that is not paginated, an aggregate over a growing table, a size limit that refuses a request, a client that walks another party's pages, or code that decodes, stores, logs or computes on input another party controls
**Sources**: b42labs/tally#5, b42labs/tally#18, b42labs/tally#9, b42labs/tally#22, b42labs/tally#12, b42labs/tally#25, b42labs/tally#27, b42labs/tally#37, b42labs/tally#55

## What to check

- Does the read have a bound at all? An answer that grows with stored events or resources needs one.
- Is the refusal decided before the rows are in memory? A sqlc `:many` query drains the result into a slice before the handler sees a row.
- Does the pre-check stop early? `count(*)` walks every matching row. Count over `SELECT 1 ... LIMIT bound+1` instead.
- Does the pre-check count the set the read returns, with the same filters, joins and scope?
- Does the read also ask for one row past the bound, so that a row stored between the two queries leads to a refusal and not to a short answer?
- Does a `LIMIT` sit behind a `GROUP BY`? It bounds the answer, and the database still aggregates every matching row. Bound the input too, such as the width of the time window, before the query.
- Does the bound measure what drives the cost? A bound on buckets admits years of daily buckets, however many events they hold.
- Does the bound count what costs memory? A row bound does not bound bytes: 10,000 rows with large payloads still hold 10,000 payloads in memory.
- Does the input grow after it arrives? YAML aliases and JSON escaping multiply a small file. Charge the budget in what comes out, such as emitted bytes after escaping, not only in input bytes or nodes visited, and refuse a reference that holds itself. A decode into a `yaml.Node` leaves aliases unexpanded, so yaml.v3's own expansion limit never runs.
- Is a `jsonb` document measured as the column returns it? `jsonb` keeps numbers as `numeric`, so `1e131071` comes back as 131072 digits, and every later read serves them. Measure the stored value inside the write transaction and roll back past the bound.
- Does a schema validator report one error per element of an oversized array? A `maxItems` beside `items` evaluates both. Read the length and refuse before the walk.
- Does a body's size check run before the decode? What is resident before the check can run? An AMQP client assembles the whole body first, so prefetch times the broker's `max_message_size` is the real bound.
- Is a response read through `io.LimitReader`, and is the number of entries logged from it capped?
- Does a cursor walk end? Refuse a cursor that does not advance, and remember the followed cursors or cap the pages to catch a longer cycle.
- Does a page cap also cap what the walk collects? `limit=` is a request, and a server can ignore it.
- Is another party's text cut before it is kept once per item, such as an error carrying a problem document's `detail`?
- Is a number bounded in text length and exponent before any arithmetic? `encoding/json` checks syntax only, and `1e2000000000` expands into a two-billion-digit integer at the first addition.

## Why it matters

The responses look correct, so tests pass while one request can exhaust memory or keep the database busy. Review found an unbounded history read, then a 422 decided only after every payload was resident, then a count added to fix that which scanned the whole history on the request it was meant to keep cheap. On the statistics endpoints it found a `LIMIT` behind a `GROUP BY` that let any window be aggregated whole, a bucket bound that still admitted 27 years, and a count of a project's own events guarding a join that reached other projects' events. On the collector it found a notification large enough to kill the process before its acknowledgement, an ingest answer decoded and logged without a limit, and a payload exponent that stalled the mapping. On a read client it found a cursor walk with no end, a page cap that did not bound the items, and an error text kept whole for every failed resource. On the pricing import it found a YAML anchor holding itself that overflowed the stack, a node budget that let a 1271-byte file marshal into 11.4 MB, and a byte budget that counted text before `encoding/json` escaped it to as much as six times the size. On project relations it found an adjustments array with no ceiling, where each refused element added a field error to the answer, and a `jsonb` document that a 15,894-byte body grew to 131 MB.
