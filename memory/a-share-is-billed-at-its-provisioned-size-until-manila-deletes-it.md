<!-- planwerk-agent: captured from b42labs/tally#295 -->

# A file share is billed at its provisioned size until manila deletes it

**Summary**: Meter a manila share by its provisioned GiB and share type from the end of its create until manila deletes it, the time in the recycle bin included, and never by used bytes.

## What was decided

The size is `size` as manila's notification and listing state it. Used bytes are not metered, and `share.consumed.size`, which only some drivers send, stays unmapped.

A share in manila's recycle bin still holds its storage, so the author decided to bill it until manila removes it. Manila sends nothing for a soft delete or a restore and sends `share.delete.end` on removal, so the bus already behaves this way. A sync has to list the recycle bin too, or it books a delete ([[a-services-default-listing-is-not-its-inventory]]). The recycle bin has no state of its own in Tally. A sync books manila's status as it reads, and a price list can bill a status through `state_modifiers`.

A share with replicas is billed once, by its size. Share snapshots, backups, replicas, groups, servers and networks are not metered.

## Accepted costs and open points

- **Manila before 2023.2** names no share type on the bus. A new share has no `type` until a sync books it, and an extend or a shrink drops it again until the next sync, because an event's size replaces the whole size. Rating bills a share without `type` with no type modifier, so a `replicated` share is billed at the plain price for that time. The run does not report it, and the sync's correction is dated at the poll, so nothing re-rates the gap. The #325 review left this open: re-dating the introduced member, or carrying `type` forward in the projection fold and the usage drafts, changes more than shares.
- **A host-assisted migration** creates a second share instance and deletes the first, and manila sends `share.create.end` and later `share.delete.end` with the share's own id. The payload names no instance, so the collector books the delete. The share is unbilled until the next sync books it created at the poll ([[a-sync-revives-a-wrongly-deleted-resource-at-the-poll]]).
- **Changes manila announces nothing for** reach Tally through a sync alone: a transfer to another project, a revert to a snapshot that changes the size, a manage, an unmanage and a driver-assisted migration to another share type.

Related: [[a-volume-copy-is-billed-at-its-volumes-provisioned-size]], [[a-correction-no-notification-could-carry-counts-as-refreshed]].
