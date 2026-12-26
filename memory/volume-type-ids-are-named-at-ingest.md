<!-- planwerk-agent: captured from b42labs/tally#163 -->

# A volume type id is replaced by its name when the event is ingested

**Summary**: Cinder's notifications carry a volume type by id, so the Reporting API replaces the id with the name at ingest, before the size schema, from `size_names` rows that a sync stored, which keeps `type_modifiers` keyed by name and the collector without a cloud credential.

A price list keys `type_modifiers` by type name. It is written once per platform while type ids differ per cloud, and an id would also print on the invoice line. Cinder's volume listing reports the name, but every volume notification carries the id ([`_usage_from_volume`](https://github.com/openstack/cinder/blob/ef0d50cb18d0ceb5d70d500c9a032b0eb66e749b/cinder/volume/volume_utils.py#L95-L120)). Before #163, an interval opened by a collector event matched no modifier and was billed at factor 1. Every sync also booked a `sync.update` to the name, and the next resize, retype or transfer wrote the id back.

Reconciliation already holds a credential for the cloud and runs on a schedule, so it reads the type list and stores it. The collector stays a consumer of the bus.

## Rules of the step

- A `size_names` row maps `(cloud, resource_type, member, value)` to a name. The table and the pipeline name no platform. The rows alone decide, whatever the event's `source`.
- An adapter fills the table through the optional `SizeNamer` interface. An adapter with nothing to name implements `Adapter` alone.
- Resolution runs before `checkSize`, so the size the schema accepts is the size that is stored and folded. A refused item is dead-lettered as it arrived.
- A member is replaced at most once, so a name that equals another row's value is not resolved again.
- The pipeline records the arrived values under `payload.provider.size_as_reported`. It writes that member only when it replaced something. On an unresolved event, an item's own value stays, so the member does not prove that the pipeline wrote it.
- A failed or incomplete type listing keeps the stored rows and ends the run `failed`, but holds back no resource type. A successful empty listing deletes the cloud's rows.
- `SizeNames` sends no scope probe. The sync calls it after `ListResources` of the same run proved the scope. It sends `is_public=None`, so cinder lists private types too.

## Turned down

- **Resolving in the collector through the cinder API.** The collector would need a cloud credential and depend on an OpenStack API.
- **Booking the id on both paths and keying prices by id.** Ids would reach price lists and invoice lines.
- **An operator-maintained id-to-name list in the collector's configuration.** A forgotten type would be billed unmodified until the next sync.
- **Rewriting stored events, or backdating the correcting `sync.update`.** Events are append-only, and the correction is dated at poll time like any drift correction.

## Limits that stay

- An event that arrives before the first sync of its cloud stored names, or that names a type created after the last sync, keeps the id. The next sync corrects the projection, and the interval before that correction stays billed under the id.
- A cloud nothing reconciles has no rows. Its volumes keep the id, and its price list keys `type_modifiers` by id.

## The simulator keeps the name on purpose

The simulated notifications carry the name in `volume_type`, where cinder sends the id. A month is ingested without a sync before its first notification, so volumes booked under ids would match neither the oracle nor the totals the tutorials state. The fake OpenStack API still lists the three types under fixed ids.

The collector's golden fixtures carry ids, as cinder sends them. They used to carry names, like the simulator and the worked examples, which is why the gap went unseen.

See also [[adapters-report-what-the-collector-books]], [[events-are-the-source-of-truth]] and [[servers-run-no-ddl]].
