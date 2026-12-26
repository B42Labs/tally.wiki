<!-- planwerk-agent: captured from b42labs/tally#280 -->

# The console reads a project's name from the registry while it renders

**Summary**: To print a project's name, the console reads `GET /api/v1/projects` while it renders the page and formats the project with `registry.ref` and the `projectRef` partial, so add no `project_name` field to the Reporting API and no registry cache to the console.

`Resource` and `StoredEvent` name a project by cloud and external id alone. The console matches them to the registry itself, in `internal/console/httpui/registry.go`.

## Why there is no API field and no cache

Issue #280 turned down a `project_name` field on those two schemas. The field would change a published contract and need a scope check on the lifecycle's resource row. The routes that answer with these schemas admit a `project` token, while `GET /api/v1/projects` takes `read_all` (see [[project-token-gets-a-project-reference-not-the-registry-row]]).

The console also keeps no copy of the registry between requests. A console page reads what it shows at request time, and a cache would add staleness and shared state.

The price is extra calls on each view. `/resources` reads the whole project list under its own `cloud` and `project_id` filters, one call per 1000 projects. `/resource` makes one call for each distinct project that the resource and its events name. A page that names no project reads nothing, and a failed registry read fails the page.

## How to print a project

Use `registry.ref` with the `projectRef` partial in `layout.gohtml`, and sort and filter the column on `projectRef.text()`.

- A registered project prints its name as the link to its project page, with the external id on its own line in muted `<code>`. The id does not go into a `title` tooltip, which keyboard, touch and screen-reader users miss. The id and the name share one cell, because another column would widen a resource list that already has ten.
- A registered project without a name prints the external id as that link.
- An unregistered pair prints the id as a link to the resource list, filtered to its cloud and project under every status, followed by the words `not registered`. It does not link to `/project?cloud=&external_id=`, which answers 404 for such a pair. Expect unregistered ids: registration from Keystone is off by default (see [[a-registered-projects-name-follows-keystone]]).

## Scope

Only `/resources` and `/resource` name projects this way. Pages built from engine data, such as the statement and credit-note pages, still print Keystone ids. Issue #280 was scoped to the resource pages, and each other page would need its own registry read.
