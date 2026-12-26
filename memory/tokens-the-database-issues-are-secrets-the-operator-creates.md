<!-- planwerk-agent: captured from b42labs/tally#252 -->

# A token the database issues becomes a Secret the operator creates

**Summary**: Never generate with kustomize the Secret of a token that `tally-reporting-admin` issues (the collector's ingest token, the console's `read_all` token): the operator creates it with kubectl once the database is migrated and `make prod-up` does not wait for the pod that mounts it, while `make up` on the dev stack issues the console's token only while its Secret is absent.

## Why there is no generator

A token exists only once the admin CLI has written its row into the migrated database, so there is no value to put in a file before the first `make prod-up`. That target refuses a secret file left unfilled, so a generator would ask for a value the operator cannot have yet. The pod that mounts the Secret waits in `ContainerCreating`, and the kubelet starts it once the Secret exists.

`tally-collector-token` and `tally-console-token` work this way. `make prod-up` waits for neither pod's rollout. It prints the `rollout status` commands instead, because each pod waits for a Secret the operator creates after the run, and the collector's readiness also depends on a broker outside the cluster.

A new token of this kind needs:

- the mount, and a line in the component's `kustomization.yaml` that states what an overlay supplies
- an entry in `handCreated` in `TestEverySecretHasAnExampleWithTheKeysTheBaseMounts`, which refuses a generator for it
- a `rollout status` line in `prod-up`
- the command in `docs/how-to/cluster/deploy-the-collecting-stack.md`
- where `make up` deploys the pod, a step that issues the token on the dev stack

## The dev stack issues the console's token once

`define console_token` in the `Makefile` creates `tally-console-token` while it is absent and then restarts `deployment/console`, so a pod that started with an earlier token reads the new one. An existing Secret is left alone. The Secret and the database live and die with the kind cluster, so an existing Secret was issued against this database, and issuing on every run would leave one `api_tokens` row per `make up`. To mend a stale or revoked token, delete the Secret and run `make up` again. A failed read of the Secret stops the recipe and never counts as absent. `TestConsoleTokenIsIssuedOnceIntoTheSecret` runs the step against stand-ins for `kubectl` and `go`.

## Why the documented command has this order

The admin CLI writes the token's row before `kubectl create secret` gets a chance to fail. An existing Secret, a wrong context or a forbidden identity would leave a live token that is discarded. So the command chains three steps with `&&`:

1. `kubectl create secret` with `--dry-run=server`, which stops the chain before anything is issued. A second run therefore issues nothing and replaces nothing.
2. The issue. If it fails, no Secret with an empty key is created.
3. `kubectl create secret` with the token piped to `/dev/stdin`, so the token reaches neither a file nor the argument list of a process.

If the third step fails all the same, revoke the id the CLI printed.

The ingest credential takes its `--cloud` from `collector.env`, the file that gives the collector `TALLY_OSC_CLOUD`. The API refuses an event outside its credential's scope and never takes it again ([[collector-deletes-an-event-only-after-a-200]]).

To replace the collector's or the console's token, delete the Secret, run the command again, restart the Deployment and then revoke the old token. The delete comes first because `kubectl create` refuses an existing Secret. Both processes read the file only at start.
