<!-- planwerk-agent: captured from b42labs/tally#173 -->

# On a cloud with `register_projects`, Keystone owns a project's name

**Summary**: On a cloud whose clouds file entry sets `register_projects` (off by default), every sync and project refresh overwrites a registry row's name with Keystone's, a hand-set one included, replaces only the `keystone` member of its metadata and writes no relation from Keystone's hierarchy.

`refresh` in `internal/reporting/projects/projects.go` holds the rule. The sync's project step (`RefreshCloud`) and `POST /api/v1/project-refreshes` (`Refresh`) share it.

- An absent row is registered through `projects.Register`.
- A present row gets Keystone's name and `metadata.keystone = {"domain_id": ..., "parent_id": ...}`. Every other metadata member stays, so operator data belongs under another member. The row's platform is never written.
- A row that already matches is not written and gets no audit row.

## Why it is opt-in

On a cloud with a hand-curated registry, a run undoes the curation, including names set through `PATCH /api/v1/projects/{id}`. The switch sits in the clouds file and not in a Reporting API variable, because the API reaches Keystone through that entry's `os_cloud`.

The collector's forwarding has a switch of its own, `TALLY_OSC_REFRESH_PROJECTS` (default `false`). The compose stack binds the `keystone` exchange, so forwarding by default would change the skipped counts the tutorials show. The dev overlay and the compose stack leave registration off, and the simulator's fake API serves no `/v3/projects`.

## Where the values come from

Keystone's notifications carry the project id alone (`resource_info`), so name, domain and parent always come from Keystone's API. The Reporting API reads them with the reconciliation account, and the collector holds no Keystone credential. The route takes `cloud` and `external_id` only. The row's platform comes from the clouds file entry, which is why the route compares an ingest credential by its cloud alone.

## Turned down

- **A relation between a project and its parent.** Relations say who pays for what, and Keystone's hierarchy does not decide that. A top-level project's parent is its domain, which has no registry row.
- **Domain names.** Keystone's project listing carries none, so storing them needs a second listing and a second access rule.

## Writing the rows

The sync writes the whole listing in one transaction. One row whose metadata is not a JSON object rolls all of it back and fails the run, without costing a resource type its completeness.

`Refresh` and `RefreshCloud` take a per-cloud advisory lock, so they need a transaction's handle. `POST /api/v1/projects` does not take that lock. A hand registration of the same pair during a refresh fails the refresh's transaction, and the next sync updates the row.

See also [[a-project-keystone-no-longer-lists-keeps-its-row]] and [[virtual-projects-own-no-resources-and-never-attribute]].
