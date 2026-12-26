<!-- planwerk-agent: captured from b42labs/tally#167 -->

# Dev runs the production kustomize base on kind behind one Gateway

**Summary**: Deploy dev and prod from the shared `deploy/kubernetes/base` with kustomize and no Helm chart of Tally's own, behind one Gateway with no per-service NodePorts or host ports, keep passwords and implementation-specific objects out of that base (a new protection in `components/envoy-gateway` also goes into the how-to for other implementations), and publish no metrics store, alerting UI or database listener in prod.

Dev and prod share the kustomize base. An overlay sets the hostnames, the certificate issuer and the Secrets, and lists the components it runs. The prod overlay also points the images at the registry and sets their tags. The kind cluster runs the dev stack. Tilt drives the loop of build, `kind load` and redeploy. The dev stack runs the OpenStack collector and simulator outside the cluster, beside a RabbitMQ broker, in `deploy/compose/compose.yaml`. The prod overlay runs the collector in the cluster through `components/openstack-collector`.

Traffic enters through one Gateway. Each published service has an `HTTPRoute` or `GRPCRoute`. The base also carries a `TCPRoute` for Postgres on the Gateway's `postgres` listener, which the prod overlay removes. The kind node publishes only the Gateway's three ports, bound to `127.0.0.1`, so no service gets a host port of its own.

## Tally's manifests are kustomize only

The repository ships no Helm chart of its own. A chart was optional when the migration Job and the sync CronJob were added, and it was left out: `roadmap/00-conventions.md` names kustomize as the deployment surface dev and prod share, and a chart would be a second one to keep in step. `make prod-addons` installs Envoy Gateway and cert-manager from their upstream Helm charts. No Tally manifest goes through Helm.

The collector, the migration Job and the sync are components under `deploy/kubernetes/components/`, and each of them states in its `kustomization.yaml` what an overlay supplies. The dev overlay lists neither `migrations` nor `reconciliation`. `make migrate` runs the CLIs from the checkout there, and a sync at wall time would observe the simulated cloud outside its month.

## The base names no Gateway implementation

A cluster behind another Gateway API implementation has no CRDs for Envoy Gateway's objects, and its apply fails on them. The `GatewayClass`, the rate limits and the 403 filters therefore live in `components/envoy-gateway`, which both overlays list. `TestBaseNamesNoImplementation` in `deploy/kubernetes/base/manifest_test.go` refuses a `GatewayClass`, an `ExtensionRef` filter and any API group outside its list.

The neutral form is Gateway API and not plain `Ingress`. An Ingress needs controller-specific annotations for gRPC, the redirect and TLS, which would tie the base to one controller again.

Core Gateway API has neither a rate limit nor a response without a backend, so the base has no substitute for them. `docs/how-to/cluster/use-another-gateway-api-implementation.md` lists each protection the operator has to supply and a check for it, because a missing one causes no error. When you add an object to the component, add its replacement and check there, or say why it needs none. No test ties the two together.

The repository's stacks run Envoy Gateway only. Neutrality rests on the static test and on one manual run against Traefik v3.7.13, which did not cover certificate issuance through the listener, OTLP traffic or a LoadBalancer.

## Hostnames and certificates

The dev overlay serves each published service under `*.tally.127-0-0-1.nip.io`, which resolves to `127.0.0.1` without `/etc/hosts` edits. A self-signed CA `ClusterIssuer` in cert-manager signs its certificate.

The prod overlay reads every hostname and external URL from `hosts.yaml` through kustomize replacements. Its Let's Encrypt issuer solves HTTP-01, which cannot issue a wildcard, so the certificate names each published hostname. A new published hostname needs an entry in `hosts.yaml`, in the certificate's `dnsNames` and in the replacements. The LoadBalancer has to pass the client's address on, because the rate limits count per address.

In dev, HTTP and HTTPS are published on host ports 8081 and 8443, because Docker Desktop without the `com.docker.vmnetd` helper, and rootless Docker or Podman, cannot publish a port below 1024. Only the host side moves: the node ports, the Envoy Service ports and the Gateway listeners keep their standard numbers. The dev URLs that a browser opens therefore carry `:8443`, and the dev overlay patches that port into the HTTP-to-HTTPS redirect.

## What prod does not publish

The prod overlay removes the VictoriaMetrics, vmalert and Alertmanager routes, whose UIs answer without a credential, and turns off Grafana's `/metrics`. It also removes the Postgres listener and its `TCPRoute`, because a `TCPRoute` on a LoadBalancer would put the database on the internet. An operator reaches those services with `kubectl port-forward`. `TestNothingUnauthenticatedIsPublished` in `deploy/kubernetes/overlays/prod/manifest_test.go` pins the exact deletions. The listener is removed by index, and the test holds that index to the name `postgres`.

## Passwords stay out of the base

A password written in the base would be the password of every deployment built on it, published in this repository, while the base also publishes Postgres through the Gateway. Manifests in the base name a Secret, and each overlay sets its value: the dev overlay as a literal, and the prod overlay from an untracked file under the same key.

An initdb script that needs a password reads it from the environment and passes it to `psql` as a variable (`PASSWORD :'engine_password'`), so a quote in the value cannot become SQL. A `secretKeyRef` that only a first start reads, such as `engine-password`, is `optional: true`. A Secret without that key would otherwise keep the database pod from starting.
