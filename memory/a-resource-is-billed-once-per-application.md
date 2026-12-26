<!-- planwerk-agent: captured from b42labs/tally#287 -->

# A resource is billed once per application, in line items and corrections

**Summary**: A statement or credit note carries one line item per resource and application, and a correction diffs by the application too, so count resources distinctly rather than by line items and keep issuing the credit note when moved usage makes it total 0.00.

## One line per resource and application

The alternative was one line item per resource with the application on each of its periods. With separate lines, a consumer sums line items to get an application's cost, and credit notes get the same shape. The price is that a retagged resource appears twice on its statement.

`UnregisteredProject.Resources` therefore counts distinct resources and not line items.

## The correction key

`corrections.Key` includes the application. A late event can move usage between applications without changing what the project owes. Without the application in the key, both amounts fall under one key, their difference is zero, and the per-application amounts of the closed month stay wrong with nothing on record.

The project gets a credit note with a credit under the old application and a debit under the new one. It can total 0.00 and then asks for no payment. It is issued because an application's cost in a corrected month is read from the statement and its credit notes together. The two sides can differ by a cent per dimension, since each part of a split record is rounded on its own ([[a-size-member-no-price-reads-still-splits-billed-records]]).

A run finalized before engine migration 10 reads as `untagged` throughout. Correcting it yields an offsetting pair for every resource whose events already named an application. See [[correction-diffs-against-the-latest-finalized-run]].

## The split is taken before adjustments

Adjustments apply to the sum of all lines. The per-application sums therefore add up to `base_cost` where a statement has one and to `total` otherwise, and the Reporting API's `applications` adds up to `base`. `total` is not split by application, and `kickbacks.csv` and `rollup.csv` carry none, because both are built from amounts after adjustments.

The application is its own field on `UsageDraft` and stays out of `Usage`, whose members are size fields and priced quantities.
