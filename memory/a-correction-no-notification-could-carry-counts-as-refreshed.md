<!-- planwerk-agent: captured from b42labs/tally#303 -->

# A correction no notification could have carried counts as refreshed, not as drift

**Summary**: A sync update counts as `refreshed`, which the drift alert leaves out, only when it is no sign of a lost event (a changed application tag, a size member in `ObservedResource.Unannounced`, or a member in `ObservedResource.Introduced` that the row still lacks), so name those members narrowly in the adapter and otherwise map the notification in the collector.

`TallyReconciliationDriftHigh` reads each correction as a sign that the event stream missed something. In a 16 hour load test of v0.6.0, that reading was false for all 194 `sync.update` corrections. 180 changed a volume between `available` and `in-use`, which cinder announced and the collector skipped. The other 14 changed the `listeners` and `pools` counts of load balancers, which octavia never announces. None was a lost or late event. An alert that fires on routine work hides the drift it exists for.

## Map it, or count it apart

- **The platform announces the change.** Map its notification in the collector. For volumes, the collector maps cinder's `volume.attach.end` and `volume.detach.end` instead of counting volume-state corrections apart. Before that mapping, an attached volume stayed booked `available` until the next sync or billable notification, and a pricing model can price a state differently. Every transition the mapping maps must be a billable transition in the simulator, or `TestEveryBillableTransitionMapsToAnEvent` fails. See [[a-booking-change-states-what-earlier-releases-booked]].
- **Nothing announces the change.** The sync is the only source, so its correction is delivery and counts as `refreshed`. The load balancer counts are the example.

Glance's `image.update` is an exception to the first rule. Glance sends it for a rename or a property change, and also on every save of an image, the saves around an upload included. An update ordered before the `image.upload` that creates the image would start its history without a create. The collector therefore leaves it unmapped, and the adapter names `name`, `os_distro` and `os_version` as `Unannounced`.

## Only the tally differs

The event is still a `sync.update` with the same id derivation and payload as any other correction, so the projection and rating treat it like any other update. The difference lives in the run: `Stats.Refreshed` reaches the `sync_runs` row and the sync answer, and `tally_sync_resources_reconciled_total` counts it under `action="refreshed"`. `refreshed` is a value of the existing `action` label, not a separate counter. A copy of `TallyReconciliationDriftHigh`, or any query that sums the actions as drift, needs `action!="refreshed"`.

## When `diff` counts a refresh

- A state or an owner that differs makes the correction `updated`. An event could have reported either.
- When the state and the owner match the row, the update is `refreshed` if everything that differs is the application, a size member in `Unannounced`, or a member in `Introduced` that the observation holds and the row lacks.
- An `Introduced` member that the row holds with another value, or that the observation lacks, still differs. So does any other member that only one side holds. The sync that books the size of a row a lost create left without one counts as `updated`.
- Creates and deletes are never refreshed.
- A deferred correction is not counted. See [[a-sync-leaves-a-change-in-flight-to-the-collector]].
- A refresh of a measured size (`DailySize`, set for buckets) is dropped, uncounted, on a UTC day that already holds an event of the resource.

## Marking a member

`Unannounced` names the size members of one observed resource that no mapped notification carries:

- `listeners` and `pools` of a load balancer
- `name`, `os_distro` and `os_version` of an image
- `image_id` of a server booted from a volume, and only of such a server
- `size_gb` of a bucket

`Introduced` names members that events carry now but that older events did not:

- `image_id` of every instance, which collectors up to v0.9.0 did not book
- `type` of a share, which a manila before 2023.2 does not announce

List only what qualifies. A wrongly listed member hides a lost event under `refreshed`. A member that no notification carries and that the observation leaves out of `Unannounced` makes its corrections drift.

## Why `Introduced` names each member

Without it, the first sync after an upgrade books a new member on every resource that has it and counts each as `updated`, which fires the alert on a cloud with more than 50 instances. #303 first counted any member the row lacked as `refreshed`, on every resource type. Review found that this also counted the sync that repairs a row a lost create left without a size, and that the rule never expired. The adapter now names the members, which also keeps provider member names out of the generic diff. The exemption for a named member still does not expire.

Related: [[a-size-no-notification-carries-comes-from-a-sync]], [[a-sync-leaves-a-change-in-flight-to-the-collector]], [[adapters-report-what-the-collector-books]].
