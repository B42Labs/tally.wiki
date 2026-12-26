<!-- planwerk-agent: captured from b42labs/tally#51 -->

# The billing period lock is a session lock that is tried and never waited for

**Summary**: Take `withPeriodLock` in `internal/engine/runs` around anything that writes a period's runs or their records (a session-level `pg_try_advisory_lock` that refuses with `ErrRunInProgress`, so no transaction-mode pooler), and since migrations do not take it, suspend CronJob `tally-engine` and wait out its running Job before `tally-engine migrate-down-to`.

The roadmap specifies `pg_advisory_xact_lock`. The author replaced it for two reasons. A run commits its run row before metering starts and spans several transactions, which a transaction lock cannot cover. A blocking lock would also hold the hourly CronJob pod for the length of another process's run.

The lock also does the work of a unique index on in-flight runs. Migration 0001 leaves that index out on purpose: a killed process would leave a `running` row that rejects every retry until someone edits the production database by hand.

## Releasing it

- Unlock on the connection that locked. pgxpool resets no session state, and one `tick` process runs several periods.
- A failed unlock hijacks and closes the connection, which ends the session and frees the lock.
- A release that fails after a committed run returns `ErrLockReleaseFailed` beside the result. Report the run as done and warn. The tick leaves finalization to a later pass.

## Poolers

Transaction pooling can send the unlock to another server connection than the lock. The run then ends with `ErrLockReleaseFailed`, and the lock can stay held on a pooler backend. No client-side change prevents this. The fix is a transaction lock or a lock row.

## A schema rollback does not take it

The migration chain locks with goose's own session lock, so a rollback and a run do not exclude each other. A `DROP TABLE` waits only for the transaction that holds the table, and a run spans several. The tick can then work on tables that are gone.

`suspend: true` on CronJob `tally-engine` stops new Jobs and leaves a created one running. Read `.status.active` on the CronJob, not the pods, because a Job can exist before its pod. The controller writes that list after it creates the Job, so `docs/how-to/engine/migrate-both-databases.md` waits for two empty reads before it rolls back.

## Reclaiming a dead run

`ReclaimStaleRuns` fails a `running` row only once it is two hours old, and every caller holds the period lock (`Execute` and `runs.Reclaim` for the tick). Neither signal is enough alone. The lock's connection is idle for the whole run, so an idle timeout or a failover can free the lock under a live process. The age bounds the CronJob's Job (`activeDeadlineSeconds: 3000`) but not a `tally-engine run` started by hand. Keep the Job's deadline below two hours. A dead run keeps reading `running` until a later operation on its period reclaims it, and nothing waits for it.
