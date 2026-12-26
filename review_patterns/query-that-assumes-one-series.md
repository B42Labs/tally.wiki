<!-- planwerk-agent: captured from b42labs/tally#177 -->

# Review Pattern: Query That Assumes One Series per Selection

**Review-Area**: reliability
**Detection-Hint**: PromQL or MetricsQL that does arithmetic or an exact comparison over `sum()` of a series with a sentinel value such as -1; `on(...)` matching on fewer labels than tell two targets apart; a numerator and a denominator filtered differently; a query tried with one cloud and one target while the dashboard variable takes several values
**Severity**: WARNING
**Category**: correctness
**Applies-When**: A change adds or edits a PromQL or MetricsQL expression in a dashboard, alert rule or recording rule that aggregates, divides or matches series
**Sources**: b42labs/tally#177

## What to check

- How many series can one selection return? Count a multi-value variable set to All, a second exporter target of one installation (same `cloud`, different `instance`), two regions that share a Keystone, and a second replica.
- Does an aggregate run over a sentinel? Filter it out before `sum()`, and test "every series is the sentinel" with `max()`.
- Do numerator and denominator cover the same series? A series left out of one has to be left out of the other.
- Can `on(...)` pair a series with another target's? Match on all labels unless the two sides differ in labels by design.
- Has the expression run against the store with two series per case? A test that pins substrings cannot show the number.

## Why it matters

The panel shows a plausible number that is wrong. Review of the Quota usage gauge found three such readings in turn. Two `-1` series summed to `-2` and read No data. A `-1` from one cloud summed with a quota of 20 from another read 237 %. Matching on `(cloud, tenant_id)` paired one target's usage with another target's quota and read 250 %. Each version worked with one series per project.
