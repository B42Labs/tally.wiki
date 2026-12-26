<!-- planwerk-agent: captured from b42labs/tally#108 -->

# Documentation rules are enforced by go test

**Summary**: Enforce a documentation rule as a Go test in `docs/` rather than a Node script or a new CI step, keep any site link list a rule has to check as JSON that VitePress and the test both read, leave `ignoreDeadLinks` unset, and search for links to a heading's anchor before renaming it, because no gate checks anchors.

`docs/docs_test.go` is a test-only package beside the pages. `make test` and the `test` step of `.github/workflows/ci.yaml` already run `go test ./...`, so a rule added there is enforced without a new step or a Node toolchain. The repository pins other non-Go files the same way ([[ci-never-runs-a-cluster]]).

The VitePress build is the second gate. The `docs` job of `ci.yaml` and `make docs-build` run it, and it is the check for dead internal links in page text. It fails on one by default, which is why `docs/.vitepress/config.mts` does not set `ignoreDeadLinks`.

VitePress checks dead links in rendered Markdown only. Nothing in the build checks the sidebar or the top navigation, so they live in `docs/.vitepress/sidebar.json` and `nav.json`. `config.mts` loads both, and the test resolves every entry against the set of pages. A file that exists on disk but is not a page does not count as a target. A link list written inline in `config.mts` would be checked by nothing.

The pages are `docs/index.md` and the Markdown under the five section directories. Any other Markdown file under `docs/` fails `TestNoMarkdownFileEscapesTheGate`, because VitePress would publish it past every rule.

The rules themselves are in `docs/contributing/authoring-conventions.md`, and the shape of each kind of page is in `docs/contributing/writing-documentation.md`. The test also holds every how-to guide outside `how-to/alerts/` to opening with `## Before you start` and closing with `## Check the result`, with exceptions to the closing rule listed in `guidesWithAnAppendix`.

## What no gate checks

- **Anchors.** VitePress 1.6.4 removes the `#...` part of a link before it looks up the page, and no Go test reads anchors. A renamed heading breaks every link to it while both gates pass. `docs/reference/observability/alert-rules.md` links `/how-to/#respond-to-an-alert`, so that H3 in `docs/how-to/index.md` keeps its text. The link cannot be `/how-to/alerts/`, because a link ending in `/` names an `index.md` and that directory has none.
- **Published URLs.** The build does not follow `https://b42labs.github.io/tally/...`. The `runbook` annotations are checked, by `deploy/kubernetes/base/vmalert/rules_test.go` and by the overlay tests that compare their copies with the base. The URLs in `README.md`, `packaging/tally-openstack-collector.service` and `api/reporting/openapi.yaml` are not, so search for a page's path before moving it. A code comment cites the repository path of a page instead.
- **The index lists.** `docs/how-to/index.md` lists every guide in sidebar order, and `docs/explanation/index.md` lists its pages in reading order. No test reads either list, so a new page needs its entry by hand.
