<!-- planwerk-agent: captured from b42labs/tally#179 -->

# A sync never re-dates a delete it booked

**Summary**: Book no server delete in a run whose nova deleted-servers listing failed, ask that listing for at most the 24 hours before the run's instant, and take from it no delete dated after that instant.

A delete correction ends the resource's billing at the instant the correction carries. A delete booked at poll time bills every hour between the termination and the sync. The diff does not correct a row it already holds as deleted, so that instant stays. Nova's deleted-servers listing is the only source of a real termination instant, which makes it the one chance to book the delete at that instant.

- A failed deleted listing is an `EnumerationError` for `instance` and `baremetal_server`, even when the live listing succeeded. The absence pass then leaves the rows of both types alone for that run.
- The listing reaches back past the last completed run by the settle window: `Syncer.Sync` moves a non-nil `since` back by `TALLY_REPORTING_SYNC_SETTLE_S`. A deletion the last run deferred because it lay inside the window happened before that run started. Without the shift the next listing would not name it, and the absence pass would date it at poll time. A deletion already booked is listed again and corrects nothing. See [[a-sync-leaves-a-change-in-flight-to-the-collector]].
- A failed run does not move `since`, so the next run walks the same window again and books the real instants.
- A deleted server without `terminated_at` is skipped without a log. The absence pass dates it at poll time, and an invented instant would be no better.
- The listing starts no earlier than 24 hours before the run's instant. Without that floor, a cloud that has not completed a run for a week asks nova for a week of churn within one run's time budget. The run times out before it completes, so the bound never moves and the window grows on every failed run. Deletes before the floor are booked at poll time.
- A `since` later than the run's instant also asks for the whole 24 hours before the instant. A run told an earlier instant than the last one, or a host clock that ran ahead, puts it there. Nova answers a window that has not happened yet with an empty listing and no error, so the types would count as enumerated and every delete would be dated at poll time.
- `changes-since` is a lower bound and nova has no upper one, so the listing runs to nova's own present. A delete dated after the run's instant is skipped, because a correction dated there falls outside the period the run reconciles. The absence pass books it at poll time.
- The window is measured from the instant the framework gives the run, not from the pod's own clock ([[a-sync-is-told-its-instant-only-in-development]]).
- Both clamps of the window and the skip of a delete dated after the run's instant are logged at warn level. A completed run does not say which delete corrections carry nova's own instant, so the log is the one place this shows. A nova clock ahead of the Reporting API's host by more than one sync interval leaves every delete past the run's instant, and only the warning tells that apart from a cloud that destroyed nothing.

Nova's deleted listing is the only listing of deletions, and it covers servers alone. Every other resource type is dated at the poll that found it missing, so the sync interval bounds the error for those types.

See [[an-incomplete-listing-is-never-read-as-deletion]].
