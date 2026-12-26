<!-- planwerk-agent: captured from b42labs/tally#294 -->

# A measured size is refreshed at most once per UTC day

**Summary**: For a size that moves by itself, such as a bucket's volume, set `ObservedResource.DailySize` and name its members in `Unannounced`, so that the first sync of a UTC day that sees a change books it and the day's later syncs leave it, while a changed owner or state is still booked at once.

Nobody sets the volume of a bucket. At one sync every ten minutes a busy bucket would get up to 144 updates a day, and each opens a usage record that the engine rates and rounds on its own ([[a-size-member-no-price-reads-still-splits-billed-records]], [[money-is-decimal-and-rounded-once]]).

## What one reading a day means

The first changed volume a sync sees on a day stands for the rest of that day. A bucket filled and emptied between two bookings is not billed for it. On the day of a create, the volume of the create stands. A run that finds the volume unchanged books nothing and leaves the day open.

## The rule in `diff`

`diff` in `internal/reporting/reconciliation/sync.go` drops an update when all three hold: it is a refresh, the observation sets `DailySize`, and the date the event would carry falls on the UTC day of the row's newest event.

- A changed member that is not in `Unannounced` makes the update no refresh, so the rule does not apply ([[a-correction-no-notification-could-carry-counts-as-refreshed]]).
- The date compared is the one `correctedAt` gives, so a row dated ahead of the run waits for the day after.
- The rule comes before the settle window. A skipped volume is measured again on the next day, so it counts neither as a correction nor under `deferred`.

## What not to promise

The rule gives at most one volume refresh per UTC day. A day can still hold a second volume, after an owner change or after a delete and a new create. #294 said that no two volume bookings ever share a day. #327 found that this does not hold and documents the narrower statement.
