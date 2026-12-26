<!-- planwerk-agent: captured from b42labs/tally#36 -->

# A value from ingested events is refused from MetricsQL, not escaped

**Summary**: Put a cloud, resource id or project id into a MetricsQL query only through `counters.RenderQuery`, which refuses anything outside `A-Z a-z 0-9 . _ : / @ -` instead of escaping it, and refuse a configured query that matches such a value with `=~` or `!~`.

The three values come from ingested event data, while the query around them is text an operator wrote. Ingestion bounds their length and not their characters (`event.Validate`), so the check sits where the query is built. A value that closes a literal or starts an expression could select another tenant's series and put them on an invoice.

#36 first asked for `\` and `"` to be escaped, and review rejected that. MetricsQL writes literals in double quotes, single quotes and backticks, and a placeholder may sit outside any literal. An escaper for one form leaves the others open. The allowed characters have no syntactic meaning in any of these positions.

## Patterns are a second hazard

The allowed characters are inert in a literal but not in a regular expression: `.` matches any character, so `=~"{resource_id}"` can select neighbouring resources. `.` stays allowed because ids such as `1.2.3` carry it. The counter sources file is therefore refused on load when:

- an identity placeholder sits in the literal of a `=~` or `!~` matcher, or
- the query calls `label_replace`, `label_transform`, `label_match` or `label_mismatch` and substitutes an identity anywhere.

The matcher check reads the whole literal, in all three quote forms, for every matcher in the query. An earlier `[^,{}]*` version was bypassed by a quantifier: `=~"node-[0-9]{1,3}-{resource_id}"`. The function check is coarse on purpose, because finding which argument holds the placeholder needs a MetricsQL parser.
