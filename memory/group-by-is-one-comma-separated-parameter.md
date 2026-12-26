<!-- planwerk-agent: captured from b42labs/tally#185 -->

# group_by stays one comma-separated parameter

**Summary**: Keep `group_by` on `/api/v1/stats/events` and `/api/v1/stats/resources` at `style: form` with `explode: false`, and never accept a repeated `group_by`.

The two forms exclude each other here. With `explode: true`, `group_by=cloud,event_type` is one value, `cloud,event_type`, and not a list. Accepting the repeated form `group_by=cloud&group_by=event_type` would therefore give up the comma-separated form.

The console's Reporting API client sends the list joined with commas (`internal/console/reporting/client.go`), and so does any client that follows the contract. The contract says the parameter is given once, and a repeated `group_by` is answered with a problem document. [[a-value-the-validator-lets-through-is-still-a-validation-problem]] describes how that refusal is answered.
