<!-- planwerk-agent: captured from b42labs/tally#177 -->

# In-cluster scrape jobs discover pods and each has an absent() clause

**Summary**: Scrape an in-cluster service through `endpointslice` discovery with `instance` set from the pod name, never through its Service address, and give every such job an `absent(up{job="..."})` clause in `scrape-rules.yaml`, which an overlay replaces together with its scrape config.

A Service address is one ClusterIP that kube-proxy resolves to an arbitrary backend per connection. With a second replica, one series mixes two independent counters under one `instance` label. `rate()` reads each decrease as a counter reset, the target stays up and nothing is logged, so the numbers billing reconciles against are wrong.

`instance` comes from the pod name because the default is the pod IP and port. A pod IP is reused, so a later pod would continue its predecessor's series.

Discovery has one cost. `up` is a per-target series, so a job that resolves to no targets has no `up` series and `up == 0` stays silent. A Deployment scaled to zero, a renamed Service or port, a removed RoleBinding and an unreachable API server all look like this. The `absent()` clause covers it.

To add an in-cluster job:

- Add it to `deploy/kubernetes/base/victoriametrics/scrape.yaml` with `own_namespace: true`, a `keep` rule on `<service>;<port-name>` and the `instance` relabel. The Role in `victoriametrics.yaml` grants discovery in the pod's own namespace only.
- Add its clause to `vmalert/scrape-rules.yaml`, and carry both changes into the overlays, which replace these files.
- A clause for a job the deployment does not scrape fires forever. A clause for a static job never fires.

`rules_test.go` and the overlays' `manifest_test.go` hold the clauses to the discovered jobs. Review has to catch a `static_configs` job that points at an in-cluster Service. Exporters outside the cluster stay static targets.

## Why the clauses have a file of their own

The absent list is the part of the rules that depends on what a deployment scrapes. An overlay replaces a generated file whole, so with one rules file it would have to copy every rule to change one clause. The project rejected that copy. It also rejected gating `absent()` on the job having been present recently, because a job that never resolved a target would then never be reported.

Only a rule that fires on absence needs a per-deployment copy. A rule that selects a missing job by name matches nothing and stays quiet, so `TallyExporterServiceSilent` keeps `job="openstack-db-exporter"` in `rules.yaml`.

A second replica exports the same stored-state gauges under another `instance`, so rules that compare such gauges aggregate them with `max` ([[state-gauges-are-never-reset]]).
