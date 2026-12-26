<!-- planwerk-agent: captured from b42labs/tally#296 -->

# A stored pricing version is never changed

**Summary**: No code edits or removes a stored pricing version, so a price change is a new version with its own `valid_from`, and a new resource type enters the shipped `pricing/2026-03.yaml` in place while operators add it under a new version of their own.

An invoice names the pricing version it was rated from, and it has to stay reproducible from that version. The import path therefore writes each version once and never overwrites it.

`pricing.Import` runs `INSERT ... ON CONFLICT (version) DO NOTHING`. When the insert writes a row, the import is fresh. When it writes nothing, `Import` reads the stored document, parses it through `ParseDocument` the way a file is parsed, and compares the two models with `Model.Equal`. An equal model is a replay, so replaying an import is safe. An unequal model returns an error that wraps `ErrVersionConflict` and names the version. A new version that claims the `valid_from` of a stored one is refused too, because one instant is priced by one version.

The comparison runs on parsed models, not on stored bytes. The `document` column is JSONB, and Postgres writes it back with its own key order and number formatting. Prices compare by decimal value, so `"0.5"` and `0.50` are the same content. Reordered dimensions are different content, because a resource type's amounts follow the order its entry lists the dimensions in.

## Keep these when you change the model

- Compare every priced field and modifier in `Model.Equal`. A field that `Equal` skips lets a re-import with a new value report "already imported" and keep the old price.
- A new check in `ParseDocument`, or a schema change, must accept every document already stored. `Import` and `ForPeriod` both parse stored documents through `ParseDocument`, and no command edits a stored version to satisfy a stricter rule.

## A new member binds a version to the releases that know it

The schema refuses a member it does not know, and the engine, the Reporting API and the console all parse stored documents through `ParseDocument`. A version that uses a new member, such as `price_per_unit_hour_by_type`, therefore fails in every earlier release.

- Upgrade all three before such a model is imported.
- To roll back, `docs/how-to/openstack/meter-bare-metal-servers.md` has the operator suspend CronJob `tally-engine`, dump `pricing_models`, delete the version with SQL, and import the catalog under a new version name with the same `valid_from` and without the member.
- A month finalized with the deleted version cannot be corrected on the earlier release, because a correction prices with the version its finalized run recorded ([[a-correction-keeps-prices-and-clouds-and-measures-again]]).

## The shipped file gains new resource types in place

A release that meters a new resource type adds its entry to `pricing/2026-03.yaml` under the same version. The author chose this for volume snapshots and backups (#297). A review raised a new version file instead. One valid from August 2026 would have left July 2026, the month the tutorials rate ([[the-tutorial-tracks-chain-one-simulated-month]]), without prices for the new types.

The refusal still applies to the shipped file: wherever the earlier `2026-03` is stored, importing the edited one fails with `ErrVersionConflict`. A month whose run used the earlier version stays unpriced for the new type, corrections included ([[a-correction-keeps-prices-and-clouds-and-measures-again]]). A corrected price belongs in a new version with its own `valid_from`.

For the next new type:

- Add the entry to the shipped file and name it in the header comment, which lists the entries that are not part of the worked examples.
- In the upgrade how-to, have operators copy the catalog they bill with into a new version, set `valid_from` to the first month that bills the type, and add the entry.
- Where the how-to offers to drop the engine database instead, say what that destroys: every run, finalized period, statement, correction and cost snapshot. It fits only a database whose history nobody needs.
- `make demo` skips the import when `pricing list` already names the version. A dev database that holds an older `2026-03` keeps billing without the new entry until it is reset.

## Known limit

No command removes a version. `valid_from` is unique, and `ForPeriod` selects the newest version whose `valid_from` is at or before the period's first instant. A version with a wrong `valid_from` at a month's first instant therefore prices that month, and no later import can change it. No other version can start at that instant, an earlier version loses to it, and a later version does not apply to that period. A later version prices the periods that start at or after its own `valid_from`.

Adding a removal path is a product decision. One candidate is deleting only a version that no run references.

The golden cases rely on the same rule: see [[golden-expectations-are-derived-by-hand]].
