<!-- planwerk-agent: captured from b42labs/tally#58 -->

# A group or volume discount is a stored rate, never derived from usage

**Summary**: Express a customer's group or volume discount as a `project_discount` on each member's `member_of` relation to a meta-project, change that rate from a month boundary, and never compute a rate from the usage of the period it rates.

## One modeling for a group discount

A customer's group discount is one `project_discount` in the `pricing_adjustments` of each member's `member_of` relation to the customer's meta-project. The adjustment walk carries it from the relation to the member's statement, with the meta-project as the relation target. Each member's relation carries the rate, so a rate change is made for every member.

Do not model the group discount as a `discount` on each member, as a `project_discount` on the meta-project's own relation, or as a hand-edited statement. One modeling keeps operators from each inventing their own.

## Changing the rate

Close each member's current relation with a PATCH of `valid_to` to the first instant of the month the new rate starts in, and create the successor with `valid_from` at that same instant. Do not use DELETE, which closes the relation at the current instant. The freeze on `pricing_adjustments` and the close-and-successor rule are in [[project-relations-are-temporal-and-attribution-exclusive]].

Closing mid-month is the mistake to avoid. A relation applies to every month it overlaps, so that month carries both relations, and both discounts stack on the member's statement.

A successor whose `valid_from` falls before the start of an earlier month applies to that month too, so a later correction of that month resolves it. Only a successor that starts at a later boundary leaves that month's correction on the old relation.

## Why volume tiers are not computed

A rate derived from period usage changes when a late event moves the usage across a tier boundary. A correction would then have to re-derive the rate as well as the base, and the engine has no such correction semantics. Automatic tiering is a future extension in `roadmap/05-phase-5-commercial-pricing.md` (WP 5.5), and it needs its own correction semantics before anyone builds it. Until then, operations sets a tier's rate per period through the change described above.
