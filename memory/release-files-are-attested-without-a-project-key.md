<!-- planwerk-agent: captured from b42labs/tally#144 -->

# A release attaches only files its attestation covers

**Summary**: Sign release files with the GitHub artifact attestation that `release.yaml` creates, so that the project holds no key, and name every file a release attaches, the Sigstore bundle excepted, as a subject of its `attest` step.

An operator takes the collector's `.deb` from the release page and has to prove where it came from before installing it on a control node. `actions/attest` creates a SLSA build provenance attestation for that, signed with a short-lived Sigstore certificate minted from the workflow's OIDC token and stored on the repository. #144 chose it over cosign. It also rules out signing the `.deb` with `debsigs` or `dpkg-sig`, because both want a key the project would have to hold.

The `.deb`, the SPDX SBOM and `SHA256SUMS` are subjects of one attestation. The SBOM is a subject of the provenance attestation and gets no separate SBOM attestation through `sbom-path`; being a subject is what ties it to the run that produced it.

The release also attaches the bundle as `attestation.sigstore.json`. The bundle cannot be a subject of itself. It lets a host with no route to the attestations API verify with `gh attestation verify --bundle`.

The `attest` step runs before `publish`, so a failed attestation publishes nothing. Keep that order.

## What checks it

No pull request runs the release workflow, so `packaging/release_test.go` reads the file. `TestReleaseWorkflowAttestsEveryFileItPublishes` requires the `attest` step and the `publish` step to name the same `dist/` paths, bundle aside. It sees only paths under `dist/`, so a file attached from anywhere else gets past it. It does not check the order of the steps either.

The rule covers the files attached to a release. The container images that the `images` job pushes are not attested.
