<!-- planwerk-agent: captured from b42labs/tally#175 -->

# The compose stack and the dev cluster reach each other over the `kind` network

**Summary**: Connect the compose stack and the dev cluster over the Docker network `kind` (the cluster by the node's address and the Gateway's node port, a container by its alias and container port), never through the host with `host-gateway` or `host.docker.internal`, and add no platform switch.

Before #175 the stack assumed Docker Desktop. The compose services reached the cluster through `host-gateway`, and pods reached the simulator as `host.docker.internal`. On a Docker Engine on Linux `host-gateway` is `docker0`, where kind publishes nothing, because the node's ports bind `127.0.0.1`. Only Docker Desktop resolves `host.docker.internal`. On Linux the collector delivered nothing and the exporter job stayed down.

## One path for both platforms

The project rejected both a Linux note in the setup lesson and a platform switch (a compose override file, an `ifeq` on `uname`). CI runs no kind cluster ([[ci-never-runs-a-cluster]]), so with one path a maintainer's run on macOS exercises the wiring a Linux reader gets.

## Compose to cluster

- `deploy/compose/compose.yaml` declares `kind` as `external`. kind creates that bridge network and never deletes it.
- `extra_hosts` maps the nip.io names to `${TALLY_KIND_NODE_IP}`, and the URLs name node port 30443, which `deploy/kubernetes/overlays/dev/envoyproxy.yaml` pins for the https listener. The names stay so that the Gateway's certificate and routes still match.
- `kind_node_ip` in the `Makefile` reads the address on every `make simulator-up`, because the cluster may have been recreated. It reads a running node only. A stopped node keeps its network entry, with an address that Docker prints as nothing or as `invalid IP`, depending on the version.

## Cluster to compose

A container that the cluster dials gets an alias on `kind` and is dialed on its container port: `tally-openstack-simulator:8080` and `tally-openstack-collector:8080`. Pods resolve an alias because CoreDNS forwards to the node's resolver, which is Docker's. Between runs no container answers, so the scrape targets are down.

The ports that compose publishes on `127.0.0.1` are for the developer's host, not for the cluster.

## What the network exposes

The broker stays on the stack's own network, because on `kind` every pod could reach it with the guest password. The simulator's control endpoint is on `kind`, where every pod of a kind cluster on the machine reaches it. That is accepted ([[the-simulator-refuses-a-browser-on-every-route-that-changes-a-run]]).

## When you add a connection

Extend `deploy/compose/compose_test.go` and `deploy/kubernetes/overlays/dev/manifest_test.go`, which hold the aliases, the ports and the node port to each other. No test searches the tree for the two old host names.

The stack assumes a Docker network named `kind`. Podman, rootless Docker and a network renamed through `KIND_EXPERIMENTAL_DOCKER_NETWORK` were left out of scope.
