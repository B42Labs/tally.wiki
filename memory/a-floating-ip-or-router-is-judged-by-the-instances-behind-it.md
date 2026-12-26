<!-- planwerk-agent: captured from b42labs/tally#289 -->

# A floating IP or router is judged by the traffic of the instances behind it

**Summary**: Nothing Tally reads measures traffic per floating IP or router on OVN, so the network report judges each by the instances behind it, counts their traffic among themselves as use, and answers `unmeasured` instead of `silent` where that traffic is not fully known.

#289 settled that all clouds run OVN. Neutron's metering agent works only with the L3 agent and has no counter per floating IP, so Tally does not use it ([OVN gaps](https://github.com/openstack/neutron/blob/3594fd4c68af1f23bbc5ac0d38f8f72a4382ccd3/doc/source/ovn/gaps.rst)). Traffic per floating IP, router or port is a non-goal. Per port would need a second daily measurement and only changes the answer for instances with several ports.

Behind a floating IP is the instance on its port. Behind a router is every instance with a port on a network it has an interface on. A port neutron owns (`network:`) counts nowhere. Any other port without an instance, such as a load balancer's virtual address or a trunk subport, is unmeasured.

## Order of the findings

The first that holds names the finding:

1. `used`: the binding is younger than `min_days`.
2. `unbound`: the resource is not bound.
3. `used`: an instance behind it reached the idle network threshold on a day of the window. `last_active_day` is the newest such day since the binding began.
4. `unmeasured`: the deployment measures no traffic, fewer than half of the window's days are measured, a port behind it is unmeasured, or an instance behind it ran (`active_seconds` above zero) on a window day since the binding began without a busiest hour of network traffic that day.
5. `silent`: everything else, a bound router with nothing behind it included.

## The window

The window is the `min_days` days that end with the cloud's newest measured day, however old that day is. A window day counts as measured only when it is not before the UTC day of now minus `min_days`. Every judged binding began no later than that UTC day, so every counted day falls after the binding began.

Day rows outlive the measurement. Without that bound, a window that ends on an old day would keep counting its days as measured, and a router would read `silent` long after the measurement stopped. With the bound, the count falls as the measurement ages, and the resource becomes `unmeasured` once fewer than half of the window's days count. The window still ends at the newest measured day, so a past month keeps its `used` routers, and an active day wins in a stale window too. See [[a-missing-measurement-is-a-gap-never-zero-use]].

## Limits that stay

- Activity reaches a finding only with the next sync, which reads active days only for the instances it lists then. An instance gone before its day is measured never counts, so a router whose instances live less than about a day reads `silent` while it carries traffic.
- The stored `last_active_day` stays when `TALLY_REPORTING_INSTANCE_IDLE_NETWORK_BPS` is raised.

## Changing the rules

The `CASE` is written twice, in `ListNetworkResources` and `SummarizeNetworkUsage` (`internal/reporting/store/queries.sql`), because sqlc shares no SQL between two queries. Change both together.

Two items remain open: moving the rules into a database function, and an index for the `unmeasured` probe of `instance_usage_days`, whose primary key is `(cloud, day, resource_id)` ([[index-migrations-do-not-block-ingestion]]). Each needs a decision on the schema.
