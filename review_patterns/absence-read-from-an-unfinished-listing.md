<!-- planwerk-agent: captured from b42labs/tally#7 -->

# Review Pattern: Absence Read From an Unfinished Listing

**Review-Area**: reliability
**Detection-Hint**: Stored rows deleted, ended or replaced because a listing did not name them; an iterator or channel drained with no `ctx.Err()` check afterwards; a listing loop that skips an item it cannot read
**Severity**: CRITICAL
**Category**: reliability
**Applies-When**: A change adds or edits a provider adapter, or code that compares a platform listing with stored rows
**Sources**: b42labs/tally#7, b42labs/tally#20

## What to check

- Can the listing end without an error before it is complete? Look at cancellation and deadlines.
- Does a skipped or unreadable item protect its stored row? An item with no type has to hold back every type.
- Does a failed listing leave the stored rows as they are, instead of replacing them with an empty set?
- Does a test end the stream early and assert that no row is deleted?

## Why it matters

The run deletes resources that still exist, and billing for them stops. Review found a stream cut off by the run's deadline being read as the whole fleet; only a later query on the same expired context kept the deletes from landing. It also found an observation without a resource type that held back no delete, with a test asserting that behavior.
