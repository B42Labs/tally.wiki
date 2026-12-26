<!-- planwerk-agent: captured from b42labs/tally#296 -->

# A bare-metal server is priced per flavor name, not by a type modifier

**Summary**: Price models whose price follows the hardware with `price_per_unit_hour_by_type`, not with `type_modifiers` on a base price, so that a type the file forgot is billed 0.00 and named instead of silently billed at the base price.

A type modifier multiplies one base price, and a type the entry does not name is billed unmodified. For a volume type that is accepted. For a server model it would invoice a wrong amount without saying so. `type_modifiers` kept their behavior, and the model gained a second kind of price.

- A `time_gauge` dimension carries exactly one of `price_per_unit_hour` and `price_per_unit_hour_by_type`. A counter takes neither.
- `ParseDocument` refuses `type_modifiers` beside a dimension priced by type, because a type is priced once.
- The usage's `type` selects the price. A missing or unnamed type is billed 0.00 with its quantity and listed as an unpriced type ([[rating-reports-gaps-instead-of-failing]]).
- State modifiers apply to a price by type. The shipped `baremetal_server` entry has none, because the machine is reserved for the project whether it is powered on or not.

A model that uses the new member cannot be read by an earlier release ([[stored-pricing-versions-are-never-changed]]).
