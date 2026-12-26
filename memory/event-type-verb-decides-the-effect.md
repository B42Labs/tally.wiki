<!-- planwerk-agent: captured from b42labs/tally@f48a94c341162c8a72c6c405845f3d1195f79720 -->

# The event type alone decides create, delete or update

**Summary**: An event type with a `create` segment creates, one with a `delete` segment deletes, and every other type updates, so a collector sends only event types whose segments match what happened to the resource.

This keeps the core free of platform code. A collector maps the provider's shape onto the normalized payload envelope: `payload.state`, `payload.size`, and an optional `payload.provider` for raw provider data. The core never reads `payload.provider`, which exists for debugging and audit. A new event type needs no core change when its verb segment is right.

`event.Categorize` matches whole dot-separated segments, so `compute.instance.create.end` creates, and a segment such as `recreate` does not match `create`. Check a new mapping against these rules:

- `compute.instance.delete.start` counts as a delete and ends the resource's billing. Forward the phase that marks the completed change (`.end`). Forward a `.start` only when the start itself changes what is billed, as `shoot.hibernate.start` does by changing state.
- A create requires `payload.state` and `payload.size`.
- Every event except a delete requires `payload.state`.
- An absent `payload.size` means the size is unchanged.
- The top-level `project_id` is the owner at and after the event.

Reconciliation sends `sync.create`, `sync.update` and `sync.delete`, which categorize by the same rule.
