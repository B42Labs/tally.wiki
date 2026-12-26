<!-- planwerk-agent: captured from b42labs/tally#159 -->

# Review Pattern: Mistake That Goes Silent When a Failure Is Relaxed

**Review-Area**: reliability
**Detection-Hint**: A change turns a fatal startup or session error into a skip, a warning or a retry, or changes a default that state created under the old value still follows, such as a binding on a durable queue
**Severity**: WARNING
**Category**: reliability
**Applies-When**: A change makes a missing dependency tolerable, or changes the default of a setting that selects what a service collects
**Sources**: b42labs/tally#159

## What to check

- Which mistakes did the old failure catch? A misspelled name, a space after a comma and an outdated name now all read as "not there yet".
- Can configuration load normalize or refuse the mistake? The `env` library does not trim slice elements, so trim each entry and refuse an empty one.
- Does the fix cover every sibling setting that is matched by name? A padded topic binds a key that nothing publishes under, and the bind succeeds.
- What stays visible after the first warning? A retry that logs nothing while readiness passes leaves no lasting signal. Name the signal, or the switch that restores the stop.
- Does the case where nothing is left still fail?
- After a default changes, does an upgraded deployment show the break, or does something it created earlier keep working until it is recreated? Give an upgrade step that finds the leftover.
- Is input recorded under the old value refused before the first side effect?

## Why it matters

The service starts, reports ready and collects less than the operator configured, and in Tally what is not collected is not billed. Review of the change that made a missing exchange non-fatal found that a padded exchange name would lose a service's notifications behind one warning, and a padded topic behind none. It found that the new default exchange list showed no loss on an upgraded collector, whose queue kept the `cinder` binding until somebody recreated it. It also found that a typo such as `nuetron` is probed without further log lines while readiness stays at 200.
