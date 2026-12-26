<!-- planwerk-agent: captured from b42labs/tally#179 -->

# An adapter keeps a resource in transition in its listing and says so

**Summary**: A reconciliation adapter observes a resource the platform is still changing instead of filtering it out, marks it `Transitional`, and reports as `ChangedAt` its update instant, or its creation instant when it has none.

The adapter reports the evidence and the framework applies the deferral rules ([[a-sync-leaves-a-change-in-flight-to-the-collector]]). Both fields are optional. Their zero values mean no evidence, and the run then books the difference at once.

For an enumerated type, the absence pass books the delete of a live row the listing does not name. An adapter that filters out a resource the platform still holds therefore gets that resource's delete booked at poll time, before the platform's own notification.

## Keep the resource listed

The OpenStack adapter once skipped a load balancer in `PENDING_DELETE`. Its row was then live and unnamed, so the absence pass booked the delete at poll time before octavia had sent `delete.end`. The adapter now observes it as transitional and skips only `DELETED`.

## What marks a transition

- Nova: any task state, or `vm_state` `building`. Nova sets a task state for every operation in flight, so there is no list to maintain.
- Cinder volumes: the statuses in `transitionalVolumeStatuses`, a package-level set of the twelve statuses cinder holds a volume in while an operation on it is in flight. The set links to cinder's source at a pinned commit ([[upstream-source-links-are-pinned-to-a-commit]]). A status outside the set is not transitional, an unknown one included, so a volume in `error` rests there and is observed in that state.
- Octavia: a `provisioning_status` that starts with `pending_`.
- Floating IPs and images are never transitional.

## When it last changed

Use `changedAt(updated, created)`. It returns the update instant, or the creation instant when the platform reports no update. Cinder reports `updated_at` as null until the first update, which is why the fallback exists. An observation from nova's deleted listing sets neither field, because `DeletedAt` is its instant.

A new type also gets its row in the table under "What a run defers" in `docs/explanation/how-reconciliation-observes-a-cloud.md`.
