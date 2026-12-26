<!-- planwerk-agent: captured from b42labs/tally#4 -->

# A change is audited in the transaction that makes it

**Summary**: Write each audit row with `audit.Log` on the `sqlcgen.New(tx)` handle inside the `WithTx` that makes the change, so a change the log cannot record rolls back; a projection rebuild spans several transactions and is audited after the run.

A billing system is audited on whether every write can be attributed. `audit.Log` takes a queries handle rather than the pool. A caller inside `store.WithTx` passes `sqlcgen.New(tx)`, and an insert that fails returns its error out of the callback, which rolls the change back.

- The action is `<object>.<verb>`, such as `ingest_credentials.create`, `resource_types.register` or `current_resources.rebuild`. The object part names the table the change lands in.
- The actor is the credential or token id. A change with no credential behind it (internal routes, disabled auth mode) takes `audit.ActorInternal`. Spell it only through the constant, so the log does not split into two identities.
- The admin CLI records `admin-cli` as the actor of every action it takes. Each mutation and its audit row share one transaction.
- A registry or credential call that changes nothing writes no row. Revoking a token that is already revoked prints "already revoked" and exits 0 without an audit row.
- Ingest and rebuild record each call instead. Every non-empty batch writes `events.ingest` with the accepted, duplicate and rejected counts, even when all items are duplicates. Each successful rebuild writes `current_resources.rebuild`.
- A rebuild replays 100 keys per transaction, so its audit row is written on the pool handle when the run ends. A run that fails partway keeps its committed batches, logs how far it got and writes no audit row.
- A sync writes no audit row for its event corrections, because `sync_runs` records the run. Its registry writes are audited as `internal`.
