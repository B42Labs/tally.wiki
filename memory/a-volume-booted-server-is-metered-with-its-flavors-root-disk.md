<!-- planwerk-agent: captured from b42labs/tally#85 -->

# A volume-booted server is metered with its flavor's root disk

**Summary**: A server booted from a volume is booked with its flavor's root disk as `disk_gb`, so a simulated one runs on a flavor with no root disk, and a change to the collector's disk size needs the same change in the reconciliation adapter.

A server booted from a volume reports the root disk of its flavor (`root_gb`), and cinder reports its root volume as well. When the flavor has a root disk, that disk is billed twice: once as the instance's `disk_gb` and once as the volume's `size_gb`. Tally does not correct it:

- The collector sums `root_gb` and `ephemeral_gb` into `disk_gb` (`diskGB` in `internal/providers/openstack/mapping.go`). The empty `image_ref_url` of such a server only leaves `image_id` out.
- The reconciliation adapter sums the flavor's root and ephemeral disk the same way (`flavorSize` in `internal/reporting/reconciliation/adapters/openstack.go`).

The instance is then rated for `disk_gb` and its root volume for `size_gb`, under the `openstack.instance` and `openstack.volume` entries of `pricing/2026-03.yaml`.

What follows from this:

- The simulator gives a server that boots from a volume the flavor `c1.large` (`bootVolumeFlavor` in `internal/providers/openstack/simulator/world.go`), which has a root disk of 0. The flavor sits outside `flavors` so that the classic draws over the catalog stay as they are.
- A change that corrects the size in the collector needs the same change in the adapter, or a sync reports drift ([[adapters-report-what-the-collector-books]]).
