<!-- planwerk-agent: captured from b42labs/tally#11 -->

# The Gateway publishes only VictoriaMetrics' read paths

**Summary**: Publish only `/api/v1/query`, `/api/v1/query_range`, `/targets` and `/vmui` of VictoriaMetrics through the Gateway, and publish no VictoriaMetrics route in prod.

Port 8428 serves `/api/v1/write` and `/api/v1/admin/tsdb/delete_series` beside the read API. Routing the whole port would publish both. The write API takes a remote write from anyone who reaches it, and the delete API drops matching series. The route names the four read prefixes and nothing else. The `-deleteAuthKey` flag makes the delete endpoint refuse callers without the key.

The write endpoint stays open to every pod that reaches port 8428, because `deploy/` has no NetworkPolicy. The route does not close that path, and the flag does not either.

The read paths carry no credential. Anything that reaches the `vm.` hostname can read every series with its project, resource and instance labels. On dev the hostname resolves to 127.0.0.1, and the kind cluster binds the Gateway to 127.0.0.1 (`deploy/kind/kind.yaml`). The prod overlay deletes the route. A deployment that publishes the read paths elsewhere needs an authenticating proxy in front of them, or it must drop the route.

The narrow route has a recorded cost in vmui's autocomplete. `docs/explanation/the-openstack-metrics-pipeline.md` describes it.

The Reporting API applies the same rule to its own route ([[gateway-publishes-only-api-v1-of-the-reporting-api]]). The dev and prod split is described in [[dev-runs-the-production-kustomize-base]].
