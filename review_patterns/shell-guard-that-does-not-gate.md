<!-- planwerk-agent: captured from b42labs/tally#163 -->

# Review Pattern: Shell Guard That Does Not Gate

**Review-Area**: reliability
**Detection-Hint**: A runbook, how-to or script block that checks or waits before a command that drops, rolls back or deletes; a `while` or `if` condition that is a pipeline; a wait loop that takes empty output as the signal to go on; a status command whose output nothing tests; `kubectl rollout status` used to wait for pods to stop; a dump written with `>` before a destructive step; a `pg_restore --table` without `--strict-names`
**Severity**: WARNING
**Category**: reliability
**Applies-When**: A change adds or edits a shell procedure, in the docs or in a script, that runs a destructive command after a precondition
**Sources**: b42labs/tally#51, b42labs/tally#108, b42labs/tally#163

## What to check

- Can the destructive command still run when the check reports the bad state? A `get` that only prints gates nothing.
- Does a failed read stop the block? `set -e` does not apply to a `while` or `if` condition, and a pipeline's status is its last command's. `kubectl get ... | grep -q Running` reads an unreachable cluster as "nothing running". Assign the output first and follow the read with `|| exit 1`.
- Does the read name the thing that does the work? Suspending a CronJob leaves its created Jobs running, and a Job can exist before its pod. Read `.status.active` on the CronJob.
- Can the wait end while the work still runs? After a scale to zero, `kubectl rollout status` returns while a terminating pod still writes, so use `kubectl wait --for=delete pod`. A CronJob's `.status.active` is written after its Job is created, so require two empty reads some seconds apart.
- Does the step rely on readiness to stop writers? Readiness takes a pod out of the Service only after the schema has already changed.
- Does a pasted block run in a subshell under `set -e`, so that a failed write stops it before the first destructive command and `exit 1` does not close the operator's terminal?
- Does a stopped block leave the safe state, or does a `trap` restore what it took down?
- What does a second run do after a stop part-way? `>` empties the earlier dump before `pg_dump` starts, and a dump of a half rolled back database lacks the dropped tables. Refuse to start from that state or say how to finish without the dump commands, and name any stop the refusal does not catch.
- Does a restore that restores nothing fail? `pg_restore --table` on a dump that lacks the table exits 0 without `--strict-names`.
- Does the destructive command name its target on its own line, not through a variable exported much earlier?
- Was the guard run with a stubbed command on `PATH` for the busy, failed-write and failed-read cases?

## Why it matters

An operator trusts a guard, so one that lets the step run is worse than none. Review of one database reset first found it running with the hourly CronJob live and one target read from an old export. It then found a pod listing that gated nothing, and after that a wait loop that read a failed `kubectl` as idle and watched pods while the work was a Job. Review of a later rollback guide found no writer stopped, a loop that went on after one empty read, a `rollout status` that returned while a draining pod still wrote, and an abort that left the Reporting API at zero replicas. Review of a rollback that had to restore a stored table found that a rerun after a routine abort overwrote the only dump, after which the restore exited 0 with no rows. It also found that a `migrate-status` failing inside a pipeline read as a stopped rollback.
