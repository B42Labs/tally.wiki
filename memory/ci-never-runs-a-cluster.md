<!-- planwerk-agent: captured from b42labs/tally#168 -->

# CI never runs a cluster

**Summary**: Because CI never runs kind, prove an end-to-end chain in-process with testcontainers and keep its cluster proof as a documented manual drill, and pin a manifest or dashboard property that would break silently with a `go test` that reads the file from disk.

The CI runner provides Docker for testcontainers, and `.github/workflows/ci.yaml` states that kind is never used there. The dev cluster a drill targets runs on kind (see [[dev-runs-the-production-kustomize-base]]), so a drill cannot run in CI.

A criterion that names the dev cluster therefore gets two proofs. One is an integration test that assembles the real router, ingest pipeline and authenticator over a migrated database container, as `cmd/tally-vertical-slice/slice_integration_test.go` does. The other is a documented drill with the exact commands. A person runs the drill by hand when a change touches what it exercises.

Manifests and dashboards also get static tests. A pod that mounts the wrong Secret key passes its readiness probe, a datasource that names the store still renders every panel, and Grafana reports a broken dashboard file only in its own log. Go tests beside the files under `deploy/` (`manifest_test.go`, `dashboards_test.go`, `rules_test.go`) parse the YAML or JSON and assert such properties. Add an assertion there when a change rests on a property that no probe, rollout or render would report. `docs/contributing/tests.md` describes what these files pin.

Such a test checks the file, not the software that reads it. The first test of Grafana's read proxy took "no matching route" to mean "refused", while vmauth answered its own endpoints ahead of the route map ([[grafana-reaches-the-store-through-a-read-only-proxy]]).

## Nothing renders an overlay

`ci.yaml` has no kustomize step, and no Go test builds an overlay, so an overlay that fails to build fails at deploy time. kustomize refuses some wrong references when it builds:

- A `$patch: delete` whose target matches nothing fails the build. A renamed CronJob fails this way. `TestEveryDeletePatchHasATarget` holds the prod overlay's delete patches to an object that the base or the component declares, matched by API version, kind and name.
- A dropped `components:` entry still renders. The overlay tests assert the component list.

Give a new patch a test that resolves its target against the file that declares it, as `deploy/kubernetes/components/envoy-gateway/manifest_test.go` does, because CI renders no overlay to catch the mismatch. Render both overlays by hand when you move an object.
