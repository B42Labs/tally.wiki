<!-- planwerk-agent: captured from b42labs/tally#165 -->

# compare refuses an input only when the export proves it wrong

**Summary**: `tally-openstack-simulator compare` refuses only an export it can show belongs to another cloud, month or pricing model, reports the rest as differences, and counts load balancers, bare-metal servers and buckets without comparing them, so it finds no fault in how those were billed.

A wrong input turns every resource into a difference, which says nothing about the engine. `compare` in `internal/providers/openstack/simulator/compare.go` therefore refuses:

- an export without a rated record of the oracle's cloud on platform `openstack`;
- an export of another period;
- a rated resource type or dimension that the model does not price;
- a `time_gauge` that the model prices for a rated resource type and no record of that type rates by.

## Why the model gate stops at dimensions

Do not extend the last refusal to a resource type with no rated record at all. The export holds nothing that tells a wrong model from an engine that dropped the whole type, and catching the second is what the oracle is for. A refusal would blame the model for an engine bug. The resources of a compared type appear one line each as `missing from the export`. When a whole type is missing, check first that the run rated with the model you passed.

## Resources a sync completes are counted, not compared

When the model prices them, load balancers, bare-metal servers and buckets get a line per type: `<type>: N resources are completed by reconciliation and were not compared`. The oracle states what the cloud did, and the engine bills what the notifications and the syncs booked. No notification states a balancer's listeners and pools or tells a bare-metal server from an instance, and none announces a bucket. The two sides part ways at the instants the syncs ran, which a drill does not control, so an interval comparison would differ on every run.

The cost is that `compare` checks nothing about such a resource. One that is missing from the export, rated twice, booked under the wrong project or billed over the wrong lifetime is no difference. Review of #165 raised checking presence, conflicts and lifetime for load balancers. It was not done, because the issue required that an export missing every row of a balancer yields no difference.

`TestOracleAgreesWithTheEngineFold` still holds balancers and bare-metal servers as the bus alone books them, and the round trips in `api_adapter_test.go` hold what a sync observes.

A new type that the bus does not describe in full gets a predicate in `oracle.go`, beside `sizedByReconciliation`, `typedByReconciliation` and `bookedByReconciliation`, a place in the skip condition of `compare`, and its handling in the engine-fold test.

## What compare cannot detect

`rated.csv` carries nothing that identifies the seed or the build of the month. An oracle of the same cloud and period from another seed, or from a later build that kept the format number, passes every refusal, and the differences are then blamed on the engine. Take the oracle from a file-mode `run` with the binary, seed, period and cloud that published the month ([[a-simulated-month-is-reproducible-from-seed-period-and-cloud]]).

Two fixes were weighed and left out. A guard on a reused `--out` directory would not help, because one run writes all its files in one pass. Writing the seed into `notifications.jsonl` would change the payload format the collector parses.
