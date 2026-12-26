<!-- planwerk-agent: captured from b42labs/tally#57 -->

# A partner receives only its own part of the settlement

**Summary**: Give a partner only the settlement filtered to its own `beneficiary`, never the unfiltered document.

The unfiltered document lists what every partner is paid. Through the `base` of each breakdown entry it also shows what each customer project was billed, so a partner handed the whole document learns what the other partners earn and what their customers were billed. Finance reconciles a month against the unfiltered document.

The `base` of a breakdown entry is what the customer project was billed within the kickback's scope.

## Where the unit adds an unfiltered settlement

This list covers the two places the unit adds. Readers added by later work are not covered here.

- `tally-engine kickbacks` without `--beneficiary`.
- The `kickbacks.json` and `kickbacks.csv` that `tally-engine export` writes into `--out`. That directory holds the run's artifacts for the ERP. Per-partner files from `export` were left as a separate scope decision.

## The filter

- `--beneficiary` goes beyond the flags that WP 5.4 of `roadmap/05-phase-5-commercial-pricing.md` lists. Without it the command reports every partner, as WP 5.4 specifies.
- The filter compares `adjustment_records.beneficiary` exactly. It refuses a name the run settles nothing under, because an empty document would let a typo read to a partner mailer or an ERP importer as a month the partner is owed nothing. The cost: a correction that leaves the named partner no nonzero difference is refused too.
- `beneficiary` holds the partner's external id without a cloud. Roadmap D8 makes beneficiaries the relation target projects with `platform="partner"`, and external project ids are unique per cloud only. Match the id to a registry project only where the platform is `partner`.
- A test of the filter needs a run that owes two partners. With one partner the filtered copy equals the whole document, so the test cannot fail.
