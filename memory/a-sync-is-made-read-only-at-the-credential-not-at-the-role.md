<!-- planwerk-agent: captured from b42labs/tally#170 -->

# A sync is made read-only at the credential, not with a reader role

**Summary**: Get least privilege for reconciliation from `GET` access rules on an application credential of an admin account, keep that credential optional, and add no support for reader, system reader or custom `policy.yaml` roles and no per-project enumeration.

The role behind the credential stays `admin`, so every listing is complete. The restriction is on the credential: keystonemiddleware answers a request that no rule matches with 401, a write included. The account's password is not restricted by the rules, so it stays out of the Secret the Reporting API mounts.

#170 answered the request for a read-only role with documentation alone, and the adapter's behavior did not change. The steps are in `## Restrict the account to read requests` of `docs/how-to/openstack/reconcile-a-cloud.md`. The upstream policy facts are in `## Why no reader account passes` of `docs/explanation/how-reconciliation-observes-a-cloud.md`.

## Turned down

- **A custom read-only role in `policy.yaml`.** Cinder and glance list every project for an admin context alone. Neutron does the same for an admin context and for the `service` role (or `advsvc`) that OpenStack services call one another with. Such a role is either an admin in those services, or it passes the probe with nova's rules while other listings narrow and the missed-delete pass books permanent deletes. See [[a-sync-proves-its-account-sees-every-project]].
- **Per-project enumeration with the stock `reader` role.** It needs one token per project inside the run's budget. A project the account holds no role on would read as deleted. Nova gives a non-admin neither `deleted=true` nor private flavors.
- **The restricted credential as the guide's default.** `## Before you start` keeps asking for an admin-scoped account, because the credential depends on `service_type` in every API the sync reads and fails on a default Kolla cinder.

See also [[each-request-of-a-sync-gets-its-own-access-rule]].
