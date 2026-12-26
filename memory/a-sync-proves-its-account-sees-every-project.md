<!-- planwerk-agent: captured from b42labs/tally#229 -->

# A sync proves its account sees every project before it observes

**Summary**: Establish the reconciliation account's reach by asking nova for one server across all projects before any listing, abort the run on refusal, and add no setting that names the admin role or skips the check.

Nova refuses an account without the reach: it answers `all_tenants` with a 403. The other services do not refuse. Cinder and manila accept `all_tenants` and ignore it for an account they do not admit, and neutron, glance and octavia have no such flag. Each narrows the listing to the caller's own project and answers 200, and the framework cannot tell that answer from a complete one. The missed-delete pass would then book a delete for every other project's rows, which ends their billing. No later run removes those deletes. Once the account's reach is restored, a run observes the resources live and books a `sync.create` at poll time, and the interval between stays unrated ([[a-sync-revives-a-wrongly-deleted-resource-at-the-poll]]).

`probeAdminScope` in `internal/reporting/reconciliation/adapters/openstack.go` sends that one request before any type is listed. It reads the first page only, because nova links a next page even for a limit of one. A refusal aborts the run. So does a cloud with no compute endpoint, since nothing else can establish the scope.

The probe does not compare a role name. A name on the token proves nothing about what the token can list, and a name in `adapter_config` could be chosen to match a role the token already holds. Only the cloud knows what its `policy.yaml` resolves `context_is_admin` to, so the probe asks the cloud, and no setting names the role.

## What the probe does not cover

The probe proves nova's rule and nothing else. Under the stock policies that is enough for the project scope, because the role nova's rule asks for is the role the other services treat as admin. A deployment that grants nova's two rules to a role of its own, and leaves the other services alone, gets a passing probe and narrowed listings. Such a role is not supported.

#170 turned down extending the probe: no request proves the scope of cinder, neutron, glance or octavia, because each answers a narrowed listing with 200. The explanation page warns about that configuration instead.

The probe also says nothing about a service's default filters, which narrow a listing for an admin too. See [[a-services-default-listing-is-not-its-inventory]].

The object gateway's bucket listing is outside the probe. It signs in with its own key pair, and the gateway refuses a user without the capability instead of narrowing the listing.

See [[an-incomplete-listing-is-never-read-as-deletion]] and [[a-sync-is-made-read-only-at-the-credential-not-at-the-role]].
