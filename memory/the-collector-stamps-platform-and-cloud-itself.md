<!-- planwerk-agent: captured from b42labs/tally#177 -->

# The collector stamps platform and cloud on its own series

**Summary**: The OpenStack collector puts `platform` and `cloud` (from `TALLY_OSC_CLOUD`) on every `tally_collector_*` series as constant labels, so a scrape job of a collector sets neither label statically.

One collector process serves one cloud, and the process knows which. The store finds an in-cluster collector through a discovered job ([[in-cluster-scrape-jobs-discover-pods]]), which cannot stamp a label per cloud. Without the labels, `TallyCollectorBufferAging` and the two collector panels of Ingestion Health cannot tell two collectors apart ([[cloud-is-part-of-every-resource-key]]).

The rejected alternative was to stamp the pair from the scrape config: a static label on dev, and a kustomize replacement into a pod label on prod.

## What follows

- A job that sets `platform` or `cloud` on a collector target keeps its own pair and renames the collector's to `exported_platform` and `exported_cloud`, because the store renames a colliding scraped label unless the job sets `honor_labels`. A deployment whose job stamps the pair has to drop both labels.
- A push of these series has no collector process behind it, so it carries the pair as attributes, as the push in `docs/how-to/observability/fill-the-dashboards.md` does.
- A third-party exporter is still labelled from outside, by the static labels of its job.
- A new instrument gets `ConstLabels: labels` in `NewMetrics` and its name in `collectorSeries` in `internal/providers/openstack/metrics_test.go`. The label test checks only the listed names.
- The Go runtime and process collectors carry neither label, because they report the process and not the product.

`NewMetrics` panics on an empty cloud. The binary refuses an empty `TALLY_OSC_CLOUD` before it builds the metrics, so an empty value there is a caller's mistake.
