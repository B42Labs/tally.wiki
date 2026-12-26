<!-- planwerk-agent: captured from b42labs/tally#66 -->

# Review Pattern: Run Instant Taken for the Present

**Review-Area**: reliability
**Detection-Hint**: A job, request or query that takes an "as of" instant from a caller, a replay or a virtual clock where it used to read `time.Now()`; a window opened at a stored watermark with no check that it starts before the run's instant; a remote listing filtered by a lower bound alone (such as `changes-since`) whose dated results are booked by the run
**Severity**: WARNING
**Category**: correctness
**Applies-When**: A change lets a run happen at an instant other than the wall clock, or edits how a sync or job bounds a time window from a stored watermark or a remote filter
**Sources**: b42labs/tally#66

## What to check

- Can the stored watermark lie after the run's instant? A told run, a re-run or a clock that ran ahead puts it there. An empty answer for a window in the future reads as "nothing happened".
- Does the remote filter have an upper bound? If not, are results dated after the run's instant left out or handled on purpose?
- Can the caller pass an instant the data does not cover, such as a clock that ran past the end of a simulated month?
- Does anything the run sends to another party need the wall clock, such as a signature date?
- Is each clamp or skip logged, so that an empty window differs from a cut one?
- Is there a test with the watermark after the run's instant, and one with the instant between two remote events?

## Why it matters

The run finishes as completed while its corrections carry a poll-time instant instead of the platform's, or a date outside the period the run reconciled, and a booked delete is never re-dated. Review of one change found a deleted-servers window opened at a bound in the future with no log, servers destroyed after the run's instant booked by that run, a drill loop that could tell instants past the end of the simulated month, and a skip of later deletes that logged nothing.
