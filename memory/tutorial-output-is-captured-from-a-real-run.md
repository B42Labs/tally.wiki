<!-- planwerk-agent: captured from b42labs/tally#297 -->

# Tutorial output is captured from a real run, and no gate rechecks it

**Summary**: Paste every output a tutorial shows from one real run on the dev stack, never type or edit it, name that run's commit (usually a branch sha that the merge rewrites), machine and tool versions only in the page's capture comment, and re-run each lesson that a change moves, because no test or CI job compares a lesson's output with the code.

Each lesson carries an HTML comment under its frontmatter that names the commit, the date, the tool versions and the operating system of the run its output came from. The reader holds their own terminal against the page, so every output block is followed by a paragraph that says which values must match, which values are the reader's own (run ids, timestamps, `virtual_now`, `published` while the clock runs, token ids), and, where a mismatch has one known cause, that cause and its fix.

## The run stays in the capture comment

No visible sentence names the machine, the browser or the tool versions the page was captured with, and no step has the reader print the commit they are on. These facts are the page's provenance, and a reader cannot act on them. The review checklist of `docs/contributing/writing-documentation.md` states the rule.

The rule does not cover versions the repository pins: lesson 1 names the cert-manager and Envoy Gateway releases that `make up` installs. What the reader's machine needs is checked by `make check-tools` ([[check-tools-probes-instead-of-naming-versions]]).

## The sha in a comment is usually not on main

A recapture runs on the pull request's branch, and the pull request lands on `main` as rebased commits with new shas. #297 recaptured its lessons from `a357955`, and the recapture landed on `main` as `26dd2d8`. Commit `5737b29` once repointed eight comments after a branch was deleted, but no step of a merge does that and no gate checks it. A sha that is missing from `main` does not show that a capture is wrong. A criterion that every comment names a commit of the change cannot hold after the merge without a repoint.

## No gate rechecks the output

Re-running a lesson needs a kind cluster, which CI does not have ([[ci-never-runs-a-cluster]]). No test pins a lesson's numbers. The docs gate, `go test ./docs/`, checks the form of a lesson (the frontmatter contract, one H1 with sentence-case headings, and a sidebar and navigation that reach every page) and that the tear-down lesson removes the export directories the other lessons name.

A change outside `docs/` can move a lesson's output without touching its page. The figures come from the simulator's workload, the commands from the `Makefile` targets, and the panels from the dashboards the lessons read. The gate reports none of these changes.

When a change moves output, re-run the affected lessons in lesson order, because each lesson starts from the state the lessons before it leave ([[the-tutorial-tracks-chain-one-simulated-month]]). Give each re-run lesson a new comment with the new run's date and commit. Update the prose that explains a moved value as well: the figure, the rule for matching it and the cause of a mismatch.
