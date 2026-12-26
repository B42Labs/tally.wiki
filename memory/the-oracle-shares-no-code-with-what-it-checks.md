<!-- planwerk-agent: captured from b42labs/tally#165 -->

# The simulator's oracle states a month without the code it checks

**Summary**: Build the simulator's oracle from what the generator knows as it emits a transition, with a fold and tables of its own, and never from the rendered notification, the collector's mapping, `internal/core/timeline` or the metering engine.

`oracle.json` is what `compare` holds an engine export against. An oracle that shares code with what it checks agrees with that code's bugs. An oracle read back from a rendered notification would agree with the notification even when the payload lost a member and the collector maps it to a size nobody meant.

So the generator states the effect of each billable transition while it still holds the resource: the state the resource is in from that instant and its whole size object, or that the resource is gone. A bucket has no transition, so `buckets.go` states its facts itself. `foldFacts` in `internal/providers/openstack/simulator/oracle.go` folds the facts into intervals.

## The payload carries what the service sends, the ledger what the cloud holds

A rendered notification leaves out what the real service leaves out. `loadBalancerPayload` renders create, update and delete without `listeners` and `pools` ([[a-size-no-notification-carries-comes-from-a-sync]]). The ledger still states the counts, the fake API serves them ([[the-fake-openstack-api-answers-from-the-oracle]]), and a sync books them. The author preferred this over a simulated cloud whose balancers hold nothing.

Until #165 the simulator rendered the update with both lists and booked the size from it, so every test agreed with a payload no octavia sends.

Where the ledger states more than the bus, a predicate in `oracle.go` names the type: `sizedByReconciliation`, `typedByReconciliation` or `bookedByReconciliation`.

## Repetition that is deliberate

`billableTypes` in `oracle.go` repeats the table of `mappings` in `internal/providers/openstack/mapping.go`. The repetition is on purpose: the oracle states the month without reading the mapping. Do not replace the table with an import.

The package does import `internal/providers/openstack`, so the rule is about what `oracle.go` imports, not about the whole package.

## What holds the copies together

- `TestOracleAgreesWithTheMapping` compares the resource type, event type, project, state and size of each fact with the mapping's event for the same transition. It compares no size where the event states none.
- `TestOracleAgreesWithTheEngineFold` compares the oracle's intervals with the drafts that `metering.MeterResource` folds, for seeds 1 to 5. It first restates load balancers and bare-metal servers through `asTheBusBooksIt`, and leaves buckets out.
- `TestOracleUsesNoEngineFold` forbids `internal/core/timeline` and `internal/engine/metering` in the package's production files. No test forbids an import of the collector's mapping, so review has to catch one.

## Changing what the month books

State the effect where the transition is emitted, and add its row to `billableTypes`. A change to the booked types, the size members, the members of the oracle document or the states also raises `oracleFormat`, together with `surface` in `TestOracleFormatCoversTheGeneratorsBookedSurface`. `ReadOracle` then refuses an older file instead of comparing it.

That test does not see which transitions a month schedules. A change that only adds or moves a step keeps the format number, so fold the oracle with the build that published the month ([[compare-refuses-only-what-the-export-proves-wrong]]).
