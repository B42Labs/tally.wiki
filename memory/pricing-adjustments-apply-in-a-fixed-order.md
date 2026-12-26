<!-- planwerk-agent: captured from b42labs/tally#56 -->

# Pricing adjustments apply to a statement in a fixed order

**Summary**: Apply a statement's adjustments in the order surcharge, discount, project discount, kickback, rounding each line once and spreading it over the (platform, resource type) buckets its scope covers.

`internal/engine/adjustments` holds the arithmetic. The rules come from decisions D3 to D7 and WP 5.3 of `roadmap/05-phase-5-commercial-pricing.md`.

## Order and base

`adjustment.TypeOrder` fixes the order, so the order of elements in a relation's array does not decide which type applies first. Two adjustments of one type apply by relation id, then by position in the array.

- A surcharge is computed on the base, so two surcharges add and do not compound.
- A discount and a project discount are computed on the running net, surcharges included, so they stack multiplicatively.
- A kickback is computed on the running net and leaves it unchanged. It is what a partner is owed, not what the customer pays.

## Why the running net is kept per bucket

The roadmap's pseudocode keeps a "running net per scope partition", which is not defined for nested scopes such as `all` beside `openstack.instance`. The engine keeps one running amount per (platform, resource type) bucket instead.

A line is the sum over the buckets its scope covers, times the rate, rounded once with `money.Round2` (see [[money-is-decimal-and-rounded-once]]). The rounded amount is then split back over those buckets. Each bucket but the last takes its own rounded share of the amount the line was rated on, and the last takes the remainder. The shares sum to the line exactly, and a later, narrower scope reads a two-place base.

Three buckets of 33.33 under a 10% discount give one line of -10.00, split -3.33, -3.33 and -3.34. Rounding per bucket and summing would give -9.99.

## What reaches a statement

- The walk follows outgoing relations of the configured types from the statement's project, up to `TALLY_ENGINE_ADJUSTMENT_DEPTH` levels, and visits each relation once.
- The walk never starts at an attributed project. That project's costs are in the base of its root's statement, and the root's walk decides how they are adjusted. A discount on the attributed project's own `member_of` relation therefore does not apply.
- A (cloud, project id) pair with no registry row is not adjusted.
- Every collected adjustment renders a line, a zero one included. A statement no adjustment reaches holds no adjustment member and keeps the bytes it has without an adjuster.
- An empty `TALLY_ENGINE_ADJUSTMENT_RELATION_TYPES` turns adjustments off. A correction reads the setting again, so one run with it empty credits back every adjustment the corrected run applied.

## Kickback rows

`adjustment_records.beneficiary` holds a partner's external id on kickback rows and nothing on any other row. Migration 0002 checks that with `CHECK ((type = 'kickback') = (beneficiary IS NOT NULL))`, so the database refuses a discount that names a beneficiary and a kickback that names none. When a relation's kickbacks are dropped, its other adjustments still apply. The rule that drops them is recorded in [[virtual-projects-own-no-resources-and-never-attribute]].
