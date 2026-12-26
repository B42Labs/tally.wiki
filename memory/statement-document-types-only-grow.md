<!-- planwerk-agent: captured from b42labs/tally#322 -->

# Statement and credit note types only grow

**Summary**: Never rename or remove a member of `statements.Document`, `corrections.CreditNote` or a type nested in them, add a member only with `omitempty` (as a pointer when it is a struct such as `money.Amount`), declare it in the closed schema in `api/reporting/openapi.yaml`, give an amount member no currency suffix, count a charge that enters the base in the XLSX workbook's columns, and roll out the readers before an engine that writes a new member, because stored documents are decoded strictly.

`project_statements.document` is `jsonb`, which does not keep key order. The JSON export therefore decodes each stored document and marshals it again with `json.MarshalIndent` to get the field order the concept prints. The decoder disallows unknown fields, so a stored member the current type lacks fails the export rather than being dropped from it.

Finalized runs cannot be rewritten ([[finalized-runs-are-immutable]]), so the types have to keep reading every shape that was ever stored.

## What breaks otherwise

- A renamed or removed member makes each stored document that holds the old name fail to export.
- A new member without `omitempty` appears as a zero or `null` in the export of a run stored before the member existed, because the export marshals the decoded type. `omitempty` never omits a struct, so a struct-valued member is a pointer.

## Readers are upgraded before the engine

The releases already deployed refuse unknown members too. The release that added `application` writes it on every line, `untagged` included, so the release before it cannot read a new document. Its Reporting API answers the costs of that run and every document 500, its console answers the JSON files 503, and its `export` refuses the run.

- Roll out the Reporting API and the console before the engine, and update every `tally-engine` that runs outside the cluster.
- To roll back, take the engine first and run every open month again with it. Documents of a finalized month stay unreadable for the older release until the services are upgraded again.

The rollout and rollback steps for the release that brings reporting migration 16 and engine migration 10 are in `docs/how-to/engine/migrate-both-databases.md`, under "Roll out the services after the chains" and "Roll the services back".

## The Reporting API publishes these types

The API serves the rendered bytes, and the `Statement` and `CreditNote` schemas and their nested schemas declare the JSON members of the Go types with `additionalProperties: false`. An `omitempty` member is not required.

No test compares a schema with its Go type. The check is the response validation in the integration tests, so an `omitempty` member that no fixture writes passes while clients receive an undeclared member. Add the member to the schema, run `make generate`, and set it in a fixture.

Keep the two schemas closed. The document operation answers `oneOf: [Statement, CreditNote]`, and `CreditNote` requires every member `Statement` requires. With `Statement` open, a credit note without line items would match both schemas and fail the `oneOf`. Review on #291 asked for open schemas so that additive changes do not break clients, and left it open for this reason. Opening them needs another way to tell the two apart, such as a discriminator.

## Amount members carry no currency suffix

Name an amount `base_cost` or `net_cost`, not `base_cost_eur`. The document's `currency` member states the currency of every amount in it, as it does for `total`.

WP 5.3 in `roadmap/05-phase-5-commercial-pricing.md` and the reseller example in `docs/explanation/commercial-pricing-on-relations.md` still spell the adjustment members with `_eur`. The shipped members do not, and #56 departed from the roadmap on purpose. Do not copy those spellings into a type.

## A charge in the base has to reach the workbook

The XLSX export gives each statement one column per resource type, and the columns have to add up to its base: `base_cost` or `base_delta`, or the total where the document carries neither. `workbookRowOf` in `internal/engine/export/xlsx.go` fills the columns from `line_items` and from the `line_items` of each `related_costs` entry, and from nothing else. A new member that adds an amount to the base outside those lists makes `--format xlsx` refuse every run that carries it, until `workbookRowOf` counts it. The workbook tests render hand-written documents, so put the new member into a fixture there.
