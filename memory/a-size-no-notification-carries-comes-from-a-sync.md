<!-- planwerk-agent: captured from b42labs/tally#303 -->

# A size no notification carries comes from a sync alone

**Summary**: A size member no notification carries, such as a load balancer's `listeners` and `pools` or the image of a server booted from a volume, is booked by a reconciliation sync alone, so never read its absence as zero or empty, never have the collector fetch it from the cloud's API, and where a sized event drops it, fill it in on the read side as `stats.Images` does.

## Load balancer counts

Octavia publishes a load balancer without its collections. The create, the update and the delete carry the dictionary of the finished flow ([`notification_tasks.py`](https://github.com/openstack/octavia/blob/d3a882b734cdcc176301c77e20cac9f7720451b0/octavia/controller/worker/v2/tasks/notification_tasks.py#L31-L40)), and octavia-lib's `to_dict` leaves out every list ([`data_models.py`](https://github.com/openstack/octavia-lib/blob/0444975bf3cf6c5eca7d191d5c672df75ba4970f/octavia_lib/api/drivers/data_models.py#L60-L68)). This holds on 2025.1, 2026.2 and master. Octavia sends nothing when a listener or a pool is added or removed. The finding comes from reading the source for the amphora provider, not from a probe of a deployment.

Until #165 the collector counted the absent lists on `octavia.loadbalancer.update.end`, so a rename or an admin-state change reset the counts a sync had booked to zero.

### What the code does

- The update entry in `internal/providers/openstack/mapping.go` has no `size`, and it ignores the lists even when a payload carries them. An event without a size leaves the size the projection holds ([[event-type-verb-decides-the-effect]]).
- The create still states a size, because a create must and the `loadbalancer` schema requires both counts. It books zero of both, also for a balancer created with its listeners in one API call.
- The reconciliation adapter reads the counts off the API, and a sync books them as a `sync.update`. The adapter names both in `ObservedResource.Unannounced`, so a correction of them alone counts as `refreshed` rather than drift ([[a-correction-no-notification-could-carry-counts-as-refreshed]]).

### Turned down

- **Counting the lists only when a payload carries them.** No release would trigger it.
- **Reading the octavia API from the collector.** The collector holds bus credentials only, and the reconciliation adapter already lists the load balancers.
- **Syncing on a notification, or dating a `sync.update` before the sync's own instant.** Reconciliation keeps its schedule and its dating.

### Costs that stay

- The time between a change and the next sync is billed at the earlier counts.
- Without a sync of a cloud whose entry sets `include_octavia`, every load balancer is billed at zero listeners and zero pools.
- A sync that runs ahead of the collector books the counts first. The collector's create then folds in after it at the same instant and resets both to zero until the next sync. Having the fold ignore a late create's size would change the engine. #165 documented the behaviour and left that choice open.
- Intervals that a collector up to v0.5.0 booked at zero stay ([[a-booking-change-states-what-earlier-releases-booked]]).

## The image of a server booted from a volume

Nova names no image for such a server, so the collector books no `image_id`. The reconciliation adapter finds it through cinder: it takes the volume attached to the server as the root device nova reports, and reads that volume's `volume_image_metadata.image_id`. It lists the volumes once per run, and only when such a server exists (`bootImage` in `internal/reporting/reconciliation/adapters/openstack.go`). The author accepted that a new server of this kind is reported under no image until the first sync.

**Unknown is not empty.** The adapter observes the server without a size, which the diff reads as no evidence, when nova names no root device, when the volume listing holds no root attachment for the server, or when cinder cannot be listed. The reserved attachment of a shelved server and a root still being attached are never listed. Review caught a version that read a missing attachment as "no image", which dropped the booked image on a shelve. The price is that the run corrects nothing of that server's size. The run logs how many servers had no root device and how many had no listed root, and reports a failed listing as an enumeration error.

**A sized event drops the image.** Unlike octavia's update, a resize, rebuild or evacuation states a size, and a size replaces the whole size. `stats.Images` gives each later size without `image_id` the one named before. It does this on the ordered events, before the fold and before the window and owner filters. It works on events because a rebuild that books the same imageless size as the event before it opens no interval.

**A rebuild ends the carry.** A `compute.instance.rebuild.end` without an image resets it, because nova also rebuilds a volume-backed server onto another image. Nova sends an evacuation as the same notification, so the time after an evacuation lands in the row with a null `image_id` until a sync, although the image did not change. #303 preferred unknown to wrong.

Only `stats.Images` carries the image. A usage record holds `image_id` only where its events booked it, so a new reader of `image_id` has to decide how to handle the gap.
