<!-- planwerk-agent: captured from b42labs/tally#322 -->

# Text from outside is never a formula in an export

**Summary**: Pass every CSV column that holds text from outside through `cell` in `internal/engine/export/csv.go`, which puts an apostrophe before a leading `=`, `+`, `-`, `@`, tab or carriage return, and leave numeric columns out so that a credit keeps its minus; in `run.xlsx` write such text as a string cell with `SetCellStr` and add no apostrophe.

The identifiers in the tables are text that an event carried in, and `rated.csv` is meant to be imported into an ERP and opened in a spreadsheet. Excel and LibreOffice evaluate a cell that starts with one of those characters as a formula, which can call functions such as `HYPERLINK`, `WEBSERVICE` or DDE on the workstation that opens the file. RFC 4180 quoting does not prevent this, because both applications strip the quotes and evaluate what is inside.

In `rated.csv`, the columns cloud, platform, resource type, resource id, project id, state and dimension pass through `cell`. In `deltas.csv`, the same columns pass through it except state. The amount and quantity columns do not, so a credit keeps its leading minus.

The cost is that a value which starts with one of those characters differs from the stored one: a consumer that matches the CSV identifiers against the registry sees the apostrophe. A new column that holds text from an event takes the same path.

## The workbook

An XLSX cell has a type, so `run.xlsx` needs no apostrophe. `workbookWriter.text` in `internal/engine/export/xlsx.go` writes through `SetCellStr`, which stores a string cell that a spreadsheet does not evaluate. A project id that starts with `=` is shown exactly as stored. Write new text in the workbook through `text`; `SetCellDefault` is for amounts, which it stores as numbers. `TestWorkbookKeepsAFormulaAsText` pins this.
