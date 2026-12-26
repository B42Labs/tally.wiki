<!-- planwerk-agent: captured from b42labs/tally#290 -->

# A metadata member Tally acts on is schema-checked at write time

**Summary**: Hold each metadata member Tally acts on to a JSON Schema embedded in one `internal/core` package that writer and reader share, and refuse a rejected document with 422 before anything is stored; a reader that meets a refused stored member fails the run where the member changes a bill (`pricing_adjustments`) and skips the project where it only drives alerts (`cost_alerts`).

The contract types `metadata` as a free object, so without a check a rate written as the number `0.15`, a scope spelled `Openstack.Instance` or a rate of `1.5` is stored without complaint. The first reader to notice would be the rating engine, in a billing run, for a relation written weeks earlier. Decision D2 of `roadmap/05-phase-5-commercial-pricing.md` moves that failure to the operator's request, and the 422 answer names each element and rule that has to change.

| Member | Stored on | Package |
| --- | --- | --- |
| `pricing_adjustments` | project relation | `internal/core/adjustment` |
| `cost_alerts` (budget, warning shares, anomaly factor) | project | `internal/core/costalert` |

For `cost_alerts` the author of #290 chose a metadata member over a table and endpoints, so a budget sits where the registry already describes the project.

## One artifact for writer and reader

The Reporting API validates what it writes, and the rating engine (issue #56) and the cost gauges read through the same packages, so what the API accepts is what they read. Neither a handler nor a reader spells a member's name or shape a second time.

The OpenAPI document keeps `metadata` a free object. It describes each member in prose and names the schema file as the rule that is enforced. `roadmap/00-conventions.md` puts wire schemas in the OpenAPI document. A schema that the API shares with another reader is the exception, because a second copy in the contract could drift from the one the reader uses.

Rates and budget amounts are decimal strings, never JSON numbers, so no float enters the money path (see [[money-is-decimal-and-rounded-once]]).

## What is checked, and when

For both members:

- A refused document is answered 422, with one field error per violation located under `body.metadata.<member>`. The schema check runs before the transaction opens, so a refused creation writes no row and no audit row.
- A refused write leaves no audit row, so the handler logs a warning that names the actor and the number of violations.
- A request that carries no `metadata` is not checked. A project whose stored member the schema refuses stays renamable, and such a relation stays closable with a `PATCH` of `valid_to` alone or a `DELETE`. No migration checks stored members.

For `pricing_adjustments`, the array holds at most 64 elements (`adjustment.MaxAdjustments`). The length is read before the schema walks the array, so an oversized array is refused with one violation that names its length, not one per element.

For `cost_alerts`:

- An `anomaly_factor` on a meta-project or a partner is refused, because such a project bills nothing. An update reads the platform from the row it updates and rolls the transaction back.
- The package checks what a schema cannot. An amount of zero is refused. A share or factor is checked again as the `float64` it is read into, because the schema compares the decimal as written and the float can round onto an excluded bound.

## Adjustments the schema refuses fail the run

The engine does not read such a relation as one that adjusts nothing. `adjustments.New` keeps the parse error on the relation, and `Adjust` returns it when a statement's walk reaches that relation, which fails the whole run or correction, and the to-date rating of the running month too. A relation that no walk reaches breaks nothing.

Do not move the error back into `New`. The first implementation refused the whole graph there, and review of #56 changed it: `metadata` is a document a tenant writes, and a stale one on a project the run bills nothing from failed every run and every tick of the deployment. `TestAdjustRefusesUnreadableAdjustments` and `TestAdjustBillsPastAnUnreachableUnreadableRelation` pin both halves.

The engine loads every relation whose validity overlaps the period, closed or not. Closing a broken relation today therefore does not unblock a run of the current month or an earlier one. Only a `valid_to` at or before the period's start takes the relation out of that period. `PATCH` accepts such a value when it is after `valid_from`, and a backdated close also changes what a later correction resolves (see [[project-relations-are-temporal-and-attribution-exclusive]]).

## Cost alerts the schema refuses skip the project

The cost gauges leave that project out, export the others, and log one `skipping cost alerts the schema refuses` line per refresh with the count and the first project id.

## A violation below `propertyNames`

jsonschema v6.0.3 can locate a `propertyNames` violation at a sibling member, depending on map order, while its keyword location stays right. `costalert.appendLeaves` therefore derives the location from the keyword path. The copy in `internal/core/adjustment` does not do this. Its schema uses no `propertyNames` today, so it needs the same handling when it gains one.
