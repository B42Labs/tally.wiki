<!-- planwerk-agent: captured from b42labs/tally#106 -->

# The README stays a project readme

**Summary**: Keep `README.md` to what Tally is, where the documentation site is, where each reader starts, a link to the roadmap page and the license, with no diagram, command listing, badge or phase status, and put other documentation on a page under `docs/`.

`README.md` used to be the concept document Tally was generated from. #106 moved that content into the explanation pages under `docs/explanation/`. A second copy in the README would leave two sources for one argument.

The `## Status` section only links the roadmap page. A phase status written in the README goes stale, so `docs/explanation/roadmap.md` states what is built and is the page to update when that changes.

#106 set a limit of under 60 lines. No test checks the README, so the limit holds only if a change and its review keep to it.

The README is read on GitHub, so it links the published pages under `https://b42labs.github.io/tally/`. The rules for pages of the site are in [[documentation-rules-are-enforced-by-go-test]].
