<!-- planwerk-agent: captured from b42labs/tally#28 -->

# Grafana keeps no state across restarts

**Summary**: Provision everything Grafana serves from the repository and give its database no volume, so a change that needs alert rules, annotations or users in Grafana has to add storage first.

The datasource, the dashboard provider and the dashboards are files under `deploy/kubernetes/base/grafana`, mounted from generated ConfigMaps. Editing one changes the ConfigMap's name hash and rolls the pod. `editable: false`, `allowUiUpdates: false` and `disableDeletion: true` keep the UI from offering changes that a restart would discard.

Grafana's SQLite database stays in the container's writable layer on purpose. A PersistentVolumeClaim was weighed and declined:

- Nothing in the database has to survive. The files above are provisioned, and the admin user is seeded from the `tally-grafana` Secret on every start.
- That seeding depends on a fresh database. Grafana sets the password when it creates the admin user, so with a persisted database a rotated Secret would not reach it.
- A volume adds a one-way migration floor on the image tag. A claim also brings `strategy: Recreate`, an `fsGroup` and a claim in every overlay.

Alert rules live in vmalert (`deploy/kubernetes/base/vmalert/rules.yaml`), not in Grafana (decision D2 of `roadmap/02-phase-2-reporting-dashboards.md`).
