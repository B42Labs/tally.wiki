<!-- planwerk-agent: captured from b42labs/tally#88 -->

# The oracle states what the cloud did, whatever a fault switch puts on the bus

**Summary**: The oracle states what the generated cloud did and marks each resource a `--faults` switch touched, whatever the switch puts on the bus, and `compare` counts a difference on a marked resource like any other.

The switches exist so that a drill can learn what one fault looks like in the collector's counters, the engine's warnings and `compare`. A difference marked `(touched by ...)` is one the drill's write-up has to explain. An unmarked one is a finding about the engine.

## Rules for a switch

- The four stream switches, `held-back`, `reordering`, `duplicates` and `refused-shapes`, work on `Month.Stream` and `Month.Held` through `applyStreamFaults` in `internal/providers/openstack/simulator/faults.go`. They leave `Month.Schedule` alone, which the oracle and `events.jsonl` read.
- Intervals state what the cloud did, and counts state what the collector records. `missing-create` marks the facts behind the notifications it removes as `dropped`. `buildOracle` folds them into intervals and leaves them out of the counts.
- Held transitions stay in the schedule and in the counts, because the run publishes them on `POST /release`. Duplicates and refused twins are in neither.
- `compare` keeps its verdict and exit status. A comparison that passed a month with unexplained differences because a switch was on would hide the finding the switch was turned on to produce.
- Each switch draws from `faultStream(seed, <name>)`, never from a shape stream. A stream switch picks over the schedule's billable transitions, so turning on another switch does not move its picks. `missing-create` draws from the `pre-existing` stream so that both pick the same instances. The two exclude each other.
- Shares are package constants and not flags, because a drill wants a known, reproducible effect.
- A mark is keyed by resource type and id, as the oracle keys a resource. A type announced under another type's event names needs its case in `billableKey`, as bare-metal servers have.

## The two switches that reach into the generator

`pre-existing` and `missing-create` move the create of one in three classic instances to between 1 and 30 days before the month, and its volumes and floating address follow it. The oracle intervals of these resources therefore differ from the plain month's.

`pre-existing` publishes the earlier notifications in a burst at the start of the run. `missing-create` removes them before the schedule is sorted, so they are in neither `Month.Schedule` nor the bus, and `events.jsonl` has no line for them. The daily `compute.instance.exists` audits still report the instance, because the audits are built before the removal.

The author decided that both cover the classic tenants' instances alone, with their volumes and floating addresses, and not the Gardener shoots or the CI runners. The generator creates those inside the month (`gardener.go`, `ci.go`). Neither switch picks bare-metal servers or buckets.

## What depends on the collector

The versioned twin of `refused-shapes` is counted as skipped. The collector's `ParseEnvelope` reads it, and the mapping table has no entry for the versioned type name, so `MapNotification` claims nothing for it. The collector reads only the unversioned nova format by design ([[collector-reads-unversioned-notifications-only]]). A mapping for the versioned names would change what that switch produces.

The truncated and oversized twins are counted as unparseable. The body bound is checked before any decode, and the truncated body fails the decode of its inner `oslo.message`.

See also [[the-oracle-shares-no-code-with-what-it-checks]] and, for the message ids under these switches, [[a-simulated-month-is-reproducible-from-seed-period-and-cloud]].
