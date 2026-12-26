<!-- planwerk-agent: captured from b42labs/tally#40 -->

# A correction keeps the corrected run's prices and clouds and measures everything else again

**Summary**: A correction takes the pricing version and the clouds from the run it corrects and reads everything else as it is now, counter metrics included, so a metrics series that has expired since reads as 0 and is credited back.

A correction changes what was used in a month. It does not change what a unit costs or which clouds were billed. The price rule comes from WP 3.9 of `roadmap/03-phase-3-metering-rating.md`, which says "(corrections fix usage, not prices)". The cloud rule is the engine's own.

## Taken from the corrected run

- The pricing version, read with `pricing.ByVersion`, whatever was imported since. An unknown version is refused before a run row exists. See [[stored-pricing-versions-are-never-changed]].
- `runs.clouds`. `correct` has no `--clouds` flag. A correction that metered every cloud of a month billed over one of them would debit whole clouds nobody invoiced.

## Read again

The events, the project registry and relations, the relation-type and adjustment-depth settings, and the counter sources and their values. Counters go through the same `counters.Measurer` as in a regular run and are not copied from the corrected run, because decision D6 of `roadmap/03-phase-3-metering-rating.md` asks for a full re-meter.

## What measuring counters again costs

A `metricsql` counter is only as repeatable as the metrics store.

- An empty result is 0 and raises no warning (`VMClient.Query`). The shipped VictoriaMetrics keeps 13 months (`-retentionPeriod=13`). A correction that runs after a month's samples left retention therefore credits back that month's charges for the counter.
- A `required: false` source that fails leaves the counter out of the usage and records a warning. The correction completes and credits the whole charge. See [[a-required-counter-fails-the-run]].

Nothing in `runs.Correct` refuses either case. The counter warnings sit in the correction's `runs.stats`, and finalizing a correction does not read them, so a correction with a counter warning finalizes like any other. A counter's effect shows in the deltas of its dimension, such as `egress_gb`.
