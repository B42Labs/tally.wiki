<!-- planwerk-agent: captured from b42labs/tally#167 -->

# A migration Job is never killed, and only a finished one is replaced

**Summary**: Give Job `tally-migrate` no deadline and no TTL, replace it only once it is `Complete` or `Failed`, and keep each of its steps safe to run again.

Migration 9 of the reporting chain builds an index outside a transaction ([[index-migrations-do-not-block-ingestion]]). A build killed in the middle leaves a state that an operator repairs by hand. "When an apply fails" in `docs/how-to/engine/migrate-both-databases.md` describes the repair.

## What holds it

- The Job has no `activeDeadlineSeconds`. It has no `ttlSecondsAfterFinished` either, so the finished Job keeps its log until the next deploy.
- `make prod-up` reads the Job's true conditions before it applies. No Job, `Complete` or `Failed` leads to `kubectl delete job`. Any other state, or a read that fails, stops the run. When `PROD_MIGRATE_WAIT_S` (1800 by default) runs out, the target stops waiting and leaves the Job running.
- A pipeline does not run `prod-up`. The two how-tos under `docs/how-to/cluster/` print the same guarded delete as a shell block, and no test compares it with the Makefile.
- The pod template carries `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` and `karpenter.sh/do-not-disrupt: "true"`. Each autoscaler reads its own key. There is no PodDisruptionBudget, so `kubectl drain` still evicts the pod.
- Every container sets CPU and memory requests, so the pod is not `BestEffort` and first in line for eviction.

`deploy/kubernetes/components/migrations/manifest_test.go` pins the missing deadline and TTL, both annotations and the requests.

## Why each step has to be safe to run again

The Job runs on every apply, and `backoffLimit: 3` retries it. A deploy that changes Secret `tally-db` gives the Secret a new generated name, which restarts TimescaleDB under the Job. A retry runs the same idempotent command an operator would. A chain already at its head prints `nothing to apply`, which is no error. A new step has to be idempotent for the same reason.

## Why the Job is deleted before the apply

A Job's pod template is immutable, so applying a new release over the old Job fails with `field is immutable`. A Job name per release was rejected because it leaves a Job per release behind. A TTL was rejected too, because a deploy tool would then recreate the Job on every sync.

## What it costs

A Job that can never finish, because an image does not pull or the database never comes up, blocks every later `make prod-up`. Deleting it automatically was rejected: a check can find no migration container running just before the `reporting` init container starts, and the delete then kills that migration. Documenting when a manual delete is safe, or bounding the wait for TimescaleDB, was left open.
