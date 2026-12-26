<!-- planwerk-agent: captured from b42labs/tally#59 -->

# Golden billing expectations are derived by hand

**Summary**: Derive each expected value of an engine golden case by hand from the worked examples, the pricing model and, for the commercial cases, the WP 5.6 table, never from engine output, and stub nothing in a case's run but the metricsql querier.

A number the engine wrote says nothing about whether the engine is right. A golden test that copies engine output would pass whatever the engine does, so it would catch no regression. A mismatch is a report about the engine: find what changed there and fix it, and do not write the engine's new number into the expectation.

The golden cases live under `internal/engine/testdata/golden/` (roadmap 03, WP 3.11). Each case's expected numbers come from its source: the worked examples in `docs/explanation/worked-examples.md`, the pricing model version in `pricing/` (for example `pricing/2026-03.yaml`), and, for the commercial cases, the WP 5.6 table in `roadmap/05-phase-5-commercial-pricing.md`. Amounts are compared exactly, with no tolerance.

When a billing rule, an example or a price changes, re-derive the affected cases from those sources in the same change. A price change is a new pricing version, and existing versions are never edited ([[stored-pricing-versions-are-never-changed]]).

A case that compares two runs also holds the first of them to its `expected.json` (`reproducibility`, `phase3_regression`, `adjusted_reproducibility`). Two runs that agree only with each other can agree on the wrong bill.

## Round bases

Over the whole of March, a `time_gauge` dimension is 744 hours times a price, a quantity and the state and type modifiers. Unrounded, that product is 744 times a finite decimal, and 744 is 24 times 31. A sum of unrounded amounts therefore equals a base only if the base divided by 744 is a finite decimal. None of the WP 5.6 bases (1200.00, 1000.00, 100.00 and 50.00) is: each has 31 in its reduced denominator once divided by 744.

Rounding can still produce one of these bases. Each dimension is rounded to cents with `money.Round2`, so a 672 GB ssd volume over the whole of March is 49.9968 before rounding and 50.00 after it. A base reached this way depends on the sizes a case picks, so a case that asserts one of these bases creates its resources inside March.

The reseller, scoped_discount and order_and_stacking cases do that. They create their resources at `2026-03-07T00:00:00Z` (600 hours before the period ends) and at `2026-03-11T04:00:00Z` (500 hours), so every dimension amount is exact. The cases whose bases the table leaves open, inherited_member_discount and temporal, bill the whole month.

## How a case is fed

A case tests how the engine's parts meet, so a fixture should not get past a check that production applies before it stores the same data. `internal/engine/golden_fixture_test.go` writes by SQL, applies some of those checks and skips the rest.

- It inserts events by SQL after `event.Validate` and after the size-schema check that ingest applies. `event.Validate` alone does not check the size, so without the second check a case can meter an event that production would dead-letter.
- It holds a relation's `metadata` to `adjustment.ValidateMetadata` before the insert, as the Reporting API does before it writes a relation ([[metadata-members-tally-acts-on-are-schema-checked-at-write]]). Without this a case could bill from adjustments the API would refuse.
- It folds the events into `current_resources` with `projection.Replay`. Do not write `current_resources` rows by hand.
- It stubs `counters.Querier`, because VictoriaMetrics is another process. The stub returns an error, not zero, for a query and instant the case does not list.

Of ingest's checks, it skips the credential scope check and the sync rules that move a resource type or name a size. Of the API's checks on a new relation, it skips the cycle check and the cap on stored metadata. The suite does not test them.
