<!-- planwerk-agent: captured from b42labs/tally#11 -->

# Tally runs the vexxhost database exporter unchanged

**Summary**: Run `vexxhost/openstack_database_exporter` unchanged and write no supplementary exporter or fork; fix a coverage gap upstream once it starts to matter.

A source-level evaluation at upstream commit `9d4895323e98c7752889abae5df4ed923cfae2b4` found nine of eleven requirements covered and two partial. Neutron port series carry no project label, and nova quota series name the project by name. Neither is a billed resource type, so a fork would carry output nothing reads. The details are in `docs/explanation/the-openstack-metrics-pipeline.md`.

What depends on the exporter's behaviour:

- One scrape runs its whole query set against the live OpenStack service databases, and dropping the HTTP request does not stop the queries. The job therefore runs every 300 s with a 60 s timeout, and the database account caps connections and statement time.
- A connection cap below one pool per DSN truncates the scrape while the exporter answers 200 with `up == 1`. `TallyExporterServiceSilent` reads the series for this reason.
- The simulator, that alert and the Grafana dashboards use the upstream metric names.
- Nova, cinder and glance series name the owner `tenant_id`; neutron and octavia series name it `project_id`. The shipped dashboards select `tenant_id`, while the `metric_relabel_configs` block in `docs/reference/formats/label-convention.md` drops it. A deployment that applies the block loses the panels that select `tenant_id`.
