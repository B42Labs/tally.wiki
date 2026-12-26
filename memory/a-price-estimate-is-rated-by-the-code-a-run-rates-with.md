<!-- planwerk-agent: captured from b42labs/tally#302 -->

# A price estimate is rated by the code a run rates with

**Summary**: Price a resource ahead of any run only through `pricing.ForPeriod` and `rating.RatePeriod`, from quantities the caller sends, as the list price of the whole UTC month that holds `at`, with no price arithmetic or flavor lookup of the API's own.

`POST /api/v1/pricing/estimates` selects the version with `pricing.ForPeriod`. `rating.RatePeriod` builds the draft with `metering.PeriodDraft`, which goes through `draftsOf` like every draft of a run, and rates it with `rating.Rate`. A second implementation would drift from the invoice on rounding, modifiers and month length (#302). The handler only sums the amounts, which are already rounded per dimension. `TestGolden/estimate_matches_run` holds each estimated amount to the rated record a run writes for the same resource.

## What the number is

- A list price: the base rated amount, before the discounts, surcharges and kickbacks a statement applies. #302 excluded per-meta-project adjustments.
- The price of one calendar month, 672 to 744 hours long, not of a fixed 30-day month. It equals what a run bills for a resource held in one state and size for that whole month. The answer names `period_from` and `period_to`.
- Priced by the version that rates the period, not the one valid at the instant. `at`, or the server clock, is resolved to its UTC month, and the newest version whose `valid_from` is at or before the month's start wins. A version valid from mid-month prices the next month. The rates operation follows the same rule.

## The caller sends the size

Tally stores no flavor catalog. A reconciliation run reads a flavor's dimensions and drops them (`flavorCache` in the OpenStack adapter). The author rejected two ways to price a flavor by name. Resolving the name from live instances cannot price a flavor nobody runs, and a stored catalog needs a table and sync writes of its own.

The usage is not validated against the resource type's registered size schema. That schema requires members rating never reads, such as `flavor` for an instance, so a client would have to send one to price three numbers. A member no dimension prices is ignored, and a metric the usage leaves out is rated 0.00 and still listed.

## Where an estimate differs from a run

A run bills a gap at zero and names it in its stats. A single resource has no stats, so the estimate refuses the gap with 422 ([[rating-reports-gaps-instead-of-failing]]). It also refuses a negative quantity, which rating would turn into a negative amount.

## Publish the rates as they are billed

The rates operation publishes each state modifier rounded to the four places rating bills it at (`stateModifiers` in `internal/reporting/httpapi/pricing.go`). The rule that code showing a state modifier rounds it first is in [[money-is-decimal-and-rounded-once]], and the rates follow it. Every price and modifier the rates publish leaves through `money.Exact`, which writes each significant digit as a bare JSON number. A unit price has no fixed scale, and a bare decimal marshals as a quoted string.

[[rated-cost-is-read-from-the-engine-database]] says who may call these operations and what they cost the engine pool.
