<!-- planwerk-agent: captured from b42labs/tally#303 -->

# A project token is given a project's identifiers, not its registry row

**Summary**: A route that a `project` token can call names a project by `id`, `cloud` and `external_id` (`ProjectRef`) and never returns its registry row, and one that aggregates a meta-project's members answers every filtered scope with the unknown-id 404.

The registry row is read through `GET /api/v1/projects/{id}`, which takes `read_all`. `GET /api/v1/projects/{id}/summary` hangs off that route and takes `project` on purpose: it reports what a project ran, and roadmap WP 2.1 gives a project owner that view.

The first version of the summary answered with the whole `Project` schema. Review found that this served `name`, `platform`, `metadata` and `created_at` to a project token. The role stayed and the body was narrowed.

For a new route under `/api/v1/projects/{id}` at `project` role:

- Answer with `ProjectRef`, not `Project`.
- Answer a project outside the scope with the same 404 an unknown id gets. [[project-token-reads-its-own-part-of-a-resource]] states that rule for resources.
- If the route folds or sums a meta-project's members, answer the meta-project only for an unfiltered scope (`admin`, `read_all`). A filtered scope gets the 404 even when it holds the meta-project's own id, because the members are projects the scope need not reach. `GET /api/v1/projects/{id}/images` does this. It covers members whose `member_of` relation overlaps the window, one hop and unprorated, as the rollup does ([[a-rollup-reads-membership-when-it-is-asked-for]]).

A project token cannot list the registry to learn an `{id}`. Review raised this and the route kept its shape: a project token is issued for specific registry ids, so its holder learns them when the token is issued.
