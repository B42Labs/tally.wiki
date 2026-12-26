<!-- planwerk-agent: captured from b42labs/tally#166 -->

# The in-cluster collector is one Deployment that is recreated, never rolled

**Summary**: Run the collector in a cluster as a Deployment with `replicas: 1` and `strategy: Recreate`, not as a StatefulSet or a rolling update, because one process writes the outbox file and an apply has to replace a pod that never became Ready.

The component `deploy/kubernetes/components/openstack-collector` keeps the outbox on a `ReadWriteOnce` claim. The Debian package remains for a control node without a container runtime.

## Why this workload

- A second replica, or the new pod of a rolling update, would open the outbox file while the first process holds it.
- The collector's `/readyz` answers 503 while the broker is unreachable. A StatefulSet under its default pod management policy waits for a pod to be Ready before it updates it, so a corrected broker URL would not roll out until someone deleted the pod.

`TestOneCollectorWritesTheOutbox` pins the replica count and the strategy.

## What `Recreate` does not cover

`Recreate` orders a rollout and nothing else. A deleted or evicted pod is replaced while it still terminates, and on the same node the claim admits both. For up to the grace period the two processes share the file under SQLite's locking. No cluster run reproduced that overlap, so this page does not say whether it can lose an event. The new pod can report `tally_collector_buffer_depth` and the `buffered` field of its summary line up to one batch too high until its next start, because it counts the depth once at open and then tracks only its own inserts and deletes.

## Settings

The overlay generates a ConfigMap from `collector.env`, so an operator sets a variable without writing a patch. The manifest fixes in `env` the variables that name something it declares: the HTTP port, the two `*_FILE` paths, the Reporting API URL with its `INSECURE` switch, and the buffer path. `env` wins over `envFrom`, so a line for one of these in `collector.env` changes nothing, and a prod overlay test refuses it.

The collector posts to `http://reporting-api`, the Service of its own namespace, with `TALLY_OSC_REPORTING_INSECURE=true`. This is the case the [[reporting-api-tokens-travel-over-https]] rule allows: the ingest token crosses the namespace in plaintext. The link does not use the Gateway, so neither the Gateway's DNS name nor its certificate is on the path. The pull request lists this link among the decisions and non-goals it assigns to #169 and #177.

## The volume's owner

A fresh volume is root-owned. Without `fsGroup: 65532` the collector exits with `unable to open database file (14)`. A drill on the dev cluster cannot show this, or a storage driver that ignores `fsGroup`, because kind's local-path volumes are world-writable. `TestTheCollectorIsConfinedToWhatItNeeds` pins the value.
