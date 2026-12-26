<!-- planwerk-agent: captured from b42labs/tally#36 -->

# A required counter that cannot be measured fails the run

**Summary**: A `metricsql` counter source is required unless it says `required: false` and an `events` source is always required, so a required source that fails ends the run whatever caused the failure; give no single resource or error an exception.

Rating bills a counter that a draft does not carry at 0.00 and reports nothing (`rating.Rate`). A counter that drops out is therefore unbilled revenue that no statement shows. A rerun costs minutes and a missing counter costs money (decision D7 and WP 3.4 of `roadmap/03-phase-3-metering-rating.md`).

## The exception that review removed

Resource and project ids come from ingested events, and some hold characters that a MetricsQL query may not carry (see [[ingested-values-reach-metricsql-only-through-renderquery]]). A fix during #36 turned that refusal into a warning even for a required source, because no rerun clears it. The next review reverted it: whoever writes an event would then decide whether a billed counter is measured, and the roadmap grants no exception.

The price is that one resource id with a space or a `ü` in it fails the whole metering pass. The way out is `required: false`, which yields a `counter_identity_not_queryable` warning for that resource. Refusing such ids at ingestion was rejected. The wire contract declares `resource_id` and `project_id` as plain strings (`roadmap/00-conventions.md` section 4), a narrower rule would dead-letter billable events, and it would not reach events already stored.

## What `required` covers

- An `events` source has no opt-out. A failed statement aborts the snapshot transaction, so nothing after it can be read. `counters.Parse` refuses `required` on an `events` entry.
- A canceled run fails even on an optional source.
- A counter whose metric name a size member already holds fails the run, whatever `required` says. [[usage-keys-are-never-overwritten]] is the related rule for `minutes` and `count`.
- A sources path that cannot be read is an error. Only an explicitly empty path means no counters.
- `required` does not catch a query that selects nothing. An empty result is 0, as the roadmap specifies, so a wrong series name or label bills 0.00 with no warning. The series name in `counter-sources.example.yaml` is an illustration, so check it against what the deployment stores.

## An optional source that keeps failing

After 5 failed drafts in a row, `Apply` stops querying the source and tries it again every 50th draft. Each skipped draft carries its own warning. Without this, a dead store costs the full retry sequence for every draft while the snapshot stays open. An identity refusal and an error wrapping `counters.ErrAnswerShape` (several series, a result that is not a vector, NaN or Inf, an oversized body) do not count toward the 5, because they say nothing about the next draft. Every other failure counts. A new `Querier` implementation has to wrap `ErrAnswerShape` for failures that belong to one answer.
