<!-- planwerk-agent: captured from b42labs/tally#3 -->

# Service settings carry the service prefix

**Summary**: Name the Reporting API's environment variables `TALLY_REPORTING_<NAME>` (`TALLY_REPORTING_HTTP_PORT`, not the `TALLY_HTTP_PORT` that roadmap conventions section 8 names), and leave cross-service variables such as `TALLY_LOG_LEVEL` and `TALLY_METRICS_ENABLED` unprefixed.

Section 8 of `roadmap/00-conventions.md` names `TALLY_HTTP_PORT` as the common port variable. The author chose the service prefix instead and decided not to edit the roadmap. Do not change the code to match section 8.

`TALLY_INGEST_REQUIRE_SIZE_SCHEMA` keeps the name the issue gives it, without the prefix. It is ingest's setting rather than a cross-service one, so it is the one exception to the rule.

A secret's file variant appends `_FILE` to the full variable name, as in `TALLY_REPORTING_DB_URL_FILE`. Setting both the variable and its `_FILE` form is a startup error.
