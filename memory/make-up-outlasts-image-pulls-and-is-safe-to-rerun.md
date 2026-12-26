<!-- planwerk-agent: captured from b42labs/tally#175 -->

# `make up` puts images on the node and repeats expired waits

**Summary**: `make up` loads images onto the kind node with `kind_load`, as an archive of the node's platform and never with `kind load docker-image`, and copies the third-party images that `deploy/kubernetes/base` names as `image: name:tag` before it applies the overlay, so give them a release tag and no digest there, and keep `up` safe to run again.

A kind node holds no images when it is created. Before `up` preloaded them, the node pulled each image itself after the overlay was applied, one at a time, inside the readiness waits. On the machine the tutorials were captured on, the TimescaleDB pull ran past 15 minutes against a five-minute wait. The wait expired, `up` ended before `make migrate`, and the Reporting API stayed at 0/1 because it never migrates on its own ([[servers-run-no-ddl]]). The abort printed only `make: *** [up] Error 1`, so the run gave no reason. Running `make up` again is the recovery.

## Images go to the node first

The host Docker builds the `tally-*:dev` images and usually holds the other images from earlier runs. `up` copies the third-party images onto the node before it applies the overlay, so the node no longer fetches them inside a wait. An image the node already carries is skipped, which keeps a second `make up` from moving them again. An image the host lacks is pulled on the host, where no timeout runs, and then loaded onto the node.

The cost is disk. Docker and the node each hold the third-party images, which come to 3.3 GB, so lesson 1 asks for 13 GB of free disk where it asked for 10 GB.

## Images go over as an archive of one platform

`kind_load` in the `Makefile` writes an archive with `docker save --platform`, imports it with `kind load image-archive`, and removes it after a success and after a failure. The containerd image store, the default on a fresh Docker Engine 29, holds one platform of a pulled image, while `kind load docker-image` imports every platform the index names. On that store it fails with `ctr: content digest sha256:...: not found`.

The platform is asked of the node, not of the engine. With `DOCKER_DEFAULT_PLATFORM` set, the node and the images have that platform and not the engine's.

The choice has two costs:

- `docker save --platform` needs Docker Engine 28.0 (API 1.48). `make check-tools` does not check this, so an older engine fails at the first load. No fallback to `kind load docker-image` exists for older engines.
- Every `make up` saves and imports the `:dev` images of `SERVICES` again, where `kind load docker-image` skipped an unchanged one.

## The image list is a grep over the base

`NODE_IMAGES` in the Makefile is not a list. It greps `image: <name>:<tag>` out of every file under `deploy/kubernetes/base`.

- A comment that writes `image: ` before an image reference gets that image preloaded too.
- The match ends before an `@`. A digest pin would preload the tag alone, and whether the pod then starts from that copy has not been tried. #168 kept tags for this reason. `deploy/compose/compose.yaml` and `deploy/kind/kind.yaml` pin tag and digest, and this grep does not read them. To pin the base by digest, change `NODE_IMAGES` and prove `make up` on a fresh cluster.
- The grep reads the base alone. A third-party image that only a component names is not preloaded.

## Expired waits are repeated

Every readiness wait of `up` goes through `await`. A rollout gets `WAIT_ATTEMPTS` (6) waits of `WAIT_TIMEOUT` (300s), and both can be overridden. An expired wait prints that the node may still be pulling an image, and it waits again.

The repeats stay after the copy. cert-manager and Envoy Gateway install from their upstream manifests, so the node still fetches their images.

A rollout that never comes up still fails once the budget is spent. The error says that stopping there leaves the migration chain unapplied and that `make up` is safe to run again.

## When you change `up`

Put each new readiness wait of `up` through `await`, so that a slow pull repeats the wait instead of ending the run. Make each new step of `up` safe to run again, because the recovery from a failed run is another `make up`. Load an image with `$(call kind_load,<image>) || exit 1`; [[make-recipes-work-with-and-without-errexit]] says why the `|| exit 1` is needed.
