<!-- planwerk-agent: captured from b42labs/tally#295 -->

# The fake OpenStack API answers a sync from the oracle

**Summary**: Serve what the oracle states from the simulator's fake OpenStack API at the virtual clock's instant, in documents that hold no member the real service's view lacks, and what nothing bills (routers, ports, floating IP bindings) from the schedule's notification payloads, round-trip each listing through the real adapter, and never import the simulator from `internal/reporting`.

A drill reads the corrections of a sync as drift. An observation that disagreed with the oracle would report drift that never happened. The oracle is also what `compare` holds an engine export against, so the sync and the comparison answer to one statement of the month ([[the-oracle-shares-no-code-with-what-it-checks]]). Serve each resource the oracle states in the document shape the adapter's tests recorded.

## Serve only the members the real service lists

Read the service's API view at a pinned commit before you write a document, and leave out every member it does not have. A field on the client library's struct is no evidence. gophercloud's `shares.Share` has `UpdatedAt`, but manila's share view names no `updated_at`. The first `shareDocument` served one, and the #325 review removed it. The adapter dates a resource's last change from that member for the settle window, so against a real manila a share's `ChangedAt` is its creation instant. `api_test.go` asserts that the served share has no `updated_at`.

## What the oracle does not state

The oracle holds only what is billed, so it has no router, no port and no binding. `internal/providers/openstack/simulator/api_network.go` serves them from the schedule, out of the payloads neutron sent:

- A router or port is listed over `[create, delete)`. A port update replaces its document, and `router.interface.create` makes the interface port.
- A floating IP carries the port, fixed address and router its create named.
- The index is built once, before the API serves anything, and only read afterwards. `routerFold`, which the metrics read from the same schedule, has a cursor that only moves forward, so concurrent requests cannot share it. `TestFakeAPIListsTheRoutersTheMetricsFold` holds the two to each other at every router create and delete.
- #289 added no transition and no random draw for these listings, so every seed renders the bytes it rendered before ([[a-simulated-month-is-reproducible-from-seed-period-and-cloud]]).

`TestFakeAPIListsTheNetworkThroughTheRealAdapter` round-trips the network listing and fails without an unbound address, a load balancer address and a router with instances.

## Pick the instant of a round trip by what is live there

A round trip holds an observation to the oracle only for the kinds live at its instant. A kind that nothing of stands at that instant passes whatever the adapter reports for it. `TestFakeAPIObservesThroughTheRealAdapterWhatTheOracleStates` looks twenty days into the month, where no snapshot and no incremental backup is live, so a `backupDocument` that always answered `is_incremental: false` passed it. `TestFakeAPIObservesTheCopiesThroughTheRealAdapter` looks ten days in, where a snapshot, a full backup and an incremental backup all stand, and it fails when any of the three is missing.

Hold a new kind of a listing to the oracle at an instant where it is live, and let the test fail when that kind is missing there.

The two sides meet over the wire. A test of the simulator imports the adapter, and nothing under `internal/reporting` imports the simulator. No test enforces that direction, so review has to catch a breach.
