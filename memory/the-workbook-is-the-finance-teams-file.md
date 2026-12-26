<!-- planwerk-agent: captured from b42labs/tally#322 -->

# `run.xlsx` is the finance team's view of a whole run, not a customer's file

**Summary**: Never give `run.xlsx` to one customer, because it lists every meta-project of a run and every project in no meta-project; a file for one customer is a separate output in the scope of #323, and it must not name what a partner is paid.

`tally-engine export --format xlsx` writes one workbook per run. Its `Summary` sheet has a row per meta-project and a run total. The workbook also has one sheet per meta-project and a `No meta-project` sheet for the projects in none. Whoever receives the file reads every customer's billing for the month.

## What a single customer gets is decided elsewhere

The export writes no file for one customer. #323, which delivers statements after a period is finalized, owns that output. The export command has no flag that cuts the workbook down to one customer, because such a flag would be a public interface that belongs to #323.

## Partner amounts stay out

The workbook has no partner sheet and no kickback column, and `XLSXFiles` writes no kickbacks file. `Adjustments` is the total minus the base cost. A kickback is owed to a partner beside the net cost rather than as part of it, and the total is the net cost, so no amount in the workbook includes a kickback. The settlement stays in `kickbacks.json` and `kickbacks.csv`. A file made for a customer must not name what a partner is paid (see [[a-partner-gets-only-its-own-settlement]]).

## Where the repository says so

The doc comment of `XLSXFiles` in `internal/engine/export/xlsx.go`, the comment above the `--format xlsx` check in `newExportCmd` (`cmd/tally-engine/commands.go`), the Workbook section of `docs/reference/formats/exports.md` and `docs/how-to/engine/export-a-workbook.md` all say this. The Reporting API and the console do not serve `run.xlsx`. Only `tally-engine export` writes it.
