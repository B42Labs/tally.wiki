<!-- planwerk-agent: captured from b42labs/tally#294 -->

# A bucket is billed at its logical volume from the first sync that sees it

**Summary**: Meter each Ceph Object Gateway bucket as a resource of its own under its owner, with `size_gb` the logical `size` summed over every usage category in GiB (never `size_actual` or `size_utilized`), and date its create at the first sync that sees it, never at the time the gateway says it was created.

## The volume

`bucketSize` in `internal/reporting/reconciliation/adapters/rgw.go` adds up the `size` of every category, noncurrent versions included, and rounds to four places. That is the scale the engine rounds a quantity to, so a smaller change books nothing. `size_actual` carries the rounding to the allocation unit and `size_utilized` the compression. Both depend on how the cluster is set up and not on what the project stored.

## When metering starts

The gateway reports when a bucket was created and no past volumes. Dating the create there would bill today's volume into months that are closed. The adapter therefore leaves `CreatedAt` nil and does not read the creation time, although other types are dated at the platform's creation instant.

## One resource per bucket

Each bucket has its own statement line, and each of its usage records is rounded to cents on its own. #294 accepted what that costs at the shipped 0.0001 EUR per GiB and hour: a bucket whose volume changes every day is billed 0.00 below about 2.08 GiB, so 500 such buckets of 1 GiB bill nothing instead of about 37 EUR a month. `TestRateASmallBucketThatChangesDaily` in `internal/engine/rating/rating_test.go` pins the threshold. See [[a-measured-size-is-booked-at-most-once-per-utc-day]].

- The id is the name the gateway lists, `<tenant>/<bucket>`, or `<bucket>` without a tenant. A bucket that moves to another tenant is a delete and a create.
- An owner `<id>$<id>` is the project `<id>`. Any other owner is kept as it is, so its usage is billed under that name and not dropped.

## What goes unbilled, and what stays billed

- A bucket the gateway reports no `usage` of (no index, or another zonegroup) is not observed and is not booked as 0. The run logs one warning with the count and the first name. A booked bucket that starts to answer this way is booked deleted.
- With `include_rgw` switched off again, the booked buckets stay live and are billed at their last volume, as shares and load balancers are.
