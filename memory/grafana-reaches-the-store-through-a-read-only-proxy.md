<!-- planwerk-agent: captured from b42labs/tally#28 -->

# Grafana reaches the metrics store only through a read-only proxy

**Summary**: Point every Grafana datasource at a read-only proxy rather than at VictoriaMetrics, because Grafana forwards whatever path a viewer names to the datasource URL, so every path `vmauth/auth.yaml` lets through is open to every viewer.

Two Grafana endpoints forward a caller-supplied path to the datasource URL: `/api/datasources/proxy/uid/<uid>/<path>` and `/api/datasources/uid/<uid>/resources/<path>`. Both check `datasources:query` alone. The viewer role holds that permission, and the dev overlay gives the role to anonymous requests. With the datasource at `http://victoriametrics:8428`, a viewer reaches the store's write and delete APIs. A local run of the real images wrote a series through the resources endpoint that way.

A rule in front of Grafana cannot close this. The resources endpoint fills every variable dropdown, so it has to stay open. Grafana also routes on the decoded path, so a percent-encoded spelling gets past a Gateway prefix rule. The 403 on `/api/datasources/proxy` in `deploy/kubernetes/components/envoy-gateway` is an outer ring, not the bound.

The datasource therefore names a `vmauth` container in the Grafana pod, on the pod loopback (`http://127.0.0.1:8427`). Its `url_map` carries the Prometheus read paths to the store and refuses every other path. `-httpInternalListenAddr` moves vmauth's own `/health`, `/metrics`, `/flags`, `/-/reload` and `/debug/pprof/*` off the datasource port, because vmauth answers them before it reads `url_map`.

The sidecar has a cost. The Deployment has one replica, so a crashing `vmauth` takes the pod out of the Service and the whole Grafana host answers 503. `-maxConcurrentRequests=64` keeps a burst of queries within its memory limit.

The proxy bounds what a viewer can change, not what a viewer can read. Whoever opens a dashboard can query every series. The base sets no anonymous access.

`TestDatasourceReachesReadsOnly` in `deploy/kubernetes/base/grafana/manifest_test.go` checks the datasource named `VictoriaMetrics` alone, so review has to catch a second datasource.

The store also takes `-deleteAuthKey`, because other pods can reach port 8428 directly ([[gateway-publishes-only-vm-read-paths]]).
