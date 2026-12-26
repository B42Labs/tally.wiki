<!-- planwerk-agent: captured from b42labs/tally#29 -->

# The Gateway publishes only the read paths of vmalert and Alertmanager

**Summary**: Publish vmalert and Alertmanager through the Gateway by naming each read path, never `PathPrefix: /`, put `method: GET` on every Alertmanager match, and create silences from inside the cluster with `amtool`.

vmalert's route names `/vmalert`, `/api/v1/rules` and `/api/v1/alerts`. `/-/reload`, `/flags`, `/metrics` and `/debug/pprof` are answered at the root only, so the route does not publish them.

Alertmanager serves reads and writes on port 9093 under one API. Two of its reads expose more than the UI needs. `GET /api/v2/status` returns the loaded config, which is where a deployment puts its `webhook_configs` or `email_configs`, and `GET /metrics` names the delivery integrations. The Alertmanager route names the reads the UI calls and nothing wider, so both paths get the Gateway's 404. The UI's Status page reads `/api/v2/status` and reports an error. That is the cost of withholding the config.

Two edits to that route look harmless and are not:

- Merging the `/api/v2` reads into `PathPrefix: /api/v2` publishes `/api/v2/status`.
- A match without a method also forwards `POST`. The Gateway API ranks a longer path prefix above a method match, so a method-less `/api/v2/silences` match outranks the deny rule for `POST /api/v2` and reopens silence creation. Every Alertmanager match therefore names `GET`.

The 403 answers for the write paths, `/-/reload` and `/debug` come from `deploy/kubernetes/components/envoy-gateway/alertmanager-deny.yaml`. They tell the UI's silence form why a write was refused. They do not keep those paths off the host: without the component they get the same 404.

A new UI path is added to the route in `deploy/kubernetes/base/alertmanager/alertmanager.yaml` and to `publishedReads` in `deploy/kubernetes/base/alertmanager/manifest_test.go`. Check it against the pinned image first, since its UI loads its bundle under `/assets`.

Neither route carries a credential, so anyone who reaches the hostname reads every firing alert and its labels. Inside the cluster the write API stays open to every pod, because `deploy/` has no NetworkPolicy. Silences are created there with the `amtool` the image ships. The shared reasoning for read-only publication is in [[gateway-publishes-only-vm-read-paths]], and the prod overlay's removal of both routes is in [[dev-runs-the-production-kustomize-base]].
