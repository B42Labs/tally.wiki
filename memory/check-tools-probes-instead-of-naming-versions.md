<!-- planwerk-agent: captured from b42labs/tally#232 -->

# `make check-tools` probes the host's tools instead of a page naming their versions

**Summary**: Name no tool release as a prerequisite; have `make check-tools` probe that each tool of the dev stack, the simulator stack and the tutorials answers, compare a version only against a minimum read from the file that holds the repository's pin (the `go` line of `go.mod`, the `# kind-minimum:` line of `deploy/kind/kind.yaml`), and in prose name the line that holds a Go version or the kind minimum instead of writing the value.

Lesson 1 of the tutorials once asked for exact releases of macOS, Docker Desktop, git, kind, kubectl, jq and curl, and five later lessons repeated the jq line. Those were the versions of the machine the tutorials were captured on. Nothing pinned them and nothing checked them, so they could only age into telling a reader whose machine works that it is wrong. A version written in the `Makefile` for this check would age the same way, as a second pin beside the ones that decide anything.

The target prints one line per tool. `missing` is a tool that is not on the path. `broken` is a tool that is installed and answers an error, such as a Docker whose engine is not running, so that this reader is not told to install Docker. `old` is a tool under a minimum.

It compares two versions, each with a pin in the repository. A kind under its minimum creates the cluster and then fails the first image load of `make up`. Go is held to the `go` line and not the `toolchain` line, because a Go that satisfies the first downloads the second itself.

A pre-release of exactly the kind minimum is `old` too, although its release digits match. kind's main branch reports that pre-release for every commit since the release before it, including commits from before the change the minimum stands for. The cost is that a build made after that change and before the release is refused as well.

A Docker engine under `DOCKER_MIN_CPUS` (4) or `DOCKER_MIN_MEMORY_GB` (8) gets a `warn` line and not a failure, because the stack comes up on less, only more slowly.

The target touches no cluster, so it runs before `make up`, where a missing tool is cheapest to find. It leaves out Node, which `docs` and `docs-build` need and `npm ci` reports clearly enough, and `helm`, which `prod-addons` needs and which is not a tool of the dev stack.

## Prose names the line, not the version

Lesson 1 and `docs/contributing/toolchain.md` once wrote literal Go versions, and both went stale with no edit to them. Renovate moves the `toolchain` line of `go.mod` on its own, and a dependency bump has moved the `go` line. Both pages now name the two lines. Lesson 1 quotes what the Go probe prints with `<go>` and `<toolchain>` in place of the versions, and `toolchain.md` writes the build image as `golang:<version>-alpine`.

The kind minimum follows the same rule. `docs/contributing/dev-stack.md` describes the `# kind-minimum:` line without its value, because the value there would be a second copy of the pin that no test compares.

The rule does not reach every pinned version. `dev-stack.md` writes the cert-manager and Envoy Gateway releases and the `kindest/node` tag, and lesson 1 writes the first two. A record of what was run, such as a capture comment or the tested kind release in `docs/how-to/cluster/use-another-gateway-api-implementation.md`, keeps its version.

## When you change the stack

- Give a tool that the dev stack or a lesson starts to need a probe in `check-tools`, and a stand-in in `deploy/kubernetes/overlays/dev/checktools_test.go`. That test runs the target with a path that holds only stand-ins and the few commands the recipe calls, so a new command in the recipe goes into its list too.
- When a new node image needs a newer kind, raise `# kind-minimum:` in the same edit. No test compares that line with the image.
- Add a version comparison only where the repository holds the pin, and read the minimum from that file.
- In a lesson's `Before you start`, name the tool and not its release.
