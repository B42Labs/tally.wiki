<!-- planwerk-agent: captured from b42labs/tally#289 -->

# Floating IP bindings and routers come from the sync and are never booked as events

**Summary**: Keep what neutron says about floating IP bindings and routers in tables of its own that the reconciliation sync fills, and never book a binding as a floating IP's state or a router as a billed resource, because each bind would split a billed interval that is rounded on its own.

No event carries a binding. The collector books a floating IP as `active` whether a port holds it or not, and it does not know routers. #289 added both for the network usage report and left events, projection, pricing and the engine chain as they were. Booking the binding as the state was rejected: each bind would split a billed interval, and every piece is rounded to cents on its own. Pricing routers, or pricing an unbound address lower, was a non-goal.

## How the listing is stored

- A cloud entry with `observe_network: true` has each sync list floating IPs, routers and ports as its last step, after the corrections are stored, so a slow port listing cannot cost a correction. The switch is off unless set, because listing every port costs neutron work on each sync. `LoadConfig` refuses it on an adapter that is no `NetworkLister`.
- `network.Recorder` is the only writer of `network_resources` and `network_observed_clouds`. It replaces the rows of one cloud in one transaction. A failed listing fails the run and keeps the stored rows. A listing that came back empty deletes them and sets `observed_at`.
- `binding_since` is the instant of the first sync that saw the binding, not neutron's `updated_at`. Deleting a port disassociates its addresses in a [bulk update](https://github.com/openstack/neutron/blob/3594fd4c68af1f23bbc5ac0d38f8f72a4382ccd3/neutron/db/l3_db.py#L1869) that leaves that field alone, so it may be older than the change. A finding never claims more idle time than Tally observed, and a new deployment has its first findings after `min_days` days.
- `last_active_day` never moves back while the binding holds, so it outlives the instance that set it. A changed binding resets it.

The tables are not a projection of `events`. A replay does not rebuild them, and a rollback of migration 0017 loses `binding_since` and `last_active_day`, which start again with the next sync.

See [[events-are-the-source-of-truth]], [[a-size-member-no-price-reads-still-splits-billed-records]] and [[a-floating-ip-or-router-is-judged-by-the-instances-behind-it]].
