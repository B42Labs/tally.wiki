<!-- planwerk-agent: captured from b42labs/tally#289 -->

# Measured and billed traffic are two separate figures

**Summary**: The network traffic operation shows the measured `sent_bytes` per day beside the billed `egress_gb` per period without reconciling them, and reads the billed one by that literal usage name, so keep the name in the shipped counter sources and pricing or change `SumBilledEgress` with it.

#289 decided to show traffic over time twice: measured per day, and as the quantity billed per finished month. The figures do not check each other.

They differ in unit and in method. `sent_bytes` is the daily mean of the `egress` expression, a 15-minute `rate` of bytes per second, times 86400, and it is sampled every five minutes from VictoriaMetrics. `egress_gb` is the `increase` of a counter over each usage interval, in GiB under the shipped counter source, and it is read before any correction run.

## How a billed month is read

`costs.BilledQuantities` reads the newest completed or finalized regular run of each ended period that overlaps the range, the run `WindowCosts` reads, and sums the period whole. A correction run states deltas, so it is not read. A period whose run holds no numeric `egress_gb` has no entry, never a zero. Without `TALLY_REPORTING_ENGINE_DB_URL` the list is empty.

`egress_gb` is the name the shipped counter sources and `pricing/2026-03.yaml` use. `internal/reporting/costs/queries.sql` states it, together with `platform = 'openstack'` and `resource_type = 'instance'`. A deployment that bills traffic under another name gets no billed months, with no error and no warning.

## Left open

A `sent_bytes` value or sum past int64 makes `bytesOf` fail, and with it the network summary, its gauge refresh and the traffic operation. The sums made in Go wrap silently. Review of #289 left the policy to a person, because storing NULL at measurement, capping the value and reporting null each change what the API says.

See [[rated-cost-is-read-from-the-engine-database]].
