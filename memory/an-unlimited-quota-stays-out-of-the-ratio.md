<!-- planwerk-agent: captured from b42labs/tally#177 -->

# An unlimited quota stays out of the quota ratio

**Summary**: Nova limits series report an unlimited quota as `-1`, so a quota ratio drops each series with a negative max from both the used sum and the max sum, and reads `unlimited` only when `max()` of the selected maxima is `-1`.

Used divided by `-1` is a negative ratio: the Project Drilldown gauges showed `-7200%` instances for a project without a quota, which is common for admin and service projects.

One selection can hold several series for one project. The `cloud` variable takes several values and defaults to All, two regions can share a Keystone, and two exporter targets of one installation carry the same `cloud` label. The three `Quota usage` targets in `project-drilldown.json` therefore:

- keep a used series only through `and (max >= 0)`, which matches on every label. `on(cloud, tenant_id)` would pair an unlimited target's usage with another target's finite quota.
- divide by `sum(max >= 0) > 0`.
- fall back to `max(max) == -1`, which holds only when every series is `-1`. The `sum()` of two is `-2`.

The panel maps `-1` to the text `unlimited`. A project that is unlimited in one cloud and limited in another reads the ratio of the limited one. One gauge per cloud (`sum by (cloud)`) was not taken, because it changes the panel for every multi-cloud view. A max of `0`, and a project the exporter has not reported, read `No data`.

`TestQuotaUsageReadsUnlimitedQuotas` in `deploy/kubernetes/base/grafana/dashboards_test.go` pins substrings of the expressions and evaluates nothing, so run a changed expression against VictoriaMetrics with two series per case. The simulator reports constant finite quotas. To see the unlimited case, push `unlimited-project` as `docs/how-to/observability/fill-the-dashboards.md` shows.

The series come from the exporter ([[tally-runs-the-database-exporter-unchanged]]).
