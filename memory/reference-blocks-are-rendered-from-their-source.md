<!-- planwerk-agent: captured from b42labs/tally#111 -->

# Generated blocks render what the code decides, and go test compares them

**Summary**: Render what the code or a deployed file decides on a reference or handbook page as an `internal/refdoc` block that a `go test` subtest compares, run `make generate` after changing a source (a `## target:` comment of the `Makefile` included), and treat the hand-written text around it as checked by nothing.

A stale table does not look stale, so the reference quadrant does not rely on review to keep one current. The rendered text is committed between `<!-- refdoc:begin name -->` and `<!-- refdoc:end name -->` markers. `TestReferencePagesAreCurrent` in `docs/reference_test.go`, or the `TestReferencePageIsCurrent` of a binary's `cmd` package, fails `go test ./...` when a block differs from its source. The shape rules of the same pages are a separate gate ([[documentation-rules-are-enforced-by-go-test]]).

The handbook does the same for the make-target table of `docs/contributing/dev-stack.md`, so that the list cannot fall behind the `Makefile`. `MakeTargets` renders it from the `## target: description` comments, and `TestContributingPagesAreCurrent` in `docs/contributing_test.go` compares it. A target without such a comment is not listed. A comment of that form that names no rule fails the renderer, so do not write a grouping comment as `## Name: ...`.

`make generate` rewrites blocks only through the tests its `-run` pattern names, `TestReferencePage|TestContributingPages`, in `./docs/` and `./cmd/...`. A block compared by a test of another name fails `go test` and is never rewritten by `make generate`.

The test has limits:

- It compares only the blocks a subtest hands to `refdoc.Verify`. A new pair of markers with no subtest is compared with nothing.
- It compares the page with the renderer's own output, so it cannot see what a renderer leaves out. `JSONSchema`, `Settings`, `Dashboards` and `Metrics` therefore fail on input they cannot state: an unmodelled schema keyword, a setting without a doc comment or with an unknown type, a dashboard text holding a backtick, mustache or line break, a metric whose registered type contradicts its name. The OpenAPI renderers refuse a nil document and an operation whose security requirement names no scheme, and the operation renderer also refuses a document with no paths. They drop `minLength` and `maxLength`, which `ProjectRefreshRequest` declares in `api/reporting/openapi.yaml`.
- It knows a metric's registered type only if the series holds a sample. Record a new instrument in `recordedReportingRegistry`, `recordedCollectorRegistry` or `recordedConsoleRegistry` in `docs/reference_test.go`. Without that, the type is guessed from the name: `_total` is a counter, anything else a gauge.

Text outside the markers can drift. Do not restate a rendered value in prose: the hand-written sentence giving the range and default of `limit` was removed from the endpoints page once the operation tables rendered both. The variable defaults listed under the make-target table are hand-written too, and the one for `GOLANGCI_LINT_VERSION` has fallen behind the `Makefile`.
