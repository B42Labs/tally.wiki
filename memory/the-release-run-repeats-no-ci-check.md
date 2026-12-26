<!-- planwerk-agent: captured from b42labs/tally#144 -->

# The release run trusts the commit's ci result

**Summary**: `release.yaml` repeats none of the `ci` job's checks, so push a `v*` tag only on a commit whose `ci` run is green, which nothing enforces.

The `release` job builds, checksums, attests and publishes. It runs no lint, vet, test or alerting check, and it does not install the package as the `package` step of `ci.yaml` does. #144 decided this on purpose: the checks that judge a commit are the ones the `ci` job ran on it.

The accepted cost is that a tag on a commit whose `ci` run failed, or never ran, publishes an unverified package. Its attestation still verifies, because it states where the file came from and not that the commit passed. `ci.yaml` runs on pull requests and on pushes to `main` only, so a commit reached by neither has no run. Whoever cuts the release checks the commit first.

Moving the tag does not replace a published release. The run for the moved tag stops at `gh release create`, and image tags are never pushed over (see [[a-release-tags-images-are-pushed-once]]). Cut a new version instead.
