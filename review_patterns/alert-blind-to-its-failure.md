<!-- planwerk-agent: captured from b42labs/tally#29 -->

# Review Pattern: Alert Blind to the Failure It Watches For

**Review-Area**: reliability
**Detection-Hint**: An `up == 0` alert over a job that discovers its targets; a change from static targets to service discovery, or a renamed job or metric, that alert rules still select; an alert that reads `up` or scrape duration for a source that can answer with only part of its series; an alert that reads a recorded series
**Severity**: WARNING
**Category**: reliability
**Applies-When**: A change adds or edits alert rules, recording rules, scrape configuration, or a metrics source that alerts watch
**Sources**: b42labs/tally#11, b42labs/tally#24, b42labs/tally#29

## What to check

- What does the expression return when the watched thing is gone? A comparison over no series returns nothing, so pair it with `absent()`.
- Does that `absent()` stay quiet where the series is rightly missing, such as on a fresh or dev cluster? Pair it with a condition that says the series should exist.
- Does the rule read a recorded series? A stalled remote write then leaves it with no input. Alert on the record going missing while its source series is still there.
- Does the failure change the signal the rule reads? A source can lose whole groups of series and still answer 200 with `up == 1`.
- Did the change alter how a series is produced, such as its discovery, job name, metric name or labels? Re-read every rule that selects it.
- Can a healthy target answer for a silent one? Match on enough labels, and pin the job on both sides of `unless`.
- Has a test or drill caused the failure? A syntax check accepts an expression that can never fire.

## Why it matters

The alert exists, parses and stays quiet, so people trust it during the outage. Review found two cases in one change. Moving jobs to service discovery turned "target down" into "no series at all", which `up == 0` cannot see. A database exporter that ran out of connections would have dropped whole services while its target stayed up, and the gap would have surfaced as a short invoice. Review of another change found an anomaly rule that read a recorded series: a stalled remote write would have stopped it with no timer, notification or log line. The bare `absent()` first suggested for it would have fired on every dev cluster.
