<!-- planwerk-agent: captured from b42labs/tally#129 -->

# `make demo` runs the real billing lifecycle and is checked by hand

**Summary**: Keep each `make demo` step safe to run again and each wait fatal, and update its recipes whenever a `tally-engine` output line or a simulator tenant name they match changes.

The target brings up the stack, publishes `DEMO_PERIOD` with `SIM_FAULTS=held-back`, registers a customer and a partner, meters and finalizes the month, releases the held share and books it as a correction. The console therefore shows a month that went through that lifecycle, which a hand-written fixture would not exercise.

## Rules for a change to a step

- A second `make demo` carries on from what stands, and `make down && make up` starts the month over. The steps that read state look before they write: a virtual project is looked up by its key before it is registered, an imported pricing version is skipped, a finalized period keeps its run ([[finalized-runs-are-immutable]]), and no correction is booked when nothing arrived late. Two writes do not look first. The relation POST in `demo-registry` and the release in `demo` take a 409 to mean the change already stands, and go on.
- A wait that runs out ends the run. The steps after it bill the month, and billing a partial month is worse than stopping.
- The drain wait needs an empty broker, `tally_collector_consumed_total` above 0 and `tally_collector_buffer_depth` at 0. It ignores `tally_collector_delivered_total`, because a republished month is all duplicates that the Reporting API accepts none of. That counter then stays at 0, and a wait on it fails every repeated demo at its budget.

## What the recipes match as text

- `demo-bill` reads the first column of `tally-engine pricing list`, the status `finalized` in the second column of `periods list`, and the run id from `run <id> completed for`.
- `demo-correct` reads `no events arrived later` from `detect-late` and the run id from `completed as a correction`.
- `demo-registry` puts the row named `ci` under the partner, leaves out rows that start with `Infrastructure tenant of `, and puts every other row of the cloud under the customer. It reads names so that the grouping holds for every seed and month. The names come from `tenants()` in `internal/providers/openstack/simulator/workload.go`. A rename there stops no demo step: the renamed tenant is grouped as a classic one.

Tests in `cmd/tally-engine` and in the simulator pin these strings on their own side. Nothing ties them to the `Makefile`, and CI never runs a cluster ([[ci-never-runs-a-cluster]]), so run `make demo` by hand after such a change.

## Limits

- `demo-bill` and `demo-correct` port-forward VictoriaMetrics to `127.0.0.1:DEMO_VM_PORT`, because the Gateway publishes the store over HTTPS only and the engine has no CA setting for it.
- `demo-registry` issues no token and reads the admin token that `simulator-up` wrote into `deploy/compose/.env`. Each demo run adds one admin API token and one ingest credential, because `simulator-up` issues both on every run and no step revokes either.
