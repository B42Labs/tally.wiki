<!-- planwerk-agent: captured from b42labs/tally#11 -->

# Resource lifetime comes from the event history, not from a Ceilometer series

**Summary**: Take a resource's lifetime from the event history, never from the presence of its Ceilometer series.

The recorded default is Ceilometer's `prometheus` publisher, which pushes to a Pushgateway. It is the default because no OpenStack deployment exists yet to verify the native OTLP publisher against. A deployment switches to OTLP once its installed Ceilometer lists the `opentelemetryhttp` entry point, which Ceilometer 2024.1 and later carry. The native OTLP path needs no Pushgateway to operate.

A Pushgateway expires nothing. When a tenant deletes an instance, Ceilometer stops pushing for it, and the last sample stays in the gateway. VictoriaMetrics keeps scraping that sample and stamps each scrape with the current time. A billing rule that reads usage from a series' presence therefore charges for the deleted instance indefinitely, and no alert sees it. The default is correct only with a reaper that turns deletion events into `DELETE /metrics/job/ceilometer/resource_id/<id>` against the Pushgateway. The repository ships no reaper.

The instance usage report follows the rule. `rowOf` in `internal/reporting/instanceusage/measure/measure.go` joins the event history with the metrics store. An instance with no active seconds on a day reads zero used, peak, sent-byte and seconds-above values, whatever the store reports. Its measured seconds still come from the store, so that one column can be non-zero for it.

On the OTLP path a pushed sample passes no scrape job, so the static `platform` and `cloud` labels of the scrape config never reach it. The deployment attaches both labels itself, in the publisher's configuration or with a processor in its own collector config, ahead of the exporter. The cloud is part of every resource key ([[cloud-is-part-of-every-resource-key]]), and the event history is the only authority ([[events-are-the-source-of-truth]]).
