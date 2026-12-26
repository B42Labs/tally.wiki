<!-- planwerk-agent: captured from b42labs/tally#54 -->

# Meta-projects and partners are virtual projects that own no resources

**Summary**: Register a meta-project or partner as an ordinary `projects` row whose `cloud` repeats its platform (`meta` or `partner`), let no event carry either literal as its `platform` or `cloud`, and never attribute cost over `member_of` or `managed_by`.

## Registry rows

A meta-project groups the projects of one customer, and a partner is the entity a reseller relation points at. Neither has a table of its own. Repeating the platform in `cloud` keeps both inside `UNIQUE (cloud, external_id)` (decision D1 in `roadmap/05-phase-5-commercial-pricing.md`). `internal/core/project` names the literals, so read them from there.

Every path that writes a new `projects` row goes through `projects.Register`, which checks the rule. `tally-reporting-admin create-meta-project` and `create-partner` call it against the database directly. The roadmap words these commands as wrappers over `POST /api/v1/projects`. The author chose direct writes, like every other admin command, so the rule lives in a function that both paths share. The schema repeats it (`projects_virtual_key`, migration 0010), because operators hold direct database access.

## No resources

`(*event.Event).Validate()` refuses either literal in `platform` or in `cloud`. `cloud` matters as much as `platform`: a resource's owner is resolved by `(cloud, project_id)`, so an event under the cloud `meta` would give a meta-project line items of its own beside the costs rolled up to it. `current_resources` carries the same rule as `current_resources_virtual_key`.

Events stored under a virtual literal before the rule stay in `events`. A projection rebuild leaves the rows of those keys as they are, replays the rest, and ends with an error that names every skipped key.

Resource type registration has no check for either literal. Only the preflight of migration 0010 looks for such rows.

## No attribution

A reseller is never billed its customer's usage, and a meta-project never absorbs its members' costs. Both `config.Load` functions refuse a list of attributing relation types that names `member_of` or `managed_by`, so a deployment that adds one fails at startup.

Both types still affect prices: the engine's adjustment walk defaults to `managed_by,member_of` and is separate from attribution. Creating a relation does not tie `member_of` to a `meta` target or `managed_by` to a `partner` target. Adjustment resolution drops a kickback whose target is not a partner and records a warning.
