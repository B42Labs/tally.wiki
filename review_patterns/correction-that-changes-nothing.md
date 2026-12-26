<!-- planwerk-agent: captured from b42labs/tally#7 -->

# Review Pattern: Correction That Changes Nothing

**Review-Area**: reliability
**Detection-Hint**: An event appended to repair a found difference, dated at poll time or a platform instant without comparing it to the row's `last_event_at`; a change to `projection.snapshot.fold` or `timeline.Build` that resolves create or delete differently from the other
**Severity**: CRITICAL
**Category**: correctness
**Applies-When**: A change emits synthetic or corrective events, or edits how either fold path resolves create, update or delete
**Sources**: b42labs/tally#7, b42labs/tally#20

## What to check

- Does a second run over the same observation emit zero events?
- Does each correction sort after the row's newest event, for example through `correctedAt`?
- Is there a test where the row already holds an event dated ahead of the clock, or where the platform dates a deletion before the row's newest event?
- After the correction, does `projection.Replay` of the same history write the same state as `Apply`?
- Is the test history possible? A fixture that deletes a resource before its create can pass only because one fold is wrong.

## Why it matters

The correction is stored and counted as applied, so the run looks successful. The row does not change, so every later run adds another permanent event under a new `event_id`, and the resource stays wrong on the bill. Review found this three times in one change: a resurrection dated at the platform's creation time, a poll-time correction under a platform clock running ahead, and a replay that undid a resurrection.
