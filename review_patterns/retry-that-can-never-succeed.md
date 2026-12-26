<!-- planwerk-agent: captured from b42labs/tally#36 -->

# Review Pattern: Retry That Can Never Succeed

**Review-Area**: reliability
**Detection-Hint**: A requeue, a kept batch or a reconnect loop that runs until success; a step between taking an item and removing it that can panic or run out of memory; a delete or drop decided from a status code; a batch size that shrinks on refusal; a circuit breaker or failure budget that stops calling a destination after repeated errors
**Severity**: CRITICAL
**Category**: reliability
**Applies-When**: A change adds or edits a consumer, a sender or another loop that keeps work until it is delivered, or one that stops calling a destination after failures
**Sources**: b42labs/tally#9, b42labs/tally#22, b42labs/tally#36

## What to check

- For each failure in the loop, would the same input fail the same way on the next attempt? If so, what is the way out: refuse it at intake, split it, or drop it with a log line and a counter?
- Can anything between taking the item and removing it kill the process? The restart is then handed the same item. Look for an unbounded decode before the acknowledgement and for a value from a response that panics before the delete (a Prometheus counter panics on a negative number).
- Does a failed delete or acknowledgement go onto the backoff? A swallowed error reposts the same batch with no wait.
- Before data is discarded, does the signal describe the item or the destination? A 413 from an ingress says nothing about an event that is within the size the producer allows.
- Does an adaptive retry settle? Halving on refusal and then returning to the maximum, at once or by doubling, repeats the refusal forever.
- Can a configuration value make every attempt fail? Refuse it at startup.
- Does a failure budget count only failures of the destination? A refusal or a malformed answer that one item caused says nothing about the next item, and counting it takes work away from healthy items.
- Can a tripped breaker close again? A skipped call observes no success, so the breaker needs a probe.
- Does a test keep the destination refusing over several rounds and assert the sequence of attempts and the error count?

## Why it matters

One item or one condition holds back everything behind it, or a hasty way out destroys data that exists nowhere else. Review found an oversized notification that wedged the whole collector, a failed delete that turned the sender into an unthrottled POST loop, a negative count in an answer that crashed the process on every retry, a 413 that deleted billing events one at a time, and a batch size that oscillated between accepted and refused. Existing tests asserted the last two behaviors. On the engine's counter pass, review found a breaker that one resource's refused id or two-series answer could trip for every other resource, and that never closed once tripped.
