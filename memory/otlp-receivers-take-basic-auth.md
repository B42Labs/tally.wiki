<!-- planwerk-agent: captured from b42labs/tally#108 -->

# OTLP ingest takes Basic auth and a per-address rate limit

**Summary**: Keep both OTLP receivers behind HTTP Basic auth rather than a bearer token, store the password of a real deployment as a bcrypt hash at cost 12, and rate limit both OTLP routes per client address.

Both OTLP hostnames are published through the Gateway, and the collector writes what it accepts to the billing metrics store under the labels its producer chose. Without a credential, anyone who resolves the hostname could invent usage series or fill the store's fixed volume.

Basic auth and not a bearer token, because Ceilometer's OTLP publisher takes credentials only from the userinfo of its URL and cannot set an arbitrary header. A bearer token would leave the documented push path unusable. The publisher URL, including the `ssl` parameter a TLS endpoint needs, is in `docs/how-to/observability/publish-metrics-over-otlp.md`.

The htpasswd file comes from the `tally-otlp-auth` Secret and is read at startup. The dev overlay generates a plain `user:password` line. A real deployment stores a bcrypt hash made with `htpasswd -nBC 12`, which prompts for the password. `-B` alone takes htpasswd's default cost of 5, below OWASP's floor of 10, and the Secret is readable by every role with `get secrets` in the namespace and by whoever holds an etcd backup.

A request with a wrong password costs the collector a bcrypt comparison, tens of milliseconds of CPU, and costs the sender nothing. Each step of cost doubles that work, and the comment in `otlp-rate-limit.yaml` that gives the estimate names no cost. Measure at the deployed cost before relying on the limit's headroom. The limit is 10 requests a second per client address, in `deploy/kubernetes/components/envoy-gateway/otlp-rate-limit.yaml`:

- The first rule gives each source address its own bucket (`sourceCIDR` with `type: Distinct`). A rule without `clientSelectors` is one bucket for every publisher on both hostnames, and an unauthenticated sender can empty it for all of them.
- The second rule has no selectors. It is the route default for sources the IPv4 matcher does not select, such as IPv6 clients, which stay unlimited without it.

The limit exists only where an overlay lists the `envoy-gateway` component. The dev and prod overlays both do.

Two gaps are accepted. A local limit counts per address and per proxy replica, so a flood spread over many addresses still reaches bcrypt. Closing that gap takes the Global type and a rate limit service, which this tree does not deploy.

Basic auth at the proxy was rejected. Envoy's basic auth filter takes only SHA-1 htpasswd entries, and the Secret holds bcrypt hashes in production and a plain line in dev.
