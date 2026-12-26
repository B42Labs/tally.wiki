<!-- planwerk-agent: captured from b42labs/tally#296 -->

# A bare-metal server is told by its flavor's extra specs

**Summary**: A flavor is bare-metal when its extra specs hold `resources:VCPU` as `0` and a positive `resources:CUSTOM_*`, so configure no flavor list, and with `include_baremetal` set fail `instance` and `baremetal_server` for the run rather than book a server as an instance when nova does not show the extra specs.

Nova lists and announces a bare-metal server the way it does an instance. `isBareMetal` in `internal/reporting/reconciliation/adapters/openstack.go` recognizes the flavor that the ironic guide has an operator create. The author chose this derivation over a configured list of flavors.

Both conditions are required. A custom resource class alone also stands for a device a virtual machine is given, and such a flavor still requests its vCPUs.

The flavor name is the server model. A notification carries it as `instance_type`, a statement line shows it, and two flavors of one hardware class can carry two prices ([[a-bare-metal-server-is-priced-per-flavor-name]]).

## Nothing falls back while the setting is on

A run that took every server for an instance would move all bare-metal servers to the other type for one run ([[only-a-sync-moves-a-resource-between-types]]).

- A nova that cannot speak compute microversion 2.61 fails both types and is asked for no server.
- A server whose embedded flavor has no `extra_specs` fails both types once and is not observed.
- A flavor listing without `extra_specs` is an error. Read as a cloud without bare metal, it would delete the stored type rules.

With the setting off, the listing keeps microversion 2.47 and its catalog fallback.

Nova leaves `extra_specs` out for a credential its policy hides them from. The flavor listing asks `os_compute_api:os-flavor-extra-specs:index`. From nova 25 the server listing asks `os_compute_api:servers:show:flavor-extra-specs`, so a policy can show one and hide the other.

## Limits

- Nova copies a flavor into a server at create and resize. Extra specs set on a flavor later do not reach the servers already running on it, which stay `instance`.
- Tally reads neither the ironic API nor its notifications. Node inventory reaches the price through the flavor name.
- A deleted server's flavor is not read. Each deletion is reported under both types, and the diff books nothing for a resource it never held.
- The image report, the reports on idle, oversized and saturated instances, the network usage report and the egress counter read `instance` alone, because no agent runs on a bare-metal server.
- `TALLY_ENGINE_TO_DATE_RECORD_TYPES` defaults to `instance`, so the running month has no rated bare-metal records unless an operator adds the type.

The classification is not a filter. Every server is still metered ([[metering-has-no-filter-by-project-or-flavor]]).
