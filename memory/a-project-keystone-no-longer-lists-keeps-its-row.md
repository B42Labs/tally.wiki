<!-- planwerk-agent: captured from b42labs/tally#173 -->

# A project Keystone no longer lists keeps its registry row

**Summary**: Neither a sync nor a notification deletes, renames or marks the registry row of a project Keystone no longer lists, and `identity.project.deleted` stays ignored, because absence from a listing does not prove deletion.

- Keystone narrows the project listing of a domain-scoped token to that domain and answers as usual (`ProjectsResource.get` in `keystone/api/projects.py`, `stable/2026.2` at `8310709`). The default `identity:list_projects` policy admits a domain reader.
- `[resource] list_limit` cuts a listing short. `ListProjects` refuses a page marked `truncated`, and the run fails.

The collector forwards only `identity.project.created` and `identity.project.updated`. It counts `identity.project.deleted` as skipped.

The project listing sends no scope probe of its own. The doc comment on `ListProjects` in `internal/reporting/reconciliation/adapters/openstack.go` says Keystone never narrows it, which does not hold for a domain-scoped token. A sync reaches that listing only after `ListResources` of the same run has passed `probeAdminScope`, which nova answers with a 403 for an account without all-tenants reach. The probe's error ends the run before the project step runs, so a credential nova refuses never lists projects. The narrowing needs a credential that nova admits and that Keystone still narrows. Such a credential would register part of the cloud, which does no damage only because absence changes nothing. The probe is the subject of [[a-sync-proves-its-account-sees-every-project]].

The probe proves reach for resources. It does not prove that Keystone's project listing names every project, and the sync has no check that does. A change that gives absence a meaning (deleting, closing, marking or hiding a project) first has to add that proof.

Resources follow a different rule: a type listed to its end does book missed deletes ([[an-incomplete-listing-is-never-read-as-deletion]]). Projects get no such step, even after a complete walk.

See also [[a-registered-projects-name-follows-keystone]].
