<!-- planwerk-agent: captured from b42labs/tally#111 -->

# Build tools run at pinned versions outside go.mod

**Summary**: Run Go build tools, the linter included, with `go run <package>@<version>` at a version pinned in the Makefile, not as host binaries or `go.mod` `tool` directives, and move the golangci-lint pins in the Makefile and `ci.yaml` together by hand, because nothing checks that they match.

A `tool` directive for the goose CLI was tried and reverted. The CLI pulls in database drivers for ClickHouse, MSSQL, YDB, Vertica and libsql, which added 60 indirect dependencies and 240 lines to `go.sum` for one Make target. Running a tool from the module cache at a pinned version keeps those drivers out of `go.mod` and `go.sum`.

The linter does not run from a host binary either. A golangci-lint built with an older Go than the module's toolchain refuses to load the module, which broke `make lint` with a Homebrew binary. `go run` from the repository root builds the linter with the module's own toolchain. The first run compiles it, and later runs start from the build cache.

`make fmt` runs `golangci-lint fmt` rather than a standalone `gofumpt`, so the formatter that writes the code and the linter that checks it share one version.

## The two golangci-lint pins

The version is written as `GOLANGCI_LINT_VERSION` in the Makefile and as the `version:` input of `golangci/golangci-lint-action` in `.github/workflows/ci.yaml`. Both are meant to move in one commit, so the host and CI run the same linter. CI keeps the action instead of calling `make lint` because the action caches between runs.

No test compares the two pins, which #111 left out on purpose. Renovate updates the action's `version:` input, and `renovate.json` has no rule that reaches the Makefile variable, so a Renovate pull request can move CI alone. The pins have come apart, with `ci.yaml` at v2.16.0 and the Makefile at v2.15.0.

When you take a linter bump, move the Makefile pin in the same pull request. Update the hand-written copies of the value in `docs/contributing/toolchain.md` and `docs/contributing/dev-stack.md` too, because no test reads them.
