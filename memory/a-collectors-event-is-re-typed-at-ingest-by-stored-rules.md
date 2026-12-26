<!-- planwerk-agent: captured from b42labs/tally#296 -->

# A collector's event is re-typed at ingest by rules a sync stored

**Summary**: The collector books every nova server as `instance`, and the Reporting API moves a collector's event to `baremetal_server` at ingest by `type_rules` rows a sync stored, judged at the event's own instant, so add no flavor lookup to the collector and never re-type a sync's events.

The collector reads the bus only, and a nova notification carries the flavor name but no extra specs. Reconciliation already holds a cloud credential, as with volume type names ([[volume-type-ids-are-named-at-ingest]]).

Events of source `reconciliation` are left alone. A sync names the type it observed, and re-typing its delete of the old row would hit the row it just created.

`resolveResourceType` in `internal/reporting/ingest/ingest.go` runs after the scope check and before the size names and the size schema, so what is validated is what is stored. A moved event gets `size.type` from its flavor and records `provider.resource_type_as_reported`. The adapter sets the same `type` on the servers it observes, so change both together ([[adapters-report-what-the-collector-books]]). The seeded `baremetal_server` size schema requires it.

## The flavor alone does not decide

- An event dated inside an ended life under the type it arrives under stays there.
- An event of a server that is live as `instance`, and that nothing places under the other type, stays `instance` whatever flavor it names. #296 let the flavor decide first, which opens a second live row before the sync moves the server ([[only-a-sync-moves-a-resource-between-types]]).
- Otherwise a matching rule moves the event.
- An event no rule matches follows its resource: the batch's memory, a live row, or the ended life it is dated inside. This carries deletes and power events, which have no size.

## Rules outlive the flavor listing

- Each observed bare-metal server carries the rule of its own flavor.
- A sync deletes no rule that leads to a type it did not reach the end of.
- A sync that finds no rule deletes the stored ones after its corrections, and keeps those that lead to a type with a live resource.
- A sync that cannot store its rules moves no resource and creates none that carries a rule.

## Wrong-type windows that shipped

The interval before the correcting sync stays billed under the wrong type.

- A server on a flavor nova gained after the last sync is an instance.
- A sizeless event that overtakes the create of a new bare-metal server is booked as `instance`. The fix suggested in review would leave the server live under both types, so it is not in place. The choice is open: keep the window until the next sync, accept two live rows until then, or have the pipeline end the `instance` row itself.
- A sizeless event dated at or after a bare-metal server's delete finds no live row and is booked as `instance`.
- If a bare-metal flavor name is reused for a virtual machine flavor while old bare-metal servers still run, new machines on it are booked as `baremetal_server`. Closing that window needs either a resource lookup on clouds without rules, which the issue's design excludes, or a `type_rules` column that marks the rules which only follow a resource. The column is not in the schema.
