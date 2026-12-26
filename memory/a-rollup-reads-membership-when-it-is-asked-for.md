<!-- planwerk-agent: captured from b42labs/tally#290 -->

# A rollup sums stored statement totals under the registry read when it is asked for

**Summary**: Sum a meta-project or partner with `export.BuildRollup` over stored statement totals and read its membership from the registry when the rollup is asked for rather than storing it with the run; the console reads membership at a period's first and last instant, and the budget gauges sum the members a group has at refresh time without `BuildRollup`.

## Membership is read when the rollup is asked for

The engine database records a relation only on the `adjustment_records` rows of adjustments a run applied. A `member_of` relation without `pricing_adjustments` leaves nothing there. A run therefore stores no membership, and every rollup reads it from the registry.

`tally-engine export --rollup` reads it through `export.LoadRollup`, which takes the projects and the relations of the rollup's type that overlap the run's period from one reporting snapshot. `GET /api/v1/runs/{run_id}/rollup` reads by the same overlap (`internal/reporting/httpapi/runrollup.go`). Both sum with `export.BuildRollup`.

The cost is reproducibility. Two answers for one finalized run differ when a relation was created or closed retroactively between them. This is an accepted exception to [[a-finalized-run-exports-to-the-same-bytes]]. The statements a rollup sums are the same in both.

## The console reads the two ends of a period

The meta-project page (`internal/console/httpui/rollup.go`) hands `export.BuildRollup` a different set of relations. It asks the Reporting API for the `member_of` relations that reach the meta-project at the period's first instant and at `period_to` minus one microsecond, and merges the two answers by relation id. The relations route answers for one instant: a relation is valid at `t` when `valid_from <= t` and `valid_to` is unset or later than `t` (`ListProjectRelations` in `internal/reporting/store/queries.sql`). A membership that begins after the period's first instant and ends before its last instant is therefore not counted, although the export counts it.

The console keeps two sources, the Reporting API and the engine database ([[the-console-writes-nothing-and-never-re-rates]]). The two alternatives are a login to the Reporting database that runs `export.LoadRollup` in the console, which adds a third source, and an API route that lists the relations overlapping a period, which changes the API's contract. Until one of them is taken, the console's rollup keeps the gap. The run rollup route reads by overlap, but the console does not call it.

The page prints the gap under the table, and the console reference states it. Change both when the read changes.

A period on the page adds the rollups of every run that stands, while an export covers one run.

## A budget on a group reads the members it has now

A `cost_alerts` budget on a meta-project or a partner is compared with a sum that `CostRefresher` adds up from the newest cost snapshot ([[the-cost-of-a-running-month-is-a-snapshot-not-a-run]]). The members are the sources of `member_of` and `managed_by` relations, both together, that are valid at the time of the refresh (`ListMembersOfTargetsValidAt`). The walk is one hop, a project related twice counts once, and a member without a statement adds nothing.

A project that left the group during the month therefore counts in the run's rollup and not in the cost to date. `docs/reference/formats/cost-alerts.md` states the difference. Change it when the read changes.

## What a rollup sums

- A rollup re-rates nothing. A group's total is the sum of the two-place statement totals its members carry. Attribution and billing stay per project.
- Only direct relations count. A meta-project that is itself a member of a larger one is not followed, although the adjustment walk follows several levels ([[pricing-adjustments-apply-in-a-fixed-order]]).
- A project counts once per target, however many relations of the period reach that target from it, so a membership closed and opened again inside the period is one member. A project related to two targets is a member of both. The groups of one rollup are therefore not disjoint, and their totals add up to more than the run.
- A project the run billed no statement for adds nothing. An attributed project has no statement of its own: its costs sit in its root's statement and follow the root's membership.
- A group whose members were billed in two currencies is refused.

## Refusals

- A relation whose target is neither `meta` nor `partner` is refused only when a project the run billed reaches it. The filter for billed sources runs first. Judging every relation of the type let one unrelated registry row block every rollup export, so keep that order. A real project owns resources and carries a statement of its own, and a rollup under it would leave that statement out.
- A relation of the other type than the one summed is an error. So is a relation that names a project the registry snapshot does not hold.
- The Reporting API answers 422 `urn:tally:error:rollup_refused` only for an error that matches `export.ErrRollupRefused`: a target that is not virtual, or two currencies in one group. Every other error of `BuildRollup` is a caller's mistake and answers 500. Return a new refusal that the registry's contents cause as a `rollupRefusal`, and nothing else.
- With `target_id`, the API keeps only the relations that reach that target, so another group cannot refuse the answer.

## Scope

`tally-engine export --rollup member_of` and `--rollup managed_by` open the reporting database as well as the engine database. `--format xlsx` sums under `member_of` and opens the reporting database even without `--rollup`. An export in `json` or `csv` format without `--rollup` reads the engine database alone. The console rolls up `member_of` on a meta-project's page alone. A partner's page shows its settlement and no `managed_by` rollup.
