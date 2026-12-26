<!-- planwerk-agent: captured from b42labs/tally#105 -->

# Review Pattern: Gate That Reads Less Than It Claims

**Review-Area**: testing
**Detection-Hint**: A test or script that holds repository files to a stated convention and walks a list of included directories while the build or publisher takes everything not excluded; a tool config with links or entries that neither the tool nor the test reads; a contributor page that states a rule with no matching assertion; a line-by-line format parser driven by an on/off flag; a gate tested only against files that already pass
**Severity**: WARNING
**Category**: correctness
**Applies-When**: A change adds or edits a test, script or CI step that enforces conventions on repository files, or a document that states rules such a gate is said to enforce
**Sources**: b42labs/tally#105

## What to check

- Compare the files the gate reads with the files that ship. Does a test fail on a file that is published but in neither the checked set nor an explicit exclusion?
- For each rule the contributor page states, find the assertion that enforces it.
- Which references does the tool check itself? VitePress checks links in rendered Markdown only, so sidebar and navigation entries need their own check.
- Does the gate read its lists from the file the tool reads, rather than from a second copy?
- Does the parser follow the format's closing rules on nested input? A code fence closes only on the same character at the same length or longer.
- Does each rule have a test that feeds it input it must reject?

## Why it matters

A passing gate tells authors the convention holds, so nobody checks by hand. Review of one change found five gaps in a new documentation gate. Files outside the walked directories were published unchecked. The top navigation links on every page were checked by nothing. A documented rule against skipping heading levels had no assertion. A fence flag flipped on a nested fence and read code as prose. No test fed any rule an input that had to fail.
