<!-- planwerk-agent: captured from b42labs/tally#322 -->

# A finalized run exports to the same bytes every time

**Summary**: Keep anything that differs between two exports of one finalized run (an export timestamp, a row order left to chance, a local time zone) out of every export, `run.xlsx` included (excelize's in-memory API only, never its `StreamWriter`), so that one release exports it byte-identically except for the membership a rollup or a workbook reads from the registry, and add a new CSV column only at the end of its header.

The subcommand's help text makes this promise and names the exceptions. The golden files under `internal/engine/export/testdata/golden/` pin the bytes of the JSON and CSV writers. The golden files of the workbook are its sheets rendered as CSV, so they pin cell values and not the bytes of `run.xlsx`. A writer run again over one directory replaces each file with the same bytes, while the command itself requires an empty or absent `--out` ([[an-export-leaves-one-whole-run-or-nothing]]).

## Keep these

- Give every listing that an export renders a total order, in its `ORDER BY` or in a Go sort. `ListRatedRecords` orders by cloud, platform, resource type, resource id, `from_ts` and dimension. That order is total because the drafts of one resource never overlap, so `from_ts` is unique per resource within a run, and rating emits one record per usage record and dimension. `ListCorrectionDeltas` uses the order `corrections.Diff` sorts by.
- Render timestamps as UTC in `time.RFC3339Nano`. Render CSV amounts at `money.AmountPlaces` and quantities at `money.QuantityPlaces`.
- Record no time of export in any artifact. `run.json` carries the run's own start and completion times only.
- An export that reads state outside the run no longer gives this promise, so its help text has to say so. `--rollup` and `--format xlsx` are those exports ([[a-rollup-reads-membership-when-it-is-asked-for]]).

## The workbook

- Build `run.xlsx` through excelize's in-memory API. Its `StreamWriter` writes its parts in map order, and the stack table of `roadmap/00-conventions.md` records that it is not used.
- Set the document properties `Created` and `Modified` to the run's `StartedAt`, as `renderWorkbook` does.
- Write sheets, rows and cells in a fixed order, and sort what comes out of a map, as the resource type columns are.
- `TestWorkbookRendersTheSameBytesTwice` compares one render with 20 more. Go randomizes map order, so two renders would not reliably show a part written in it. Keep it comparing many.

## Across releases

A stored statement or credit note without a newer member renders the same bytes as before, because the member is `omitempty` ([[statement-document-types-only-grow]]). A CSV table can gain a column: `application` is new in `rated.csv` and `deltas.csv`, and reads `untagged` for runs stored before it. It goes after `currency`, so an import that reads columns by position keeps working. A new column that holds text from outside also passes through `cell` ([[free-text-csv-cells-are-never-formulas]]).
