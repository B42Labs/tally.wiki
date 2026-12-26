<!-- planwerk-agent: captured from b42labs/tally#297 -->

# A volume snapshot or backup is billed at its volume's provisioned size

**Summary**: Meter a volume snapshot or backup, an incremental one included, at its volume's size as cinder reports it, never at the bytes it occupies.

A snapshot's `size_gb` is the size its volume had when the snapshot was taken. A backup's `size_gb` is the volume's size for a full and an incremental backup alike ([`cinder/backup/manager.py`](https://github.com/openstack/cinder/blob/b5de51c977077ee767cb4937f7b2d256382f7ed3/cinder/backup/manager.py#L608)). On Ceph RBD a snapshot is copy-on-write, and the bill does not reflect that.

## What was weighed

Tally reads from the cloud and runs nothing inside a tenant. Neither cinder's API nor its notifications report the bytes a snapshot or an incremental backup occupies. Reading them would take an agent beside the storage backend, which the design rules out. The operator who asked for the feature accepted the provisioned size, because a snapshot has a price of its own.

## Where the discount goes

The discount belongs in the price list, not in the size. `volume_snapshot` and `volume_backup` each have their own price per GB hour. A backup's size names `type` as `full` or `incremental`, which `type_modifiers` prices. The shipped model bills an incremental backup at half a full one.

## Known limit

A sync books the status cinder reports, so a copy that failed is observed in the state `error`. The shipped model has no `state_modifiers` for `volume`, `volume_snapshot` or `volume_backup`, so such a copy is billed at full price. Billing that state at zero takes `state_modifiers` on both copy types in the price list.
