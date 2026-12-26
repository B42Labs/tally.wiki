<!-- planwerk-agent: captured from b42labs/tally#4 -->

# The Gateway publishes only /api/v1 of the Reporting API

**Summary**: Keep the Reporting API's `HTTPRoute` limited to `PathPrefix: /api/v1`, so the Gateway does not publish `/healthz`, `/readyz`, `/metrics` or the `/internal/` routes.

The probes take no credential, and each one runs a database check. Publishing them would let anyone on the internet occupy the connection pool that serves requests. The probes are verified on the pod's port, which is where the kubelet reaches them.

Put a new public operation under `/api/v1`. The `/internal/` routes, such as the projection rebuild and the cloud sync, are for in-cluster callers.

Two limits remain. The manifests under `deploy/` define no `NetworkPolicy`, so any pod in the cluster can reach the probes on the Service. The kind cluster uses its default CNI, which does not enforce `NetworkPolicy`, so a policy added now would take no effect there. Closing the gap needs a policy-enforcing CNI and a namespace-wide default-deny ingress policy, which is work for the whole stack.
