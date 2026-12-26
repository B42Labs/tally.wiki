<!-- planwerk-agent: captured from b42labs/tally#36 -->

# The engine reads the Reporting database only through one run snapshot

**Summary**: Every engine read of the Reporting database is a method on `source.Snapshot`, one read-only `REPEATABLE READ` transaction, so add a new read as a method there and do not export the transaction or open a second connection.

The engine reads the database directly and not over the API, because a run scans full event histories (decision D1 of roadmap 03). All reads of one operation share one snapshot (D3), because two reads of one resource at different instants could disagree inside a single month. The engine writes nothing to that database.

- The first statement of the transaction reads `now()`. A run stores it as `runs.stats.snapshot_at`, and late-event detection lists the events of the period whose `received_at` is after it.
- The connection role may select only the tables granted to `tally_engine_reader` (see [[read-only-database-access-goes-through-a-group-role]]). A read of another table needs a grant in a reporting migration. Call the new method in `TestReaderRole` (`internal/engine/source/source_test.go`), which runs reads as a member of that role.
- Close the snapshot as soon as the reads are done. It holds a connection and pins the Reporting database's vacuum horizon.
- The pool sets `statement_timeout` to 5 minutes and `idle_in_transaction_session_timeout` to 10 minutes, over any value in the connection string. A hung read then fails instead of holding the horizon without end.

## Counters are measured while the snapshot is open

`meter` in `internal/engine/runs/runs.go` runs `counters.Measurer.Apply` after `metering.Meter` and before it reads the project graph. Event counts go through the snapshot, so a counter and the drafts it slices into see the same data. VictoriaMetrics queries run serially in the same stretch, one per draft and source. Review of #36 left the question of moving them out to the caller, and the caller keeps them inside.

With only `metricsql` sources, `Apply` sends the Reporting database no statement. By the code, a counter pass longer than the 10-minute idle-in-transaction timeout then loses the session and fails the run at the next read. No test or run has shown this.
