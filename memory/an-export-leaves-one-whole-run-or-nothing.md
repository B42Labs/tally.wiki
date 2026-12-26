<!-- planwerk-agent: captured from b42labs/tally#57 -->

# An export directory holds one whole run or nothing

**Summary**: Render every export file before `--out` is touched, pass the files of one delivery to `writeFiles` or `writeIndexedFiles` as one batch, and require an empty or absent `--out`, because an ERP that reads the directory bills whatever it finds there.

A directory that holds some of a run's statements and no index bills the projects it holds, and nothing marks the rest as missing, because every document in it is well formed. A correction exported over the regular run's directory leaves the statements beside the credit notes, and the ERP bills the month twice. The export does not list or remove what an earlier export left there, so an operator who wants to replace an export empties the directory first.

## Keep these when you add an artifact or a writer

- Add data read from the engine database as a field of `export.Run`, filled by `load` inside its snapshot, and render its file inside the `Export` of each writer that carries it. Do not add a second method to `BillingExporter`: an ERP adapter implements the one method and receives the partner settlement in the same call as the statements.
- Write an artifact that applies to the run even when it holds nothing, such as `kickbacks.json` with an empty `beneficiaries` list, or a `kickbacks.csv` or `deltas.csv` with the header alone. An empty file says the run has nothing to report, and a missing file says nothing at all. The XLSX export carries no kickbacks file.
- Render everything in memory before `prepareDir`, and load the run before any directory exists, so a refused run leaves `--out` uncreated.
- Pass every file of one delivery to `writeFiles`, or to `writeIndexedFiles` for the documents and the index. A write per file leaves the earlier files behind when a later one fails.
- `writeFile` syncs a temporary file and renames it onto its final name. `writeFiles` then syncs the directory, and removes the files of its batch that it wrote when a write or that sync fails.
- `run.json` goes through `writeIndexedFiles`, which makes the documents' names durable before it writes the index. A reader that finds the index therefore finds every file it names, also after a power loss.
- The CSV tables stay one batch with one directory sync. Do not make `rated.csv` durable ahead of `deltas.csv`: debits without the credits owed back are the state to avoid.
- The empty-directory check is `validateOut` in `cmd/tally-engine/commands.go`. The writers do not check the directory, so a new caller has to check it itself.

## Accepted limits

- `validateOut` is not a lock. It runs with the flag checks and again just before the write, and two concurrent exports into one directory can both pass it. Claiming the directory with `mkdir` was rejected: an export writes only at the end, so a second process would find the directory empty and proceed, and a refused run would leave `--out` behind.
- The command reads the run's status again after the load. This narrows the race with a superseding run and does not close it: a run superseded during rendering or writing is still written.

[[a-run-writes-all-of-its-output-or-none]] states the same all-or-nothing rule for the database write.
