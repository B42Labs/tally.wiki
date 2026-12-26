<!-- planwerk-agent: captured from b42labs/tally#303 -->

# A size member no price reads still splits billed records

**Summary**: A change to any size member, priced or not, opens a new interval and a second usage record that is rounded on its own, so weigh that before you book a descriptive fact as a size member.

`timeline.Build` compares whole size documents, and `draftsOf` in `internal/engine/metering/metering.go` copies every size member into the usage record. No pricing dimension reads `image_id`, `name`, `os_distro` or `os_version`. #303 booked them as size members anyway, so that the existing fold splits an instance's history at a rebuild.

What this costs:

- The first sync after an upgrade that books a new member splits the record of every affected resource at the sync's instant.
- A rename of an image splits the image's record.
- A server booted from a volume loses `image_id` at a resize and gets it back at the next sync, which splits the record again ([[a-size-no-notification-carries-comes-from-a-sync]]).

A split changes the usage totals in two small ways. `draftsOf` gives every record a `count` of 1, so a resource split into two records contributes 2 where one record contributes 1. A resize already splits a resource this way. The minutes of the parts differ from the minutes of the whole by rounding, because `money.Minutes` rounds each record's minutes to four places on its own. Each dimension of each record is also rounded to two places on its own ([[money-is-decimal-and-rounded-once]]), so the billed total can move by that rounding.

Merging intervals that differ only in members no price reads was raised in review. It changes the billing output, so #303 left it for discussion and documented the split in `docs/reference/formats/notification-mapping.md`.
