<!-- planwerk-agent: captured from b42labs/tally#292 -->

# Review Pattern: Result Recorded as Final Before Its Inputs Arrived

**Review-Area**: reliability
**Detection-Hint**: A pass or command that stores one result per period, cloud or key with a "done" marker and later skips what carries it, fed by events, samples or a sync that arrive on their own schedule; a completeness guard that refuses only a wholly empty input; a backfill that accepts a range or key for which nothing is known
**Severity**: WARNING
**Category**: correctness
**Applies-When**: A change adds or edits a background pass, backfill command or cache that materializes derived rows once from data that may still be arriving
**Sources**: b42labs/tally#292

## What to check

- Which inputs feed the result, and can any arrive after it is stored: late events, a first sync, samples from a metrics pipeline that was down?
- Does the marker record what the result was computed from, such as a count or a watermark, so that a later pass can tell it was computed too early?
- Is a partial input refused as well as an empty one? Try half a day of samples.
- Can one odd item, such as a deleted or thinly sampled instance, decide completeness for the whole set in either direction?
- When the recomputation is itself refused, is the old record deleted or kept on purpose?
- Does a command accept a mistyped cloud name, or a date before the first event, and record it as done with nothing in it?
- Is there a test that computes first, delivers the late input, runs again and asserts that the result changed?

## Why it matters

The result looks complete and nothing computes it again, so readers take the gap as a fact. Review of the instance usage measurement found a long metrics outage recorded as a complete day, and days of a newly connected cloud recorded before the sync had booked its older instances. It found a backfill that recorded days for an unknown cloud, and days before a cloud's first event, as measured with no instance. It also found a too-early day that stayed recorded when its second measurement hit an outage, which kept the synced instances off the report.
