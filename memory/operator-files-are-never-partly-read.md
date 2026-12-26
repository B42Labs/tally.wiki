<!-- planwerk-agent: captured from b42labs/tally#289 -->

# An operator's YAML file is refused whole when part of it would be ignored

**Summary**: Decode an operator-written configuration file strictly (refuse an unknown key and a second YAML document, and fail on a named path that cannot be read instead of falling back), and make a key you add later optional, so that older files still load.

Each of these mistakes is silent when the loader accepts it. A misspelled `event_typ` leaves a counter source measuring nothing. A second document, appended to add another team's counters, drops its sources from every draft. A wrong path drops a billed metric.

`counters.Parse` follows the rule. It sets `KnownFields(true)` and refuses a second document with an error, so a misspelled key and an appended document both fail the run before the first query. `counters.Load` fails on a path it cannot read, and it reads only an explicitly empty path as no counter sources. `instanceusage.LoadQueries` decodes the usage queries file the same way.

`reconciliation.LoadConfig` does not follow the rule. It calls `yaml.Unmarshal`, which ignores an unknown key and every document after the first. #36 noted this and left it unchanged because it was outside the counter sources work. Do not copy that behavior into a new loader.

## Adding a key to a strict file

A file written for an earlier release lacks the new key, so the key is optional. #289 added `egress` to the usage queries file. A file without it still loads, and `sent_bytes` stays NULL. `tally-reporting` then warns once at start. That warning comes only when `TALLY_REPORTING_VM_URL` is set, because the file is read at start only then. `queriesFile` decodes the key as a `yaml.Node`, which tells a missing key from an empty expression, and an empty one is refused.

A release from before the key refuses a file that holds it and exits at start, but only when `TALLY_REPORTING_VM_URL` is set. Without the URL that release never reads the file. Say so where the key is documented, and tell the operator to remove it before a rollback, as `docs/how-to/observability/report-network-usage.md` does.
