<!-- planwerk-agent: captured from b42labs/tally#287 -->

# Tally records one configured metadata key as a resource's application

**Summary**: Tally records the value of the one metadata key an operator names per cloud, set identically as `TALLY_OSC_APPLICATION_KEY` on the collector and `application_key` in the clouds file, on instances and volumes when the event is booked, stores no other tag, and reports `untagged` where there is none.

The collector and the reconciliation adapter put the value into `payload.application`.

## Why one key, read at collection

Storing every tag and choosing the key at read time would let a new key cover old months. #287 turned that down because it stores tenant data nobody asked for and grows every event.

- A different key applies from the moment it is set. Usage recorded before keeps the old value.
- Removing the key from both places clears nothing. A resource keeps its last application until it is deleted.
- Several keys at once, such as application and environment, were turned down too. A second dimension would multiply the usage records.

## The same key in two places

The collector and the clouds file are configured separately, and nothing compares the two. With different keys, events and syncs overwrite each other, and every overwrite splits the usage. The sign is a `refreshed` count that stays above zero on a cloud whose tags nobody changes. With `include_rgw`, changed bucket sizes count as `refreshed` too, so there look at the `sync.update` events of an instance or a volume. Both sides trim the key and match it case included.

## What the member says

- An absent `payload.application` means unchanged. The empty string means the resource has no tag, which is how a removed tag is expressed. Missing or unreadable metadata leaves the member absent, and readable metadata without the key sets the empty string.
- A delete event says nothing about tags. The collector sets none on it, and the timeline and both projection paths ignore it.
- `application.Name` turns the empty string into `untagged`. Use it for anything stored or grouped by application. A tag that reads literally `untagged` joins that group.
- The collector and the adapter pass the value through `application.Clean`, which removes NUL characters. A tenant chooses the value and ingest refuses a whole event that holds a NUL, so the resource would drop off the bill. A new reader of the tag has to call it too, because the sync compares what it read with what an event left in the projection.

## What stays out

- Snapshots, backups, images, floating IPs, load balancers and shares are `untagged`. Snapshot and backup notifications name the volume but not its tags, so inheriting them would need a lookup per event. Manila's notification carries no metadata.
- Nova server tags, neutron tags and octavia tags are plain words without a key, so there is no value to read.
- `compute.instance.update` stays unmapped. A changed tag is booked with the resource's next mapped notification or the next sync, whichever comes first, and a sync dates it at its own instant ([[a-correction-no-notification-could-carry-counts-as-refreshed]]).
- No Prometheus series carries an application label, because tenants choose the values and the number of series would have no limit.
