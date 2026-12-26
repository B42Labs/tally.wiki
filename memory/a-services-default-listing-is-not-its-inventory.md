<!-- planwerk-agent: captured from b42labs/tally#229 -->

# A reconciliation adapter asks for a service's full inventory, not its default listing

**Summary**: A reconciliation adapter asks each service for everything it holds, not for its default listing, and sends a second listing where one query cannot return all of it.

A default listing can leave out resources, even for an admin. The missed-delete pass books a delete for every live row that the listings do not name, so a default filter can end the billing of a resource that still occupies the cloud. The run completes, and its deletes look like any other missed delete. A passing admin-scope probe ([[a-sync-proves-its-account-sees-every-project]]) and a listing walked to its end ([[an-incomplete-listing-is-never-read-as-deletion]]) do not show it.

The adapter once listed glance with no query. On a 2025.1 test cloud running v0.6.0, all seven hidden images were booked deleted while glance reported each one `active` (#229). The adapter now asks glance for `visibility=all`, then for `visibility=all&os_hidden=true`, and observes both listings.

Before you add a listing, read in the service's source which filters it applies to a request that names none, for an admin too.

For a type that takes two listings, follow `listImages`:

- One observe closure serves both, so one ownerless flag spans them.
- Walk the second even after the first failed. Holding the type back stops only its deletes.
- Order them so that the routine change between the two requests is the harmless one. An image hidden between them is observed twice. One un-hidden between them is booked deleted, and the next run revives it ([[a-sync-revives-a-wrongly-deleted-resource-at-the-poll]]).
- Teach the simulator's fake the second query. A fake that ignores it answers with every resource again ([[the-fake-openstack-api-answers-from-the-oracle]]).
