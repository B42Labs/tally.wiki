<!-- planwerk-agent: captured from b42labs/tally#176 -->

# A simulated month's metrics are pushed with their virtual instants

**Summary**: Push the traffic, usage and inventory series of a simulated month over OTLP at their virtual instants, serve `GET /metrics` only as a live view of the inventory, and end the month's dashboard range less than five minutes after its last inventory sample (23:59:59 at the default 300-second interval), without reshaping the shipped dashboards for it.

A scrape cannot follow a virtual clock. At the default factor of 744, a 31-day month replays in one hour of wall time, while the `openstack-db-exporter` job scrapes every 300 wall seconds. About twelve scrapes would cover the whole month, and each would carry the wall-clock time of the drill.

Under a compressed clock, a scraped inventory and a pushed traffic series sit on two time axes on one dashboard. The inventory therefore goes out through the push as well. An operator reads the month by setting a dashboard's time range to the simulated period.

The endpoint stays for what a scrape is good for. It gives the dev cluster a target that answers and a live view while a run publishes, and it serves the series that `TallyExporterServiceSilent` asks of an exporter. A `replay` serves no `/metrics` and pushes nothing, because a recorded file holds notifications and no world state.

The traffic series are the two counters that `TrafficOf` places in `internal/providers/openstack/simulator/metrics.go`. The usage series are the CPU, memory and disk samples that `UsageOf` places in `usage.go`. The push carries both, and the endpoint serves neither.

## Where the dashboard range ends

The range end has to fall less than five minutes after the month's last inventory sample, and not before it. The push samples on the `--metrics-interval` grid, counted from the period start. The flag's help allows 30 seconds to 24 hours and defaults to 300 seconds. At the default, the last inventory sample is the last grid instant before 2026-08-01, which is 2026-07-31 23:55:00, so the range for July 2026 runs from `2026-07-01 00:00:00` to `2026-07-31 23:59:59`.

An instant panel reads the last sample inside the five minutes before the range's end, and that window is open at its start. An end at `2026-08-01 00:00:00` leaves the 23:55:00 sample outside the window, so the half-open period ([[intervals-are-half-open-and-periods-are-utc-months]]) is the wrong range to type into Grafana here.

Such an end empties five panels that read pushed series at one instant: `Projects (OpenStack)` and `Top 10 projects by instance count` on Fleet Overview, and the three `Quota usage` gauges on Project Drilldown. The shipped dashboards keep these as instant queries. A dashboard change to range queries reduced with `lastNotNull` would reach every installation and the dashboards reference page, for a mismatch only the simulated month shows. The range is stated in the lesson instead, as Watch the month in Grafana does.

## Adding a series to the simulator

- A traffic or usage series is a `Sample` at its virtual instant, placed by `TrafficOf` or `UsageOf`. `Run` merges both lists into the samples that `pushSamples` in `simulator.go` walks, so a new series reaches the push without a change to `pushSamples`.
- An inventory gauge goes into `inventoryAt` in `metrics.go`. The endpoint and the push both read it, so they state one world. It keeps the upstream exporter's name and label spellings ([[tally-runs-the-database-exporter-unchanged]]).
- An inventory sample carries no `platform` or `cloud` label. The scrape job's static labels supply both to a scraped series, and `NewPusher` adds them to every pushed point, because a push has no scrape job. A scraped sample that stated `cloud` would keep the job's value and store its own under `exported_cloud`, since `honor_labels` is not set and so defaults to false.
- End a pushed counter's name in `_total` and declare no unit. The collector's `prometheusremotewrite` exporter appends `_total` only to a monotonic cumulative sum whose name lacks it, and a unit suffix only to a metric that declares a unit, so the name sent is the name stored.
