<!-- planwerk-agent: captured from b42labs/tally#89 -->

# Project relations are temporal and attribution is exclusive

**Summary**: Close a relation with `valid_to` instead of deleting it, change its `pricing_adjustments` only by closing it and creating a successor, apply a relation to a billing period by overlap, bill each attributed project only under the top-level project its chain starts at, do not limit a project to one relation of a type, and never assume the graph is acyclic.

## History is kept

Re-processing March in May must see the March graph, so deleting a shoot in April must not detach its March infrastructure costs. The `DELETE` endpoint therefore sets `valid_to` and never removes the row. No endpoint deletes a project either.

A relation applies to a period when its validity overlaps the period: `valid_from < period_to`, and `valid_to` is unset or later than `period_from`. Nothing is prorated within a period, which is a v1 limitation.

Do not add a way to reopen a closed relation by clearing `valid_to`. Create the relation again. Each activation then stays its own auditable row, and creation stays the only path that adds an open relation. The cycle check runs there for attributing types.

## What a client can read and undo

`GET /api/v1/projects/{id}/relations` answers the relations valid at one instant (`at`, now by default), and `/related` walks the graph at one instant too. Neither answers the relations that overlap a period, which is what attribution bills by. A relation that starts inside a period and is closed by now is valid at neither the period's first instant nor now, and it still attributes that period.

`DELETE` closes a relation at now, so it takes the relation out of no month that has ended. `PATCH` accepts a `valid_to` only after `valid_from` and answers 422 otherwise, so it cannot end a relation at or before its start. A message that names `PATCH` or `DELETE` as the way out has to respect both limits.

## Pricing adjustments are fixed for a relation's lifetime

The relation history is the only version of what a project is charged. An adjustment edited in place would leave a finalized statement irreproducible from that history, because the row it was rated from would no longer say what it said then. A `PATCH` whose `pricing_adjustments` differ from the stored ones answers 409. To change an adjustment, close the relation and create a successor.

`PATCH` replaces `metadata` wholesale, so a caller who changes another member sends the adjustments back. The handler compares the decoded member by deep equality, and a missing member counts as missing. Adding, dropping or reordering elements is a change, and so is respelling `0.15` as `0.150`. Object key order and whitespace are not. The contract replaces `metadata` rather than merging it, so merge-patch semantics would change the documented behavior of every relation.

The freeze covers a row, not the history. The API accepts any `valid_from` on creation and any `valid_to` after `valid_from` on `PATCH`, and attribution loads every relation that overlaps the period. A backdated close with a backdated successor therefore changes what a later correction of a past month resolves, although the finalized run itself cannot change ([[finalized-runs-are-immutable]]). Neither the handler nor the attribution query guards against this.

## Exclusive attribution

Exclusive attribution prevents double billing. The engine walks attributing relations breadth-first, starting from every project that is not itself attributed away. A project reached by several paths is billed only under the shortest one, and the smallest relation ID breaks a tie. A project reached by more than one path produces a warning in the run's stats.

Billing goes to the top-level project a chain starts at. In A → B → C, both B and C bill under A, not under B.

## A project may hold several relations of one type

The only uniqueness rule is the index `uq_relations_active` over `(source_id, target_id, relation_type)` for open relations (`migrations/reporting/0001_init.sql`). A project can hold open relations of one type to several targets, and every one of an attributing type attributes. The model needs this: a Gardener project takes one `infrastructure_tenant` relation per shoot tenant (`docs/explanation/project-registry-relations-and-attribution.md`).

A successful creation therefore says nothing about the source's other targets. A writer that replaces a target reads the source's relations and ends the old one itself.

The simulator's registrar is such a writer. Its Gardener rows are keyed by name and stay across months, while the tenant ids differ with the seed, period and cloud ([[a-simulated-month-is-reproducible-from-seed-period-and-cloud]]). `Registrar.relate` refuses a source that already reaches another tenant instead of closing the earlier relation. Closing needs a `valid_to` policy, and it would rewrite registry state the run did not write.

That check is advisory. It reads the source's relations at the month's first instant and at now, so it misses a relation that starts inside the month and is closed by now: that relation is valid at neither instant and still attributes the month. Two concurrent registrations can also both pass it. A comment in `registry.go` names one open relation per `(source, relation_type)` of an attributing type, answered 409, as the invariant the Reporting API should enforce. That holds for a simulated month, where each Gardener project runs on one tenant. As an API rule it would refuse a Gardener project's second shoot tenant.

## What the cycle check covers

Creating a relation of an attributing type walks the open relations (`valid_to IS NULL`) of all attributing types out of the target. If the walk reaches the source, the API answers 422 `urn:tally:error:relation_cycle`. An advisory lock serializes these creations, so two racing inserts cannot each pass the walk. `PATCH` runs no check.

The graph can still hold a cycle:

- A backdated `valid_from` can form a cycle with a relation that has since closed. The check ignores closed relations and does not compare validity intervals.
- A `PATCH` can set `valid_to` to a future instant, on an open or a closed relation. That relation is still valid, but the cycle check and the `uq_relations_active` index read only `valid_to IS NULL`, so neither sees it.
- The API checks the types in `TALLY_REPORTING_ATTRIBUTING_RELATION_TYPES`, and the engine attributes over `TALLY_ENGINE_ATTRIBUTING_RELATION_TYPES`. Both default to `infrastructure_tenant` and nothing compares them, so name every attributing type in both.

Code that walks relations must therefore track what it has visited. `projects.Traverse`, `projects.GuardCycle` and adjustment resolution do. Attribution bills a project that only a cycle reaches standalone, with an `attribution_cycle` warning.
