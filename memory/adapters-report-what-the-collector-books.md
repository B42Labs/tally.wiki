<!-- planwerk-agent: captured from b42labs/tally#303 -->

# Reconciliation reports state and size as the Reporting API stores them

**Summary**: The OpenStack adapter reports each state and size member as the Reporting API stores it for the collector's event of the same resource, so a change to one of those conventions goes into the collector's mapping and the adapter together, and a release that books a new size member upgrades the Reporting API before the collectors.

The diff compares a resource's state and size with its projection row. A difference in convention alone, such as an uppercase neutron status or a float where the collector wrote an exact decimal, books a `sync.update` on a resource that never drifted, and every run books it again.

These conventions look wrong on their own and are deliberate:

- A floating IP is `active`, not neutron's `ACTIVE` or `DOWN`. The collector books every allocated address as active, so neutron's status would make every detached address drift.
- A volume carries cinder's status as it reads.
- A load balancer carries its lowercased `provisioning_status`.
- An image is `active`. The adapter observes an image only once glance has finished uploading it, because the collector books an image only when its bits are in.
- A quotient goes through `money.Div` into a `json.Number`, so 512 MiB is exactly 0.5.
- An instance's `image_id` and an image's `name`, `os_distro` and `os_version` are copied only when they are non-empty strings. The collector and the adapter each hold this rule in their own code.

An adapter that cannot describe a size in full reports none. The diff reads a nil size as no evidence and leaves the stored size as it is.

## Which side is upgraded first

The adapter runs in the Reporting API, and the diff compares whole sizes. A newer collector beside an older adapter books a new member on its events, and every sync drops it again and counts that as `updated`. Upgrade the Reporting API first.

To roll back, take the collectors first and then the Reporting API. The older adapter's first sync still drops the member from every resource that has it and counts each as `updated`, which fires `TallyReconciliationDriftHigh` above 50 corrections, so silence the alert for that run. State both orders in `docs/reference/formats/notification-mapping.md` ([[a-booking-change-states-what-earlier-releases-booked]]).

## A volume's type is an id on the bus

Cinder's notifications carry a volume's type by id, and its volume listing carries the name. The collector copies the id, the adapter books the name, and the ingest pipeline replaces the id with the name before it stores the event. Do not change the adapter to book the id. See [[volume-type-ids-are-named-at-ingest]].

## Shared tables

The shared tables live in `internal/providers/openstack/osmap`: the MiB and byte divisors, nova's `vm_state` map, and the floating IP's address family. The package imports only `net/netip` and decimal arithmetic. Put a new shared table there. Do not import `internal/providers/openstack` from the adapter or the Reporting API, because that package links the AMQP consumer and the SQLite outbox into the binary.
