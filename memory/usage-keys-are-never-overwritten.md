<!-- planwerk-agent: captured from b42labs/tally#35 -->

# No size member may take the usage key `minutes` or `count`

**Summary**: The engine derives the usage keys `minutes` and `count` itself, so no provider size member may take either name, and a size that does fails the metering run instead of one value overwriting the other.

A usage object holds the provider's size members, the engine's `minutes` and `count`, and the counter metrics (roadmap/03 decision D9). Neither merge order is right for a size member with one of these names. Writing the engine's value over it drops a quantity the customer pays for, such as a listener or object count, and the implicit count invariant would then confirm the value written over it. Keeping the provider's value bills a number the engine did not derive. The engine therefore refuses such a size rather than merging it.

Ingestion does not refuse such an event. Refusing the names at ingestion would be the better boundary, but it changes the ingest contract and needs a decision on events already stored, so the refusal stays at metering for now.

Metering reports the resource under `metering.InvariantReservedUsageField` and fails the period with no drafts. The size stays in the append-only history, so each later period whose interval overlaps it meets the same refusal.
