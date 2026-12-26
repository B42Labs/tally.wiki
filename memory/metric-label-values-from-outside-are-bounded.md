<!-- planwerk-agent: captured from b42labs/tally#289 -->

# Metric label values that come from outside are bounded

**Summary**: Bound every metric label value that an ingested event decides before it is recorded (with `cardinality.Limiter.Bound`), count a refused ingest item under the credential's cloud, never under anything the item claims, and keep at most 2,000 projects under their own `project_id` on a report's gauges.

A Prometheus vector keeps every child it is asked for until the process ends. A label fed by a request body therefore lets one ingest credential exhaust the process's memory and inflate every scrape. The first version of the Reporting API's instruments bounded only the rejection `reason`. Review found the same hole in `cloud`, `event_type`, `resource_type` and `state`.

The length bounds of `event.Validate` do not solve this. They allow 512 bytes and check these values against no known set.

- `Limiter.Bound(label, value)` records a value as `other` when it is longer than 128 bytes or comes after its label has 128 distinct values. The Reporting API bounds `resource_type`, `event_type` and `state` this way. The counters and the current-resources refresher share one limiter, so both report the same names.
- Admission is first come, first served. A flood of invented types costs later real types their detail. That trade is accepted over unbounded memory.
- Admit at startup any value that alert rules or dashboards select on. The Reporting API admits `state="deleted"` before any event arrives, so that value never folds into `other`.
- When two source rows fold into one label set, add them. A second `Set` would overwrite the first.
- A refused item passed no validation, so its counter carries the credential's cloud, or an empty string without a scope. Its `reason` is cut at the first `:`, so spell a rejection reason as `<check>: <detail>` with a fixed `<check>`.
- `platform`, `cloud` and `source` of a stored event are not limited. The scope check pins the first two to the credential, and the pipeline sets the third. With authentication disabled, nothing pins `platform` and `cloud`.

## Project labels on report gauges

The refreshers of the unattached-volume, instance usage, instance load and network usage gauges keep at most 2,000 projects under their own label and sum a `project_id` longer than 128 characters under `other`. They differ past 2,000 projects:

- The first three drop the rest and count them in a `_projects_dropped` gauge.
- The network refresher sums the rest per cloud under `other` and counts them in `tally_network_projects_folded`. #289 chose this so that a sum over a cloud stays right for capacity planning. A project whose id is `other` already is folded with them.

Where a panel sums a per-project gauge over a cloud, dropping projects understates the total.
