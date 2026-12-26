<!-- planwerk-agent: captured from b42labs/tally#2 -->

# Intervals are half-open and billing periods are UTC months

**Summary**: Treat every time range as `[from, to)` and every billing period as a UTC calendar month, and query with `>= from` and `< to`.

An event exactly on a boundary belongs to the next interval, so one instant is never billed twice. UTC avoids 23-hour and 25-hour days at daylight saving changes. `BETWEEN` includes its upper bound, so it breaks the half-open rule.

`internal/core/timeline` is the one shared fold for projection replay, the lifecycle endpoint and metering, so do not write another fold. It orders events by `(timestamp, received_at, event_id)`. It closes an interval only when `state`, `size` (deep equality), `project_id` or `application` changes, so an event that changes none of them splits nothing. It drops zero-length intervals. Time arithmetic uses whole seconds, and minutes are derived from seconds.
