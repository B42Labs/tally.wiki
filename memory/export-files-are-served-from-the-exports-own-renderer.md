<!-- planwerk-agent: captured from b42labs/tally#136 -->

# An export file is served only as the export package renders it

**Summary**: Show or serve a statement, `run.json` or `kickbacks.json` only as the export package renders it and only for a completed or finalized run, never as the stored JSONB or as a rendering of your own.

Someone who opens a file in the console wants to know what an ERP receives. The engine database keeps a statement document as `jsonb`, which does not keep the member order, so the stored bytes hold the right values in a file no ERP receives. A second rendering would drift from the export when the format changes. With one renderer, the file `tally-engine export --format json` writes and the bytes shown for it are the same for the same run.

## Who follows it

- `JSONFiles`, which writes each statement and credit note from `RenderStatement` and shares its index rendering (`renderIndex`) with `RunJSON`.
- The console's statement page and its `/statement.json` route.
- The console's run page with `/run.json?run=` and `/kickbacks.json?run=`, which read through `export.LoadIndex` and render with `export.RunJSON` and `export.KickbacksJSON`.
- The Reporting API's document and settlement routes, through `internal/reporting/costs`.

The console's file routes answer `application/json`, `inline` by default and `attachment` with `download` set.

## Keep these

- A new surface renders through the export package and writes the bytes it returns. It does not decode and encode a document itself. Where a function the surface needs is private to the writer, export it and have the writer call it too, as `renderDocument` became `RenderStatement`.
- A page that tabulates a file decodes the rendered bytes instead of computing the columns again, as the run page's settlement table does with `kickbacks.json`.
- `export.Exportable` says which runs have a file. The console asks it before it renders, the same question `Load` asks, so the two cannot disagree about which runs an ERP receives. The Reporting API states the same rule in its queries (`internal/reporting/costs/queries.sql`), so change both together.
- A console page with no file stays up and says why. The route answers 404 for a run that is not exported and 503 for a stored document the export refuses.
- The route sends the file name in `filename*` as RFC 8187 encodes it, with a plain `filename` beside it. Chrome reads the `%2F` that the export puts between cloud and project in a plain `filename` as a slash, so the encoded parameter is the one that keeps the name.

## One refused statement refuses the run's files

An export writes nothing for a run with a statement it refuses, so the console shows and serves `run.json` and `kickbacks.json` only for a run an export can write. `RunJSON` renders every statement document for this reason, and the run page reads and renders all of them on each view. That cost is accepted: the console holds no state between requests, so nothing is cached.

The console's `/kickbacks.json` therefore answers 503 for such a run although the settlement does not depend on the documents. `tally-engine kickbacks` and the Reporting API's settlement read use `export.LoadKickbacks`, which reads no statement.

## Accepted limits

- Of two statements of one run whose file names differ in ASCII case alone, the export writes the second under its key's digest, and `run.json` names it so. The console's statement page reads one statement at a time and names each file from its key alone, so the download of the second statement carries its escaped name. The console reference states this.
- `/run.json` and `/kickbacks.json` download under the export's own names, so two runs' downloads carry the same name and collide when saved into one directory. `tally-engine export` refuses an `--out` that is not empty, so the export never writes two runs into one directory.
- The console's `run.json` is the one an export writes without `--rollup`.

## Related

The export and the console both refuse a stored member the current types lack, as [[statement-document-types-only-grow]] describes. The byte promise rests on [[a-finalized-run-exports-to-the-same-bytes]]. A partner's payout is read through the export package for the same reason: [[partner-payouts-are-read-through-loadkickbacks]].
