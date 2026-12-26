<!-- planwerk-agent: captured from b42labs/tally#59 -->

# A rerun of a period bills and settles the same

**Summary**: Two runs of one period over the same inputs and pricing version must yield byte-identical statements, equal adjustment records and kickback files that differ only in the run id they name, so let no time of run or order left to chance into any of them, and no run id into a statement.

This is the third exit criterion of Phase 3 (`roadmap/03-phase-3-metering-rating.md`): the same inputs give identical outputs across runs. The second exit criterion of Phase 5 (`roadmap/05-phase-5-commercial-pricing.md`) extends it to adjustment records and kickback reports.

An operator reruns a month, and the new run supersedes the earlier one. A rerun that bills differently would make the invoice depend on when it was produced. With adjustments, a rerun that settles a partner differently would pay that partner twice or at another amount.

## Statements

The golden case `reproducibility` in `internal/engine/golden_integration_test.go` meters one period twice from the same events. It checks that the two runs agree on the statements, on the rated records and on the bytes of the statement files the export writes.

Those bytes match across the two runs, so a statement document holds nothing that differs between runs with the same inputs. Its members include the billing period, the project, the platform, the line items, the related costs, the totals and the currency. A credit note also names a run: its `corrects_run_id` is the run it corrects, not the correction run that wrote it.

`run.json` names the pass. It carries `run_id`, `started_at`, `completed_at` and `stats.snapshot_at`, which differ between two runs of one period. The pricing version and the index of statements in it must agree.

## Adjustment records and kickbacks

The golden case `adjusted_reproducibility` meters the `inherited_member_discount` fixtures twice. Beside the statements it compares:

- the `adjustment_records` rows, in every column but `id` and `run_id`
- `kickbacks.json` and `kickbacks.csv`, byte for byte once each run's own id is replaced by a placeholder

The relation ids in those rows come from the registry, so they agree while the registry is unchanged. Adjustments of one type apply by relation id and then by position in the array ([[pricing-adjustments-apply-in-a-fixed-order]]).

Exporting one finalized run twice is a separate promise: see [[a-finalized-run-exports-to-the-same-bytes]].
