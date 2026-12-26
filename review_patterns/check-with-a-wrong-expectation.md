<!-- planwerk-agent: captured from b42labs/tally#289 -->

# Review Pattern: Check That Cannot Fail, or Fails Correct Data

**Review-Area**: reliability
**Detection-Hint**: An invariant or test total whose expected value is computed from the same bounds or parts as the value it checks; a guard added to stop a false alarm; an interval check exercised only with one resource life and whole-second timestamps; a verification that loads the records it checks into a map or set keyed by what should be unique; a substring assertion on a whole log that another line also satisfies; a table of cases whose leak assertion searches for one shared fixture value and not the value each case fed in; a concurrency-limit test that releases the blocked calls before an excess call could start; a test that blocks without a deadline where a regression would hang; a concurrent test that asserts how calls split a count when only the sum is fixed; a test of a rule with a direction or a boundary (a value that never moves back, a half-open span, a sum over folded rows) whose data only moves forward, sits far from the boundary or never feeds the sum; an assertion in a loop that passes when the item it checks is missing; a new route or failure path without its own refusal or failure test
**Severity**: WARNING
**Category**: correctness
**Applies-When**: A change adds or edits a billing invariant, a consistency check over intervals, seconds or money, a comparison of billed records against an expectation, the totals a test expects, or a test of redaction, a concurrency limit or log output; or it adds a log line to output that existing tests search; or it adds a rule over stored state or a time span, a route or a failure path, with tests for it
**Sources**: b42labs/tally#12, b42labs/tally#25, b42labs/tally#87, b42labs/tally#249, b42labs/tally#289

## What to check

- Can the check fail? Name the bug it catches, feed it that bad input or break the code, and see it fire.
- Does the expectation come from somewhere the checked code does not read, such as the events or a hand-derived figure? A total compared with the sum of its own parts proves nothing.
- Does loading the data hide the fault? A second record under the same key that overwrites the first makes a double-billed month look right. Report the repeat.
- Do both sides truncate or round at the same step? One span truncated once differs from the sum of its truncated pieces.
- Does the check accept every legal history: sub-second timestamps, a delete followed by a create, a history with no create, an open interval?
- When a guard forgives a false alarm, does it forgive only that case? A gap between two lives is legal, an overlap is not.
- Is there a test for each legal shape that asserts no violation, next to one for each breach?
- Can another writer satisfy the assertion? Select the line first, as `requestLines` does for the console's access log, or search for text only the code under test writes. A new log line can blind an old assertion.
- Does an absence assertion search for what this case fed in?
- Does a limit test give the excess call time to start, and fail if it does, before it releases the others?
- Does a regression fail the test or hang it? Give a call that must not block a context with a deadline.
- Does a concurrent test assert only what the code determines?
- Does the data reach the rule? For a value that never moves back, feed an older value after a newer one. For a sum, seed the member that gets added.
- Is a half-open span read at its end instant and just before it, not a day later?
- Does each new route have a test of a request without a token, and each new failure path a test that sees the failure?
- Does a check inside a loop fail when the item it looks for is not there?

## Why it matters

A blind check passes while the bill is wrong, and a false alarm fails a correct run. Review of one change found a coverage check that compared two identical calculations, false breaches from sub-second timestamps and from a delete followed by a create, a fix for the latter that let overlapping records pass, and a document total asserted against the resource totals it summed. Review of another found a comparison that read two rated rows of one interval and dimension into one map entry, so a month billed twice matched. On the console sign-in, review found a leak assertion that searched every case for one fixture hash, so an error echoing the case's own hash passed most rows. It also found a comparison-cap test that released without watching for a third comparison, a test that hung instead of failing, and a burst test that failed correct code by expecting the whole suppressed count on one log line. The plan review caught a planned `status=503` assertion that the error line would satisfy with no access log at all.

On the network usage report, the code behaved correctly and no test held it. No subtest read an active day older than the stored one, so a recorder that always took the listed day passed. The router and port listings were read a day after a delete, so an off-by-one at the instant passed, and no request reached them without a token. No fold test seeded sent bytes, and no test reached a failing engine database.
