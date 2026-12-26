<!-- planwerk-agent: captured from b42labs/tally#294 -->

# The Gateway listener keeps Envoy Gateway's default for escaped slashes

**Summary**: Keep the Gateway listener on Envoy Gateway's default escaped-slash handling, so an id with a slash, such as a tenant's bucket, is readable only through the `reporting-api` Service and not through the published hostname.

A tenant's bucket has the id `<tenant>/<bucket>`, sent as `%2F` in `/api/v1/resources/{cloud}/{resource_type}/{resource_id}/lifecycle`. Envoy Gateway's default `escapedSlashesAction`, `UnescapeAndRedirect`, answers that with a 307 to the path with a plain slash, which the Reporting API answers with a 404. This affects every resource id with a slash. `docs/how-to/openstack/meter-object-storage.md` reads the lifecycle through `kubectl port-forward svc/reporting-api`.

#327 did not change the listener, because doing so would weaken the rule that denies Grafana paths. A listener that kept `%2F` encoded would let `/api/datasources%2Fproxy` pass the prefix rule in `deploy/kubernetes/components/envoy-gateway/kustomization.yaml`, since Grafana routes on the decoded path. [[grafana-reaches-the-store-through-a-read-only-proxy]] explains why that rule is an outer ring and the read-only proxy is the bound.

No manifest under `deploy/` sets a `ClientTrafficPolicy`, so the behavior is the implementation's default.
