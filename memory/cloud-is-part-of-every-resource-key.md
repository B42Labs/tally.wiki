<!-- planwerk-agent: captured from b42labs/tally#89 -->

# cloud is part of every resource and project key

**Summary**: Identify a resource by `(cloud, resource_type, resource_id)` and a project by `(cloud, project_id)`, carry `cloud` into every query, join, lock, cache key and metric over them, and never use one cloud name for two platforms.

`platform` names the platform type (`openstack`), and `cloud` names one installation of it (`os-prod-eu1`). Two OpenStack clouds share the platform, and their ids are unique only inside each installation. A key that drops `cloud` merges resources of different installations.

Ingest credentials are scoped to one `(platform, cloud)` pair, so a collector can write events for its own cloud alone.

The deduplication key of `events`, `(event_id, timestamp)`, holds no `cloud`. `event_id` therefore has to be unique across clouds.

## One cloud name, one platform

A cloud is one installation of one platform. The registry key is `(cloud, external_id)` without `platform` (`projects` in `migrations/reporting/0001_init.sql`), so two platforms that share a cloud name share one id space. `statements.Build` relies on the rule too: it takes the platform of an unregistered project's statement from the first line item.

A project of another platform therefore gets a cloud of its own. A Gardener project is registered under a Gardener cloud, not under the OpenStack cloud its shoots run on. The golden case `related_costs` does this (`gd-golden-related` beside `os-golden-related`). `make simulator-up` defaults to `garden-sim` beside `os-sim`, and `run --register-projects` refuses a `TALLY_SIM_GARDEN_CLOUD` equal to `TALLY_SIM_CLOUD`.

Registration does not check the rule: `projects.Register` guards only the `meta` and `partner` literals ([[virtual-projects-own-no-resources-and-never-attribute]]).
