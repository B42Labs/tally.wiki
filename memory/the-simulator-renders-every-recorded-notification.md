<!-- planwerk-agent: captured from b42labs/tally#85 -->

# The simulator renders every recorded notification type it has an exchange for

**Summary**: A new mapped notification type ships with a recorded sample under `internal/providers/openstack/testdata/golden/notifications/`, plus a forced simulator workload step when `exchangeFor` names an exchange for it, while the drift guard skips a type with no exchange so that the collector can record it before the workload renders it.

The samples tie what the collector maps to what the simulator publishes. A recorded type that the simulator never renders is one that no run tests, whatever seed an operator picks. The guards are in `internal/providers/openstack/simulator/`:

- `TestEveryRecordedNotificationTypeIsRendered` requires every recorded type that has an exchange to appear in the July 2026 month of each of seeds 1 to 5. It logs and skips a type for which `exchangeFor` returns the empty string, and fails when that leaves no type to check.
- `TestRenderedPayloadsCarryTheRecordedMembers` compares the member set of each rendered payload with the sample file `sampleFile` names for its type. A billable type without a sample fails.
- `TestEveryBillableTransitionMapsToAnEvent` holds each transition's `Billable` flag to what `MapNotification` reports, and checks each mapped event with `testkit.AssertValidEvent`.

The forced steps of the workload are what guarantee that every seed renders every type. A new type with an exchange needs a forced step, because a random one does not hold for every seed.

## Why a type without an exchange is exempt

No seed can render a type that the workload publishes on no exchange. The exemption lets one change add a service's mapping and samples, and a later change generate them. Octavia's load balancer types were skipped this way until the simulated Gardener shoots created load balancers.

Adding the type's prefix to `exchangeFor` arms the guard without an edit to the test. A new exchange also goes into `ServiceExchanges` in `publish.go`, which `Connect` declares, and into `TALLY_OSC_EXCHANGES` of the collector in `deploy/compose/compose.yaml`. A topic exchange copies a message only to the queues bound to it, so an exchange missing from the collector's list loses its notifications with no event and no skip counter. `TestCollectorBindsEveryExchangeTheSimulatorPublishesOn` in `deploy/compose/compose_test.go` holds the two lists equal.

`exchangeFor` matches the prefix of the event type. A new type under a prefix it already names (such as `volume.` or `compute.`) is held against every seed at once. A type under a new prefix is skipped, even if its service publishes on an exchange the simulator already declares.

## What the guards miss

A skipped type leaves only a log line in `go test -v`, so a missing case in `exchangeFor` does not fail the drift guard.

The tests in `mapping_test.go` and `render_test.go` read the sample directory and `MapNotification`. Neither reads the `mappings` table in `internal/providers/openstack/mapping.go`, so a mapping added with neither a recorded sample nor a workload step goes unseen by them.

The payload comparison reads one file per type. A second recorded variant of a type is not compared.
