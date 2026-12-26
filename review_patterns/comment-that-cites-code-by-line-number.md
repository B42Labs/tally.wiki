<!-- planwerk-agent: captured from b42labs/tally#229 -->

# Review Pattern: Comment That Cites Code by Line Number

**Review-Area**: quality
**Detection-Hint**: An added or edited comment that points at a line or line range of a file in this repository, such as `sync.go:524-534`
**Severity**: INFO
**Category**: quality
**Applies-When**: A change adds or rewrites a code comment that refers to other code in the repository
**Sources**: b42labs/tally#229

## What to check

- Does the comment name a line of this repository's code? Ask for the symbol instead, such as `reconciliation.diff` or `reconciliation.collect`.
- Open each cited line. Does it still hold what the sentence says?
- A link to another project's source that is pinned to a commit keeps its line numbers and is not a finding.

## Why it matters

A line citation sends the reader to unrelated code once the cited file grows, and nothing checks it. Review of the glance listings change found `listImages` citing three places in `sync.go` that held unrelated code, and five older citations of the same kind elsewhere in `openstack.go`.
