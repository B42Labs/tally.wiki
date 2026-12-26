<!-- planwerk-agent: captured from b42labs/tally#295 -->

# A new path a sync requests needs its own GET access rule

**Summary**: When a sync starts to request a new path with its Keystone token, give the credential a `GET` rule that names it as `/**/<path>`, never a bare `/**`, and document what the path can answer beyond what a run reads, because a rule matches neither the query nor the microversion header.

A bare `/**` lets whoever holds a leaked credential read every project's resources on that service, such as image data, ports, backups, hypervisors and amphorae. The #170 setup first used `/**` on the ground that the path an API receives differs between deployments. Review found that ground wrong: keystonemiddleware turns `**` into `.*` anywhere in a pattern, the start included, so a leading `/**/` absorbs the API version, a project ID and a URL prefix.

Take each path from the requests a full run sends. The #170 review logged those requests through the fake cloud, and a Python port of keystonemiddleware's `_path_matches` matched every path of a run while refusing the image file, port, backup, hypervisor and amphora paths.

A rule matches the request's method, the API's `service_type` and the request path. The `service` of a rule is that `service_type` under `[keystone_authtoken]`, and the catalog has to list it. Otherwise the API answers every request of the credential with 401.

The query is not part of the match, because keystonemiddleware compares [`request.path`](https://github.com/openstack/keystonemiddleware/blob/9401c513219f86008d1df380a10d57464bb20b2d/keystonemiddleware/auth_token/__init__.py#L586). A new query on a covered path therefore needs no rule. The `images` rule covers both image listings and the `shares/detail` rule both share listings, so an operator keeps the credential they have.

## A rule cannot pin what a path answers

A rule does not match a header such as the microversion header either, so it admits every answer the path can give, not only the one a run asks for. Manila's `shares/detail` is the case. Below microversion 2.9 it lists every share's export locations ([the view](https://github.com/openstack/manila/blob/415064aa991b1382ddebed47fa6028c96f4b0e3f/manila/api/views/shares.py#L134-L137)), which a run never reads because it asks for 2.69. A leaked credential with the share rule therefore tells its holder where every project's shares are exported.

No rule closes this, so the how-to and the explanation page state it. The documentation first claimed that a leaked credential reads what a run reads and nothing more, and the #325 review found that false for this rule. Before you add a rule, read what the service answers on that path at older API versions.

## Failures and upkeep

A request that no rule matches answers 401, and the run fails with it. The one exception is nova's version document: a 401 there only logs the microversion negotiation warning. The token request needs no rule, because it goes to Keystone with the credential's secret before a token exists. The version documents of glance, neutron and octavia need none either, because those APIs answer them before keystonemiddleware runs.

The #170 rules were derived from source and from the logged requests, and none of them ran against a real cloud. The one real-cloud report ran five `/**` rules on OSISM 2025.1.

A credential keeps the rules it was created with. To cover a new path, an operator creates a credential that carries the rule and replaces the entry the Secret carries. The how-to and the explanation page both list the rules, so both change with the new one.

See also [[a-sync-is-made-read-only-at-the-credential-not-at-the-role]].
