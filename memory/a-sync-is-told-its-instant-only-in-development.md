<!-- planwerk-agent: captured from b42labs/tally#66 -->

# A sync is told its instant only in a development deployment

**Summary**: Only a deployment that turns on `TALLY_REPORTING_SYNC_ALLOW_AT`, meant for development, may tell a sync the instant it runs at, and such a run takes its poll-time stamps, its time windows and `sync_runs.started_at` from that instant.

Reconciliation dates a missed change at poll time and measures nova's deleted-servers window from the run's instant. The simulated cloud lives in a generated month on a virtual clock. A sync at wall time would book its corrections outside that month, and its window would never reach a virtual delete. `POST /internal/sync/{cloud}` therefore takes an optional `at`. The author allowed this as the one change the simulation makes to Tally.

The Reporting API does not know when a simulated month ends. The drill loop passes the earlier of `virtual_now` and `period_to`, both read from the simulator's `GET /clock`, as `at`. The virtual clock keeps running after the month ends while a run holds, so `virtual_now` alone can pass `period_to`.

The setting is off by default. With it on, any caller holding the shared internal token chooses the timestamps of the corrections a run books. With it off, a body that names `at` is answered 400 before a `sync_runs` row is written. A call without `at` runs at wall time.

## Rules for the sync path

- `Syncer.Sync` reads a told instant once and uses it for the whole run. The adapter receives that instant as the `at` of `ListResources`, and measures anything about the cloud's history from it, not from `time.Now()`.
- What a remote party checks against its own clock stays on the wall clock. The fake keystone's token expires 24 wall-clock hours after it is issued.
- `started_at` holds the told instant because it is where the next run of the cloud opens its window. `completed_at` stays wall time, so the row of a told run holds both clocks.
- The instants told to the runs of one cloud must not go backwards. Nothing refuses one that does. [[a-sync-never-re-dates-a-delete]] says what the deleted listing does then.
- A told instant moves Tally's clock and not the cloud's. A resource the cloud deletes after `at` and before the listing is found missing and booked as deleted at `at`, which is earlier than the platform's own delete.
