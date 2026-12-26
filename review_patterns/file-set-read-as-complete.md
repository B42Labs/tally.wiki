<!-- planwerk-agent: captured from b42labs/tally#41 -->

# Review Pattern: File Set a Consumer Reads as Complete When It Is Not

**Review-Area**: reliability
**Detection-Hint**: Code writes several files into a directory that another system or person picks them up from; an index or manifest names other files; `os.Rename` without a `Sync` of the file or of its directory; a write loop that returns on the first error and keeps what it wrote; an output directory flag that accepts a non-empty directory; a file name built from an identifier
**Severity**: WARNING
**Category**: reliability
**Applies-When**: A change writes, names or orders files that are consumed as one delivery
**Sources**: b42labs/tally#41

## What to check

- Does every error path remove the files already written, including the last step, such as the directory sync?
- Is each file synced before its rename, and the directory synced after the last rename?
- When an index names other files, are their names durable before the index is written?
- Can files of an earlier delivery stay beside the new ones?
- Can two identifiers give one file name on a case-insensitive file system, or one name pass the file system's length limit? Does such a name fail the whole delivery?
- Does a test block a later file (for example with a directory of that name) and assert that nothing else survives?

## Why it matters

The consumer acts on what it finds, and a partial or mixed set of well-formed files looks correct. In one change, review found that a failed write left statements without an index, that a second export kept the first one's statements beside credit notes, that a failed directory sync reported an error and left a complete export, and that the index could reach the disk before the files it names. One long project id made every JSON export of its run fail, and two ids that differ in case wrote one file.
