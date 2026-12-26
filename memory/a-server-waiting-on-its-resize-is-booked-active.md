<!-- planwerk-agent: captured from b42labs/tally#162 -->

# A server waiting on its resize is booked active

**Summary**: `osmap.VMState` books nova's `resized` as `active`, so a server resized while stopped is billed without the `shutoff` modifier until its confirm or revert reports it stopped, a cost the author accepted.

Nova sets `vm_state` `resized` when the destination host finishes a resize or a cold migration, and keeps it until the resize is confirmed or reverted. The server runs on the new flavor during that wait, so it is billed as a running server.

Before #162, `resized` passed through unchanged. Every resize and cold migration left the instance in that state until a later notification or a reconciliation run moved it on. Those corrections counted as drift on clouds that lost no events.

## The accepted cost

Nova also reports `resized` for a server that was stopped before the resize, and keeps it powered off. The legacy payload's `state` is the `vm_state` and carries no power state, so neither the payload nor the table can tell the two servers apart. The stopped one is rated as `active` instead of `shutoff` (factor 0.5 in `pricing/2026-03.yaml`).

Nova confirms on its own only when `resize_confirm_window` is set. The default of 0 disables that, so the higher charge lasts until the user confirms or reverts.

## What follows

The reconciliation adapter reads the same table ([[adapters-report-what-the-collector-books]]). A server in `VERIFY_RESIZE` has no task state, so the sync does not treat it as in transition. It observes the server as `active`, which matches the collector.

A `resized` entry under `state_modifiers` in a pricing model matches only intervals that a release up to v0.5.0 booked.
