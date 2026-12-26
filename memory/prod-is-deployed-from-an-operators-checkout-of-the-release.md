<!-- planwerk-agent: captured from b42labs/tally#166 -->

# Prod is deployed from an operator's checkout of the release

**Summary**: No CI job deploys to prod: an operator runs the `prod-*` make targets from a checkout of the release tag against an explicit `PROD_CONTEXT`, the overlay deploys one release so every `newTag` is the same tag, and a new `make prod-up` refusal also needs a command in the how-to for other Gateway implementations, which skips `prod-up`.

The dedicated cluster is reached from a laptop, not from CI. CI publishes the release images and the GitHub release (see [[a-release-tags-images-are-pushed-once]]), and no workflow reaches the cluster. `make prod-addons` installs Envoy Gateway and cert-manager, and `make prod-up` applies the prod overlay. A manifest change merged to `main` therefore reaches the cluster only when an operator deploys a checkout at a release tag that contains it, and nothing applies the overlay between runs.

## The context is always named

`PROD_CONTEXT` has no default, and `prod_context_guard` is the first recipe line of every `prod-*` target. Without the guard, a target would run against whichever cluster the current kubectl context names. `TestEveryProdTargetStartsWithTheContextGuard` in `deploy/kubernetes/overlays/prod/makefile_test.go` fails a prod target whose first recipe line is not the guard.

## The checkout is the release

`make prod-up` refuses unless a Git tag on `HEAD` equals the `newTag` of the prod overlay. The apply uses the checkout's manifests with the images the tag names, so a checkout at another commit would pair its manifests with the release's images. The how-to also runs the checkout's CLIs against the schema of the image. The guard reads `newTag` from the working tree, so an uncommitted edit of `newTag` passes it. A test in `makefile_test.go` runs the guard in a throwaway Git repository.

## The overlay deploys one release

Every `images` entry of the prod overlay carries the same `newTag`. With two tags the checkout matches one of them at most, and a Reporting API or scheduler of another release than the migration Job refuses or misreads the schema. Three things hold the rule:

- `prod_release_guard` refuses more than one distinct `newTag`.
- `TestImagesComeFromTheRegistry` fails on differing tags. It also requires an `images` entry for every locally built `:dev` image the overlay keeps, because without one the overlay renders and the pod pulls a tag no registry holds.
- `renovate.json` groups `ghcr.io/b42labs/**` as `tally images`. One pull request per image would move one tag alone and fail that test.

A new image in the overlay needs an entry at the same tag and a row in that test.

## `prod-up` refuses what would apply quietly

Before it applies anything, `prod-up` refuses a secret file that is missing, or that has a key left empty or on a `<placeholder>`, and it names the keys. The `secrets/*.env` files are untracked, and each has a tracked `.example` beside it that says how to fill it. An empty value applies without an error: Grafana keeps its default admin password when `admin-password` is empty, and VictoriaMetrics serves `delete_series` to every pod when `delete-auth-key` is empty.

It refuses other input that fails only after the apply, such as an empty `TALLY_OSC_CLOUD` in `collector.env`, a clouds config that names another cloud, or a `db-url` without its role's password.

The checks live in make. An apply that runs `kubectl apply -k` directly skips them.

## Deploys that skip `prod-up`

`docs/how-to/cluster/use-another-gateway-api-implementation.md` uses neither `prod-addons` nor `prod-up`. The first installs Envoy Gateway, and the second waits on the LoadBalancer Service Envoy Gateway creates. #168 left both targets tied to Envoy Gateway, because reading the address from the Gateway's status could not be checked without the demo cluster. A pipeline that follows "Deploy from a pipeline" in `deploy-the-collecting-stack.md` skips `prod-up` too, and that section points it at the same checks.

The guide for other implementations therefore repeats the refusals as commands the operator runs. A shared `prod-secrets-check` target was considered and left out, because a new target is a new public interface. No test compares the Makefile with the guide, so change both together, and give the hand check the guard's own pattern so that it accepts nothing the guard refuses. The guide has no command for the `db-url` check or the release-tag guard.
