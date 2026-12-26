<!-- planwerk-agent: captured from b42labs/tally#28 -->

# Review Pattern: Path Rule the Request Reaches Around

**Review-Area**: security
**Detection-Hint**: A route, deny rule, proxy allow-list or comment that keeps callers from some paths of a server, while another way in exists: a datasource or reverse proxy that forwards a caller's path, a sibling endpoint or percent-encoded spelling of a denied prefix, or endpoints a proxy answers before its route map
**Severity**: CRITICAL
**Category**: security
**Applies-When**: A change publishes a service through a Gateway or Ingress, points a server-side forwarder at a backend, or restricts a backend by path
**Sources**: b42labs/tally#28

## What to check

- Does the published service forward a caller-supplied path to a backend? Then whoever holds the forwarder's permission reaches the whole backend, writes and admin calls included. Find every endpoint that forwards, not only the one named `proxy`.
- Does a rule deny a prefix in front of the server? Look for a sibling endpoint with the same effect, and for a percent-encoded spelling that the server decodes after the Gateway has matched.
- Is the limit at the far end, on what the forwarder can reach or on the backend itself? A rule at the edge is only an outer ring.
- Does the filtering proxy answer some paths itself (health, metrics, flags, reload, pprof) ahead of its allow-list?
- Can another caller reach the backend port directly? If nothing restricts the network, close the dangerous endpoint on the backend.
- Does a comment justify publishing a whole host with a claim about authentication? Check the claim for every endpoint.
- Does a test assert the refused paths as well as the allowed ones, and has someone tried them against the real image?

## Why it matters

The gap does not show. The manifest reads as restricted, every probe passes and every dashboard renders. In one change, an anonymous viewer could reach the metrics store's delete API through Grafana's datasource proxy. The first limit at the Gateway missed the sibling resources endpoint and encoded paths. The read proxy that replaced it as the bound still served its own pprof and reload endpoints ahead of its route map.
