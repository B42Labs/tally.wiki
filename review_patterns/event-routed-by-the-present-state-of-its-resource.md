<!-- planwerk-agent: captured from b42labs/tally#296 -->

# Review Pattern: Event Routed by the Present State of Its Resource

**Review-Area**: reliability
**Detection-Hint**: An ingest or enrichment step that picks an event's resource type, key, owner or size from what the projection, a rule table or a per-batch memory holds now, without comparing the event's `timestamp` with the time that state held; a job that ends or re-keys a resource while collector batches for it are in flight
**Severity**: CRITICAL
**Category**: correctness
**Applies-When**: A change makes the ingest pipeline decide something about an event from stored or batch state, or adds a writer that moves, ends or re-keys a resource that events still arrive for
**Sources**: b42labs/tally#296

## What to check

- Where does an event go that is delivered late and dated before the state changed? It belongs to the life it happened in.
- What about an event dated inside a life that has ended, and one at the exact instant of the delete? A bound that is not strict reopens an interval there.
- Can an event overtake its create? Can one without a size arrive after the delete?
- Does per-batch memory carry the decision for a late event onto later events of the same resource?
- Is the read of the state locked against the writer that changes it, so that no batch looks a resource up before a move and folds after it?
- After each arrival order, is the resource live under at most one key?
- Do tests deliver each pair of events in both orders, in one batch and in two?

## Why it matters

Collectors buffer events, so they arrive late and out of order. Routing by present state opens a second live row or puts current events behind the end of a closed one, and the time is billed twice or not at all. The stored event keeps the wrong type, because events are never rewritten. Review of the bare-metal re-typing found a late sized event moved to before the sync's move, a late power-off of a deleted server opening a live `instance` row, a late event in a batch dragging the resource's current events onto the ended row, and a batch that read the projection without a lock while a sync moved the server.
