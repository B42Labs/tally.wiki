<!-- planwerk-agent: captured from b42labs/tally#9 -->

# The collector reads unversioned nova notifications only

**Summary**: The collector parses only the unversioned notification format, so a deployment is configured with `notification_format = unversioned` and `notify_on_state_change = vm_state` and the collector gets no second parser for the versioned format.

WP 1.12 of the Phase 1 roadmap (`roadmap/01-phase-1-core-platform-openstack.md`) allowed either choice: require the unversioned format, or handle versioned payloads. The author chose the requirement and decided to document it in `docs/how-to/openstack/connect-the-collector.md` instead of working around it in code.

The mapping table knows only the unversioned payloads. A nova that publishes versioned notifications therefore produces no event for them, and an unmapped type is counted as skipped.
