<!-- planwerk-agent: captured from b42labs/tally#292 -->

# Tally reports unused and oversized resources and never acts on them

**Summary**: Tally's reports on volumes, instances, floating IPs and routers only name what is unused, oversized or at its limit; Tally never deletes, stops, resizes, releases, archives or tags a resource, because that stays with the project that owns it.

#288 set this limit for the unattached-volume report: Tally "reports and does not act", and deleting, archiving and tagging a volume are non-goals. #292 repeated it for idle and oversized instances, with stopping, resizing and deleting an instance as non-goals. The package comments of `internal/reporting/unattached`, `internal/reporting/instanceusage` and `internal/reporting/network` each say that the report reads and does not act.

#292 also excluded recommending a flavor. The instance report names the shares used, and which flavors a cloud offers is not in Tally.

Treat a request for a cleanup or resize action as a new product decision, not as an extension of a report. Such an action would give the report a write path into the cloud.
