<!-- planwerk-agent: captured from b42labs/tally#250 -->

# The run's kind says whether a stored document is a statement or a credit note

**Summary**: Decode a stored `project_statements` document as `corrections.CreditNote` when its run's kind is `correction` and as `statements.Document` otherwise, never by the document's shape.

A correction run stores a credit note in the `document` column where a regular run stores a statement. It stores one only for each statement its deltas change, under that statement's key ([[correction-diffs-against-the-latest-finalized-run]]).

The two types share members such as `currency` and `billing_period`, so a credit note decodes into a `statements.Document` without an error. That decode drops everything the note adds: the `dimensions` of each line item, `base_delta`, `net_delta` and `kickback_delta`, and the `old`, `new` and `delta` of each adjustment change. `statements.Document` has no member for any of them.

Before the console decoded by kind, its statement page decoded every stored document as a statement. The credit notes showed items of 0.00 hours, empty detail blocks and no deltas, above an export block that showed them correctly.

## Who follows it

- `decodeDocument` in `internal/engine/export/json.go` picks the type by the run's kind. `RenderStatement` calls it for the JSON export, for the console's export block (`buildExportView` in `internal/console/httpui/export.go`) and for the console's statement file. The renderer is described in [[export-files-are-served-from-the-exports-own-renderer]].
- `workbookRowOf` in `internal/engine/export/xlsx.go` calls `decodeDocument` for the xlsx workbook.
- The console's statement handler in `internal/console/httpui/runs.go` reads the run, then calls `storesCreditNotes` in `internal/console/httpui/creditnote.go`. A correction run goes to `creditNote`, and every other kind goes to `readStatement`.

## Keep these

- Read the run before the document is decoded. Its kind is the only thing that says which type the document is.
- A lenient decode needs a check that the document is what its kind says, because JSON accepts any object into a struct of optional members. `readStatement` checks `currency` and `billing_period.from`, which a credit note also has. `readCreditNote` also requires `corrects_run_id`, so a statement stored under a correction run is answered 503 instead of rendering as a note of nothing. The page says that the stored document could not be read, and the reason `not a credit note document` goes to the log ([[console-error-pages-keep-error-text-in-the-log]]).
- The console renders the two on separate pages, `statement.gohtml` and `creditnote.gohtml`, so a member added to both types is added to both pages.

Both types are bound by [[statement-document-types-only-grow]].
