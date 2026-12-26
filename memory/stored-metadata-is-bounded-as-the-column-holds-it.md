<!-- planwerk-agent: captured from b42labs/tally#55 -->

# Project and relation metadata is bounded as the column stores it

**Summary**: Measure a project or relation `metadata` document as the `jsonb` column returns it, roll the write back past 64 KiB, and decode the stored document with `UseNumber` so that no number in it becomes a `float64` on the project and relation paths.

## The request cap does not bound the column

`jsonb` keeps a number as `numeric`, so a member spelled `1e131071` is stored, and answered, as 131072 digits. In review, a 15,894-byte body of 1000 such members answered as a document of 131,081,893 bytes. The request cap in `router.go` bounds what a body spells, not what the column holds.

The four writes check `len(stored.Metadata)` against `maxStoredMetadata` (64 KiB) inside their write transaction, the only place the normalized size is known: `CreateProject` and `UpdateProject` in `internal/reporting/httpapi/projects.go`, and `CreateProjectRelation` and `UpdateProjectRelation` in `projectrelations.go`. Past the bound the transaction rolls back, and the answer is 422 with a `body.metadata` field error. A new write route that stores caller-supplied metadata checks the same way.

The update routes measure only a request that carries `metadata`. A rename or a close sends none, so a row already past the bound stays renamable and closable.

## Decoding

`metadataDocument` decodes metadata with `UseNumber()`, and `projectOf`, `relationOf` and `adjustmentsMember` decode through it. With a plain `json.Unmarshal` into `map[string]any`, a number the contract accepted, such as `1e999`, made writes and later reads of that row answer 500, list pages included. Under `UseNumber` the number comes back as the database spells it, so `1e999` is answered as `1` followed by 999 zeros.

This page covers the project and relation paths that these writes touched. It does not cover every reader of stored metadata.
