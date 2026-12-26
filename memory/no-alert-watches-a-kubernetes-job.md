<!-- planwerk-agent: captured from b42labs/tally#167 -->

# No alert watches a Kubernetes Job

**Summary**: No alert watches a Kubernetes Job, because the stack runs no kube-state-metrics, so a failed Job is read with `kubectl`.

An alert on a failed Job was left out when the sync CronJob was added, because the stack has no source of Kubernetes object state. A rule over `kube_job_*` or `kube_cronjob_*` series would parse and never fire. A scheduled Job is therefore noticed by an alert only through what a service exports.

## The sync

`TallySyncStale` fires when 30 minutes pass without a completed run. It covers only a cloud that has completed one run, so a cloud that has never completed a run gets no sync alert from it.

`make prod-up` refuses a clouds config that names another cloud than `collector.env`, a mismatch that would never produce a run. To check a new deployment, `docs/how-to/cluster/deploy-the-collecting-stack.md` creates a Job from `cronjob/tally-sync` and reads its `sync_run_id`.

## The scheduler

On a fresh cluster, the hourly Job of `tally-engine` fails once a month is past its grace window and no pricing model prices it. The failed Job is the intended signal, and an operator reads it with `kubectl`.
