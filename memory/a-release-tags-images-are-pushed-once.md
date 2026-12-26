<!-- planwerk-agent: captured from b42labs/tally#147 -->

# A release tag's images are pushed once

**Summary**: CI pushes each release image under the release tag and never over a tag the registry already holds, a re-run of the same commit keeps what it pushed and pushes what is missing, and the prod overlay references those images.

A real cluster cannot `kind load` its images, so it pulls each one from a registry by tag. A tag that never changes names one image, so every node that pulls it runs the same image. A rebuild is not the same image, and a node that cached the first one keeps running it. The dev cluster is the exception: it side-loads its images onto the kind node and needs no registry.

The `images` job of `release.yaml` builds every name in the Makefile's `RELEASE_IMAGES` from the root `Dockerfile` with `ARG CMD` set to that name, and pushes it to `ghcr.io/b42labs` under the raw Git tag. A new name in `RELEASE_IMAGES` starts as a private package, which an organisation admin makes public before a cluster can pull it without a secret.

## A re-run has to be able to finish

A push can fail after earlier images are already in the registry. Refusing every existing tag then blocks each re-run for good, and checking all tags before the first push still blocks when a later push fails. So each image carries its commit in the `org.opencontainers.image.revision` label. An image in the registry that carries this run's commit is kept and not rebuilt. Any other image under the tag, an unlabelled one included, fails the job.

A re-run keeps the commit of its first attempt. After the Git tag has moved, it would publish the old commit under the tag, so the push step asks the GitHub API which commit the tag names and stops on a difference before it logs in.

## The registry check fails closed

Only a `not found` answer from `docker buildx imagetools inspect` leads to a build. Any other failure ends the job. `docker manifest inspect` was rejected because it reports a registry it cannot reach as a missing manifest, and the job would then push over the tag.

## The push has its own job

`images` waits for `release`, so a tag whose release failed publishes no image. Only `images` holds `packages: write`, so no action of the `release` job holds a token that writes packages, and no third-party action logs in or pushes. Every action in `release.yaml` runs at a commit SHA, because each reaches the token of its job and its owner can move a tag.

## What the rule does not cover

The rule closes the workflow's own path. Someone with write access to a package can still push over a tag. Pinning the overlay by digest and signing the images were left for the maintainer to decide, and neither is done.

## What checks it

No pull request runs the release workflow, so `packaging/release_test.go` reads the file. It pins the lines of the push step, the `needs` and permissions of the `images` job, and the SHA pin of every action.
